# yet-another-handover

Use YaHo (Yet another Handover) when you need to share the full context with another LLM or a colleague, so they can pick up the work without the actual conversation.

It borrows some ideas from [claude-handover-skill](https://github.com/flexscalex/claude-handover-skill) and [claude-handover](https://github.com/fergalbittles/claude-handover).

No emojis.

> [!WARNING]
> Read everything before you share it: the document leaves out personal names and email addresses, but keeps IDs, URLs, code, messages and your rules. Companion files can still contain names and email addresses.
>
> Credentials are left out on purpose. The handover lists the ones needed, so pass them on separately, for example through a password manager.

**What it contains**

- A briefing: status, next step, gotchas and dead ends
- The rules you set for the work, word for word
- Your original request, and the decisions with their reasons
- Every message sent, drafted or received
- Scripts, queries and their outputs
- Gaps: what is missing and what to attach
- Companion files, when something is too large to include

**When it runs**

- You type `/yet-another-handover`, or say "handover" or "yaho"
- Only when you ask, never by itself

**Limits**

- It is a set of instructions, with no scripts or hooks, so the result depends on the LLM following them.
- It takes up part of the context window, and so does every update. Ask for it before the window is nearly full, make it the last step, and start a new conversation from it.
- It covers the work up to the moment it was made. If you carry on, ask for an update before you share it.
- It can't recover details already lost to compaction. It lists them as gaps.

To keep those details in the first place, use [`yacc`](https://github.com/funedoog/yet-another-context-checkpoint). The two work together, but neither needs the other.

## Install

**Claude Code:** clone the repo into your skills folder:

```bash
git clone https://github.com/funedoog/yet-another-handover ~/.claude/skills/yet-another-handover
```

**Claude app:** zip the skill's folder and upload it as a custom skill in the settings.

## Authors

[funedoog](https://github.com/funedoog), with Claude Opus 5.6 as co-author.

## License

MIT-0. Use it however you like, no credit needed. Although, it’d be nice to get some.
