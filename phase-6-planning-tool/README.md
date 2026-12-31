# Build an AI Coding Agent — Phase 6: Planning

**The problem:** give the Phase 5 agent a big job like *"build a Flask app with a database, 3 routes and tests"* and it often drifts. It forgets a step (the tests never get written), does steps in the wrong order, or says "Done!" halfway through. And when Phase 4 compression summarizes the chat, the details of what was already finished can disappear.

Skills (Phase 5) tell the agent **how** to do a job. Nothing yet tracks **what's done and what's left**.

**The fix in Phase 6:** the agent gets a **task list**, a checklist it writes *before* it starts and ticks off as it goes. The list lives in Python memory, **outside** the chat, so compression can never erase it.

- ✅ **A new `task` tool**: create, update, list, get and delete tasks
- 🔗 **Dependencies**: "task 2 can't start until task 1 is done"
- 🎯 **One thing at a time**: only one task can be in progress
- ⏰ **Stuck reminder**: if one task takes too long, the agent gets a nudge
- 🏠 **Still fully local** with [Ollama](https://ollama.com): free, no API key

## Quick start

You need **Python 3.10+** and **[Ollama](https://ollama.com/download)** running.

```bash
ollama pull qwen2.5:7b-instruct         # download the model (once)

python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt

python -m agent.cli                     # start the agent
```

**Try it:** ask *"create a folder calc with a Python calculator module and a test file, then run the tests"*. You'll see `[tool: task]` calls first (the plan), then the real work. Type `/tasks` at any time to see the checklist.

> ⚠️ The agent changes real files in the folder you start it from. Try it in a folder you don't mind changing.

## Skills vs. tasks

| | Phase 5: Skills | Phase 6: Tasks |
|---|---|---|
| Answers the question | *How do I do this kind of job?* | *What's done, and what's next?* |
| Like a... | Recipe book | Checklist on the fridge |
| New tool | `load_skill` | `task` |
| Fixes | Agent doesn't know special procedures | Agent forgets steps, works out of order, stops early |

A good cook needs both. The agent can load the `code-review` skill **and** plan the review as 4 tasks.

## Who does what

```
┌──────────────────────────┐                     ┌──────────────────────────┐
│           LLM            │  task(create/update)│        tasks.py          │
│        (thinking)        │ ──────────────────► │     (memory + rules)     │
│                          │                     │                          │
│ • decides the steps      │ ◄────────────────── │ • stores the list        │
│ • decides the order      │   result as text    │ • blocks wrong order     │
│ • does the real work     │   "Task #2 is       │ • only 1 in progress     │
│                          │    blocked by #1"   │ • counts rounds          │
└──────────────────────────┘                     └──────────────────────────┘
```

`tasks.py` does **not** plan. The **LLM** decides how to split the work, because the system prompt tells it to plan first. `tasks.py` is the notebook: it remembers the list and enforces the rules.

## The `task` tool

| Action | What it does | Example |
|--------|-------------|---------|
| `create` | Add a task (status: pending) | `task(action="create", subject="Write tests", blocked_by=[2])` |
| `update` | Change status or description | `task(action="update", task_id=1, status="completed")` |
| `list` | Show every task | `task(action="list")` |
| `get` | Show one task in detail | `task(action="get", task_id=2)` |
| `delete` | Remove a task | `task(action="delete", task_id=3)` |

Statuses: `[ ]` pending · `[>]` in_progress · `[x]` completed

```
Tasks:
  #1 [x] Read app.py
  #2 [>] Add /health route
  #3 [ ] Write test (blocked by: [2])
```

## The 3 rules

### 1. Blocked tasks can't start

A task created with `blocked_by=[1]` can't become `in_progress` or `completed` until task #1 is completed.

```
AI:   task(action="update", task_id=2, status="in_progress")
tool: Error: Task #2 is blocked by: #1
```

The tool returns an error message instead of crashing, so the AI reads it and does task #1 first.

### 2. Only one task in progress

If the AI starts task #3 while #2 is in progress, #2 is moved back to `pending` automatically. This keeps the AI focused.

### 3. Stuck reminder

Before every AI call, the loop calls `tick()`, which counts rounds. If the same task has been in progress for **8 rounds**, a reminder is added to the chat. At **16 rounds** a stronger one is added:

```
<reminder>Task #2 "Add route" has been in progress for 8 rounds. If you're still
working on it, keep going. If it has grown larger than expected, consider
splitting it into smaller sub-tasks.</reminder>
```

The wording is careful: it says *"mark it completed only if the work is actually done"*, so the easy way out is **not** to pretend the task is finished.

## Data flow

What happens after you type a message:

```
              You type a message
                      │
                      ▼
      ┌───────────────────────────────┐
      │ 1. Shrink / summarize memory  │   same as Phase 4
      └───────────────┬───────────────┘
                      │
                      ▼
      ┌───────────────────────────────┐
      │ 2. tick(): a task stuck for   │   ✨ NEW
      │    8 or 16 rounds?            │
      │    yes → add a reminder       │
      └───────────────┬───────────────┘
                      │
                      ▼
      ┌───────────────────────────────┐
      │ 3. Send to the AI:            │
      │    rules (+ "plan first") +   │
      │    skills menu + CLAUDE.md +  │
      │    memory + 9 tool definitions│
      └───────────────┬───────────────┘
                      │
                      ▼
             AI wants to use a tool?
               │               │
              yes              no
               │               │
               ▼               ▼
      ┌─────────────────┐   ┌─────────────────┐
      │ 4. Run the tool │   │ Show the answer │
      │  (task, bash,   │   │      Done       │
      │   read_file...) │   └─────────────────┘
      │  save the result│
      └────────┬────────┘
               │
               └──────► back to step 1
```

**Example:** you ask *"add a /health route to app.py and test it"*.

```
Round 1: AI → task create ×3    "Read app.py", "Add route" (blocked by 1), "Write test" (blocked by 2)
Round 2: AI → task update #1 in_progress, read_file app.py
Round 3: AI → task update #1 completed, #2 in_progress, edit_file app.py
Round 4: AI → task update #2 completed, #3 in_progress, write_file test_app.py
Round 5: AI → bash "pytest"
Round 6: AI → task update #3 completed
Round 7: AI → "Done! I added /health and the test passes."   ← no tool call → exit loop
```

Only step 2 and the `task` tool are new. The rest of the loop is the same as Phase 5.

## How the AI sees the task list

The AI can't look inside `tasks.py`. It only sees the task list as **text that comes back to it**, in 3 ways:

1. **The result of its own call.** Every `create` and `update` returns the task's new state.
2. **Asking for it.** It calls `task(action="list")` or `get`.
3. **The reminder.** The only time `tasks.py` speaks without being asked.

The list is **not** added to every AI call automatically, and `/tasks` prints to **your** terminal only.

## Tasks and compression

| | Chat memory | Task list |
|---|---|---|
| Where it lives | `messages` list (sent to the AI) | `TaskManager._tasks` dictionary (Python memory) |
| Removed by compression? | ✅ yes: old tool results shrunk, or the whole chat summarized | ❌ never |
| After compression | The AI may forget what it finished | The AI calls `task(action="list")` and sees the exact status |

That's the main reason the list lives outside the chat: **the AI's memory can fade, but the plan can't.**

> ℹ️ The list is **not** saved to disk. It lives for one session and is gone when you quit. The `/tasks` help text says "persistent", but that means it survives compression, not restarts.

## Inside `tasks.py`

Everything is one dictionary plus a few `if` checks:

```python
self._tasks = {}          # all tasks, by ID
self._next_task_id = 1    # next ID to give out
self._round = 0           # loop rounds, for reminders
```

One task looks like this:

```python
{"id": 2, "subject": "Add route", "description": "",
 "status": "pending",
 "blocked_by": [1],      # must wait for these
 "blocks": [],           # these are waiting for me (filled in automatically)
 "started_at": None}     # round when it became in_progress (starts the reminder clock)
```

| Function | What it does |
|----------|-------------|
| `handle()` | Entry point for the AI. Checks the inputs, calls the right function, **always returns text** |
| `_create()` | Checks that `blocked_by` tasks exist, gives an ID, links both ways (`blocked_by` ↔ `blocks`) |
| `_update()` | Rule 1 (blockers done?), rule 2 (demote other in-progress task), starts or stops the clock |
| `_delete()` | Removes the task and cleans its ID out of every other task's links |
| `tick()` | `_round += 1`, then `age = _round - started_at`. Returns a reminder at exactly 8 and 16 |

## Commands

| Command | What it does |
|---------|-------------|
| `/tasks` ✨ NEW | Show the task list |
| `/compact` | Summarize the chat now |
| `/tokens` | Show roughly how big the memory is |
| `/debug` | List every message in memory (first 80 characters) |
| `/clear` | Forget the whole chat |
| `/model` | Show the model |
| `/inspect` | Show every AI call's input and output |
| `/clear-inspect` | Clear the `/inspect` records |
| `/help` | Show the commands |
| `/quit` | Exit |

## Tools

The agent now has **9 tools**: the 8 from Phase 5 (`bash`, `read_file`, `write_file`, `edit_file`, `list_files`, `search_files`, `compact`, `load_skill`) plus the new **`task`**.

## What changed in the code

```
agent/
├── cli.py               ✨ "plan first" in the system prompt, creates TaskManager,
│                           adds the task tool and the /tasks command
├── core/
│   └── loop.py          ✨ calls tick() before every AI call, adds any reminder
└── planning/            ✨ NEW folder
    └── tasks.py         the task list, its rules and the stuck reminder
```

Everything else is the same as Phase 5.

**The new system prompt rule** (in `cli.py`) is what makes the AI plan:

```
For simple one-step requests, act directly. For multi-step or complex
work, plan first with the `task` tool:
- Create your tasks BEFORE starting any work, not after.
- Mark each task in_progress when you begin it, completed as soon as
  it's done — don't leave finished work in pending or in_progress.
- Don't create tasks retroactively to log work you already finished.
```

**Want to experiment?** In `agent/planning/tasks.py`:
- `SOFT_NAG_AGE = 8` / `HARD_NAG_AGE = 16`: when reminders fire. Set them to `2` and `4` to see one quickly.
- `MAX_TASKS = 50`: the most tasks the list can hold.

> ℹ️ Smaller local models sometimes skip planning and start working right away. If that happens, ask explicitly: *"plan this with the task tool first, then ..."*.

## What's next

**Phase 7: Subagents.** Some tasks are big enough to give to a helper. The agent learns to start a child agent with its own clean memory, and gets back only the result.
