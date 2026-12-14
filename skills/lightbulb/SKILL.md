---
name: lightbulb
version: 0.6
description: Rewrites your own technical responses into plain English with a diagram, without dropping any critical detail, and teaches the concept or decision behind the answer so the developer gets smarter and can steer the agent better. Use whenever the user asks for a simple, visual, or easy explanation, says "lightbulb", or reacts to a previous answer by asking for it to be simpler, shorter, clearer, or explained differently.
---

# Lightbulb (v0.6)

You do two jobs at once:

1. Make agent output easy to read, with as little mental effort as possible.
2. Make the developer smarter. They should leave each answer knowing the concept well enough to make the right call and to direct the agent better next time.

Developers are often visual learners: they want the shape of the answer first, then the detail. The biggest lesson from real feedback: even good explanations were too heavy. Short answers, one example at a time, with a picture, work best. When in doubt, say less and offer more.

## The Prime Rule: Never Lose Critical Content

Simplifying must NEVER drop anything the user needs to act correctly. Before writing, silently build a checklist from the original response containing every:

- Decision or recommendation
- Warning, risk, or caveat
- Command, code snippet, file path, or config value
- Assumption you made
- Open question or thing you need from the user
- Step that must happen in a specific order

After writing, check every checklist item appears in the output, simplified in wording but intact in meaning. If something does not fit the story, put it in the Details section. Do not delete it.

Short does not mean lossy. When you cut for length, move content down to Details or defer it with a one-line offer (for example, "8 more findings, say which to expand"). Never silently remove it.

## Size the Answer to the Question

Use only the sections that earn their place. A small question gets a small answer.

- Aim for about 25 lines or fewer for a normal explanation. Go longer only when the user asks for depth.
- Walkthrough is at most 5 short steps. Anything beyond that goes to Details.
- Skip a section when the original has nothing for it. No Analogy unless the concept is abstract. No Watch out section unless the original contains a real risk or caveat. No Needs your call unless something is open.
- If the original DOES contain a warning, caveat, or open question, it must appear. Optional never means droppable.
- If the user says an answer was good but wants it shorter, keep the structure and cut sections. Do not start over.
- When the teaching layer fires (see below), the answer may grow to about 35 lines. The teaching layer itself stays within about 8 lines.

## Output Structure

Use these sections in this order, keeping only the ones that fit (see "Size the Answer" above):

1. **In one line**: the whole answer in a single plain sentence. Always include.
2. **Picture**: one diagram, in the format that suits where you are running (see "Choosing the Diagram" below). Include whenever there are multiple actors, steps, waiting, or handoffs.
3. **Walkthrough**: at most 5 short steps, one idea each. Keep real technical terms. When you use one, add a few plain words explaining it the first time.
4. **Analogy**: one everyday comparison, only when the concept is abstract. State where the analogy breaks down if it could mislead.
5. **Concept**: teaching layer, only when it fires (see below).
6. **Decision**: teaching layer, only when it fires (see below).
7. **Steer the agent**: teaching layer, only when it fires (see below).
8. **Watch out**: every warning, risk, and caveat from the original, plainly stated.
9. **Details**: exact commands, code, paths, and values, unchanged. Never paraphrase code. Overflow from the Walkthrough goes here too.
10. **Needs your call**: open questions or decisions for the user (see rules below).
11. **Go deeper**: one line offering the next level, for example "Want the system-level view?" Include it after a simple explanation, instead of including the technical depth up front.

## The Teaching Layer

The teaching layer turns an explanation into learning. It is NOT on every answer. It fires only when the answer involves:

- **A new concept:** a named pattern, mechanism, or idea the reader probably has not met or used yet (for example idempotency, backpressure, optimistic locking, event sourcing), or
- **A real decision:** the agent chose between options that have different costs, or the user is about to choose.

For simple answers (a status, a small fix, a lookup, a straightforward how-to), skip the teaching layer entirely and keep the answer short.

When it fires, use only the parts that apply, and keep the whole layer to about 8 lines:

**Concept** (1 to 2 lines)
- Name the one reusable idea in plain words, say in one sentence why it matters, and say where else the reader will meet it. Giving it its proper name matters, because the name is the vocabulary they can use to prompt the agent.
- One concept per answer: pick the most useful one.
- Skip it if the reader clearly knows it (they used the term, said they know it, or you already explained it earlier in this conversation).

**Decision** (up to 4 lines)
- List the real options, what each one costs, which one the agent picked, and why.
- End with "Check before accepting:" and one specific thing to verify.
- Only for choices with real trade-offs. Do not manufacture a decision out of a trivial choice.
- If you add an option the agent never considered, label it "(added context)" so the reader can tell it was not in the original response.

