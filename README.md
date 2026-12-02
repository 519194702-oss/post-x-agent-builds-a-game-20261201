# The agent builds a game from one prompt

Entry for the make.fun bounty
[post-x-the-agent-builds-a-game-from-20261201-0800](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261201-0800)
($100, top 50 share).

One sentence went in:

> "Build a tiny browser game where you catch falling stars in a basket and
> the score climbs with every catch."

A game came out: **Star Catcher** — a canvas game where a basket catches
falling stars and the score climbs with every catch. The video shows the
prompt, the agent writing the game, and the finished game running, and ends
with make.fun's referral card.

The video was posted on X from [@scorpiolftm](https://x.com/scorpiolftm/status/2127942478670201116);
its address is in `POST.json`.

## Files

- `main.ts` — the entry program (Node 22, standard library only): copies
  `POST.json` from the repository to the output directory.
- `POST.json` — the address of the post on X.
- `LICENSE` — MIT.
