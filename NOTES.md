# Fairway Tales · Handover notes

*Kris uploads this at the start of a new session. Read it first, then ask for the repo or index.html if you need the code. Update this file at the end of each session and send it back.*

Last updated: 26 November 2026 · game version **1.4.1**

---

## The project

- **Fairway Tales:** a top-down golf RPG for phones, designed by Kris (kralnu90) and built with Claude.
- **Code:** a single HTML file with canvas and plain JS, no build step and no libraries.
- **Live game:** https://kralnugames.com/Fairway-Tales/
- **Repo:** github.com/kralnu90/Fairway-Tales. It holds `index.html`, `README.md`, `sw.js`, `manifest.webmanifest` and `icons/`.
- **Claude preview artifact:** https://claude.ai/artifact/2iNHmP6aADJCUizUAAueyG. Publish to this URL to update it.
- **Other games:** Solaris Gambit (kralnugames.com/Solaris-Gambit/). The studio site is kralnugames.com ("Kralnu Games"); its videos use `?v=2` cache-busting.
- **Ko-fi:** ko-fi.com/kralnu90. The `KOFI` const in the game holds this link, and the menu has a ☕ button.

## Kris's house rules

- **Costs:** give a heads-up before anything that would cost money (paid APIs, hosting, assets).
- **Delivery:** send unzipped **index.html** and **README.md**, because he uploads to GitHub from his phone. He sometimes edits the README on GitHub, so ask before overwriting if he says he has.
- **Credit line:** "Ideas, design and testing by Kris. Built with Claude, an AI by Anthropic." plus "© 2026 kralnu90. All rights reserved." Kris wants Claude credited in every game.
- **README:** never mention "Formerly Stroke of Luck".
- **AI:** be open that it's AI-assisted ("designed by Kris, built with Claude"). r/golf bans AI content.
- **Usage:** he cares about it, so keep sessions focused and avoid re-reading the whole 370 KB file.

## How to work on it

1. **Get the code:** pull `index.html` from the repo, or ask Kris to attach it.
2. **Edit:** use Python string replacements that assert each anchor matches once, rather than reading the whole file. Use `grep -n` to find anchors. Section headers look like `/* ---------- Name ---------- */`.
3. **Syntax check:** extract the `<script>` block and run `node --check`.
4. **Test:**
   - Run headless Playwright on a debug copy.
   - Inject `window.__e=x=>eval(x);` before `applySettings();startGame({mode:'solo'});` to reach the game's internals.
   - Simulate shots with `strike({p,path,pause,speed,follow,drift,wob})`.
   - Putts go through `startPutt({yd,tilt})`, not `strike`.
5. **Release:**
   - Bump `GAME_VERSION`.
   - Add a changelog entry at the top of the README's `## Changelog` in the same style.
   - Update "What's in it" if features changed.
   - Publish the preview artifact, then send index.html and README.md.
   - Bump `version.json` and the `BUILD` value in the `kg-update` script to the same version, so players get the update notice and the red dot.
   - The preview artifact is index.html with a different wrapper: keep everything from `<title>Fairway Tales</title>` onwards, put `<!DOCTYPE html><meta charset="utf-8"><meta name="viewport" ...>` in front, and drop the final `</body></html>`. Publish with `publish_files` from a file.
6. **Service worker:** `sw.js` fetches the game page from the network first, so updates show without changes. Only bump its `VERSION` if icons or the manifest change.

## How the game is built (key systems)

- **Save:**
  - Stored in `localStorage` under `fsl-save`.
  - It holds coins, kits, owned clubs (lvl/xp/tuned), bag, shards, pity, rounds, fits, fitOn, story flags, chal, daily, st (career stats), ach and title.
  - Use `persist()` to save; it also runs `checkAch()`.
  - `ensureSave()` patches older saves.
