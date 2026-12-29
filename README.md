# Show me

A picture-touching game for early receptive vocabulary, in English or Spanish. The game asks for a
picture ("Show me the ball"), and the child touches it among two to four choices. Correct first
touches start a sensory reward: race cars, falling balls, a marble run or bubbles.

## Running it

There is no build step. Clone this repository, serve the folder and open the printed address:

```bash
python3 -m http.server 8000
```

## Page language

The Español and English buttons at the top change the home page, instructions and settings. The page
starts in the browser's language. In `index.html`, Spanish text sits in `data-es` beside the English;
in `game.js`, `L(english, spanish)` holds both.

## Files

- `words.js`: the 137 words, their groups, and pairs that must never share a screen
- `pics.js`: the object pictures, embedded as data
- `photos/`: real photos, one for each word (`photos/ball.jpg`). They are not in this repository, so
  the Photos choice stays hidden until you add your own square pictures here. Credits for the hosted game are in `photo-credits.csv`.
- `actions.js`: the 25 action drawings, one function for each action
- `stage.js`: the rewards and sound effects
- `game.js`: trials, scoring, word selection, progress and settings
- `index.html`, `style.css`: the page

## Scoring

A set has five requests. Only the first touch counts, and a touch after a hint counts as a miss.
Practice mode gives hints; Check mode does not. A word counts as known when at least three of its
last four first touches are correct. Drawings and photos are
tracked separately. Progress stays in the browser and holds no names.

## Drawings and photos

Every card in a turn uses the same kind of picture. `NO_PHOTO` in `words.js` lists words without a
clear photo, and `PHOTO_CLASH` lists photos that must never share a screen. If photos fail to load
during a set, the rest of the set uses drawings.

## License and credits

Show me is free to use, copy and adapt under the [MIT License](LICENSE).

The object pictures are Microsoft Fluent Emoji 3D, under their own [MIT License](LICENSE-pictures).
The photos listed in `photo-credits.csv` are not part of this repository or its license. They come
from Pexels and follow the Pexels license.
