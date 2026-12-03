# Game QA Evaluation Kit

I built this kit for the way I actually review games: play the build, compare it
against the Game Design Document, write down exactly what is wrong and where,
and make a clear call — Approve, Redo, or Reject.

I have spent seven years on the side of the work that gets reviewed. As a
freelance 3D artist and game artist since 2019, I build characters, props, and
environments and test them in the engine before I deliver. As art director of
my own brand, ImajinFactory (2018–2022), I was the person who said yes or no
to other people's work. Through Fiverr, I learned to give feedback a developer
can act on: what I found, where it happened, and what should change.

I am not a titled UX researcher or a QA engineer. My judgment comes from
playing games, building them, and reviewing them — not from a research degree.
This kit is honest about that. It does not pretend a checklist replaces
playing the game. It just makes sure nothing important gets skipped, and that
the final decision has reasons behind it.

## What is in here

- `evaluate.html` — a small browser tool. Open it, score the five categories,
  log findings, and it builds a written summary and suggests a decision. No
  server, no install, no external files.
- `qa-checklist.md` — the playtest checklist I work through, category by
  category, with concrete things to check and examples of specific findings.
- `rubric.md` — how I score each category, and the thresholds for Approve,
  Redo, and Reject.
- `feedback-template.md` — the feedback format I use, with two worked
  examples: one Redo, one Approve with small notes.

## How to use it

1. Read the GDD and the design reference first. Know what the game is
   supposed to be before you play it.
2. Play the build all the way through, the way a player would — not just the
   first level, and not just the parts that look finished.
3. Work through `qa-checklist.md`. Log every real problem in `evaluate.html`
   as you find it. One finding per problem, with the exact place it happened.
4. Score the five categories in the tool. Read the suggested decision, then
   make your own call. If the tool says Approve but you found something the
   scores missed, trust what you played — and write down why.
5. Press "Build summary" and send that text as your review. It is already in
   the format from `feedback-template.md`.

## How to run the tool

Open `evaluate.html` in any modern browser. That is all. It runs entirely
offline and saves nothing — if you want to keep a review, press
"Download .md" before you close the tab.

## The decision, in short

- **Approve** — the game matches the GDD. Average score 3.5 or higher, no
  blocker or major findings. It moves to the final review layer.
- **Redo** — the game is close, but something real needs fixing. Average
  score below 3.5, or at least one major finding. Send it back with the
  findings as revision notes.
- **Reject** — the game cannot go forward in this state. At least one blocker
  finding. Discard it and restart from scratch.

The full thresholds and scoring are in `rubric.md`.

## A note on feedback

Good feedback is specific and ordered: what I found, where it happened, and
what should change. "The game feels bad" helps no one. "The jump has no
landing feedback on level 1, so it feels floaty — add a small squash and a
dust puff on landing" is something a developer can fix in one pass. That is
the standard this kit holds me to.
