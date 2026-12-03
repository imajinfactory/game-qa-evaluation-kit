# Rubric — How I Score a Game

Score each category from 0 to 5. Score what you played, not what the
developer intended. If the GDD promises something and the build does not
deliver it, that costs points in the category it belongs to.

## Scores

| Score | Meaning |
| ----- | ------- |
| 5 | Ready. Matches the GDD, no real problems. |
| 4 | Good. Small issues only, nothing that hurts play. |
| 3 | Workable. The game is playable, but real problems show. |
| 2 | Weak. Problems get in the way of playing normally. |
| 1 | Broken in places. Core parts do not work as described. |
| 0 | Not working. The category cannot be judged or the game cannot be played. |

## What each category means

### Game Feel (0–5)

- **5:** Every action answers clearly. Movement, hits, and feedback match
  the action and feel good to repeat.
- **4:** Mostly responsive, with one or two small moments that feel flat.
- **3:** The game is playable, but feedback is thin in places — a jump with
  no landing, a hit with no reaction.
- **2:** Actions often feel wrong: delayed, floaty, or silent when they
  should answer.
- **1:** The core action does not feel right at all.
- **0:** The game cannot be controlled well enough to judge feel.

### Balance (0–5)

- **5:** Difficulty, rewards, and pacing match the GDD. Fair from start
  to finish.
- **4:** Mostly fair, with one rough spot that a player can still get past.
- **3:** Playable, but a section is clearly too hard, too easy, or off
  from the GDD.
- **2:** Balance breaks normal play — a wall most players will hit, or a
  strategy that makes the rest pointless.
- **1:** The game is not finishable as built, or the GDD's core loop does
  not work.
- **0:** Balance cannot be judged because the game does not run.

### Visual Polish (0–5)

- **5:** Consistent style, clear hierarchy, readable everywhere. Looks
  like the design reference.
- **4:** Clean overall, with a few small inconsistencies.
- **3:** Readable, but the style drifts or the important elements do not
  stand out.
- **2:** Visuals fight the gameplay — unreadable text, hidden goals,
  confusing layout.
- **1:** The game is hard to read or looks nothing like the reference.
- **0:** Nothing renders in a usable way.

### Technical Bugs (0–5)

- **5:** No bugs found in a full playthrough.
- **4:** Minor bugs only — cosmetic, no effect on play.
- **3:** A few real bugs, but the game can be finished.
- **2:** Bugs that block normal play or force a restart.
- **1:** Crashes, stuck states, or data that does not reset.
- **0:** The game does not run.

### UI Clarity (0–5)

- **5:** Menus, HUD, and instructions are clear at first sight.
- **4:** Clear, with one label or layout choice that could be better.
- **3:** Usable, but the player has to guess in places.
- **2:** Important information is hidden, wrong, or unreadable.
- **1:** The player cannot tell what to do or what is happening.
- **0:** No usable UI.

## Severity of findings

- **Minor:** Cosmetic or small. Fix it, but it does not block play.
  Example: a label that is one word too long.
- **Major:** Hurts the experience. The game is playable, but this problem
  will bother most players. Example: a level that is far harder than the
  GDD describes.
- **Blocker:** The game cannot go forward. It crashes, cannot be finished,
  or a core feature does not work at all. Example: the door needs 30
  coins and only 18 spawn.

## The decision

Work out the average of the five category scores, then apply the findings.

- **Approve** — average 3.5 or higher, and no blocker or major findings.
  The game matches the GDD well enough to move to the final review layer.
- **Redo** — average below 3.5, **or** at least one major finding.
  Send it back to the developer with the findings as revision notes.
- **Reject** — at least one blocker finding, whatever the average is.
  Discard the submission and restart from scratch.

A blocker always wins over a good average. A game can look polished and
still be rejected if it cannot be finished. That is the point of the
decision: it is about whether the game works, not whether it looks nice.
