# Priority Board

A lightweight RICE prioritization tool for product engineers and PMs. Score your feature ideas and see what to build first.

**Live demo:** https://priority-board.netlify.app/

## What it does

- Scores each feature using Reach, Impact, Confidence and Effort
- Ranks features automatically and highlights the top pick
- Copies the ranking as a Markdown table for PRDs or Notion
- Saves data in your browser, so nothing leaves your device
- Works in light and dark mode

## How scoring works

```
RICE = (Reach × Impact × Confidence) ÷ Effort
```

| Input | Meaning |
|---|---|
| Reach | Users affected per quarter |
| Impact | 3 = massive, 2 = high, 1 = medium, 0.5 = low, 0.25 = minimal |
| Confidence | How sure you are of your estimates, in percent |
| Effort | Person-weeks of work |

A higher score means more value for each week of work.

## Design

A spatial interface inspired by visionOS: frosted glass panels, layered depth, pointer-driven parallax and a floating action bar. The palette is lemon, charcoal black and electric lavender. Motion is turned off for people who prefer reduced motion.

## Tech

Vanilla HTML, CSS and JavaScript in a single `index.html` file. There are no dependencies and no build step.

## Run it locally

Open `index.html` in any browser.

## Deploy

Upload `index.html` to any static host, such as GitHub Pages, Netlify or Vercel.

## Built with

Designed and iterated with Claude.

## Next steps

- Edit existing features
- Effort vs. Impact chart
- CSV export
- Shared boards with a backend
