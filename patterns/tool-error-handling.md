# Tool Error Handling for Agents

1. Catch exceptions from every tool call
2. Convert them into clear messages the LLM can understand
3. Let the agent decide whether to retry, skip, or ask the user

Example message format returned to the agent:

```text
TOOL_ERROR: web_search failed
Reason: rate limit exceeded (429)
Suggestion: wait 30 seconds and retry, or use a different query
```
