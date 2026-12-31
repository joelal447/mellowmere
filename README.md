# Mellowmere

A gentle first-person learning adventure for young children (roughly ages 5–8). Explore three magical realms, meet friendly creatures, solve hands-on maths, reading, spelling and science puzzles, and fill your Wonderdex with cards.

**Version 5.0**

The whole game is a single HTML file. No install, no accounts, no ads, no tracking, and it works offline.

![Exploring Moonberry Meadow](screenshots/meadow.png)

## Play

**Online:** `https://joelal447.github.io/mellowmere/` (once GitHub Pages is switched on, see below)

**Offline:** download `index.html` and open it in any modern browser.

## What's in the game

- **Three realms to explore** in first-person 3D: Moonberry Meadow, Crystal Coast and the Starlit Library, each with its own maze, scenery, sky and music.
- **Eight card keepers per realm.** Each one offers a short quest of three to five puzzles. Finish it to earn their card.
- **The Rainbow Gate.** Collect all eight cards and a gate appears. A mixed quiz from all four subjects opens the way to the next realm. After the third realm, Endless Star Mode keeps going with fresh card sets.
- **Restore each realm.** Realms start faded. Every card and every mended wonder brings back colour, flowers and a flowing fountain.
- **Things to mend.** Three hands-on puzzles in each realm: fit planks to a bridge, balance scales, plant equal rows, and turn mirrors to steer light. Nothing is marked wrong; pieces can always be taken back.
- **My Garden.** Spend stars on ponds, paths, native trees and more. Pets and creatures the player has met wander through it. Ten garden ideas practise area, rows, patterns, doubling and symmetry. Taking something back returns all its stars.
- **Dance Studio.** Line up move cards to teach a pet a dance. Ten lessons introduce sequences, loops, counting steps and fixing mistakes. “My dance” is free play, and the saved dance becomes the pet's trick in the world.
- **Show me why.** After a miss, the keeper acts out the answer one step at a time, at the child's own pace. It stops one step short so the child can finish it.
- **Birthday party.** A grown-up can set a birthday under “My Learning”. On that day there is a cake, candles, a sharing puzzle, a present and balloons in every realm. The date stays on the device, and no year is stored.
- **A living sky.** Day, sunset, starry night, rain and puddles pass as you explore. Seasons follow the Southern Hemisphere calendar, the moon shows its real phase, and Matariki appears in June and July. Tap the sky button for thirteen sky cards.
- **Wonder spots.** Thirty glowing "?" bubbles hide short facts about nature, the sea and space, most with a kupu Māori (Māori word). They collect in a Wonder Journal.
- **Creatures to meet.** Nine animated creatures of Aotearoa wander the realms, three in each. Walk up to one to earn its Kupu Card, with its Māori name, a guide to saying it and a fact. Words already met come back in matching puzzles.
- **Daily star wishes.** Three small goals each day.
- **Animated pets, accessories and a Star Shop** to spend earned stars in.
- **A grown-ups view** ("My Learning") showing level and accuracy for each subject.

| | |
|---|---|
| ![Reading a clock](screenshots/puzzle-clock.png) | ![Sorting puzzle](screenshots/puzzle-sort.png) |
| ![A wonder spot fact](screenshots/wonder-spot.png) | ![The Starlit Library](screenshots/library.png) |
| ![A faded realm waiting to be restored](screenshots/faded.png) | ![Night in the restored meadow](screenshots/night.png) |
| ![Steering light with mirrors](screenshots/mirrors.png) | ![My Garden](screenshots/garden.png) |
| ![The Dance Studio](screenshots/dance.png) | ![Show me why](screenshots/show-me-why.png) |
| ![Meeting a kiwi](screenshots/creature.png) | ![The welcome screen](screenshots/welcome.png) |

## What children practise

Difficulty adapts separately for each subject across four levels, moving up after a run of first-try answers and quietly easing back after three misses in a row. A missed puzzle returns in the next quest for that subject. There are no timers.

| Subject | Puzzle types |
|---|---|
| Maths | Counting, ten-frames, number lines, patterns, addition and subtraction, odd and even, analogue clocks, arrays and early multiplication, fractions, New Zealand coins |
| Reading | Picture–word matching, rhymes, opposites, synonyms, contractions, nouns, verbs and adjectives, sentence ordering, simple inference |
| Spelling | Missing letters with picture clues, choosing the correct spelling, building words from letter tiles, typing words |
| Science | Living and non-living, float or sink, magnets, solids and liquids, animal homes, babies and diets, the body, natural and made things |

Every question has a hint, a short explanation after answering, and a read-aloud button (where the browser supports speech). Switch on **Read to me** in any puzzle to have every question read automatically.

## Controls

| Action | Keyboard | Touch |
|---|---|---|
| Move | W A S D or arrow keys | Joystick |
| Look around | ← → or drag with the mouse | Drag the screen |
| Talk to a friend | E, or click them | TALK button, or tap them |
| Jump | Space | JUMP button |
| Where next? | G | Follow the arrow |
| Pet trick | F | 🐾 button |

## Hosting on GitHub Pages

1. Make sure the game file is named `index.html` in the root of the repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, pick `main` and `/ (root)`, then **Save**.
4. After a minute or two the game is live at `https://joelal447.github.io/mellowmere/`.

## Privacy and saving

- Progress is saved only in the browser's local storage on the device being used. Nothing is sent anywhere.
- The only thing a player types is an adventurer name, which stays on the device.
- The game makes no network requests and loads no external fonts, scripts or images.
- Clearing browser data, or playing in a private window, resets progress.

## Technical notes

- One self-contained HTML file with inline CSS and JavaScript. No build step and no dependencies.
- Canvas 2D raycaster with textured walls, perspective floor and panoramic skies, all drawn procedurally at start-up.
- Pets, creatures and keepers are drawn and animated in code, so they look the same on every device.
- Rendering detail scales down automatically on slower devices.
- Music and sound effects are generated with the Web Audio API. Read-aloud uses the browser's built-in speech voices.
- Respects the "reduce motion" accessibility setting, supports keyboard-only play, and has screen-reader labels on controls and dialogs.
- Tested in desktop Chrome at desktop, tablet and phone sizes.

## Credits

Made as a family project, built with help from Claude (Anthropic). Keepers, pets and creatures are original drawings. Scenery, icons and card symbols use standard emoji, which look slightly different on each device.

## Licence

No licence has been chosen yet, so all rights are reserved by default. Add a `LICENSE` file if you want others to be able to reuse or adapt the game.
