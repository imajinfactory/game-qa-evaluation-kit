# Feedback Template

Use this format for every review. One finding per problem. Write in plain
English, in the order below. If you cannot fill in "Where it happened",
you have not played the game enough to write the finding yet.

## Format

**Decision:** Approve / Redo / Reject

**Scores:** Game Feel __/5 · Balance __/5 · Visual Polish __/5 ·
Technical Bugs __/5 · UI Clarity __/5 · Average __/5

**Finding 1 — [Category — Severity]**
- What I found:
- Where it happened:
- Why it matters:
- What should change:

**Finding 2 — [Category — Severity]**
- (same four lines)

**Overall:** One or two sentences. What the game does well, what holds it
back, and why the decision is what it is.

---

## Example 1 — Redo

**Game:** Demo build 12 — a small platform game, tested in Chrome
**GDD:** GDD v2 — three levels, 30 coins per level, door opens at 30 coins

**Decision:** Redo

**Scores:** Game Feel 3/5 · Balance 2/5 · Visual Polish 4/5 ·
Technical Bugs 3/5 · UI Clarity 4/5 · Average 3.2/5

**Finding 1 — Balance — Major**
- What I found: Level 2 cannot be finished. The door needs 30 coins to
  open, but only 18 coins spawn in the level.
- Where it happened: Level 2, full playthrough, counted twice.
- Why it matters: The player does everything right and still cannot
  finish. That is not difficulty, it is a broken level.
- What should change: Spawn 30 coins in level 2, or lower the door
  requirement to 18. Match the GDD, one way or the other.

**Finding 2 — Game Feel — Major**
- What I found: The jump has no landing feedback. The character lands
  silently, with no squash and no sound.
- Where it happened: Every landing, all three levels.
- Why it matters: Landings feel floaty, so the player cannot tell when
  they are safe to move again. It makes the platforming feel loose.
- What should change: Add a small squash on landing and a short landing
  sound. Keep it subtle — the point is to confirm the landing, not to
  show off.

**Finding 3 — Technical Bugs — Minor**
- What I found: Pressing Restart after game over keeps the old score on
  the HUD instead of resetting it to 0.
- Where it happened: Game-over screen, Restart button.
- Why it matters: The player starts a new run thinking they already have
  points. It is a small bug, but it is confusing on the first screen of
  a new run.
- What should change: Reset the score to 0 when Restart is pressed.

**Overall:** The game looks good and the first level plays well, but level
2 cannot be finished and the jump feel needs work. Fix the coin count and
the landing feedback, and it is ready to be reviewed again.

---

## Example 2 — Approve, with small notes

**Game:** Demo build 7 — a small catch game, tested in Chrome
**GDD:** GDD v1 — catch falling items, 60 seconds, score as many as you can

**Decision:** Approve

**Scores:** Game Feel 4/5 · Balance 4/5 · Visual Polish 4/5 ·
Technical Bugs 5/5 · UI Clarity 4/5 · Average 4.2/5

**Finding 1 — UI Clarity — Minor**
- What I found: The timer is white text on a bright background and is
  hard to read during the last 10 seconds.
- Where it happened: HUD, top right, whole game.
- Why it matters: The last 10 seconds are the tensest part of the game,
  and that is exactly when the player cannot read the timer.
- What should change: Put a dark strip behind the timer, or make the
  numbers bold.

**Finding 2 — Visual Polish — Minor**
- What I found: The game-over screen uses a different font from the rest
  of the game.
- Where it happened: Game-over screen only.
- Why it matters: It is a small break in consistency. It does not hurt
  play, but it makes the game feel less finished.
- What should change: Use the same font as the menu and HUD.

**Overall:** The game matches the GDD: it is clear, fair, and fun for the
full 60 seconds, and I found no bugs in a full playthrough. The two notes
above are small fixes, not reasons to send it back. I am happy for it to
move to the final review layer.
