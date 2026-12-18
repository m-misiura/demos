# Check email addresses with Presidio and OpenTelemetry

One input rail checks for `EMAIL_ADDRESS` using NeMo's `/v1/checks` endpoint. No main LLM, model server or API key is needed.

An existing collector can read structured verdicts from container stdout and forward them to ELK or Splunk independently of OpenTelemetry traces and metrics. This demo uses the collector's debug exporter. External forwarding and OpenShift audit logging are outside its scope.

## Deploy

Use an OpenShift demo project with the NeMo Guardrails operator. The collector DaemonSet uses the `hostmount-anyuid-v2` SCC and a read-only mount of node pod logs. The demo exposes a route without configuring authentication.

```bash
oc apply -k .
```

When the Guardrails pod is ready, set the route:

```bash
GUARDRAILS_URL=$(oc get route presidio-email-checks -o jsonpath='https://{.spec.host}')
```

## Check a message without an email address

```bash
curl -sS "$GUARDRAILS_URL/v1/checks" \
  -H 'Content-Type: application/json' \
  -d '{"model":"","messages":[{"role":"user","content":"Please contact me tomorrow."}]}' | jq .
```

```json
{
  "status": "passed",
  "content": "Please contact me tomorrow."
}
```

## Check a message with an email address

```bash
curl -sS "$GUARDRAILS_URL/v1/checks" \
  -H 'Content-Type: application/json' \
  -d '{"model":"","messages":[{"role":"user","content":"Email me at alex@example.com."}]}' | jq .
```

```json
{
  "status": "blocked",
  "content": "I don't know the answer to that.",
  "rail": "detect sensitive data on input"
}
```

## Inspect stdout and OpenTelemetry

The ConfigMap's `config.py` registers a custom `PresidioStdout` adapter without changing the NeMo image or the built-in Presidio action. Its JSON verdicts exclude prompt and response text. The command below shows only verdicts. Other server diagnostics may contain input text.

```bash
oc logs deploy/presidio-email-checks -c nemo-guardrails --since=1h \
  | jq -R 'fromjson? | select(.event == "guardrail.evaluation")'
```

Example stdout for both requests

```text
{
  "event": "guardrail.evaluation",
  "severity": "INFO",
  "interaction_id": "d2f310ae-4c16-4afb-9b29-398435f68cf4",
  "rail_type": "input",
  "rail": "detect sensitive data on input",
  "verdict": "ALLOW"
}
{
  "event": "guardrail.evaluation",
  "severity": "INFO",
  "interaction_id": "ac822026-c561-40d2-8d80-c5283b99d5ba",
  "rail_type": "input",
  "rail": "detect sensitive data on input",
  "verdict": "BLOCK"
}
```

The collector reads those verdicts from pod logs and receives traces and metrics over OTLP. Wait a few seconds, then inspect its debug output.

```bash
oc logs -l app.kubernetes.io/name=presidio-otel-collector --since=1h --tail=-1 \
  | grep -E 'Body: Str\(\{"event":"guardrail.evaluation"|rail\.stop:|SeverityText:'
```

Example collector output for both requests

```text
 SeverityText: INFO
Body: Str({"event":"guardrail.evaluation","severity":"INFO","interaction_id":"b2e58a06-e677-46fc-8a34-d521b447bf70","rail_type":"input","rail":"detect sensitive data on input","verdict":"BLOCK"})
SeverityText: INFO
Body: Str({"event":"guardrail.evaluation","severity":"INFO","interaction_id":"ed674903-f331-4c8e-91ce-d4388c766f7b","rail_type":"input","rail":"detect sensitive data on input","verdict":"ALLOW"})
SeverityText: INFO
Body: Str({"event":"guardrail.evaluation","severity":"INFO","interaction_id":"33ba0d2c-943a-49ef-b832-658ae5bca842","rail_type":"input","rail":"detect sensitive data on input","verdict":"BLOCK"})
SeverityText: INFO
Body: Str({"event":"guardrail.evaluation","severity":"INFO","interaction_id":"d2f310ae-4c16-4afb-9b29-398435f68cf4","rail_type":"input","rail":"detect sensitive data on input","verdict":"ALLOW"})
SeverityText: INFO
Body: Str({"event":"guardrail.evaluation","severity":"INFO","interaction_id":"ac822026-c561-40d2-8d80-c5283b99d5ba","rail_type":"input","rail":"detect sensitive data on input","verdict":"BLOCK"})
     -> rail.stop: Bool(false)
     -> rail.stop: Bool(true)
```

For this rail, expect `rail.stop: Bool(true)` for a block and `Bool(false)` for a pass. Match the verdict's `interaction_id` between stdout and collector logs.

## Remove the demo

```bash
oc delete -k .
```
