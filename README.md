<p align="center">
  <img src="assets/banner.svg" alt="Lightbulb: plain-English, visual answers from your coding agent" width="100%">
</p>

<p align="center">
  <img alt="Claude Code plugin" src="https://img.shields.io/badge/Claude_Code-plugin-f59e0b?style=flat-square">
  <img alt="Version 0.7.0" src="https://img.shields.io/badge/version-0.7.0-6366f1?style=flat-square">
  <img alt="Feedback PRs welcome" src="https://img.shields.io/badge/feedback_PRs-welcome-34d399?style=flat-square">
</p>

**Lightbulb** is a Claude Code plugin that turns long, dense agent answers into something you can understand at a glance, and teaches you the concept behind each answer so you make better calls and steer the agent better next time.

<p align="center">
  <img src="assets/before-after.svg" alt="Before: a dense wall of text with a buried warning. After: a one-line answer, a diagram, short steps, the warning, and a teaching layer." width="100%">
</p>

## Why Lightbulb

- **Easy to read.** A one-line answer first, then a picture, then at most five short steps. Real technical terms stay, with a few plain words the first time.
- **Never loses a critical detail.** Before simplifying, it lists every decision, warning, command, assumption and open question in the original, then checks that each one survives.
- **Makes you smarter.** When an answer involves a new concept or a real decision, a small teaching layer names the concept, lays out the trade-offs, and gives you ready-to-paste prompts to steer the agent.
- **Learns from you.** Follow-ups like "simpler", "too long" or "give an example" are logged automatically, with the context and the likely reason. You can choose to share them back, and they shape the next release.

## Install

Run these in your terminal:

```bash
claude plugin marketplace add AshishKirodian/Lightbulb
claude plugin install lightbulb@ashishkirodian-plugins
```

Or, inside a Claude Code session:

```
/plugin marketplace add AshishKirodian/Lightbulb
/plugin install lightbulb@ashishkirodian-plugins
```

Then restart Claude Code. To try it, ask your agent something technical, then say: `explain that with lightbulb`.

### Stay up to date

Auto-update is off by default for any marketplace, and a plugin cannot turn it on for itself. To get new versions automatically, open `/plugin`, go to **Marketplaces**, select `ashishkirodian-plugins`, and turn on auto-update.

To update by hand:

```bash
claude plugin marketplace update ashishkirodian-plugins
claude plugin update lightbulb@ashishkirodian-plugins
```

### Always on

The plugin applies itself. It ships a session-start hook that loads the rule from [`CLAUDE-snippet.md`](CLAUDE-snippet.md) into every session, so you add nothing to your `CLAUDE.md`. If you added that snippet by hand earlier, remove it to avoid the rule appearing twice.

## How it works

```mermaid
flowchart LR
    A["Agent writes a long answer"] --> B["Lightbulb checklist<br/>every warning, command, decision"]
    B --> C["Plain-English rewrite<br/>and a diagram"]
    C --> D{"New concept or<br/>real decision?"}
    D -- yes --> E["Teaching layer<br/>Concept, Decision, Steer the agent"]
    D -- no --> F["Short answer"]
    E --> G(["You"])
    F --> G
```

**Diagrams work in any terminal.** Lightbulb draws plain-text diagrams by default, uses Mermaid only where it renders, and opens a browser view for big diagrams.

## The feedback loop

You never fill in a form. Lightbulb watches how you react to an explanation and logs it for you.

```mermaid
flowchart TD
    A(["You react: simpler, too long, give an example"]) --> B["Lightbulb logs it automatically<br/>tag, what led up to it, likely why"]
    B --> C[("~/.claude/lightbulb/FEEDBACK.md")]
    C -->|"your choice, with a preview"| D["share-feedback opens a PR<br/>from your own GitHub account"]
    D --> E["Maintainer reviews and merges"]
    E --> F["Rules distilled into LEARNED-RULES.md"]
    F --> G["New release<br/>you get it via auto-update"]
    G --> A
```

