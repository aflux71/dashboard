# Hangman

## Overview
Classic word-guessing game. Game Master picks a word, posts it as blanks, and players guess letters one at a time. Wrong guesses build the hangman. Collaborative — everyone works together to solve it before 6 wrong guesses.

## Phases
1. **assign** — Pick 5 words with categories, post round info
2. **word_{N}** — Post blanks, collect letter guesses (90 min per word or until solved/failed)
3. **reveal** — Post final scores

## Setup (assign phase)
1. Pick 5 words across different categories:
   - Movies, TV Shows, Songs, Animals, Countries, Food, Sports, Brands, Famous People, Workplace
   - Words should be 5-12 letters, no obscure vocabulary
   - Single words are best; two-word phrases are OK (show the space)
2. Store in game_data: `[{word, category, guessed_letters: [], wrong_guesses: [], solved: false, solver: null}]`
3. Post to group: "🎮 **Game Master**\n\n🪢 **ROUND {N} — Hangman!**\n\n5 words to solve. Guess one letter at a time — type a single letter in the chat. 6 wrong guesses and the word is lost!\n\nFirst word coming up..."
4. Set phase to `word_1`

## Word Ideas (generate varied ones each game)
- Movies: TITANIC, GLADIATOR, INCEPTION, FROZEN, JAWS
- TV Shows: FRIENDS, SEINFELD, STRANGER, OZARK, LOST
- Animals: ELEPHANT, PENGUIN, DOLPHIN, GIRAFFE, OCTOPUS
- Countries: BRAZIL, JAPAN, ICELAND, AUSTRALIA, MEXICO
- Food: SPAGHETTI, CHOCOLATE, AVOCADO, CROISSANT, BURRITO
- Sports: BASKETBALL, HOCKEY, CRICKET, VOLLEYBALL, SURFING
- Brands: NINTENDO, SPOTIFY, SAMSUNG, NETFLIX, AMAZON

## Word Phase
**The board is always an image, never text blanks.** Cliq treats `_` as formatting and hides it, and players couldn't read the board (Dec 14, 2026). Draw it with `/api/image` (see *Messaging* in `game-master.md`) as a **public** `grid`. A board with empty boxes reveals no secret except the word's length, so it's fine for the channel. **Never** put an unrevealed letter in the image.

**Board image** (`req.json`):
```json
{"audience":"public",
 "image":{"type":"grid","title":"Word 2/5 - Movies",
   "cells":[[{"fill":"green","text":"J"},{"fill":"white","text":""},{"fill":"white","text":""}]],
   "colLabels":["1","2","3"],
   "legend":[{"fill":"green","label":"Found: J"},{"fill":"red","label":"Wrong: E, R (4 lives left)"}]},
 "caption":"🪢 Word 2/5 — Movies · ❤️❤️❤️❤️🖤🖤 · type one letter in the channel!"}
```
- One row, one cell per letter: guessed letters `green` with the letter, unguessed `white` and empty. For a space between two words use a `gray` cell with no text. Max 12 columns: split a longer phrase into one row per word.
- No emoji inside the image (it drops them); hearts go in the caption.
- Check it with `"preview": true` first if the layout changed.

1. **New word:** send a short text post, then the board image:
   "🪢 **Word {N}/5 — {category}** ({L} letters)\n\nEach box in the picture is one letter. Type ONE letter in the channel; if it's in the word I fill in its boxes, if not you lose a ❤️. Know the whole thing? Type it for 20 pts.\n\n❤️❤️❤️❤️❤️❤️ (6 lives) · ⏰ until {local time}"
2. Read group messages for single-letter guesses (case-insensitive)
3. For each new letter guessed:
   - If already guessed: ignore (or reply "Already guessed!")
   - If correct: reveal all instances of that letter in the word
   - If wrong: add to wrong guesses, lose a life
4. After processing a run's guesses, send **one** updated board image, with a caption naming who scored, e.g. "✅ A (Theresa +5) · ❌ E, R · ❤️❤️❤️❤️🖤🖤". No text board.
5. If word is fully revealed: send the full board image, all green, captioned "🎉 **SOLVED!** The word was **TITANIC**! Great teamwork!"
6. If 6 wrong guesses or time's up: the reveal may show the word (text is fine now, it's no longer secret): "💀 **Game over!** The word was **TITANIC**. Better luck on the next one!"
7. After solved or failed, advance to next word or reveal
8. If `/api/image` fails, fall back to a text board using ⬜ for blanks (never `_`), e.g. `⬜ I ⬜ A ⬜ I ⬜`.

## How to Process Guesses
- Accept single-letter messages (a-z, case-insensitive)
- Ignore messages that are more than 1 letter UNLESS it matches the full word (bonus guess)
- First person to guess a correct letter gets credit for scoring
- If someone types the full word correctly: instant solve, bonus points
- Track who guessed which letters in game_data

## Scoring
- **Correct letter guess:** 5 points per unique correct letter (first person to guess it)
- **Full word guess (correct):** 20 points (instant solve)
- **Full word guess (wrong):** Counts as a wrong guess (loses a life!)
- **Round survived:** 10 points to everyone who participated in a solved word
- **Perfect round:** If word solved with 0 wrong guesses: 5 bonus to all participants
- **Game winner:** Most points across all 5 words gets 15 bonus

## Reveal & Scoring
- Post recap: each word, category, whether solved, how many wrong guesses, key guessers
- Show stats: "Best guesser: {name} with {N} correct letters"
- Crown the winner with bonus points
- Fun stat: "Hardest word: {word} ({N} wrong guesses)"

## Notes
- Min 2 players, max 50 (scales great — collaborative)
- Very low barrier — just type a letter
- Fast-paced when multiple people are online
- 90-minute window per word keeps it moving — most words solve in under an hour with active players
- The visual hangman (hearts/lives) makes it engaging to follow
- Good game for high-participation days