- **Clubs (`DEFS`):**
  - 53 clubs with rarities common, rare, epic and legendary.
  - **0.19 rework:** `statsOf()` starts every club at 10 (putters have no P or S). Fitted parts are boosted by `partBoost(id,lv)` = `RAR_MUL` (1, 1.15, 1.3, 1.5) × (1 + 5% per level above 1), applied to bonuses only. Clubs above Common get a virtual factory head (`facFit()`, style from the club's first focus stat, tier by rarity) unless a real head is fitted. `DEF.st` is no longer used for stats.
  - **Ball (0.19):** `save.ball` is distance, tour, soft or heavy (`BALLS`). Stat deltas are added in `statsOf()`. Heavy also scales wind by `ballWind()` (0.85 since 1.2.1, inside the 30% `WIND_CAP` in `windMul()`). Ignored when `clubGear()`.
  - Sources: shop, rival shards (5 forge an epic), loot (rares only), daily, legend.
  - Clubs level up to 10, with caps at Lv 4 and Lv 7 that need tuning kits plus coins.
- **Fittings:**
  - Head, shaft and grip parts in 5 tiers, each trading one stat for another.
  - Drop rate is about 1 in 12. Trading in 3 gives 1 new part of the average tier or better.
  - Each part fits one club. The bench was redesigned in 0.12.1.
- **Swing difficulty (`DIFF`):** follows handicap, from Relaxed to Pro. Higher levels pay more (`rewardMul`). Players can lock their level in Settings.
- **Courses:** Ashby Green (parkland), Gullhaven Links (gusty wind, gorse, pot bunkers), Sun Mesa (desert, waste areas, cacti), Frostpeak (ice, snow, quick greens).
- **Story:**
  - A walkable overworld, 5 chapters and 20 rivals, with flags in `SF()`.
  - The finals are 9-hole matches with 1 Mulligan.
  - Chapter 5 (1.0) is Skyreach: `SKY` course (theme `sky`, chasms are `water` drawn by `drawChasms()`, air 1.1, firm, gusty), area `AREAS.sky` with `groundSky()`, rivals jonah, sofia, rex and reyes (final, flag `ch5champ`), host okafor, shop luca, Toby cameo `tobyx`, gull `skye`. The final's `MATCH.reyes.epilogue` plays the ending.
  - Toby's very first match uses softer odds (`makeRival`, 0.18).
- **Modes:**
  - Solo round, Pass & play (2–4 players, Clubhouse set, no rewards), Play a hole, Course creator (share codes).
  - Practice ground: driving range, chipping green and putting green with 4 surfaces.
- **Challenges:**
  - Seeded so every player gets the same pins and wind.
  - FTC1 (challenge) and FTR1 (result) codes are hash-checked, and FTR1 carries an optional title.
  - Leaderboard is in `chview`.
- **Daily challenge (0.13):**
  - Seeded by date, with 4 rotating formats: closest to the pin, long drive, up and in, putting.
  - Medals: gold 220 coins plus a 35% fitting chance, silver 120, bronze 60, 25 for finishing without a medal.
  - The first scored go each day counts. Restart is blocked during a scored go.
  - Streak: every 7 finishes gives Hawkeye, then 300 coins. The streak pauses rather than resets.
  - Known gap: quitting mid-run and starting again from the menu gives a fresh go.
- **Trophies (0.13):**
  - 42 achievements in `ACH`, grouped Story, Skill, Collection, Swing, Social, Practice and Daily.
  - Rewards are coins, kits or fittings. Some unlock titles.
  - Past progress was awarded the first time the update loaded.
- **Legendary clubs (0.13):** 7 clubs earned by trials in solo or story play (`realPlay()`). Trials and effects:
  - **Sunforged** driver: carry 300 yards. No overswing penalty.
  - **Tempest** 3 wood: par or better at Gullhaven in 18 mph wind. Wind has no effect.
  - **Starfall** 5 iron: an albatross, or an ace on a par 4. Rough and waste play like fairway.
  - **Heartwood** 7 iron: all 9 greens in regulation. Swipes within 2° of straight fly dead straight.
  - **Moonshadow** 9 iron: 3 hole-outs from off the green. No distance lost from sand or snow.
  - **Phoenix** wedge: win a 9-hole final under par with the Mulligan unused. Double spin-back.
  - **Oracle** putter: hole 3 putts from 30 ft or more. Unlimited green reads and a 1.2× cup.
- **Rollout (0.14):**
  - `rollOut()` is the single source of how far the ball runs or spins back. `land()` and `predictShot()` both use it.
  - Green `land` is 0.85, up from 0.5. Partial swings run out more (`pw` is stored on the flight), and there's a minimum of 0.8 yd on greens.
  - The ball keeps its pace through its landing hops. Spin-back waits for the hops to finish (`bounce.hold`).
- **Guide line (0.14):**
  - The 📏 button next to the club shows a green line and the carry while you swipe. It uses `cleanCarry()` and `guideShot()`, with wind included.
  - Charges are stored in `save.guides`. Everyone starts with 5, and the pro shop sells 10 for 150 coins (`GUIDE_PRICE`, `GUIDE_PACK`).
  - Each shot uses 1 charge, and a Mulligan refunds it. It's free in practice and blocked in challenges (`CH`), the daily and pass & play. The button hides at 0.
- **3-click swing (0.15):**
  - Optional, set in Settings → Swing control (`SET.ctl` = 'pad' or '3'). `CTL` locks it in `startGame()`, so it can't change mid-round. `clickOn()` checks it.
  - Section `3-click swing` (after Swing pad): `meterTap()`, `lockPower()`, `tickMeter()` (called from `frame()`), `meterHit()`, `drawMeter()`. State lives in `mtr` (`ph` up/down, `v`, `p`, `half`, `putt`).
  - Tap 1 starts, tap 2 sets power (up to 115%, auto-locks at the top), tap 3 on the white line. The meter auto-misses at `MLOW` (-0.25). A ✕ Cancel button (`#mCancel`) shows until power is set.
  - Speed `MSPD` is [.8,.9,1,1.1,1.2] (0.15.2). Kris's spec for Hard: 1 second up to 100%, 1 second back to the line, so the return runs at the same speed as the rise. Putter meter is 0.85×. Sweet half-width `MWIN` scales by swing level. Control widens it 1% per point. Strike-ball shaping (`SP.x`) shrinks it by up to 45%, and the strike ball is frozen while the meter runs.
  - Error outside the sweet spot × 70 = swipe path degrees (cap 14). Early pulls, late pushes (flipped for lefties). Fixed tempo values go into `strike()`, so Sunforged, Heartwood and the guide line all work unchanged.
  - Putts use the same 3 taps with a slower meter and 1.6× sweet spot, into `startPutt()`.
- **Two dailies (0.15):** `dailyToday(c)` seeds with `ftd3` for 3-click. `dHist(c)` gives `save.daily.hist` (pad) or `hist3` (3-click). The streak (`days`) and Hawkeye only tick if neither track has today yet.
- **Challenge results (0.15):** FTR1 carries `m:1` for 3-click, included in the hash. Older codes still validate. Leaderboard shows 🎯 3-click.
- **Shot summary (0.13.1):** tap it or its × to close. It clears itself after 10 seconds.
- **Live rooms (1.1):** section `Live rooms` after the leaderboards. One Firestore doc per room, `rooms/CODE` (6 chars from `ROOM_ABC`). Fields: host, hostName, course, seed, g, state (lobby, play, done), at, ver, plus `p_<uid>` maps {n, t, sc (comma list), h, d, at}. Each player PATCHes only their own field with `updateMask`. The host flips `state`. Lobby polls every 4 s (`roomT`); in play `roomPlayLoop` polls every 15 s and after each hole (`roomHole()` from the hole-end code), and `roomTicker()` toasts other players' holes. The round is a challenge round (`CH.room` set), so seeded pins and wind and the challenge reward rules apply. `#room=CODE` links prefill the join box. Security rules are in `firestore.rules` in the repo: paste them into Firebase → Firestore → Rules whenever they change.
- **Reviews:** the "Leave a review" button posts to Kris's Google Form.
- **Main menu (1.2):** six buttons plus a footer. **Continue** (`#mCont`, opens the story; **Resume** replaces it mid-round), then group buttons that open slide-up panels (`menuPop(key)`, panels defined in `MPOPS`, section `Main menu pop-ups` just before the hero): **Play now** (Story, 9 holes, Practice ground, Play a hole, How to play), **Compete** (Pass & play, Play with friends online, Challenges, Leaderboards), **My golfer** (My bag, Trophies), **Course creator** (direct), **Under the hood** (Settings, Backup, Version info → screen `version`, Install the app). Footer pills: Review and ☕ Support the game.
  - Icon helpers `MIC()`, `ICONS`, `CHEV`, `MB()` are top level (named `MIC` because `IC` is the Frostpeak hole builder). `storyCh()` and `storySub()` give the chapter and story line.
  - Panels close with ✕, a tap on the backdrop, Escape or the phone's back button (`history.pushState({ftPop:1})`, `popstate`). An item with `back:'screen'` sets `mpopReturn`, so backing out of that screen to home reopens the panel (`'__bag'` handles the bag sheet). Starting a game clears it.
  - **Shot of the Day** is the player-facing name of the daily challenge (code still says `daily`). It's the top card on the Challenges screen; the daily screen's Back goes to Challenges.
  - **Update dot:** the `kg-update` check sets `window.kgNewVer`/`kgLatest` and `html.kg-has-update`. CSS shows a red dot and border on `#gHood`, "Update ready" text, and a NEW tag on Version info. Opening Under the hood stores `kg-upd-seen` and adds `kg-upd-seen`, which hides the outer dot; the NEW tag stays until they update.
- **New-player help (0.18):** `coachTick()` (called from `hud()`) shows one-off tips on the pad (swing, aim, club, putt) with a ghost thumb. Stored in `fsl-coach`. Existing players get `{all:1}` on first load. `brandNew()` shows a welcome card on the menu instead of What's new (key `fsl-seen-v100`). How to play has a quick start, and its sections fold away.

- **Graphics (0.17):**
  - Section `Effects & atmosphere` (just before `draw()`): `pBurst(x,y,kind,n,pow)` spawns particles in world yards, drawn by `drawFX()` inside `draw()`. Kinds match surface names plus `cup`. Hooked into `strike()`, `land()`, `stepBounce()`, `stepRoll()` (water) and `holeOut()`.
  - `drawClouds()` drifts cloud shadows with the wind. `terrain()` caches light and dark patches in the rough per hole as Path2D. `atmos()` adds the per-course colour grade, vignette and floating seeds or snow to both the course and the overworld canvas.
  - Fairway mowing stripes are one clip of 12-yard bands and a second fairway stroke. Bunkers clip to their ellipse for the shaded lip and rake lines. `drawTree()` draws clumped canopies with radial gradients.
  - Reduced motion: particles are cut to a third, and ambient drift, foam movement and flag flapping are off.

## Agreed but not built yet (don't re-decide)

1. **Fully live multiplayer** (seeing each other's balls, taking turns) is a possible later step. Rooms (1.1) cover playing together with live scores.

Kris's rule: the Play Store release happens only once a game is completely finished, as the very last step. No Godot remake: Godot is a separate side project.

## Other notes

- **itch.io:** decided against for now. Promotion is through Ko-fi, Reddit (r/playmygame and AI-friendly communities) and YouTube or Facebook shorts.
- **Old files:** Kris's phone sometimes renames uploads to "index (1).html", so he should rename them on GitHub.

## Session log


- **27 Oct 2026:**
  - Shipped 0.13: daily challenge, trophies, legendary clubs.
  - Shipped 0.13.1: closable shot summary.
  - Created these notes.
- **28 Oct 2026:**
  - Shipped 0.14: approach shots release on the green, plus the guide line consumable.
  - Shipped 0.15: optional 3-click swing, shaping shrinks the sweet spot, a separate 3-click daily with a shared streak, and 🎯 on challenge results.
  - Shipped 0.15.1 and 0.15.2: retimed the 3-click meter (Hard is 1 s up and 1 s back).
- **1 Nov 2026:**
  - Shipped 0.15.3 (aim drag fix) and 0.16 (online leaderboards on Firebase's free plan).
- **3 Nov 2026:**
  - Shipped 0.17: graphics update (course detail, hazards, trees, lighting, cloud shadows, waving flag, particles) and the same light in story mode. Pushed straight to GitHub from Claude.
- **5 Nov 2026:**
  - Shipped 0.18: new-player pass (welcome card, first-shot coach tips, quick-start How to play, gentler first Toby match) and the Claude credit line.
  - Shipped 0.19: club rework (baseline 10, rarity and level boost parts, factory heads) and the ball slot.
  - Shipped 1.0: Chapter 5, Skyreach, with 4 rivals, 4 epic clubs, an ending and the Top of the World trophy.
  - Shipped 1.1: live rooms (play with friends online) and updated Firestore rules (rooms plus the Skyreach board).
  - Shipped 1.1.1 (room standings between holes) and 1.1.2: fixed the long-standing freeze (divide by zero in `stepRoll()` when a ball stopped mid-bounce gave NaN, `draw()` then threw every frame, state stayed 'roll' so every button was blocked). `frame()` now schedules itself first and wraps physics and drawing in try/catch, with `rescueShot()` and a 25 s `busyT` watchdog. A shot fuzzer (thousands of random strikes on every course, frames stepped by hand) is the way to hunt this kind of bug.
- **11 Nov 2026:**
  - Shipped 1.2: main menu tidied into slide-up panels, Continue button, daily challenge renamed Shot of the Day, update dot on Under the hood.
  - Shipped 1.2.1: wind now goes through one helper, `windMul(perk)` (next to `ballWind()`), used by `strike()` and `predictShot()`. Topspin up to 15% less, backspin up to 35% more, `perk:'wind'` ×0.8, Heavy ball ×0.85, and the total reduction is capped by `WIND_CAP` (0.3). `nowind` (Tempest) returns 0. Swing `DIFF` sens raised 25%: 1.25 / 2.5 / 3 / 3.5 / 4.
  - Shipped 1.3: motion swing (`SET.motion`, section `Motion swing` just above the pad's pointerdown). `onMS()` adds up `devicemotion` rotationRate while the pad is held (`msw`): beta is the swing angle (first direction past 6° is back), gamma is face twist ×`MS_K` 0.35. `msEnd()` calls the same `strike({p,path,pause,speed,follow,drift,wob})` or `startPutt({yd,tilt})` as the swipe pad. Full swing is `SET.motionFull` degrees (50/70/90, default 70); putts use half. Falls back to swiping when no sensor has reported (`MS.seen`). Counts as the Swing pad control for Shot of the Day and leaderboards. 1.3.1 added `msFire()`: the strike or putt fires after `SET.motionDelay` ms (default 1200, 0 = off) so the player can watch the shot; `msPending` blocks the pad meanwhile. Untuned on a real phone: Kris is testing. To simulate, dispatch `DeviceMotionEvent`s with real sleeps and stub `pad.setPointerCapture`.
  - Shipped 1.4: tougher courses. `toughen(h,hi)` (section `Course toughening`, just before the `prepHole` calls) rewrites the five built-in courses at load: pushes each interior `fw` vertex out from the chord of its neighbours (`TOUGH.push` 0.6, max 14 yd, skipped if it would put more of the centre line in water), adds fairway and greenside sand (`bunkers`, `pots` on links, `snow` on Frostpeak), and closes `bounds` in to 55% of the old margin (min 8 yd). No randomness, so online rounds match. The hole data in the arrays is still the pre-1.4 layout: tune `TOUGH` or edit `toughen`, not the arrays, to change the result. Practice holes, daily drill holes and custom courses are untouched.

## 26 November 2026 · 1.4.1

- The currency is now **K-Buks** (shown as **Kb**), the shared Kralnu Games currency. Only the player-facing wording and icon changed; the save still stores it as `save.coins`, so existing saves carry over.
- The K coin icon is a 16×16 hand-drawn sprite by Kris, embedded as a data URI in the `.kb` CSS class. Use `<i class="kb"></i>` before an amount to show it.