### Share your feedback

Sharing is opt-in. Nothing leaves your machine unless you run the command and approve what it shows you.

1. Run `/lightbulb:share-feedback`.
2. Lightbulb drafts a cleaned-up version of your new entries: your name becomes your GitHub handle, and every entry is rewritten in general terms with company, customer, project and people names, paths, URLs, emails and code removed.
3. It shows you the exact text, what it changed or dropped, and which GitHub account will post it.
4. Only if you say yes, it opens a pull request to this repository from your own `gh` login, adding one new file under [`feedback/`](feedback/).

Please read the preview carefully. A pull request is public as soon as it is opened, even if you close it later.

### Commands

| Command | What it does |
| --- | --- |
| `/lightbulb:feedback` | Prints your whole local feedback log. |
| `/lightbulb:share-feedback` | Drafts, previews, and (after your approval) submits your feedback as a public pull request. |

## Upgrading from a manual install

If you installed an earlier version by copying files into `~/.claude`, move your log first, then remove the old copies so there are not two Lightbulbs:

```bash
mkdir -p ~/.claude/lightbulb
mv ~/.claude/skills/lightbulb/FEEDBACK.md ~/.claude/lightbulb/FEEDBACK.md
rm -rf ~/.claude/skills/lightbulb
rm -f ~/.claude/commands/lightbulb-feedback.md
```

Then follow the plugin install steps above.

## Manual install (fallback)

If you cannot use plugins, copy the files by hand from a clone of this repository:

```bash
mkdir -p ~/.claude/skills/lightbulb ~/.claude/lightbulb ~/.claude/commands
cp skills/lightbulb/SKILL.md skills/lightbulb/LEARNED-RULES.md ~/.claude/skills/lightbulb/
cp commands/feedback.md ~/.claude/commands/lightbulb-feedback.md
cp commands/share-feedback.md ~/.claude/commands/lightbulb-share-feedback.md
```

For the always-on behavior, a manual install has no hook, so append `CLAUDE-snippet.md` to `~/.claude/CLAUDE.md`. Restart Claude Code. In a manual install the commands are `/lightbulb-feedback` and `/lightbulb-share-feedback`. Updating means copying the same files again. Your feedback log lives in `~/.claude/lightbulb/` and is never overwritten.

## For the maintainer

1. Review each feedback pull request. It should add exactly one new file under `feedback/` and nothing else, with no names, paths, URLs, emails or code in it.
2. Every few weeks, read the merged entries and distill repeated patterns into short rules in `skills/lightbulb/LEARNED-RULES.md`. Treat lost-detail entries as the highest priority.
3. Bump `version` in `.claude-plugin/plugin.json`, commit, and push. Users receive a new copy only when that version string changes, so merging feedback files alone does not push an update to anyone.

## What is in this repository

| Path | What it is |
| --- | --- |
| `.claude-plugin/plugin.json` | The plugin manifest |
| `.claude-plugin/marketplace.json` | Lets `claude plugin marketplace add` install this plugin |
| `skills/lightbulb/SKILL.md` | The skill |
| `skills/lightbulb/LEARNED-RULES.md` | Rules distilled from shared feedback, shipped with each release |
| `commands/` | The `feedback` and `share-feedback` commands |
| `feedback/` | Feedback that users chose to share |
| `hooks/hooks.json` | Session-start hook that loads the always-on rule |
| `CLAUDE-snippet.md` | The always-on rule text, used by the hook (and by manual installs) |
| `assets/` | Icon, banner and graphics |

## Privacy

Lightbulb logs only the date, your name from `git config user.name`, a tag, a short topic, your own words about what you wanted, a short description of what led up to your reaction, and the likely reason. It never records code, file contents, file paths, secrets or customer names. The log stays on your machine in `~/.claude/lightbulb/FEEDBACK.md` unless you choose to share it with `/lightbulb:share-feedback`.
