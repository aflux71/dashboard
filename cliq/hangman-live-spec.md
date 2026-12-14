# Live Hangman: build brief for the Game Master server (Base44)

**Goal:** every Hangman guess gets an instant answer, the same way Store Wars handles `fire Elora B4`. Players should never wait for the 2-hourly check-in to learn whether their letter was in the word.

**Why:** In round 16 (Dec 14, 2026), words 2 and 3 timed out. Players typed letters in the channel, but the board only changed when the scheduled Game Master ran (every ~2 h). Mayar: "you have to reply to each guess we make. We didn't see that A or J were letters in the word until the time ran out."

## How players play (bot DM, like Store Wars)
While a Hangman word is live, a player DMs the Game Master bot:
- `guess A` (also `g A`, or just a single letter `A`): guess one letter
- `solve ICELAND` (also `guess ICELAND`): guess the whole word
- `hangman` or `board`: show the current board (no secrets)

The bot answers the guesser **immediately** in the DM, e.g. "✅ Yes! A is in the word (+5). Board updated in #Company Games." or "❌ No R. 4 ❤️ left." or "Already guessed!". It also **posts the updated board image to #Company Games** with a caption naming who scored, e.g. "✅ A (Theresa +5) · ❌ E, R · ❤️❤️❤️❤️🖤🖤".

*(Optional, later: Cliq's bot participation handler can forward `message_sent` events from the channel, so a single letter typed in the channel works too. Not needed for v1.)*

## Rules (from `games/hangman.md`)
- One row of boxes, one per letter; found letters are green with the letter, the rest are white and empty. Gray box = space. Max 12 per row. Never draw an unrevealed letter.
- 6 lives. A wrong letter costs 1 life. A wrong full-word guess also costs 1 life.
- Correct letter: **+5** to the first person to guess it. Correct full word: **+20**, instant solve.
- Solved word: **+10** to everyone who guessed on it; **+5 more** each if it was solved with 0 wrong guesses.
- Letters are case-insensitive; ignore repeats ("Already guessed!").
- Robert Achal (`855006401`) is the host: he can play, but he isn't scored.
- Anyone can join mid-round by guessing (add them to the participants).

## The game runs itself once loaded
The scheduled Game Master loads all 5 words at the start of a round. The server then runs the words back to back:
1. It posts the word intro text plus an empty board for word 1 (template in `games/hangman.md` → *Word Phase*, step 1).
2. On a solve: it posts the all-green board with "🎉 **SOLVED!** The word was **X**!", then posts the next word about 1 minute later.
3. On the 6th wrong guess, or when the word's time runs out: it posts "💀 **Game over!** The word was **X**." and moves on to the next word.
4. After word 5 the round is `finished`. The scheduled Game Master posts the final recap, adds the +15 winner bonus and updates the leaderboard.
- The time limit is per word (`minutes`, default 90). Run the timeout check on each incoming DM and on `tick`.
- **Quiet hours:** don't post a new word between 9pm and 8am Toronto time. Hold it and post it at 8am (on the first `tick` or DM after 8am).

## API for the scheduled Game Master (`POST /api/hangman`, agent key, same as `/api/battleship`)
| action | body | does |
|---|---|---|
| `start` | `{round, words:[{word, category}], minutes, players:[{id,name}]}` | Loads the round and posts word 1. Refuses if a round is already running. |
| `tick` | — | Times out an expired word and advances to the next one, including posting a word held over by quiet hours. Returns `"not due"` when there's nothing to do. |
| `status` | — | `{active, current_word, total, lives_left, found_letters, wrong, deadline, finished}`. **Never** returns the unsolved word. |
| `results` | — | Only once `finished`: per word `{word, category, result: solved/failed/timed_out, solver, wrong_guesses, letter_credits{letter:id}, participants[]}`, plus `scores{id: points}`. |
| `end` | — | Stops the round early. Returns the same payload as `results`. |

Points are **not** sent through `/api/agent` scores. The scheduled Game Master takes them from `results` so it can add the winner bonus and write the round history.

## Guardrails
- The unsolved word lives only on the server. It must never appear in `status`, in any image or in any channel post until the word ends.
- Board images go through the same renderer as `/api/image` (a public `grid`). No emoji inside the image; put the hearts in the caption.
- Reply in the DM on every guess, including rejections ("No Hangman word is live right now. The next round starts soon!").
- Include the 🔓 "Proceed to allow" permission line in the first word post, because players now have to message the bot to play.

## After it's live
Update `games/hangman.md` (Word Phase) and `game-master.md` so the scheduled Game Master:
- calls `start` once registration closes,
- calls `tick` on every run (next to the Store Wars tick),
- and, once `status.finished` is true, calls `results`, posts the recap and applies scoring.
