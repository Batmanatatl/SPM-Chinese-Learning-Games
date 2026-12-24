# Super Peg Bros

An HTML5 game in one file, with nothing to install, for learning the Spanish phonetic number code and the first hundred peg words (1–100, plus 00–09) from Harry Lorayne's *Cómo adquirir una supermemoria*. In English and Spanish.

**Play:** https://batmanatatl.github.io/SPM-Chinese-Learning-Games/super-peg-bros/

**The theory page, to send to students**
- English: https://batmanatatl.github.io/SPM-Chinese-Learning-Games/super-peg-bros/#guide
- Español: https://batmanatatl.github.io/SPM-Chinese-Learning-Games/super-peg-bros/#guia

## What's inside
- **The theory:** the whole system as one scrolling page, from morning to night. The scenes move as you scroll, two tools turn any Spanish word into its number and any number into its word, and **Contents** jumps to any part. The word list, where any word can be changed, opens from here. After the last screen the sun comes up again, and the page leads to the three games.
- **The game:** opens a page with three cards, each showing a small live picture of its game.
  1. **Super Peg Bros**, the main game: choose a level, then play.
  2. **Pole Position**, the car game next door, opened as it is.
  3. **Under construction**, a place kept for the next game. Tapping it only says that it isn't ready yet.

## Choosing a level
The ground is a staircase, and the character stands on the step you will play. Tap a step, or slide a finger along them, and it hops there. Each step has its own note and its own time of day, and the character says the words of its level: first what you will see, then what you will look for.
- **Six steps:** the sounds 0–9, then five levels of twenty words: 1–20, 21–40, 41–60, 61–80 and 81–100.
- **Three stars** show how well a step is known. A word counts in full after two clean answers in a row.
- **Show me** decides what appears: the number, the word, or both in turn.
- **Erasers** are asleep or awake. Awake, they come after you.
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
- **Pole Position:** the game next door, [Pole Position](../pole-position/), opens inside this one without any change. It opens the way it was left. It needs the `pole-position` folder beside this one; everything else works without it.
- **Sound:** Spanish words are read by a Spanish voice. In English, the meaning follows in an English voice. The voices come from the device; with no Spanish voice installed, the words are not read aloud.
- Progress, missed words and your own list are saved on the device only.

## Keys
`←` `→` move, `Space` jump, `1` `2` `3` go straight to a sign, `S` hint, hold `E` laser, `L` word list, `P` pause, `M` sound, `Enter` main button. On the page with the three games, `1` `2` `3` choose a game. On the staircase, the arrows go up and down.

On opening, the game checks once whether there is a newer version than the copy the phone kept, and loads it.

## How the theory page is built
Everything is in `index.html`. The texts are in `SITE`, in both languages, and each scene is a function in `SCENE` that receives how far the reader has scrolled, from 0 to 1. With reduced motion switched on in the device, scenes change without moving.

The first screen invites people to scroll without instructions: the headline loses its own full stop, which bounces on the grass and drops behind the next page (`slip`). The next page peeks in from below, and tapping it goes down (`glide`).

The last scene (`end`) goes from night to morning. The numbers try to get away again, as on the first screen, and fly into the games.

The large type is Anton and the rest is Poppins, both under the SIL Open Font License and embedded in the file.

## When the third game is ready
Its card is the button `gNew` in `index.html`. Give it its name in `TEXT` (`soon` and `soonSub`, in both languages), draw its picture in `doorNew` (the end of the theory shows it too), and make the button open the game instead of calling `knock`, the way `gCar` opens the car game.

## Changing the words
**In the game, for one player:** open **The theory**, then **See or edit words**, tap a word, change it or its description, and save. The game shows whether the new word makes the right number. **As text** edits the whole list at once: one line per word, such as `14 Taco: a taco with wings`, or three columns pasted from a spreadsheet. Changes stay on that device.

**For everyone:** the original words are near the top of the script in `index.html`, one per line: `number|word|English meaning|Spanish picture`.
