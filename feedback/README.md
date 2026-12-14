# Shared feedback

This folder holds feedback that Lightbulb users chose to share. Each file is one contributor's batch of entries, added by a pull request from the plugin's `share-feedback` command.

- **Opt-in.** Nothing is shared unless the contributor runs the command and approves a preview of the exact text.
- **One new file per pull request**, named `YYYY-MM-DD-<github-handle>.md`.
- **Generic only.** Entries describe the situation in general terms. They must not contain company, customer, project, or people names, file paths, URLs, emails, or code.

The maintainer reviews each pull request, then distills repeated patterns into `skills/lightbulb/LEARNED-RULES.md` for the next release.

Entry format:

```
DATE | USER | TAG | TOPIC | WHAT THEY ASKED FOR | BEFORE | WHY
```

Tags: simpler, shorter, deeper, example, analogy, diagram, lost-detail, wrong, positive, learned, too-basic, decision, steer.
