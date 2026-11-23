# Building an AI Coding Agent

Building an AI coding agent from scratch in Python, one phase at a time.
Each phase adds one new skill to the agent. Each phase is in its own folder and runs on its own.

| Phase | Folder | What we add |
|-------|--------|-------------|
| 1 | [phase-1-foundation](phase-1-foundation/) | A terminal chat program that talks to a local AI model (Ollama) with live streaming answers |
| 2 | [phase-2-agent-loop](phase-2-agent-loop/) | Agent loop: the agent can use a tool (run terminal commands) |
| 3 | [phase-3-file-tools](phase-3-file-tools/) | File tools: the agent can read, write, edit and search files, locked inside the project folder |
| 4 | [phase-4-smart-context-compression-tool](phase-4-smart-context-compression-tool/) | Smart context: the agent shrinks and summarizes its own memory, and follows project rules from `CLAUDE.md` |
| 5 | [phase-5-skills-tool](phase-5-skills-tool/) | Skills: the agent keeps a short menu of skills and loads a skill's full instructions only when it needs them |

Start with [Phase 1](phase-1-foundation/README.md).
