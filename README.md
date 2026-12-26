# Fretboard Explorer

An interactive chord and scale finder for fretted and bowed string instruments. Find playable chord shapes up the neck, follow scale paths, and build shapes of your own.

**Try it:** https://instrumentalteaching.com/fretboardexplorer/ (add `?present=1` to open in presentation mode)

## Features

- **Instruments:** guitar, dobro, ukulele, bass guitar, upright bass, mandolin, fiddle, banjo, long-neck banjo, and 3- and 5-string mountain dulcimer. Change the tuning, strings, frets, scale length and capo, flip the neck for left-handed players, and save up to three presets.
- **Chord shapes:** inversions or every playable shape up the neck, with fingerings, tab and what the hand does from one chord to the next.
- **Chord groups:** shapes for the chords of a key that sit close together, so the hand barely moves.
- **Scale paths:** full, pentatonic and blues scales as a route across the strings, alone or over a chord shape.
- **My shape:** tap in a shape, name it, slide it up the neck, and save it.
- **Sound and print:** hear any chord or path, and save the views you choose as a PDF.
- **One screen:** on an iPad, a laptop or a projector the neck and its controls fit the window without scrolling the page; on a phone they stack.

## Accessibility and presentation mode

Light and dark themes, keyboard operation, visible focus, and a presentation mode for projecting (Present button, Alt + Shift + P, or `?present=1`; Escape exits). The typefaces (Bodoni Moda, Figtree, JetBrains Mono) fall back to system fonts.

## Run locally

No build step or dependencies. Open `index.html` in a browser. Sound is generated with the Web Audio API. Presets and saved shapes stay in your own browser.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole page: structure, styles and script |
| `img/fretboard-app-icon-512px.png` | Icon for a phone or tablet home screen |

## Credits

Guitar and ukulele shapes come from [chords-db](https://github.com/tombatossals/chords-db), under the MIT License. The full notice is in `index.html`.
