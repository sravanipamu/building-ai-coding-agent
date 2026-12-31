# Build an AI Coding Agent — Phase 8: Background

**The problem:** in Phase 7 the parent **waits** while a subagent works. If the helper needs a minute, the main agent does nothing for a minute, even when it has other work to do.

**The fix in Phase 8:** the agent can start a subagent **in the background**. It gets a task number back right away and keeps working. The summary is added to the chat later, when it's ready.

- ⏩ **No waiting**: the main agent keeps going while the helper works
- 👥 **More than one at a time**: start several helpers, each on its own thread
- 📬 **Automatic delivery**: summaries land in a mailbox, and the loop adds them to the chat
- 🤫 **Quiet helpers**: background helpers print nothing, so the screen stays readable
- 🏠 **Still fully local** with [Ollama](https://ollama.com): free, no API key

## Quick start

You need **Python 3.10+** and **[Ollama](https://ollama.com/download)** running.

```bash
ollama pull qwen2.5:7b-instruct         # download the model (once)

python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt

python -m agent.cli                     # start the agent
```

**Try it:** start two background tasks. Paste this as one line:

```text
Call background_run two times now. First call: prompt='Read the file agent/tools/bash.py and summarize it', agent_type='explore'. Second call: prompt='Read the file agent/tools/registry.py and summarize it', agent_type='explore'.
```

Both start right away as `#1` and `#2`. Wait about 30 seconds, then ask *"What did the background tasks find?"* You'll see `[Background task completed]` once for each finished task. Type `/inspect` to see the summaries that were added to the chat.

> ⚠️ The agent changes real files in the folder you start it from. Try it in a folder you don't mind changing.

## Data flow

```
 MAIN THREAD (parent, 12 tools)           BACKGROUND THREAD (child, 4 or 6 tools)

 You type a message
         │
         ▼
 AI calls background_run(prompt, type) ─► starts with an EMPTY chat
         │                                + only the prompt
         ▼                                        │
 "Background subagent #1 started"                 ▼
         │                                ┌► AI ─► tool? ─yes─► run it ─┐
         ▼                                └─────────────────────────────┘
 keeps working...                                 │ no
         │                                        ▼
         ▼                                last message = the summary
 before the next AI call:                         │
 empty the mailbox into the chat ◄─── 📬 mailbox ◄┘
         │
         ▼
 AI sees the summary and uses it
```

The child is the **same subagent** as in Phase 7. Only two things are new: it runs on its own thread, and it runs with `quiet=True`.

The background thread never touches the main chat. It only drops its summary in the mailbox, and the main thread picks it up.

## Wait or don't wait?

| | Phase 7: `subagent` | Phase 8: `background_run` |
|---|---|---|
| The parent | Waits | Keeps working |
| The summary comes back | As the tool result | Later, through the mailbox |
| Use it when | The next step **needs** the answer | There is **other work** to do meanwhile |

Both take the same inputs: a `prompt`, and a type (`explore` or `general`).

There is also `check_background`, which lists every background task and its status. The agent doesn't need to keep calling it, because summaries arrive on their own.

## Good to know

- **Summaries arrive only while the agent is working.** If a task finishes while you're at the `>` prompt, you'll see it after your next message.
- **It may not be faster.** All agents share one Ollama model. If Ollama handles one request at a time, they take turns. To allow more at once, start it with `OLLAMA_NUM_PARALLEL=3 ollama serve` (this uses more memory).
- **Don't let two agents edit the same file.** They share one folder and nothing locks the files.
- **Quitting loses unfinished work.** `/quit` doesn't wait for background tasks.
- **`[done]` means finished, not correct.** An error inside the child also comes back as a normal summary, so read it.
- **Name exact files in the prompt.** Asked to summarize a whole folder, the small 7B model may wrongly say it's empty.

## What changed in the code

```
agent/
├── cli.py               ✨ adds the 2 new tools and a "when to use
│                           background_run" rule in the system prompt
├── core/
│   ├── loop.py          ✨ empties the mailbox before each AI call,
│   │                       and can run quietly
│   └── streaming.py     ✨ can read the AI's answer without printing it
└── parallel/
    ├── subagent.py      ✨ passes the quiet setting to the loop
    └── background.py    ✨ NEW: starts the threads, tracks the tasks,
                            holds the mailbox
```

Everything else is the same as Phase 7, including the commands. The agent now has **12 tools**: the 10 from Phase 7 plus **`background_run`** and **`check_background`**.

## What's next

**Phase 9: Teams.** Background helpers get a name, a role and a memory that lasts from one task to the next, so they become teammates.
