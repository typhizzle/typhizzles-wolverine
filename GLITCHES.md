# Glitch log — Wolverine: False Gods Among Us
Every update re-runs the regression tests below. "Test" = the automated check that guards it.

| # | Glitch | Fix | Guarded by |
|---|---|---|---|
| 1 | Replaying a mission from the menu (M6) / Free Roam started from a blank state and overwrote the save, losing Spider-Man + Luke contacts | `loadBase()` loads the active save before any menu start; per-file saves | test29 |
| 2 | Finishing a replay of M6 reset the Spider-Man text-message state | `endM6` only resets it if he isn't a contact | test29 #7 |
| 3 | Music OFF didn't stop on phones (volume fade never finished); songs 2–3 didn't play | one audio player per song, all unlocked on first tap; OFF hard-stops after 0.7s | test30 / dbgmus.py (browser) |
| 4 | Wolverine blocked the camera on the speaker in dialogue | `csClear` swings camera around the speaker when he is in the line of sight | test31 |
| 5 | Asgardian healer knelt/sat in the Thor scene | stands upright | visual |
| 6 | Blanket popped onto Thor's body when first shown; foot poked through | cloth pre-settled on first frame; higher/softer drape | visual |
| 7 | Checkers Decent/Great tiers too hard for a casual player | shallower search + more mistakes (test32: ~45% casual win vs Cyclops, was 5%) | test32 |
| 8 | Spider-Man/Luke checkers available without being a companion | only listed when in your team | code |
| 9 | Checkers list couldn't scroll to Spider-Man | scroll fix | dbgk.py |
| 10 | Start-screen tap clicked through to the menu | splash swallows first tap | visual |

Regression run each update: test2 (save), 7, 13, 20, 21, 22, 23, 26, 27, 28, 29, 31, 33.
