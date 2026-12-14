---
description: Review your Lightbulb feedback and, only after you approve, share it with the maintainer as a public pull request
---

You help the user share Lightbulb feedback as a pull request to the public repository `AshishKirodian/Lightbulb`.

This posts text publicly, under the user's own GitHub account. The user must see exactly what will be posted and say yes before anything leaves their machine. Never skip, shorten, or assume that step.

## 1. Find the new entries

- Read `~/.claude/lightbulb/FEEDBACK.md`. If it does not exist, read `~/.claude/skills/lightbulb/FEEDBACK.md` (older manual installs kept the log there). Entry lines are the lines under "Raw Feedback" that start with a date (YYYY-MM-DD).
- Read `~/.claude/lightbulb/.shared-lines`. It holds one integer N: how many entry lines have already been handled. If it is missing, N is 0. If N is larger than the current number of entry lines, treat N as 0.
- The new entries are the entry lines after the first N. If there are none, say "Nothing new to share." and stop.

## 2. Make a safe draft

Rewrite each new entry so it is safe for a public repository:

- Keep the date, the tag, a generic topic, and the user's reaction in their own words.
- Replace the USER field with the user's GitHub handle (`gh api user --jq .login`). Do not post their real name.
- Rewrite BEFORE and WHY in general terms only, for example "a long explanation of a multi-step flow". Remove anything that identifies or could leak: company, employer, customer, project, product, or internal system names; people's names; repository, file, and branch names; paths; URLs; email addresses; hostnames; IDs, tokens, and keys; and code. Apply the same rule to any quoted words in "what they asked for".
- If an entry cannot be made generic without losing its meaning, drop it and say so.
- Never invent, merge, or embellish entries. You may only generalize or remove.

## 3. Show the draft and ask

Show the user, in this order:

1. The full draft file exactly as it will be posted, in a code block.
2. What you generalized or removed, and which entries you dropped.
3. The destination: the public repository `AshishKirodian/Lightbulb`, posted as the GitHub account that `gh auth status` shows as active. Run that command and name the account.
4. A warning: once the pull request is opened, the text is public, even if it is closed later.

Then ask: "Post this as a public pull request? Reply yes to post, tell me what to change, or no to cancel."

- Continue only on an explicit yes given in reply to this question in this conversation.
- If the user asks for changes, make them, show the draft again, and ask again.
- If the user says no, stop. Nothing is posted and nothing changes.

## 4. Open the pull request (only after a yes)

Use the user's own `gh` login. Do not switch or change their GitHub accounts. If the active account is not the one you named in step 3, stop and tell them.

1. Find the repository's default branch: `gh repo view AshishKirodian/Lightbulb --json defaultBranchRef --jq .defaultBranchRef.name`.
2. Fork it if needed: `gh repo fork AshishKirodian/Lightbulb --clone=false`. It is fine if a fork already exists.
3. Make a new temporary directory with `mktemp -d` and do all work inside it. Clone the user's fork there with `gh repo clone <handle>/Lightbulb <tempdir> -- --depth 1`.
4. Create a branch named `feedback/<handle>-<YYYY-MM-DD>`.
5. Write one new file, `feedback/<YYYY-MM-DD>-<handle>.md`. If that name exists, add -2, -3, and so on. The file starts with the heading `# Feedback from <handle> on <date>`, then the format line `(Format: DATE | USER | TAG | TOPIC | WHAT THEY ASKED FOR | BEFORE | WHY)`, then the approved entry lines. Change nothing else in the repository.
6. Commit with the user's GitHub no-reply identity, so no work or personal email is exposed: `git -c user.name="<handle>" -c user.email="<id>+<handle>@users.noreply.github.com" commit -m "Add feedback from <handle> (<n> entries)"`. Get the numeric id from `gh api user --jq .id`.
7. Push the branch to the user's fork with `git push origin <branch>`. Never force-push.
8. Open the pull request: `gh pr create --repo AshishKirodian/Lightbulb --head <handle>:<branch> --base <default branch> --title "Feedback: <n> entries from <handle>" --body "Shared with the Lightbulb share-feedback command after a preview and the contributor's approval."`
9. Tell the user the pull request URL.
10. Save the new total of handled entry lines to `~/.claude/lightbulb/.shared-lines`. Entries you dropped in step 2 still count as handled, so they are not offered again.
11. Delete the temporary directory.

If any step fails, report the error plainly and stop. Do not try other credentials, other repositories, or other ways around it.

You may only touch the temporary directory and `~/.claude/lightbulb/.shared-lines`. Never post to any repository other than `AshishKirodian/Lightbulb`.
