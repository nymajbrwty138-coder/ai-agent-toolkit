# AI Agent Toolkit

Practical tools, utilities, and patterns for building reliable AI agents and LLM applications.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## Goal

Most agent demos look good until you try to use them in real projects.  
This toolkit focuses on the practical parts:

- Clean tool interfaces
- Error handling patterns
- Structured outputs
- Simple memory helpers
- Prompt + tool composition

---

## Structure

```text
ai-agent-toolkit/
├── tools/          # Reusable agent tools (coming)
├── utils/          # Helper functions
├── patterns/       # Common agent patterns
│   ├── retry-with-backoff.md
│   ├── structured-output.md
│   └── tool-error-handling.md
├── examples/       # Minimal working examples
│   └── minimal-agent-loop.md
└── prompts/        # System & tool prompts
    └── system-reliable-agent.md
```

---

## Key Patterns Included

- **Retry with exponential backoff** — handle flaky APIs
- **Structured output** — force clean JSON from the model
- **Tool error handling** — make failures understandable to the agent
- **Minimal agent loop** — conceptual reference implementation

---

## Related Projects

- [awesome-mcp-skills](https://github.com/nymajbrwty138-coder/awesome-mcp-skills)
- [mcp-skill-forge](https://github.com/nymajbrwty138-coder/mcp-skill-forge)
- [neural-prompt-lab](https://github.com/nymajbrwty138-coder/neural-prompt-lab)

---

## Status

Actively improved. Core patterns and examples are now available.

---

## License

MIT
