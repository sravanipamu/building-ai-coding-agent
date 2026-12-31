# Building an AI Coding Agent

Building an AI coding agent from scratch in Python, one phase at a time, like a small version of Claude Code or Cursor. No frameworks: every line is plain Python you can read.

Each phase **fixes one problem** of the phase before it. Each phase is in its own folder and runs on its own.

| Phase | Folder | The problem | What we add | Tools |
|-------|--------|-------------|-------------|-------|
| 1 | [phase-1-foundation](phase-1-foundation/) | We need a way to talk to an AI model | A terminal chat with a local model (Ollama), live streaming answers | 0 |
| 2 | [phase-2-agent-loop](phase-2-agent-loop/) | A chatbot can only **talk**, it can't **do** anything | The agent loop + a `bash` tool: the AI runs commands and keeps going until the job is done | 1 |
| 3 | [phase-3-file-tools](phase-3-file-tools/) | Doing file work through `bash` is fragile and unsafe | File tools (read, write, edit, list, search), locked inside the project folder | 6 |
| 4 | [phase-4-smart-context-compression-tool](phase-4-smart-context-compression-tool/) | Long sessions fill the AI's memory | Memory compression + project rules from `CLAUDE.md` | 7 |
| 5 | [phase-5-skills-tool](phase-5-skills-tool/) | Special know-how in the instructions makes every call big | Skills: a short menu, full instructions loaded only when needed | 8 |
| 6 | [phase-6-planning-tool](phase-6-planning-tool/) | Big jobs drift: steps forgotten, wrong order, "done" too early | A task list with dependencies, kept outside the chat so compression can't erase it | 9 |
| 7 | [phase-7-subagents-tool](phase-7-subagents-tool/) | Big reading jobs fill the main chat with file contents | Subagents: a helper with its own empty memory does the job and returns only a summary | 10 |
| 8 | [phase-8-background-tool](phase-8-background-tool/) | The main agent sits and waits while a subagent works | Background subagents: helpers run on their own threads, and their summaries arrive when ready | 12 |

Start with [Phase 1](phase-1-foundation/README.md).

## The one idea behind everything

**The LLM never does anything itself. It only reads text and writes text.**

- It can't remember. The agent sends the **whole conversation** on every call.
- It can't run commands or touch files. It **asks** for a tool by name, and **our Python code** runs it and sends back the result as text.
- It can't keep a plan. **Our Python code** keeps the task list, and the LLM reads it as text.

Every phase is about the same split: **the LLM thinks, the Python code acts and remembers.**

## The full data flow (Phase 8)

This is what happens inside the finished agent when you type a message. Each box is labeled with the phase that added it.

```
                          You type a message
                                  │
                                  ▼
                 ┌─────────────────────────────────┐
                 │ /command?  (/tasks, /compact…)  │──yes──► run it, wait for next message
                 └────────────────┬────────────────┘
                                  │ no
                                  ▼
                 add the message to `messages`                         [Phase 1]
                                  │
  ┌──────────────────────────────►│
  │                               ▼
  │              ┌─────────────────────────────────┐
  │              │ Shrink old tool results;        │                   [Phase 4]
  │              │ summarize the chat if too big   │
  │              └────────────────┬────────────────┘
  │                               ▼
  │              ┌─────────────────────────────────┐
  │              │ Mailbox: background task done?  │                   [Phase 8]
  │              │ → add its summary to the chat   │
  │              └────────────────┬────────────────┘
  │                               ▼
  │              ┌─────────────────────────────────┐
  │              │ tick(): task stuck too long?    │                   [Phase 6]
  │              │ → add a reminder                │
  │              └────────────────┬────────────────┘
  │                               ▼
  │              ┌─────────────────────────────────┐
  │              │ Send to the LLM:                │
  │              │  • system prompt                │                   [Phase 1]
  │              │      + skills menu              │                   [Phase 5]
  │              │      + CLAUDE.md rules          │                   [Phase 4]
  │              │  • messages (the whole chat)    │                   [Phase 1]
  │              │  • tool definitions (12)        │                   [Phase 2]
  │              └────────────────┬────────────────┘
  │                               ▼
  │              answer streams to the screen word by word             [Phase 1]
  │                               │
  │                               ▼
  │                    LLM asked for a tool?                           [Phase 2]
  │                       │               │
  │                      yes              no ──────► final answer. Done.
  │                       ▼
  │              ┌─────────────────────────────────┐
  │              │ Our code runs each tool:        │
  │              │  bash                           │                   [Phase 2]
  │              │  read/write/edit/list/search    │                   [Phase 3]
  │              │  compact                        │                   [Phase 4]
  │              │  load_skill                     │                   [Phase 5]
  │              │  task                           │                   [Phase 6]
  │              │  subagent → same loop, new chat │                   [Phase 7]
  │              │  background_run → own thread    │                   [Phase 8]
  │              │  check_background               │                   [Phase 8]
  │              └────────────────┬────────────────┘
  │                               ▼
  │              add the tool results to `messages`
  │                               │
  └───────────────────────────────┘   (at most 50 rounds)
```

