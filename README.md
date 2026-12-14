# Lightbulb

A Claude Code skill that turns long, dense agent responses into plain-English, visual explanations, without dropping any critical detail, and teaches the concept or decision behind the answer so the developer gets smarter and can steer the agent better.

Version: 0.5

## What it does

- **Never loses critical content.** Before simplifying, it lists every decision, warning, command, assumption and open question in the original, then checks each one survives.
- **Short by default.** About 25 lines or fewer, at most 5 walkthrough steps, only the sections that fit.
- **Pictures that work anywhere.** Plain-text diagrams by default, Mermaid only where it renders, and a browser view for big diagrams.
- **Teaches, only when it matters.** When an answer involves a new concept or a real decision, it adds a small teaching layer: the concept (named), the decision and its trade-offs, and ready-to-paste prompts to steer the agent.
- **Learns from how you react.** Follow-ups like "simpler", "too long" or "give an example" are logged automatically, with the context and the likely reason. No forms.

## Install

```bash
mkdir -p ~/.claude/skills/lightbulb ~/.claude/commands
cp skills/lightbulb/SKILL.md skills/lightbulb/FEEDBACK.md ~/.claude/skills/lightbulb/
cp commands/lightbulb-feedback.md ~/.claude/commands/
```

Then restart Claude Code.

When updating to a newer version, copy only `SKILL.md`. Copying `FEEDBACK.md` again would overwrite your local feedback log.

### Make it automatic (optional)

Skills load only when their description matches what you say. To apply Lightbulb to every longer response, append the contents of `CLAUDE-snippet.md` to `~/.claude/CLAUDE.md`, then restart Claude Code.

## Feedback workflow

1. Use Claude Code as normal. Lightbulb logs your reactions to `~/.claude/skills/lightbulb/FEEDBACK.md` on its own.
2. Run `/lightbulb-feedback` to print the whole log in one block.
3. Send that block to the maintainer. The maintainer distills repeated patterns into Learned Rules and ships an updated skill.

The log holds only the date, your name from `git config user.name`, a tag, a short topic, your own words about what you wanted, a short description of what led up to your reaction, and the likely reason. It never records code, file contents, file paths, secrets or customer names.

## Files

| Path | What it is |
| --- | --- |
| `skills/lightbulb/SKILL.md` | The skill |
| `skills/lightbulb/FEEDBACK.md` | Empty feedback template with Learned Rules and Raw Feedback sections |
| `commands/lightbulb-feedback.md` | The `/lightbulb-feedback` command that prints the log |
| `CLAUDE-snippet.md` | Optional block that makes Lightbulb apply automatically |
