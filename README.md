# Digital Diet

A short browser game (about 3–5 minutes) about where your attention goes
on a phone. You sort notifications, pick posts in a fake feed and spend a
small "attention budget", and at the end the game shows a report of your
choices with some suggestions.

Plain HTML, CSS and JavaScript, no frameworks or build step. Black, white
and grey only.

`TODO(you):` add a screenshot or GIF, a link if it is hosted, and say which
class this was for and what you wanted players to take away.

## How it plays

| Part | File | What you do | Time |
|---|---|---|---|
| Intro | `index.html`, `main.js` | five scrolling screens about phone habits | – |
| Level 1: Notification Triage | `level1.js` | notifications pop up every 3–5 s; mark each as urgent (e.g. "Doctor appointment in 30 minutes") or manipulative (marketing, streak and FOMO alerts). Each one disappears after 7 s if you ignore it | 30 s |
| Level 2: Scroll Cataract Surgery | `level2.js` | an auto-scrolling feed of 20+ posts, alternating meaningful and "bait" for the first 10, then random; pick which ones are worth your time | 30 s |
| Level 3: Attention Wallet | `level3.js` | start with 10 coins: a Quick Game costs 8, Learn a Fact costs 3, Breathe is free; the level ends when you cannot afford a paid activity | – |
| Report | `report.js` | scores from levels 1 and 2, a phone-vs-real-life donut chart, a line chart, insights and a challenge | – |

The charts are drawn by hand on `<canvas>` (no chart library). Shared
helpers (timers, sounds, saving) are in `utils.js`.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server
```

## Things to fix

- **The home screen says "No data saved or collected."** Nothing is sent
  to a server, but the game does save to the browser's `localStorage`:
  past results (`digitalDietHistory`), your typed reflection and the
  reflection wall. "Nothing leaves your browser" would be accurate.
- **The reflection wall looks social but is local.** Posts, likes and
  comments are stored in `localStorage`, so only the same browser on the
  same computer ever sees them.
- **Facts without sources.** The intro says "We check our phones 96 times
  per day", and Level 3 says the brain uses "about 20%" of the body's energy
  and multitasking "reduces productivity by up to 40%".
  `TODO(you):` add a source for each, or soften the wording.
- **The urgent/manipulative and meaningful/bait labels are fixed in the
  code** and written to be obvious (`level1.js` marks them "ALWAYS
  OBVIOUS"). So the scores measure whether you can spot an obvious example,
  not your real habits.

`TODO(you):` if you used AI coding assistants on this, add the line "Built with help from AI coding assistants."