### What is sent to the LLM on every call

```python
system   = SYSTEM_PROMPT + skills_menu + claude_md    # built once at startup
messages = [                                          # grows every round
    {"role": "user",      "content": "add a /health route and test it"},
    {"role": "assistant", "tool_calls": [ task(create, "Read app.py") ]},
    {"role": "tool",      "content": "Created task #1: Read app.py"},
    {"role": "assistant", "tool_calls": [ read_file("app.py") ]},
    {"role": "tool",      "content": "1  from flask import Flask ..."},
    ...
]
tools    = [bash, read_file, write_file, edit_file, list_files,
            search_files, compact, load_skill, task, subagent,
            background_run, check_background]   # names + descriptions + inputs
```

The LLM's reply is either **text** (the answer, and the loop stops) or **tool calls** (the loop runs them and goes around again).

## How the flow grows, phase by phase

```
Phase 1   You ─► LLM ─► answer
                 (one call, no tools)

Phase 2   You ─► ┌► LLM ─► tool? ─yes─► run bash ─┐
                 └────────────────────────────────┘   no ─► answer
                 (the agent loop: the heart of every coding agent)

Phase 3   same loop, 5 more tools for files, every path checked by safe_path()

Phase 4   same loop, + clean up memory BEFORE every LLM call
                     + CLAUDE.md rules in the system prompt

Phase 5   same loop, + skills menu in the system prompt
                     + load_skill tool brings full instructions on demand

Phase 6   same loop, + task list kept OUTSIDE the chat
                     + "plan first" rule in the system prompt
                     + stuck reminder BEFORE every LLM call

Phase 7   same loop, + subagent tool runs the SAME loop again with an empty chat
                     + only the summary comes back to the main chat

Phase 8   same loop, + background_run starts a subagent on its own thread, no waiting
                     + finished summaries are added BEFORE every LLM call
```

The loop from Phase 2 **never changes**. Every later phase adds tools, or adds something that runs before each LLM call, or adds text to the system prompt.

## Where each kind of information lives

| Information | Where it lives | Added in | Survives compression? |
|---|---|---|---|
| The conversation | `messages` list | Phase 1 | ❌ shrunk or summarized |
| Tool results | `messages` list | Phase 2 | ❌ only the last 3 stay in full |
| Project rules (`CLAUDE.md`) | system prompt | Phase 4 | ✅ never removed |
| Skills menu | system prompt | Phase 5 | ✅ never removed |
| A loaded skill | `messages` list (tool result) | Phase 5 | ❌ but can be loaded again |
| The task list | `TaskManager` (Python memory) | Phase 6 | ✅ never removed |
| A subagent's chat | its own `messages` list | Phase 7 | ➖ thrown away when it finishes; only the summary is kept |
| Background tasks and their summaries | `BackgroundManager` (Python memory) | Phase 8 | ✅ the task record stays; the summary added to the chat can be shrunk |

## Run any phase

Every phase runs the same way. You need **Python 3.10+** and **[Ollama](https://ollama.com/download)** running.

```bash
ollama pull qwen2.5:7b-instruct          # download the model (once)

cd phase-8-background-tool               # or any phase folder
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt

python -m agent.cli
```

Everything runs on your own computer: free, no API key, your data stays on your machine.
