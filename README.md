# Blockling: The Legend

A tiny block was born in Super Block World, where size is everything. The Block King took one look at this one-block "Speck" and kicked it off the edge of the world. Now it has to bounce, break and grow its way home.

**To play:** open `index.html` in any modern browser. It is a single file, works on desktop and phone, and saves your progress in the browser.

## How it plays

- **Bounce back.** Red spiky balls are thrown at you. Touch one and it becomes yours. Balls bounce off any side of your block: the top aims them, the sides knock them away, and with the WALL up they can hit the bottom and boost off it, charged and hitting harder. Your balls break blocks. If a red ball gets past you, you lose a heart.
- **Grow.** Every level you clear makes you one size bigger, from Speck to Monolith at level 10.
- **Morph.** After the Level 10 boss you stop growing and start changing shape. There are six forms (Spike, Mirror, Magnet, Prism, Phase, Titan), each with a passive and an active ability. Unlock them with ◆ shards from missions and bosses.
- **Fuse.** From Level 5, merge two stored power-ups into a stronger one. After the first boss, fuse two fusions into the **SUPER BLOCK** ultimate.
- **Missions.** Every level has two optional missions that pay out shards.
- **Worlds.** Twenty hand-made worlds, each with its own scenery, weather and boss: the ten worlds on the way home to Super Block World (Levels 1–100), then ten more beyond the castle walls (Levels 101–200: Cloudtop Kingdom, Canopy Jungle, Obsidian Forge, Aurora Tundra, Pixel Metropolis, Midnight Abyss, Clockwork Spire, Sugarloaf Hills, Moonlit Oasis and Star Forge). After that, worlds are generated forever. The map lets you peek at the next world before you get there.
- **Layouts and blocks.** Thirty level layouts (from pyramids to rockets, skulls and lightning bolts). New block types keep arriving: tough, bombs, cannons, splitters, steel, ghosts, **drifters** (a row that slides side to side, from Level 31) and **healers** (green cross: they mend themselves if left alone, from Level 51).
- **Look.** Choose **Sleek** (the default: neon rims, glowing visors and block cores) or **Cute** (cartoon eyes and faces) on the title screen.
- **Big moments.** Combo callouts (ON FIRE, UNSTOPPABLE, BLOCKBUSTER, LEGENDARY, MEGA COMBO, ABSOLUTE UNIT), a short freeze-frame on big hits, one-liners from Blockling at the start of each level, and a taunt from every boss.

The game opens with an animated story: Blockling is born in Super Block World, gets kicked out by the Block King for being too small, crash-lands in the Exile Plains, and sets off home. You can watch it again from the title screen.

Each level opens with Blockling flying in, telling you "Let's do this!", then turning to face the blocks.

## Controls

| Action | Keyboard | Touch / mouse |
|---|---|---|
| Move | ← → or A D | Drag or move anywhere on the field |
| Use power-up slot | 1–4 | Tap the slot |
| Fuse | F | FUSE button |
| Morph ability | Q or Space | MORPH button |
| Pause | P or Esc | II button |

## Power-ups (catch these)

| Power-up | Effect | From level |
|---|---|---|
| GROW | Double your width for 10s | 1 |
| ×2 | Double every ball you own | 1 |
| WALL | A floor that bounces every ball back for 10s and turns red balls into yours. Balls it sends up into the bottom of your block bounce off faster | 1 |
| SLOW | Enemy balls crawl for 8s | 1 |
| FIRE | Your balls burn straight through blocks for 8s | 1 |
| +HP | Restore one heart and clear every power-down | 1 |
| LASER | Shoot lasers from both corners for 8s | 3 |

## Power-downs (dodge these)

| Power-down | Effect | From level |
|---|---|---|
| SHRINK | You shrink to half width for 8s | 6 |
| RUSH | Enemy balls fly 40% faster for 8s | 6 |
| SLUG | You move at half speed for 8s | 9 |
| FLIP | Left and right swap for 6s | 12 |
| JAM | Your power-up slots lock for 8s | 15 |
| DARK | The lights go out except around you for 8s | 20 |

+HP clears every power-down, and SUPER BLOCK makes you immune.

## Fusion recipes

| Pair | Result |
|---|---|
| GROW + ×2 | TITAN STORM: huge for 12s and 6 new balls |
| GROW + WALL | FORTRESS: huge and walled in for 15s |
| FIRE + ×2 | METEOR RAIN: 8 fireballs and 10s of fire |
| FIRE + LASER | INFERNO: burning lasers that pierce for 12s |
| LASER + SLOW | SNIPER: lasers and slow-mo for 12s |
| +HP + WALL | SANCTUARY: +2 hearts and a wall for 15s |
| FIRE + SLOW | COMET: fire and slow-mo for 12s |
| ×2 + ×2 | SWARM: quadruple your balls |
| GROW + GROW | GIGANTIC: triple width for 12s |
| Any other pair | OVERDRIVE: both effects, 60% longer |
| Fused + Fused | SUPER BLOCK (ultimate) |

## Ads (only on sites that provide them)

The game itself contains no ad code. If the page it runs on provides Google's standard `adBreak()` call (as games.dunescholars.com does), Blockling uses it like this:

- **Nothing on Levels 1–3.**
- **A short break** may play after tapping **Next** on the Level clear screen. Google limits how often, and there is never one straight after a reward ad.
- **Optional rewards**, offered only when an ad is ready and always the player's choice:
  - Level clear: watch an ad for one bonus (a free power-up or a bonus fusion waiting in slot 1 on the next level, or double the shards just earned).
  - Squashed: watch an ad to keep going on the same level with 2 hearts (once per attempt).

Anywhere without `adBreak()` (opening `index.html` directly, GitHub Pages) none of this appears.

## Saving progress to a player account (only on sites that provide it)

If the page provides `window.dsAccount` (games.dunescholars.com's accounts helper, `/accounts/client.js`), a signed-in player with a profile gets a copy of their progress in their account, so they can carry on from another device. The browser save (`blockling-save-v1`) stays the main save. On start the two copies are compared: the one further along (higher level reached, then the newest) is kept, and level missions and best scores from both are combined. Nothing is uploaded until the account copy has been checked, so a new device never overwrites real progress. The title screen shows a sign-in link or a "saved to your account" line; it never shows the player's nickname.

## Leaderboards (only on sites that provide them)

If `window.dsAccount.submitScore` exists, Blockling sends scores to four boards for profiles that opted in to leaderboards:

| Board | What it measures | Wins |
|---|---|---|
| `level` · Furthest level | Highest level cleared | Higher |
| `total` · Total score | Your best score on every level, added up | Higher |
| `combo` · Best combo | Longest combo in one level | Higher |
| `boss` · Fastest boss | Seconds to beat the Level 10 boss | Lower |

Scores are only sent when a level is finished and a value improved (plus one catch-up per board when a signed-in player opens the game), one at a time and at most one every 5.6 seconds. When a score is a new best, the Level clear screen shows it with the player's weekly and all-time rank.

## Playing it online

Turn on GitHub Pages for this repository (Settings → Pages → deploy from the `main` branch, root folder) and the game will be served at `https://kwaggamot.github.io/Blockling---The-Legend/`.
