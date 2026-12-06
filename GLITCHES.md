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
| 11 | Mission 7: Hulk froze forever after any grab/throw/slam (move phase `after` never ended) | `grab`/`doubleGrab` now end the `after` phase | t7n scripted move test |
| 12 | Mission 7: Stage 2 crash (assignment to constant in Sentinel-throw) | removed stray `tg=` assignment | t7g stage run |
| 13 | Mission 7: boss bar read "undefined" | `HK.name` set | screenshot |
| 14 | Mission 7: no damage while grabbed (squeeze/slam/throw did nothing) | removed the `grabbed` early-out in `m7HurtP` | t7h |
| 15 | Mission 7: player HP bar hidden during the mission | HUD `play` check includes M7 waves/arrive/boss | screenshot |
| 16 | Version label stayed old after rebuild (splice regenerated file) | version bump lives in `splice7.py` | grep in build |
| 17 | Coplanar surfaces flickering (Asgard pillars/wall tops, door panels, small interior items) | one-time `zFix()` pass nudges the smaller surface 1.6 cm; also runs after the lab/office build | t7z2 detector (0 left) |
| 18 | Cyclops team beam too thin to read | beam width .07 -> .24 for Cyclops only | screenshot |

Mission 7 scripts (not in the numbered suite): t7g (stage-ups/takedown/Spider-Man), t7h (Luke down/revive, grab damage, dodge), t7n (every Hulk move), t7o (grab escape), t7p (restoration), t7q (choices), t7r (pad Circle).

Regression run each update: test2 (save), 7, 13, 20, 21, 22, 23, 26, 27, 28, 29, 31, 33.

## Open — fix in the next version
- **Invisible barrier near some props:** the player is blocked by a collision area around a few items (rocks etc.) that is bigger than, or has no, visible object. A solid should only exist where a visible item is. Reported on the Mission 7 front path (iPhone). Needs a sweep of all collision boxes vs. visible meshes.
- ~~DODGE button overlaps the bottom caption~~ — fixed in V 0.2.011 (toasts moved up in portrait).
- **"Mission 7 · 29 m" distance label is clipped at the left edge** in portrait (still open).
- **Mission 7 cutscene (lab) — three notes from playtest:**
  1. Narrator/caption lines that "set the tone" aren't needed; the scene carries the tone on its own, so drop the narrator captions.
  2. Spider-Man can't be seen at the start of the scene; frame or place him so he's visible from the first shot.
  3. Luke Cage walks in place (legs animate, no movement) when the group walks out; he should actually move with the others.
- **Luke Cage model:** nose looks odd; give him a normal nose.
- **Mission numbering mismatch:** start menu says "Act II — Mission 2" while the quest banner says "Mission 7" for The Green Giant. DECIDED: use "Act II · Mission 2" style everywhere (menu, banner, journal, mission list); Act I missions become "Act I · Mission 1/2", Friendly Neighborhood "Act II · Mission 1".
- V 0.2.011: four visible save files; portrait cutscene framing (wider + pulled back); HUD de-overlap in portrait and landscape (minimap moved right, location text hidden in portrait, quest banner, boss + Luke bars repositioned).

## V 0.2.012
- Front-flip dodge now works everywhere (was Mission 7 only).
- Hulk punches now visibly play in the rampage cutscene (pose was overwritten each frame); cars/drones fly, debris added. Boss punch hold lengthened + debris/ring.
- Still open: narrator caption beats, Luke walk-in-place, invisible barrier sweep, Act numbering, label clamp/nose visual check.

## V 0.2.013
- Act numbering (Act I · Mission 1/2, Act II · Mission 1/2) on banners and title cards.
- Lab/rampage/office/intruder narrator captions removed; Luke now keeps walking out of the lab (legs froze at the stop point before).
- Barrier sweep: 443 open-world solids, 0 without a visible mesh (also after smashing props in M7). Could not reproduce the item barrier; need a screenshot/location if it recurs.
- Waypoint label clamped on-screen (portrait tested). Luke nose reduced. Spider-Man visible from first lab shot (landscape + portrait).

## Next update (planned)
- Big Sentinels: take several hits instead of dying fast (tune HP/hit reaction).
- Slicing mechanics: claw hits sever parts (arm, leg, head) that visibly fall off; damaged limbs affect the robot (dropped arm = no attack with it, lost leg = limp/fall). Sparks, exposed wiring.
- Severed parts stay on the ground until the next cutscene, then clear.
- Hulk fight (Mission 7): Sentinels there should be smaller than the big early-game ones (those were already taken out) and easier to kill. Big ones keep the multi-hit toughness.

