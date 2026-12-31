# Build an AI Coding Agent — Phase 7: Subagents

**The problem:** some jobs need a lot of reading. If the Phase 6 agent reads 20 files to answer one question, all 20 files land in its memory. The chat fills up, and the AI loses focus on the main job.

**The fix in Phase 7:** the agent can give a job to a **subagent**, a helper with its own empty memory. The helper does the work and sends back **only a short summary**.

- 🧹 **Clean memory**: the files the helper reads never enter the main chat
- 🎯 **Focus**: the helper sees only its own task
- 🔒 **Two types**: `explore` (look) and `general` (look and change)
- 🏠 **Still fully local** with [Ollama](https://ollama.com): free, no API key

## Quick start

You need **Python 3.10+** and **[Ollama](https://ollama.com/download)** running.

```bash
ollama pull qwen2.5:7b-instruct         # download the model (once)

python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt

python -m agent.cli                     # start the agent
```

**Try it:** ask *"Use the subagent tool with agent_type explore to read requirements.txt and summarize which dependencies it lists."* Then type `/inspect` to see the parent's and the child's AI calls.

> ⚠️ The agent changes real files in the folder you start it from. Try it in a folder you don't mind changing.

## Data flow

```
 PARENT (main agent, 10 tools)            CHILD (subagent, 4 or 6 tools)

 You type a message
         │
         ▼
 AI calls subagent(prompt, type) ───────► starts with an EMPTY chat
         │                                + only the prompt
         │                                        │
         │                                        ▼
      waits...                            ┌► AI ─► tool? ─yes─► run it ─┐
         │                                └─────────────────────────────┘
         │                                        │ no
         ▼                                        ▼
 summary is added to the chat ◄────────── last message = the summary
         │                                (the child's chat is thrown away)
         ▼
 AI writes the final answer
```

**Example:** the "Try it" question above.

```
Parent: AI → subagent("Read requirements.txt and list all dependencies", explore)
Child:  AI → read_file requirements.txt      ← the file stays in the child's chat
Child:  AI → "It lists one dependency: ollama"
Parent: AI → final answer                    ← the parent only saw that one sentence
```

The child runs the **same agent loop** as the parent, just with a new `messages` list.

## The two types

| Type | Tools | Use it for |
|------|-------|------------|
| `explore` | `bash`, `read_file`, `list_files`, `search_files` | Reading, searching, summarizing |
| `general` (default) | the same 4 + `write_file`, `edit_file` | Work that changes files |

A child can't start its own subagents: neither type gets the `subagent` tool.

> ⚠️ `explore` is meant to be read-only, but it still has `bash`, which can change files.

## Good to know

- **Not parallel.** The parent waits for the child, and two subagents run one after the other. Phase 7 saves **memory**, not time.
- **The child knows only its prompt.** It can't see the main chat, so the prompt must include everything it needs.
- **The parent sees only the summary.** Any detail the child leaves out is lost.
- **At most 30 rounds** per child (the parent has 50).

## What changed in the code

```
agent/
├── cli.py               ✨ adds the subagent tool and a "use a subagent
│                           for big reading jobs" rule in the system prompt
└── parallel/            ✨ NEW folder
    └── subagent.py      picks the child's tools, runs the loop, returns the summary
```

Everything else is the same as Phase 6, including the commands. The agent now has **10 tools**: the 9 from Phase 6 plus **`subagent`**.

## What's next

**Phase 8: Background.** The parent stops waiting: subagents run in the background while it keeps working.
