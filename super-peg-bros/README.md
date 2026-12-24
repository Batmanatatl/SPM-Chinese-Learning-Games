# Super Peg Bros

An HTML5 game in one file, with nothing to install, for learning the Spanish phonetic number code and the first hundred peg words (1–100, plus 00–09) from Harry Lorayne's *Cómo adquirir una supermemoria*. In English and Spanish.

**Play:** https://batmanatatl.github.io/SPM-Chinese-Learning-Games/super-peg-bros/

**The theory page, to send to students**
- English: https://batmanatatl.github.io/SPM-Chinese-Learning-Games/super-peg-bros/#guide
- Español: https://batmanatatl.github.io/SPM-Chinese-Learning-Games/super-peg-bros/#guia

## What's inside
- **The theory:** the whole system as one scrolling page, from morning to night. The scenes move as you scroll, two tools turn any Spanish word into its number and any number into its word, and **Contents** jumps to any part. The word list, where any word can be changed, opens from here. After the last screen the sun comes up again, and the page leads to the three games.
- **The game:** opens a page with three cards, each showing a small live picture of its game.
  1. **Super Peg Bros**, the main game: choose a level, then jump into the right answer.
  2. **Pole Position**, the same words, levels and characters, by car.
  3. **Under construction**, a place kept for the next game. Tapping it only says that it isn't ready yet.

## Choosing a level
The ground is a staircase, and the character stands on the step you will play. Tap a step, or slide a finger along them, and it hops there. Each step has its own time of day, and the character says the words of its level: first what you will see, then what you will look for.
- **Six steps:** the sounds 0–9, then five levels of twenty words: 1–20, 21–40, 41–60, 61–80 and 81–100.
- **Three stars** show how well a step is known. A word counts in full after two clean answers in a row.
- **Show me** decides what appears: the number, the word, or both in turn.
- **Erasers** are asleep or awake. Awake, they come after you. By car, the same switch is for the **obstacles** on the road: there, or a clear road.
- Both games share this page. By car, the steps are roads, the character is in its kart, and the stars count for both.
- **Review** starts a round straight away with the words you missed, with the twenty you know least, or with 00–09. It does not move the character.
- **The big button** always says what it starts.
- The character changes from the round picture at the top, or on the front page.

## How it plays
- Four characters, each one a peg word: 02 Rana, 4 Oca, 6 Oso, 93 Puma.
- Jump into the sign with the right answer, or tap it. The answer then shows which consonant makes which digit.
- The higher the level, the more alike the wrong answers are and the faster the erasers. A round is up to 20 words. Words you miss come back before the round ends and stay on your list until you get them right first time in another round.
- With the erasers asleep there are no enemies. Awake, they walk in to rub you out. **Jump on them**, or burn them with the character's **eye laser**: hold a finger (or the mouse) on an eraser and the beam follows it, or hold the **Laser** button or `E` to fire the way the character is looking.
  - The laser never fires, turns or aims by itself. One press burns one target; the next needs a new press.
  - The beam spends charge while it is on, and every right answer first time adds a charge. The button and the bars under the feet show how much is left.
  - Four right in a row: twice as strong, wider, and through several erasers in line. Eight in a row: burns at once and never runs out. A mistake ends the streak.
  - Burning an eraser when it is very close is worth double. One that reaches you takes one of three hearts, and every five right in a row wins one back.
  - Tap a sign and the character hops over any eraser on the way. Jump near an eraser and wrong signs swing aside, so going for the eraser never costs a wrong answer.
- Progress, missed words and your own list are saved on the device only.

## Pole Position, by car
- Three lanes and three signs, hung from the question. When the yellow line arrives, the signs come down to the road, and the one over your lane is your answer. A wrong answer shows the right one, and that word comes back once before the finish.
- **Change lanes** with the arrows, by tapping a lane or a sign, or with a swipe. **Jump** with the button or a swipe up. Nothing steers, jumps or speeds up by itself.
- **Turbo** works while it is held. It fills up with right answers and with the yellow pegs on the road. Nothing stops a kart with its turbo on, and a right answer given at full speed is worth more.
- **Three rivals**, the other three characters. Right answers overtake them; mistakes and crashes let them get away. The place at the top is the place on the road, and the race ends on the podium.
- **On the road:** potholes, erasers (jump on them), a taco (14), a cow (94), a can (51), a monkey eating a giant rose (32), runaway numbers, ink that splashes the screen, and road works. The rivals leave things behind too: the goose an egg, the bear honey, the puma a ball of wool, the frog a pond. Every level adds something new.
  - There is always a free lane, and the last second before the signs is always clear.
  - A picture never appears when it would give the answer away. If someone changes one of those words in their own list, its picture stays off the road.
- It lives in this same file.

## Sound
There is none for now. Everything that happens calls `cue()` with a name (`right`, `wrong`, `jump`, `turbo`…), and `cue` does nothing. To add sounds one day, that one function is the place.

## Keys
`←` `→` move, `Space` jump, `1` `2` `3` go straight to a sign, `S` hint, hold `E` laser, `L` word list, `P` pause, `Enter` main button. By car: `←` `→` change lanes, `Space` jump, `1` `2` `3` go straight to a lane, hold `E` turbo. On the page with the three games, `1` `2` `3` choose a game. On the staircase, the arrows go up and down.

On opening, the game checks once whether there is a newer version than the copy the phone kept, and loads it.

## How the theory page is built
Everything is in `index.html`. The texts are in `SITE`, in both languages, and each scene is a function in `SCENE` that receives how far the reader has scrolled, from 0 to 1. With reduced motion switched on in the device, scenes change without moving.

The first screen invites people to scroll without instructions: the headline loses its own full stop, which bounces on the grass and drops behind the next page (`slip`). The next page peeks in from below, and tapping it goes down (`glide`).

The last scene (`end`) goes from night to morning. The numbers try to get away again, as on the first screen, and fly into the games.

The large type is Anton and the rest is Poppins, both under the SIL Open Font License and embedded in the file.

## When the third game is ready
Its card is the button `gNew` in `index.html`. Give it its name in `TEXT` (`soon` and `soonSub`, in both languages), draw its picture in `doorNew` (the end of the theory shows it too), and make the button open the game instead of calling `knock`, the way `gCar` does.

## Changing the words
**In the game, for one player:** open **The theory**, then **See or edit words**, tap a word, change it or its description, and save. The game shows whether the new word makes the right number. **As text** edits the whole list at once: one line per word, such as `14 Taco: a taco with wings`, or three columns pasted from a spreadsheet. Changes stay on that device.

**For everyone:** the original words are near the top of the script in `index.html`, one per line: `number|word|English meaning|Spanish picture`.
