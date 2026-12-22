# Musical fireworks

New Year fireworks you can play like an instrument. A snowy town at night, a Christmas tree, a river full of reflections, and a sky where every burst has its own note.

**[Play it in your browser](https://bew2k.github.io/musical-fireworks/)**

## What you can do

- **Play the sky.** Click, tap or drag: notes are lower on the left, higher on the right, and brighter near the top. Letter keys work too.
- **Write in sparks.** Any word, name or emoji lights up in the sky.
- **Start a melody.** Little Fir Tree (a Russian New Year song), Jingle Bells, Carol of the Bells, or an endless improvisation.
- **Replay your show.** The page remembers what you played and launches it again.
- **Pick a burst.** Ball, snowflake, heart, star or willow.

The clock on the tower shows the real time, and the tree lights pulse with the music. If your system asks for reduced motion, the animation calms down.

## Run it locally

Download `index.html` and open it in a browser. There is nothing to install or build. The only thing loaded from the network is Google Fonts; offline, the page falls back to system fonts.

## How it works

Everything is in one file with no libraries. Graphics are drawn on Canvas 2D and sound is synthesised with the Web Audio API, so there are no image or audio files.

To add your own:

- **Melodies** live in the `TUNES` object as strings such as `C4 A4 A4 G4`, with `*2` for a longer note. Give the new melody a button with a matching `data-t` in the `#tunes` row.
- **Burst shapes** live in the `burst` function, with their names in `SHAPES`.

Made with [Claude Code](https://claude.com/claude-code).
