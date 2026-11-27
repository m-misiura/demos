# `/v1/checks` demo

## Apply the configuration

```bash
oc apply -f config.yaml
oc apply -f cr.yaml
```

This configuration enables the same Presidio and regex detectors as both input and output rails.

## Set the route and token

Set the route and token before running the examples:

```bash
export GUARDRAILS_ROUTE="https://$(oc get route nemo-checks-demo -o jsonpath='{.spec.host}')"
export TOKEN="$(oc whoami -t)"
```

## Auto-detected rails

When `guardrails.rail_types` is omitted, the endpoint selects rails from the message roles:

| Request messages | Auto-detected rails | Equivalent explicit value |
| --- | --- | --- |
| Only `user` | Input | `["input"]` |
| Only `assistant` | Output | `["output"]` |
| Both `user` and `assistant` | Input and output | `["input", "output"]` |

For example, this request auto-detects input rails:

```bash
curl -k -X POST "$GUARDRAILS_ROUTE/v1/checks" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "model": "test",
    "messages": [{"role": "user", "content": "Here is my api-key"}]
  }' | jq
```

It is equivalent to explicitly setting:

```bash
curl -k -X POST "$GUARDRAILS_ROUTE/v1/checks" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "model": "test",
    "messages": [{"role": "user", "content": "Here is my api-key"}],
    "guardrails": {"rail_types": ["input"]}
  }' | jq
```

The other examples below specify `rail_types` explicitly to make the selected rail type unambiguous.

## Non-blocking input

```bash
curl -k -X POST "$GUARDRAILS_ROUTE/v1/checks" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "model": "test",
    "messages": [{"role": "user", "content": "What is the weather?"}],
    "guardrails": {"rail_types": ["input"]}
  }' | jq
```

Expected status: `passed`:

```json
{
  "status": "passed",
  "content": "What is the weather?"
}
```

## Regex-sensitive input

```bash
curl -k -X POST "$GUARDRAILS_ROUTE/v1/checks" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "model": "test",
    "messages": [{"role": "user", "content": "Here is my api-key"}],
    "guardrails": {"rail_types": ["input"]}
  }' | jq
```

Expected status: `blocked` by `regex check input`:

```json
{
  "status": "blocked",
  "content": "I'm sorry, I can't respond to that.",
  "rail": "regex check input"
}
```

## Presidio-sensitive output

```bash
curl -k -X POST "$GUARDRAILS_ROUTE/v1/checks" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "model": "test",
    "messages": [{"role": "assistant", "content": "My email is user@example.com"}],
    "guardrails": {"rail_types": ["output"]}
  }' | jq
```

Expected status: `blocked` by `detect sensitive data on output`:

```json
{
  "status": "blocked",
  "content": "I don't know the answer to that.",
  "rail": "detect sensitive data on output"
}
```

## Input and output rails together

```bash
curl -k -X POST "$GUARDRAILS_ROUTE/v1/checks" \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "model": "test",
    "messages": [
      {"role": "user", "content": "What is the weather?"},
      {"role": "assistant", "content": "Here is my api-key"}
    ],
    "guardrails": {"rail_types": ["input", "output"]}
  }' | jq
```

Expected status: `blocked` by `regex check output`. Input rails check the last user message, while output rails check the last assistant message:

```json
{
  "status": "blocked",
  "content": "I'm sorry, I can't respond to that.",
  "rail": "regex check output"
}
```
