# Ruby Zhang · homebase

**Rigor at work, taste in life.**

Live at **https://rubyyyyzhang.github.io/homebase/**

This is my personal site. I'm a data scientist in New York, and the site tries to show both halves of how I spend my time: the careful, measured work side and the curious, aesthetic life side (cinema, Broadway, architecture, photography, fragrance, books).

---

## Design concept

### Every life, all at once
The site opens with a short pencil clip, about 6 seconds long. Six film frames sketch themselves in at the same moment, then each one acts out a tiny scene (the TV host raises a mic, the bunting sways, the perfume mists, a book slides off the shelf). Each frame is a different version of me, from a different universe: a TV host, an event planner and a bookshop owner every time, plus three picked at random from director, perfumer, blogger, gallery owner and designer. Then all six crack along pencil jigsaw seams, and the pieces jump wide across the screen on a beat, four quick jumps, before gathering into one pile. Six pieces come back together, and they form a life that was never on screen: data scientist. The clip drifts back and blurs while the page rises in underneath. It plays once per visit, any click, key or scroll skips it, and *reduce motion* skips it entirely. Add `#intro` to the URL to watch it again.

### One person, one wave
The home page is built around a single idea: **a person is a wave**. One line runs across the page, from work on the left to life on the right, and it changes character as it goes.

- **Work · Rigor**: the wave is thin and precise, with tick marks like a measured signal. Behind it sit faint chart sketches: a scatter plot, an A/B test, confidence intervals, a funnel, a trend line.
- **Life · Taste**: the wave loosens into a brushstroke. Behind it sit sketchbook drawings: arches, a stage curtain, a film strip, a camera, a perfume bottle, a book.

The drawings sharpen when the cursor comes near, and the wave bends toward the mouse and springs back.

### The lives I didn't live
The dots on the wave are turning points. Clicking one runs a small **simulation**: dozens of faint possible lives fan out from that moment, like a Monte Carlo run, while my real path stays the one solid line.

Clicking one of those faint lives makes a **verse jump**. The page moves into that other universe, with new colors and new labels, and stays there until you press **Jump back**. It's a nod to the idea that every choice leaves a version of you somewhere else.

### Letters from other universes
Each letter of my name has other lives too. Hover over a letter and it flips through other typefaces before settling back. Now and then a letter slips into another universe on its own.

### New York underneath
Behind my name is a faint line drawing of Manhattan: the tilted street grid, Central Park, Broadway and the two rivers. You can drag it around, and double-click to re-center it.

### Colors of the year
Scrolling moves through the **Pantone Color of the Year**, from 2016 to 2026. Each year repaints the page:

- the **life side** takes that year's color,
- the **work side** takes a color that pairs with it,
- the **background** shifts to a matching tint, in both light and dark mode.

2016 and 2021 use their official color pairs. For the other years I picked the partner colors myself. A small tag in the corner names the year and the color.

### Visual language
- **Balanced, structured, playful.** Clean enough to read in seconds, with something to discover when you play with it.
- **Quiet and line-drawn.** Thin strokes, lots of space, one accent at a time. No loud theatrical styling.
- **Type:** Instrument Serif for the name and tagline, Inter Tight for text, IBM Plex Mono for labels.
- **Two sides, two pages.** *Work* holds **Projects** (analyses, A/B tests, metrics and their impact) and **Learning** (my path so far, with what each step taught me). *Life* holds **Experiments** (small tests I run on my own life) and **Muses** (what I'm into right now).

---

## Design workflow

This site went through a lot of rounds. The process was the fun part.

1. **Vision board first.** Before designing anything, I reacted to about 70 tiles of moods, type, color, layouts and interactions. I loved gallery white, blueprint, lab notebook, Japanese minimal, generative art and neon. I passed on velvet theater, magazine editorial, Swiss poster and anything too branded. The takeaway: quiet, precise and line-drawn, with one glowing accent.
2. **Many proposals.** Early directions included a work/life switch, a map, a day in my life, a subway map and a theater program. None felt like me yet, but each one taught me something.
3. **References.** Two sites shaped the direction: one that draws a career path with reflections along the way, and one where the lines play with your mouse.
4. **The wave.** The "one person, one wave" idea, inspired by a multiverse film I love, finally tied work and life together.
5. **Strip it back.** Every time a version felt busy, we removed things. The home page became a name, a tagline and the wave.
6. **Decide words before building.** Short labels only. *Rigor* and *Taste* for the two sides. *Projects*, *Learning*, *Experiments* and *Muses* for the sections.
7. **Then add play back, one piece at a time:** background drawings, two wave styles, the simulation, the verse jump, the Manhattan map, the letter flips and the colors of the year.
8. **Compare side by side.** Fonts, color themes and interactions were each built as live versions so I could click between them before picking.

---

## Additional thoughts

- **Rigor and taste aren't opposites.** Good analysis needs taste (what's worth measuring, how to show it), and good taste gets sharper with a bit of rigor. The site tries to let them share one line.
- **Interaction should reward curiosity, not demand it.** Everything reads fine if you just scroll. The playful parts are there for people who poke around.
- **Content still to come.** Text with a wavy underline is a placeholder. Next up: my real turning points for the wave, a few real projects, and a "Now:" line for each muse.
- **Maybe later:** a custom domain, more experiments on the Life page, and a short write-up for each project.

---

## Tech notes

- **One file, no build step.** `index.html` holds all the HTML, CSS and JavaScript. Open it in a browser or let GitHub Pages serve it.
- **Canvas** draws the wave and the simulated lives. **Inline SVG** draws the map, the illustrations and the background sketches.
- **Fonts** load from Google Fonts. There are no other dependencies.
- **Light and dark mode** follow the visitor's system setting. Motion respects *reduce motion*.
- **Deploy:** GitHub Pages, from the root of the `master` branch.
- `2019/` keeps the first version of this site, from 2019.

*Pantone and Color of the Year are trademarks of Pantone LLC. This site is not affiliated with Pantone, and its colors are approximations.*
