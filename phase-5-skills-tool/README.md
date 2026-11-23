# Build an AI Coding Agent — Phase 5: Skills

**The problem:** to do special jobs well (review code, build an MCP server, work with PDFs), the AI needs detailed instructions. If we put all of them in the agent's instructions up front, every AI call carries thousands of extra words, even for "fix this typo". That is slow, costs memory, and confuses the AI.

**The fix in Phase 5:** the agent keeps only a short **menu** of skills in its instructions, and loads a skill's full instructions **only when it needs them**.

- 📚 **Skills are plain files**: `skills/<name>/SKILL.md`, no code needed
- 📋 **Menu always visible**: name + one line per skill (~100 tokens each)
- 📖 **Loads full instructions on demand**: with the new `load_skill` tool
- 🏠 **Still fully local** with [Ollama](https://ollama.com): free, no API key

## Quick start

You need **Python 3.10+** and **[Ollama](https://ollama.com/download)** running.

```bash
ollama pull qwen2.5:7b-instruct         # download the model (once)

python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt

python -m agent.cli                     # start the agent
```

**Try it:** ask *"what skills are available?"* (answered from the menu, no tool), then *"review the code in agent/memory/compression.py"*. You'll see `[tool: load_skill] skill_name=code-review` before the review. Type `/debug` to see the loaded skill in memory.

> ⚠️ The agent changes real files in the folder you start it from. Try it in a folder you don't mind changing.

## The idea in 2 layers

### 1. The menu (always in the instructions)

When the agent starts, it reads every `SKILL.md` and puts only the **name and description** into its instructions:

```
Available skills (4 total):
  1. agent-builder: Design and build AI agents with tool-calling, planning, and multi-agent patterns.
  2. code-review: Review code for quality, bugs, security issues, and best practices.
  3. mcp-builder: Build MCP (Model Context Protocol) servers that expose tools, resources, and prompts to AI agents.
  4. pdf: Read, create, merge, and manipulate PDF files.
```

Small and cheap, so the AI always knows what skills exist.

### 2. The full instructions (only when needed)

When a task matches a skill, the AI calls `load_skill`, and the full body of that `SKILL.md` comes back as a tool result:

```
AI:   load_skill("code-review")
tool: # Skill: code-review
      ## Review Checklist
      1. Correctness ... 2. Security ... 3. Performance ...
```

Now the AI follows those steps to do the job.

**Why not load everything up front?**

```
All skills up front                 Menu + load on demand
───────────────────                 ─────────────────────
4 skills × ~2,000 tokens            4 skills × ~100 tokens (menu)
= ~8,000 tokens on EVERY call       + ~2,000 tokens only when one is used
```

Think of a library: you carry the **catalog**, and take out a **book** only when you need it.

## Data flow

What happens after you ask *"review agent/memory/compression.py"*:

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
      │ 2. Send to the AI:            │
      │    rules + skills menu +      │
      │    CLAUDE.md + memory         │
      └───────────────┬───────────────┘
                      │
                      ▼
          Task matches a skill on the menu?
               │               │
              yes              no
               │               │
               ▼               │
      ┌─────────────────┐      │
      │ 3. load_skill   │      │
      │  (full steps    │      │
      │   into memory)  │      │
      └────────┬────────┘      │
               └───────┬───────┘
                       ▼
      ┌───────────────────────────────┐
      │ 4. Use tools to do the work,  │
      │    following the skill        │
      └───────────────┬───────────────┘
                      │
                      ▼
               Show the answer
```

**Example:** you ask *"review agent/memory/compression.py"*.

1. The AI sees `code-review` on the menu and calls `load_skill("code-review")`.
2. The checklist comes back as a tool result. Back to the AI.
3. The AI calls `read_file` on `compression.py`.
4. The AI writes the review, following the checklist and output format from the skill.

Only step 3 is new. The rest of the loop is the same as Phase 4.

## Writing your own skill

Create `skills/<name>/SKILL.md`:

```markdown
---
name: git-commit
description: Write clear git commit messages from staged changes.
---

# Git Commit Skill

1. Run `git diff --staged` to see the changes.
2. Write a short subject line (max 50 characters).
...
```

- The part between `---` is the **menu entry**. Write the description clearly: the AI uses it to decide when to load the skill.
- Everything after it is the **full instructions**, loaded only when needed.
- Restart the agent to pick up new or edited skills.

**Where it looks** (a project skill with the same name wins):

1. `skills/` in this repo: the 4 bundled skills
2. `skills/` in the folder you start the agent in: your project's own skills

## Skills and compression

| | Menu | Loaded skill |
|---|---|---|
| Where it lives | Instructions | Chat memory (a tool result) |
| Removed by compression? | ❌ never | ✅ yes: shrunk after 3 newer tool results, or dropped by a summary |

If a skill gets removed, the AI can simply call `load_skill` again. The menu is still there.

## Commands

| Command | What it does |
|---------|-------------|
| `/compact` | Summarize the chat now |
| `/tokens` | Show roughly how big the memory is |
| `/debug` | List every message in memory (first 80 characters) |
| `/clear` | Forget the whole chat |
| `/model` | Show the model |
| `/inspect` | Show every AI call's input and output (see the skills menu in the instructions) |
| `/clear-inspect` | Clear the `/inspect` records |
| `/help` | Show the commands |
| `/quit` | Exit |

No new commands in this phase.

## Tools

The agent now has **8 tools**: the 7 from Phase 4 (`bash`, `read_file`, `write_file`, `edit_file`, `list_files`, `search_files`, `compact`) plus the new **`load_skill`**.

## What changed in the code

```
agent/
├── cli.py               ✨ builds the skills menu into the instructions, adds the load_skill tool
└── knowledge/           ✨ NEW folder
    └── skills.py        finds SKILL.md files, builds the menu, loads full skills

skills/                  ✨ NEW folder
├── agent-builder/SKILL.md
├── code-review/SKILL.md
├── mcp-builder/SKILL.md
└── pdf/SKILL.md
```

Everything else is the same as Phase 4.

**Want to experiment?** Add a new folder in `skills/` with a `SKILL.md`, restart the agent, and ask *"what skills are available?"*. Your skill should be on the list.

> ℹ️ Smaller local models sometimes skip `load_skill` and answer directly. If that happens, ask explicitly: *"use the code-review skill to review ..."*.

## What's next

**Phase 6: Planning.** An agent without a plan drifts. The agent gets a task list it keeps outside the chat memory, so the plan survives compression.
