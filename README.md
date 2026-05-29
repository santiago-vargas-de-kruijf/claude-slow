# claude-slow

A Claude skill that shifts Claude from autonomous editor to deliberate guide. Invoke it with `/slow` and Claude will stop editing your files, answer in one sentence, draw a Mermaid diagram if the concept has structure, offer code only when you ask for it, and close every response with one question to check your understanding.

This skill is for engineers who need to absorb information at their own pace — not watch Claude race through file edits and walls of text. Think of it as StackOverflow mode: concept first, diagram second, code on request.

## Install

### Option 1 — As a plugin via the marketplace (recommended)

Inside any Claude Code session:

```
/plugin marketplace add santiago-vargas-de-kruijf/claude-slow
/plugin install slow@slow-marketplace
```

### Option 2 — Manual install (no marketplace)

Personal (available in every project):

```bash
git clone <this-repo> /tmp/claude-slow
cp -r /tmp/claude-slow/plugins/slow/skills/slow ~/.claude/skills/
```

Project-local (shared with collaborators via git):

```bash
mkdir -p .claude/skills
cp -r path/to/this-repo/plugins/slow/skills/slow .claude/skills/
```

## Usage

In any Claude Code conversation:

- `/slow` — activate guide mode for the rest of the conversation
- `/slow --no-diagram` — skip the Mermaid diagram step
- `/slow --code` — include a code snippet in the current response without asking
- `/slow off` — exit guide mode and return to default Claude behavior

Flags can be combined: `/slow --no-diagram --code`.

## What guide mode does

1. **One sentence first.** The direct answer — no preamble.
2. **Diagram before code.** If the concept has structure, a Mermaid diagram appears before any code.
3. **Code on request.** Claude offers code ("Want to see the implementation?") but never dumps it unprompted.
4. **No file edits.** Claude describes what to change and where — you apply it.
5. **One follow-up question.** Every response closes with a single question to pace understanding.

## Repository layout

```
claude-slow/
├── .claude-plugin/
│   └── marketplace.json
├── plugins/
│   └── slow/
│       ├── .claude-plugin/
│       │   └── plugin.json
│       └── skills/
│           └── slow/
│               └── SKILL.md
└── README.md
```

## License

MIT
