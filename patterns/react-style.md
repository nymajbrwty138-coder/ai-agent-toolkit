# ReAct-style Pattern

A simple pattern for tool-using agents:

1. **Thought** — Reason about the current state
2. **Action** — Choose and call a tool
3. **Observation** — Read the tool result
4. Repeat until the task is solved
5. **Final Answer**

This pattern works well with most LLM function-calling interfaces.
