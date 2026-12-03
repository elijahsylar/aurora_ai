# Aurora

A one-page static site about Aurora, a research project that gives small, locally hosted language models a world, time, memory and the means to create, with no instruction to do so, and records what they do. The page covers how a step works, the evaluation so far, and a timeline from May 2025 to now.

Author: Elijah Sylar Camp.

## Folder layout

- `index.html`: the whole page, with its styles and script inline. It makes no third-party requests.
- `data/evaluation.json`: the numbers in the "The evaluation so far" section (see below).
- `fonts/`: Inter, JetBrains Mono and Space Grotesk, under the SIL Open Font License (`LICENSES-new-site.txt`).
- `favicon.svg`, `favicon-32.png`, `apple-touch-icon.png`: the site icon.

## data/evaluation.json

The page reads this file when it loads (a relative fetch), so the numbers can be updated after each session without touching the page.

```json
{
  "updated": "2026-12-02",
  "status": "Begins soon",
  "runs_total": 9,
  "world_days_total": 27,
  "models": [
    {"name": "Llama 2 7B", "runs_finished": 0, "world_days": 0, "steps": 0, "unique_creations": 0}
  ]
}
```

- `updated`: the date of the last update, shown under the numbers.
- `status`: a short line shown at the top of the section once a run has started. While every count is zero the page shows "Begins soon" whatever this says.
- `runs_total`, `world_days_total`: the planned totals (9 runs, 27 world days), shown as "of 9" and "of 27" next to the totals.
- `models`: one entry per model, in the order shown. Each has `runs_finished`, `world_days` (world days run), `steps` (steps taken) and `unique_creations`. The page adds them up for the "All models" totals.

If the file is missing or cannot be read, the section shows "Begins soon".

## Code and data

The code and the data are private. Both are available on request for review.