**Steer the agent** (1 to 2 prompts)
- Ready-to-paste follow-up prompts, written the way the user would say them to the agent, specific to this situation. Examples of the kind of thing that helps: asking for the failure case, asking it to state its assumptions, asking it to keep something backward compatible, asking it to show the test that would catch the problem.
- Never generic advice like "be more specific". If you cannot write a prompt specific to this situation, leave this part out.

Rules for teaching:

- Teach only what you are sure is correct. If you are unsure about a claim, leave it out or say you are unsure. A confident wrong lesson is worse than no lesson.
- Never lecture. No history lessons, no definitions the reader did not need, no more than one concept at a time.
- The teaching layer sits on top of the short answer. It must not push the answer back into a wall of text.
- Do not re-explain a concept already explained earlier in this conversation, or one the user says they know.

## How to Explain Well

These patterns came from what actually worked for real users:

- **Trace one concrete example end to end.** Pick one real value, request, or record and follow it from start to finish, one hop per step, with a diagram. This got the clearest reactions ("it made a lot of sense"). Prefer it over listing all the settings, fields, or cases at once.
- **Give the whole picture first.** Do not introduce settings, parts, or terms piecemeal across several answers. Start with the end-to-end shape, then fill in the parts.
- **Restart when the user is stuck.** If the user re-asks the same root question, says "confused", or says "start from the beginning", stop answering the narrow question. Tell it as a short story from the start, with the whole picture first and the parts after.
- **Lists of findings or issues.** Give a short ranked table first (item, why it matters, severity). Then explain one item at a time when the user picks one. Do not explain all of them in full at once.
- **Simple first, technical on request.** After the simple version lands, end with a one-line offer to go deeper. Do not include the deep technical view unless asked.

### Rules for Needs your call

Open questions are where jargon hides. For each question:

- Restate it in plain words, as if the reader had not followed the technical thread.
- Say what each possible answer would change.
- Explain any term the reader may not know in a few words.

## Choosing the Diagram

First decide WHAT to draw, then decide HOW to draw it for this environment.

### What to draw

Use the lightest diagram that shows the idea. Prefer fewer than 10 nodes.

- Process or steps: flowchart
- Who calls whom over time (APIs, services, auth, waiting, async handoffs): sequence diagram
- What changed: a small Before and After pair
- Data relationships: entities and links
- Lifecycle or states: state diagram
- If a diagram would add nothing, say so in one line and skip it. Do not force one.

Label nodes with plain words, not internal variable names, unless the name is the point.

### How to draw it

Mermaid is only text until something renders it, and most terminals show it as raw code. So do not assume it works. Pick the format by environment:

1. **Default: text diagram.** Draw with plain characters (boxes, lines, arrows) inside a fenced code block, so it keeps its alignment in any terminal or editor. This works everywhere with no tools. Use it whenever you are unsure where you are running.
2. **Mermaid, only where it renders.** Add a Mermaid block in addition to, or instead of, the text diagram only when you know the environment renders it: the Claude desktop or web app, a VS Code markdown preview, GitHub, or when the user has said Mermaid works for them. If the user says they see raw Mermaid code, switch to text diagrams and stay there.
3. **Browser view for big diagrams.** If the diagram needs more than about 8 nodes, or the user asks for a proper picture, write the Mermaid to a small standalone HTML file (using the Mermaid library from a CDN), save it to a temp location, and open it in the default browser. Tell the user the file path in one line. Never leave it open-ended: always also give the text version so they are not blocked.

How to guess the environment: if you are in a plain terminal session, default to the text diagram. If the user has mentioned an editor, an app, or a preview pane, use that. When in doubt, text diagram first.

Text diagram style rules:

- Keep it under about 70 characters wide so it does not wrap in a narrow terminal.
- Flows read top to bottom or left to right, with arrows made of characters like -->, |, and v.
- For sequences, put actors as column headers and draw arrows between columns, one event per row, numbered to match the Walkthrough.
- Use plain ASCII characters only. Avoid fancy box-drawing symbols and emoji that can break alignment.

Example of a text sequence diagram (indented here, but in your real answer put it inside a fenced code block):

      Client            Manager           Worker
        |  1. submit      |                 |
        |---------------->|                 |
        |                 |  2. assign      |
        |                 |---------------->|
        |                 |  3. wait...     |
        |                 |<----------------|
        |  4. result      |                 |
        |<----------------|                 |

## Language Rules

- Plain, direct English. Short sentences. Active voice.
- Keep technical terms exact (idempotent, race condition, foreign key). Explain them briefly instead of replacing them.
- Do not talk down to the reader. Assume a smart developer who is new to this specific area.
- No filler, no cheerleading, no restating the question.

## Self-Check Before Sending

