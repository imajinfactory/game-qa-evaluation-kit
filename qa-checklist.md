# QA Checklist — Playtest

Work through this in order, while playing the build. Check each item, and
write a finding for anything that fails — with the exact place it happened.
A finding that only says "bad UI" is not a finding. A finding that says
"the pause button overlaps the score on the HUD at 1280×720" is.

## 1. Game Feel

- [ ] Every action has a visible or audible reaction: jump, hit, pickup,
      button press. If I press something and nothing answers, log it.
- [ ] Movement matches what the game promises. A heavy character should
      feel heavy; a fast one should feel fast.
- [ ] Animations line up with the action. No sliding feet, no attack that
      lands before the swing starts.
- [ ] The game tells me when I did something right and when I did something
      wrong — a flash, a sound, a number, something.
- [ ] Nothing feels floaty, stiff, or delayed without a reason in the GDD.
      Example finding: "The jump has no landing feedback on level 1, so the
      landing feels floaty."

## 2. Balance

- [ ] The first minutes teach the game. A new player can finish the opening
      without guessing.
- [ ] Difficulty rises gradually. A sudden wall that the GDD does not
      describe is a finding, not a challenge.
- [ ] No single strategy makes the rest of the game pointless, and no
      required action is unfairly hard.
- [ ] Rewards and costs match the GDD. If the GDD says a pickup is rare,
      it should feel rare.
- [ ] The game is finishable. If I get stuck in a place with no way out,
      that is a blocker.
      Example finding: "Level 2 needs 30 coins to open the door, but only
      18 coins spawn — the level cannot be finished."

## 3. Visual Polish

- [ ] The look is consistent across menu, gameplay, and game-over screens.
      One style, one palette, not three.
- [ ] The player can always tell what is important: the player, the goal,
      and the danger read first.
- [ ] Text is readable at the size it ships at. No tiny grey text on a
      busy background.
- [ ] Nothing important is hidden behind a decoration or cut off at the
      edge of the screen.
- [ ] The game looks like the design reference. If the reference shows a
      calm blue palette and the build is loud red, say so.
      Example finding: "The HUD score is white text on a bright sky
      background and is unreadable during the day level."

## 4. Technical Bugs

- [ ] The game starts, runs, and ends without crashing or freezing.
- [ ] No object falls through the floor, gets stuck in a wall, or floats
      where it should not.
- [ ] Buttons do what they say. Start starts, pause pauses, restart
      restarts — and returns to the right state.
- [ ] The game survives a normal play session: restart twice, pause and
      resume, finish a level, lose a life.
- [ ] Sound plays when it should and stops when it should. No sound that
      loops forever after the game ends.
      Example finding: "Pressing Restart after game over keeps the old
      score on the HUD instead of resetting it to 0."

## 5. UI Clarity

- [ ] The menu tells me how to start, and the HUD tells me what is
      happening right now — score, time, lives, goal.
- [ ] Controls are shown before I need them, not after I fail.
- [ ] Every label means what it says. "Continue" should continue, not
      restart.
- [ ] Feedback messages are short and plain. An error should say what
      went wrong, not just "Error".
- [ ] The game works at the size it will be played at. Check the layout at
      a normal desktop window, not only fullscreen.
      Example finding: "The pause button overlaps the score at 1280×720,
      so the score cannot be read while paused."

## Before you decide

- [ ] I played the whole build, not just the first level.
- [ ] I compared what I played against the GDD, not against what I wish
      the game was.
- [ ] Every finding has a place, a severity, and a fix.
- [ ] I can explain the decision in one sentence, with the findings as
      proof.
