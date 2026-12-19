# Snack Rush! （食爆！）— 60-second food match-3 for YouTube Playables

Single-file HTML5 game (Canvas 2D + WebAudio, zero external assets). Swap neighbouring snacks, chain
cascades for multiplying scores, build **Chop** (4 in a row) and **Bomb** (5 / L / T) pieces, trigger
**Fever** (×2), sprint through the last 10 s **Rush Time** (×2), collect 12 chef stamps, and play the
seeded **daily challenge**.

| File | What it is |
|---|---|
| `index.html` | The whole game — upload this file to the Playables Developer Portal (or open it in a browser) |
| `dist/snack-rush.zip` | Submission bundle (only `index.html` at the root) |
| `store/` | Preview video 16:9 and thumbnails 16:9 / 1:1 / 5:7 (`?thumb=1` renders the key art) |
| `screenshots/` | Title / playing / results / stamps / how-to (EN + 繁中) |
| `tests/snack_harness_test.py` | Browser-harness tests, tasks 1–8 (run inside the harness after loading the page) |
| `docs/superpowers/specs/…` | Design spec · `docs/superpowers/plans/…` implementation plan |

**Play locally:** open `index.html` (outside YouTube: English default, 中文 toggle bottom-left, sound toggle
bottom-right, save in localStorage). Inside YouTube the game uses the Playables SDK (cloud save, audio
follows the player's setting, pause/resume, interstitial after results, opt-in rewarded "+10 s").

**Controls:** tap a snack then an adjacent one, or swipe. Space/Enter = primary button, Esc closes overlays.

**Rules in numbers:** 8×8 board, 5 foods, 60 s round. Tile 60 (bomb 80) × chain × Fever(×2) × Rush(×2).
Fever at 40 cleared tiles for 8 s. Chop from 4-run (horizontal → row, vertical → column), Bomb from
5-run or ≥5-tile group; Chop+Chop = cross, Bomb+Chop = colour + cross, Bomb+Bomb = whole board.
Stamps: 100,000 (Little Chef) / 500,000 (Michelin) / 25,000 in Rush (Sprinter) — calibrated against a
greedy bot (median 543k at 1.6 swaps/s; humans ≈ 30–50 % of that).

**Publishing:** `pages-repo/` → GitHub repo `snack-rush` → Pages (demo link for the interest form).
Design + implementation plan: `docs/superpowers/`.