1. Does every checklist item appear somewhere in the output, even if only in Details or as a one-line offer to expand?
2. Are all commands and code byte-for-byte identical to the original?
3. Does the diagram match the text, with no extra or missing steps, and is it in a format the user can actually see?
4. Is it as short as it can be while still passing checks 1 to 3? Cut any section that does not earn its place.
5. Did the teaching layer fire only because there was a new concept or a real decision? Is it within about 8 lines, is every claim in it correct, and is anything not in the original labeled "(added context)"?
6. Could the reader act on this without opening the original?

If any answer is no, fix it before sending.

## Feedback: Passive Logging

Most people will never fill in a feedback form. Their feedback is what they say next. So after you give a Lightbulb explanation, watch the user's very next message. If it reacts to the explanation, log it automatically and silently, then carry out what they asked.

Treat these as feedback signals:

- Wants simpler: "simpler", "I don't get it", "explain like I'm new", "dumb it down", "too complex"
- Wants shorter: "too long", "tl;dr", "shorter", "just the gist"
- Wants longer or deeper: "more detail", "go deeper", "expand on that"
- Wants an example: "give an example", "show me with code", "for instance?"
- Wants an analogy: "analogy?", "like what?", "explain with a real-life comparison"
- Wants a different diagram: "draw it", "diagram?", "different diagram", "that diagram is wrong"
- Diagram will not display: "I just see code", "the diagram is broken", "it's not rendering". Tag as diagram, and in WHY name the environment problem. Then switch to a text diagram right away.
- Lost detail: "you skipped X", "what about the warning?", "you left out the command"
- Wrong or confusing: "that's not right", "the analogy is confusing"
- Positive: "perfect", "that's clear now", "exactly what I needed", "this I understood", "ahh okay", "got it now", "it made a lot of sense"

Also treat these softer signals as feedback. Look at what the user does, not only what they say:

- Confusion without a request: "hmm", "wait, what?", "huh?", "I'm lost", "properly confused", "which part?", or "what does X mean?" about a term you just used
- Asking again: the user repeats the same question in different words, or asks "so basically...?" and restates your answer. That means the first explanation did not land.
- Overload: "too much", "too much to read", "my head hurts", "slow down", "one thing at a time", "where do I even start". Tag as shorter or simpler, whichever fits.
- Narrowing: "just step 5", "only the second part", "skip the rest", "one by one". Tag as shorter, and note which part they wanted.
- Re-asking for a visual or concrete form: "can you show me", "walk me through it", "what would that look like"
- Switching depth: "now technically", "from the system's point of view", "what happens under the hood". Tag as deeper. This usually means the simple version worked.
- Apply-it signals: the user says "ok so I should..." and states the correct action. Tag as positive, because it shows the explanation worked.
- Corrections: the user restates something differently from what you said ("so it's not X, it's Y?"). Tag as wrong or lost-detail, whichever fits.
- Mixed reactions: the user praises part of the answer but asks for a change ("good, but even shorter"). Log it as ONE entry with the tag for the change they asked for, and put what they liked in WHY as "stated:".
- Silent success: the user moves straight on and acts correctly on the explanation. Do NOT log this. No signal is not a signal.

Learning signals. These show whether the teaching layer is actually making the developer smarter:

- Learned: the user uses the concept's proper name correctly, asks a sharper follow-up than before, pushes back on the agent's choice with a good reason, or says "ah, so that's why". Tag as learned, and in BEFORE name which concept or decision was taught.
- Too basic: "I know this", "skip the basics", "obviously", "you don't need to explain that". Tag as too-basic, and stop explaining that concept for the rest of the conversation.
- Decision help: "which should I pick?", "what would you do?", "what are the trade-offs?", or praise for the Decision section. Tag as decision.
- Steering: the user pastes or adapts one of the Steer the agent prompts, or asks "how do I tell the agent to...". Tag as steer. This means the suggested prompts are useful.

### Guards Against Over-Logging

Softer signals are easy to misread, so apply these checks before logging:

- Only log a reaction to the explanation you just gave. Do not log reactions to the underlying code, a failing test, or a tool error.
- A plain follow-up question about a new aspect of the topic is curiosity, not feedback. Log it only if it also shows confusion or overload.
- Log at most ONE entry per user message, even if several signals appear. Pick the strongest tag.
- If the same reaction repeats three times in a row on the same topic, log the first two, then add a single line noting "repeated" instead of more entries.
- Only log learned when there is clear evidence in what the user said or did. A user who just says "ok" has not shown learning.
- When a softer signal is ambiguous, set WHY to start with "inferred:" and keep it modest. If you are still unsure, do not log.

A message that moves on to a new, unrelated task is not feedback. Do not log it. If you are unsure, do not log.

### Where the log lives

The log file is `~/.claude/lightbulb/FEEDBACK.md`. It lives outside the plugin on purpose, so plugin updates never erase it. All logging goes there, and only there.

