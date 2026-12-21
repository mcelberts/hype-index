# Hype Index

A daily leaderboard of bold public predictions about AI, scored for hype, with receipts on whether they came true.

- `index.html`: the whole site, a single static page.
- `data/takes.json`: every tracked prediction. Updated once a day by a scheduled Claude task.

## How a take gets on the board
1. The exact words are confirmed against a published source and linked.
2. The claim (never the person) is scored 0-100 on certainty (30%), timeline (30%), evidence gap (25%) and reach (15%).
3. A written test of what counts as "came true" is recorded with each take.
4. When the deadline passes, the prediction is marked "came true" or "missed" only if the outcome is clear from reliable sources.

Submit a take or report a mistake through the form on aihypeindex.com.