## V 0.2.014
- Hulk easier: player damage x1.9, Luke damage x6, Hulk targets Luke more (35%/45%). Total Hulk HP 395 across 3 stages (120/135/140).

## V 0.2.016
- Regen 1.6 -> 2 HP/s (after 3s without damage). Hulk stage 1 ~8% harder. FOOD button + active food bonuses now visible in the Hulk fight (I key / pad food button already worked).

## V 0.2.017
- Luke nose shrunk to a tiny block. HUD (banner, bars, buttons) hidden during dialogue/cutscenes. Quest banner compact + left-aligned in landscape so it no longer covers the fight.

## V 0.2.018
- Big Sentinels: HP 6.8 -> 15 (about 10 claw hits). Slicing: claw hits sever arms/legs at damage thresholds, kill blow often takes the head; stumps glow with sparks. Lost arm = 40% less damage (lost right arm = melee only), lost leg = slower, both = crawl, head = dead. Parts stay on the ground until the next cutscene ends, then clear.
- Hulk phase Sentinels: scale x0.7, half HP.
- Save slot label for early missions reads Act I - Mission 1.
- Untested: feel/balance of tougher Sentinels; slicing visuals only checked in one screenshot.

## V 0.2.019
- Xavier's office (Mission 7) now has a ceiling and a front wall (was open to the sky).

## V 0.2.020 — Act III · Mission 1: The Blue Ghost
- New mission: TV broadcast cinematic (Trask, Deadpool hijack, Nightcrawler chase footage), Xavier briefing, companion select (Jean required + one of Storm/Cyclops/Spider-Man/Luke; Hulk locked), telepathy scene, city mission, Deadpool goon ambush, return to the mansion, comedic reveal. Nightcrawler becomes a mansion resident (routines, teleport hops, talk lines).
- New enemies: Mutant Hunters (3 tiers), Deadpool's goons (smg + bat), surveillance drones, Sentinel variants (armored, advanced), scanner towers, destructible street props.
- Five companion fighters with separate abilities. Jean/Wolverine bond choices (no forced romance).
- Automated bot playthroughs finished the city mission with Storm, Cyclops, Spider-Man (partial) and Luke (partial) with no script errors. Intro -> select -> telepathy -> city start and save/load of the mission checkpoint tested with Luke.
- Untested: real touch/controller input in this mission, companion ability balance and feel, Nightcrawler's mansion routine path in the live mansion, Deadpool/Trask/Nightcrawler in-game close-ups.

## V 0.2.021
- Deadpool: fixed shoulder/strap z-fighting (strap offset, buckle plates, shoulder pads), mirror-symmetric chest/abs facets, head ring count 10→16 so the face is symmetric and mask patches no longer sink into facets.

## V 0.2.022
- Deadpool: thicker neck + black collar ring, single diagonal chest strap (back straps removed so swords read clearly), black side panels run shoulders to belt and upper thighs, black shoulder caps.

## V 0.2.023
- Deadpool: removed collar; neck and head are now one continuous mask shape with a better head silhouette.

## V 0.2.024
- Deadpool: reshaped head (taller oval, fuller crown, tapered jaw); katanas rebuilt (wrapped handle, round guard, scabbard with fittings); boots rebuilt (upper, toe cap, sole) with no coplanar faces.

## V 0.2.025
- Deadpool rework: new head built as one smooth shape (chin/jaw/brow profile, patches follow surface), katanas (wrapped handle, guard, scabbard), boots, thigh holsters with pistols, longer slimmer legs with joined hips, single over-shoulder strap, belt and armband z-fight fixes, one-piece arms, smoother even low-poly shading.
- Not verified in-game: Deadpool close-ups during the ambush/reveal cutscenes (checked in model renders only).

## V 0.2.026
- Deadpool model: removed random vertex jitter and per-face tint so the body is smooth; mirrored shoulder caps and hands; thigh+shin are one shape (no seam line).
- Fixed floating gray strap buckle (now seated on the strap), red shoulder wedges, and the strap now runs down to the belt (front and back).
- Removed pecs and abs (chest is smooth).
- Not verified: Deadpool close-ups in the live ambush/reveal scenes.