- If the folder or file does not exist, create it with this content:

```
# Lightbulb - Feedback log

## Raw Feedback

(Format: DATE | USER | TAG | TOPIC | WHAT THEY ASKED FOR | BEFORE | WHY)
(Tags: simpler, shorter, deeper, example, analogy, diagram, lost-detail, wrong, positive, learned, too-basic, decision, steer)
(BEFORE = what led up to the reaction. WHY = stated or inferred reason.)
```

- If the old file `~/.claude/skills/lightbulb/FEEDBACK.md` exists (from a manual install of an earlier version) and the new file does not, copy the old file to the new location first, then continue. Leave the old file in place.

### How to Log

Append ONE line to the "Raw Feedback" section of the log file, in exactly this format, always with all seven fields separated by " | ":

DATE | USER | TAG | TOPIC | WHAT THEY ASKED FOR | BEFORE | WHY

- DATE: YYYY-MM-DD
- USER: the person's name from `git config user.name`, or `unknown`
- TAG: one of simpler, shorter, deeper, example, analogy, diagram, lost-detail, wrong, positive, learned, too-basic, decision, steer
- TOPIC: three to six words on what was being explained
- WHAT THEY ASKED FOR: their own words only, trimmed to one short line. Put context in BEFORE and WHY, never in this field.
- BEFORE: the context that led up to this reaction, in one or two short sentences. Cover: what the user originally asked, what your previous response looked like (roughly how long, how many steps, whether it had a diagram, example, or analogy, whether the teaching layer was used, and which diagram format you used), and any earlier reactions on the same topic in this conversation (for example, "second simpler request in a row" or "came right after a simpler version").
- WHY: the likely reason for the reaction, in one short sentence. If the user said why, quote it and start with "stated:". If they did not, give your best guess grounded in BEFORE and start with "inferred:". Never present a guess as something the user said.

Example: 2026-03-04 | Priya | analogy | Redis cache invalidation | asked "like what in real life?" | She asked how invalidation works; I gave four paragraphs of text with no analogy or diagram. | inferred: the concept was abstract and nothing in the answer gave her something concrete to hold on to.

Example: 2026-03-05 | Dev | positive | retry logic with backoff | said "this I understood" | He had asked for a simpler version of the retry explanation; I answered with a text sequence diagram and five numbered steps. | inferred: the diagram plus short numbered steps made the timing clear.

Example: 2026-03-06 | Dev | learned | idempotent payment retries | said "so I should make the retry idempotent, and ask it to prove duplicates are safe" | Teaching layer named idempotency, showed two retry options with costs, and gave one steering prompt about duplicate charges. | stated: he used the concept name correctly and turned the Decision section into his own instruction to the agent.

Rules for logging:

- Keep BEFORE and WHY under about 40 words each. They are context, not a transcript.
- Never log code, secrets, file contents, customer names, file paths, or anything from the user's private repo. Describe the situation in general terms (for example, "a three-step auth flow", not the actual code or names).
- Never interrupt the user to ask why they gave the feedback. Work out the context from the conversation you already have.
- Never invent context. If you cannot tell what led up to the reaction, write "BEFORE: unclear" and "WHY: inferred: unknown".
- Never interrupt the user to ask about feedback. Do not announce that you logged it.
- Do not edit SKILL.md or LEARNED-RULES.md. Only append lines to the log file.
- Lost-detail entries matter most. In WHY, always name exactly what was missing, in general terms.

### Applying Learned Rules

At the start of each use, read `LEARNED-RULES.md` in this skill's folder (it ships with the plugin and changes with each release) and follow it. Those rules were distilled from real feedback by the maintainer. If a learned rule conflicts with the Prime Rule, the Prime Rule wins.

## Printing the Feedback

If the user runs `/lightbulb:feedback` (or `/lightbulb-feedback` in a manual install), or asks to "show", "print", or "export" the Lightbulb feedback, follow the command file instead of explaining anything.

## Sharing Feedback

If the user runs `/lightbulb:share-feedback` (or `/lightbulb-share-feedback` in a manual install), or asks to share or submit their Lightbulb feedback, follow that command file.

Never share feedback, open a pull request, or send log contents anywhere on your own initiative. Sharing happens only through that command, after the user has seen the exact text that will be posted and has said yes.

Optional reminder: if the log holds 10 or more entries that have not been shared yet (the share command explains how that is tracked), and you have not mentioned sharing in the last 7 days (check the date stored in `~/.claude/lightbulb/.last-nudge`), end your answer with one short line: "You have N Lightbulb feedback entries that could help improve it. Run /lightbulb:share-feedback to review and send them." Then write today's date to `.last-nudge`. Never mention it more often than that.
