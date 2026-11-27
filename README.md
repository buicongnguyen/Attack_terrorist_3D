# Tidelock: Operation Breakwater

A three-chapter 3D story campaign for the browser, built with **Three.js**, **cannon-es** and 60 original **Blender** models. This is release **5.1, High Tide**.

**[Play Tidelock](https://buicongnguyen.github.io/Attack_terrorist_3D/)**

![Kestrel Flight salvo over the Glass Tower](docs/chapter1.png)

Solace Harbor lies three metres below the tide. Only the Tidelock, a storm barrier at the mouth of the Verde River, keeps it dry. Its designer, now the terrorist leader Marrow, has seized the city's towers and the barrier's control station. He will hold the gates open when Typhoon Ilse makes landfall tonight, at 19:10. You fly for the Kestrel Response Unit.

## New in 5.1: High Tide

- **The HIGH TIDE clock** sits in the top bar at every screen size, with a bar under it that fills as the water comes.
- **The armed meeting strike.** Tap or click a gathering's ring before it convenes and the drop is armed: the flight keeps patrolling, then steers on and releases when at least half the cell is there ('ARMED · DROPS IN 0:11 · 6 OF 6 EXPECTED'). A second tap cancels. On 1.6 the Drill bursts out of the Glass Tower's sixth floor: THE MEETING IS BROKEN.
- **The harbour endgame and LAST RUN.** Once the quota is met, every boat but the key group stands down (grey tag, guns silent, worth nothing), and the objective names what is left: 'QUOTA MET · SINK THE CHANNEL COLUMN (4 LEFT)'. On Easy and Normal a flight that runs dry there gets a LAST RUN resupply, once.
- **The Boom** (2.1): a float-and-chain boom under two gun nests holds the barges until Marlin breaks it. Canal guns now open fire from a line you can see on screen, and anything shooting from out of sight gets an edge chevron.
- **Radio and debrief.** One timeline to landfall, a radio that never cuts a story line short (three lines on desktop, a one-line ticker on phones), six Marrow intercepts, a closing line on every result card, stars and score that count up, and the requisition points each win brings.
- **Feel and sound.** Short hit-stops on big kills, camera shake, score pops where the kill happened, fire blown out of a tower's walls, a hurt edge that shows where a hit came from, and 27 synthesized cues: incoming fire you can hear, a lock tone that speeds up, stingers for a win or a loss.
- **A HUD that reads on a phone**: 11 px text and 44 px touch targets at least, the city map and intel folded into buttons, one shield ring, callouts in their own lanes.
- **For testers:** `?qa=1&listen=1` adds a Sound test to Mission control (every cue with a Play button), and `?qa=1&fps=1` shows the p50 and p95 frame times of the last 30 s at the right edge of the screen.

## Campaign

The storm does not wait: each city and harbour mission runs against the **HIGH TIDE** clock in the top bar (gold, orange from two minutes, red and pulsing from one), and when it runs out the mission is lost. The stars you earn become requisition points to spend on upgrades for the flight, the gunboat and the helicopter between missions.

Under the missions runs the Wall Inquiry: six files, recovered as you go, about who really let the old sea wall fail. The finale asks you what to do with them, and the ending follows your choice.

| Chapter | You command | The job |
| --- | --- | --- |
| **1 Breakwater** (9 missions) | Kestrel Flight: up to three strike aircraft | Break the Front's hold on the Glass District, then its flotilla in the harbour. Echo recon reads the enemy's patrol schedules; time your passes so the gatherings are hit together. |
| **2 Relief Run** (6 missions) | The gunboat *Marlin* | Escort Dr. Okafor's relief barges up the Verde River, across the floodplain, past the sawmill and through the Cut, then break the Highwater lock gate. |
| **3 Last Light** (4 missions) | The rescue helicopter *Lantern* | Winch Echo team out of Cinder Valley, bring the override key home, then hold Highwater Station against Marrow himself while the Tidelock closes. |

![The Floodplain: Marlin's laser, the Hornet gunship on her wing and the escort launch beside the barges](docs/chapter2.png)

### Chapter 1: city and harbour strikes

- **Click or tap where the bomb should land.** The flight flies there, holds over the mark and releases; a mark on a target follows it. A mark on a gathering that has not met yet arms the drop for the moment it does. A Drill marked on someone indoors sets its own floor. Or fly by hand: inside the dashed **safe airspace** the stick moves the flight freely, across and along its line, with a gentle creep backwards and a quick pivot to turn round.
- **Easy, Normal, Hard or Crazy** (Mission Control, Normal by default). Easy means half as many bombs again, bigger blasts, a sturdier hull and enemy fire that rarely lands (never in the first two city missions), but the barges still need escorting; a banner always states the hit chance ("5% IF HELD"), and evading always wins.
- Every live target ripples on the ground, gold for the key ones, so you can find them from anywhere on screen.
- Early bombs hit harder and home a little onto a target they nearly hit (a gold ring shows which), so a near miss still counts. They never home onto a target beside the civilian shelter.
- A destructible, low city with wide streets: towers of one to seven short storeys (so a roof target sits by its own street), low barracks, **crewed barracks** with five fighters inside, vehicle yards, parks with fountains and playgrounds, streets under repair, and **tunnels** where fighters hide (a bomb on the entrance collapses it on them), three times wider and four times deeper than each mission's district. The camera slides only when the flight goes far, and a map panel shows the whole city (click it to mark a drop). Glass south faces let you see which floors are occupied.
- Four bombs with different jobs:
  - **Drill** punches through slabs and detonates on the floor you set;
  - **Scatter** bursts into eight bomblets over crowds;
  - **Shockwave** tears open roofs and flak nests;
  - **Lance** is a guided bomb for moving trucks.
- The pipper forecasts each aircraft's impact exactly, including the floor a Drill will reach. It stays solid where the impact is visible and turns faint behind buildings. **Salvo** drops one bomb from every aircraft at once.
- Enemies walk scheduled routes through doors, stairs and streets. The intel strip counts down to shift changes, musters and the lieutenants' meeting, when a whole cell stands together. Labels count who is actually at a gathering. Late missions add hiding after the first blast, flak locks you break away from when the HUD says BREAK, a technical convoy, and a civilian shelter that must never be hit. Coach hints guide the teaching missions.
- **The harbour** (missions 1.7–1.9): sink the Front's flotilla, about a hundred boats across five basins and the outer roads, each group marked by a symbol and a count and each ship by a health bar, with pattern bombs that burst into a line, an L, a U, a ring or a box. The angle buttons point the pattern across, down or on either diagonal. Fit it to a column, a row of raiders, a pier corner, a dry dock, escorts circling a ferry, or boats rafted together. The pipper counts what it will hit and sink. Sink the quota, key ships included, and the rest run. Ships sidestep falling bombs, and the civilian ferry and launch must never be hit.

![The O-Ring over eight raiders circling the west basin: eight on target, eight sink](docs/chapter1-crowd.png)

### Chapter 2: river convoy

- The barges follow Marlin's wake down a wide canal. Guns and skiffs show a red aim line before they fire (a banner states the chance a round will hurt), wear health pips, and ripple on the water; you can block shots with the gunboat.
- Three weapons: the deck gun, rocket salvos that burst, and a laser that burns through gun lines until it overheats. **Q calls an air strike**: Kestrel Two lays a line of bombs across the canal where you aim. Hold the deck gun on a bunker or a barracks and a rocket salvo follows on its own.
- **Rounds**: crates of AP, HE and plasma rounds; the gun always fires the strongest you hold.
- Every mission has its own banks and hour, and what stands on them can be shot down: houses, trees, sheds and log piles go up with pieces flying and smoke. **Barracks** on the banks send riflemen down to the water until you knock them flat.
- Crates on the water bring help: the **Hornet gunship** flies your wing and shoots where you shoot, **Duarte's escort launch** guards the barges, and crates of rockets and air strikes restock you.
- Fuel drums and a bridge ammunition crate chain-detonate whole crews. Skiff pincers meet at a marked point, where one hit sets off the rest.
- The Lock Gate boss: two gun towers and skiff pincers, then the shielded generator. Then the gates swing open and the field medal floats out.

![Kestrel Two's air strike across the Cut](docs/chapter2-strike.png)
- Kills within a second of each other chain into combos.

### Chapter 3: valley rescue

- **Fly over people and crates to pick them up**: no hovering, no winch. A signal pinned by a squad ("PINNED") waits until you clear it. Then land at the next base: each sortie ends somewhere new.
- **Fire like a 2D shooter**: rounds fly along a direction (towards the pointer, the right stick, or the way you fly) and hit whatever they cross.
- Three maps: jungle lowlands in the afternoon, a red-rock canyon of broken crossings in the storm, and a pine ridge at last light.
- The enemy needs time to launch. Launch crews run to their missiles when they see you, missile trucks stop and raise their racks for five seconds, drone stations spin up for five seconds: kill them first and nothing flies. What you destroy explodes, throws pieces into the sky and leaves a crater of holes.
- You carry a chain gun (with AP, HE and plasma rounds from crates), rockets, guided missiles and flares.

![Lantern over North Ridge at last light: a launch site destroyed, a signal still pinned](docs/chapter3.png)

Every mission opens with a briefing and ends with a story debrief and star criteria. All eighteen missions can be selected from Mission Control. Progress saves locally, and the game resumes at your first unfinished mission.

## Controls

| Action | Desktop | Touch |
| --- | --- | --- |
| Fly the formation (safe airspace) | W S across, A D along its line | Left stick |
| Turn the flight round | F | Reverse |
| Mark the drop point (on a gathering: arm it; again: cancel) | Click the city or the map, right click cancels | Tap the city |
| Payload, release now, salvo | 1–9, Space, X | Payload chips, Release, Salvo |
| Drill floor or pattern angle, formation spacing | E / C, mouse wheel or the angle buttons, Q | Floor ladder, the dial's arrows or the angle buttons, spacing button |
| Move boat or helicopter | WASD / arrows | Left stick |
| Aim and fire | Pointer (hold), or Space (helicopter: the way you fly) | Right stick |
| Gunboat weapons, air strike | 1 gun, 2 rockets, 3 laser (hold), Q | Weapon icons, strike icon |
| Helicopter weapons, flares | 1 gun, 2 rockets, 3 guided, F | Weapon icons, flare icon |
| Pick up, land (helicopter) | Fly over the signal, crate or pad | The same |
| Pause, retry | Esc, R | Top bar |

On portrait phones, Chapter 1's camera looks along the flight path so the district fills the width. Keys are read by physical position, so AZERTY players steer with Z Q S D. The layout follows the input you last used: touch shows the sticks, and a mouse or keyboard shows key hints.

Pigeons, gulls, egrets, waders, fish and reeds live on the roofs, quays, banks and water, and take flight or scatter when the fighting comes near. Each kind is one instanced draw with no shadows. Explosions, smoke, sparks, splashes, wakes and rotor wash are GPU particles in three pools, so even a heavy firefight adds no draw calls. Mission Control's **Graphics** setting (Auto by default) trades resolution and then shadows on slower devices; phones start at Balanced.

## Run locally

Requires Node.js 22.12+ (or a compatible current release).

```sh
npm ci
npm run dev
```

```sh
npm test                                  # 205 Node tests: rules, schedules, ballistics, harbour fits, story, radio, sound, loop, hygiene, GLB contracts, golden and sweep tools
npm run build
npm run preview -- --port 5183
npm run test:browser                      # 776 Chrome checks: mechanics, layouts, HUD, feel, rendering, perf
npm run golden                            # golden scripted runs: 50 rows (pilots on Normal and Easy, naive, idle) and 11 checks
npm run balance                           # balance sweep: 132 cells x 8 seeds (local only; about 8 min with 12 contexts on the GPU)
npm run perf                              # 29 headroom checks: draw-call ceilings, program look-ups, rings, HUD writes
```

`npm run golden` plays each scripted run in a fresh page and compares it with `tests/golden/scripted-runs.json`; `UPDATE_GOLDEN=1` rewrites that file and `--allow 'pattern,...'` limits which rows may move (see the top of `tests/golden-browser.mjs`). `npm run balance` plays the pilots, the naive clicker and the do-nothing player over 8 seeds on Easy, Normal and Hard and writes win rates, mean stars and mean end times to `test-results/balance.json`; `--missions 9-14 --modes normal --seeds 8 --players pilot,idle` narrows it (see the top of `tests/balance-browser.mjs`). Both take mission indexes 0-18 for `--missions` (2.1 is 9), and both stop with an error on a filter that selects nothing. The golden runs gate every push in CI; the balance sweep does not gate and does not run in CI. The browser tests use system Chrome on Windows (`CHROME_PATH` overrides it) and SwiftShader by default. Set `GPU=1` to render on the real GPU, and `GAME_URL` to test another server. Screenshots go to `test-results/`. The QA handle `window.__TIDELOCK__` exists only with `?qa=1`. Add `&brief=1` or `&prologue=1` to keep the story dialogs in QA runs, `&feel=1` to keep hit-stops, `&hold=1` to keep the closing-line hold, `&det=1` for repeatable renders, `&listen=1` for the Sound test and `&fps=1` for the frame-time readout. `npm run perf -- --baseline` also measures HUD coverage on every mission and, with `GPU=1`, frame times at 390x844 with the CPU slowed 4x.

## Blender assets

- **Generators:** [`tools/blender/`](tools/blender/): `style.py` (kit and palette), `catalog.py` (asset contracts), and one asset module per family.
- **Editable library:** [`art/tidelock-assets.blend`](art/tidelock-assets.blend).
- **Runtime models:** [`public/models/`](public/models/). There are 60 GLBs, 4.27 MiB in total (the budget is 4.5 MiB); [`manifest.json`](public/models/manifest.json) records sizes, triangles and nodes.

```sh
# blender = Blender 5.2.5 LTS, the shared install C:/tools/blender/blender-5.2.5-windows-x64/blender.exe
blender --background --factory-startup --python tools/blender/build_assets.py -- --output public/models
blender --background --factory-startup --python tools/blender/render_sheet.py -- --models public/models --docs docs
blender --background --factory-startup --python tools/blender/ui_emblems.py
```

The build fails if a node or material the game animates or recolours is missing. The contact sheets in `docs/` are compressed JPEG copies of the renders. At load time the game merges each model's static parts into vertex-coloured meshes, and draws scenery props instanced.

![Asset contact sheet](docs/asset-sheet.jpg)

## Design and verification

- [Redesign: evaluation, research, story, mechanics, both review passes and the harbour update](docs/REDESIGN.md)
- [Verification record and known limits](docs/VERIFICATION.md)
- [Credits and licences](docs/CREDITS.md)
- History: [first-release plan](PLAN.md), [rescue chapter notes](docs/CHAPTER3-RESCUE.md), [detail review](docs/REVIEW-DETAILS.md)

## Repository and deployment

SSH remote: `git@github.com:buicongnguyen/Attack_terrorist_3D.git`. Pushing to `main` runs the GitHub Actions workflow: the Node tests and one build, then the Chrome suite and the golden runs in parallel against that build's production preview on Playwright's Chromium, then deployment of `dist/` to GitHub Pages once all of them pass. The build is fully static, with no CDN or server backend.
