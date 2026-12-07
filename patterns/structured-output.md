# Structured Output Pattern

Force the model to return clean, parseable data.

```text
Respond ONLY with valid JSON matching this schema:

{
  "answer": string,
  "confidence": number (0-1),
  "sources": string[]
}

Do not include any text outside the JSON object.
```

Then parse with `json.loads()`. If parsing fails, retry with a stricter prompt or use a validator.
