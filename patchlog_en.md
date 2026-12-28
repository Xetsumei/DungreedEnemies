# DungreedEnemies — Update history

## 1.3.4 — 2026-12-26

- Fixed boss music stopping mid-fight and never coming back. The music now resumes while the boss is alive after you spectate or revive in multiplayer, walk away from the boss and return, or when many sound effects play at once.

## 1.3.3 — 2026-12-20

- Fixed the Workshop version missing its asset file (`DungreedEnemies.pak`), which kept Dungreed enemies from appearing and stalled boss rooms.
- If the assets cannot be read, Dungreed bosses are no longer offered and the original boss appears instead.
- Checked compatibility with Sephiria 1.1.5.
- Uses the Harmony that ships with the game instead of the copy bundled with the mod. Requires Sephiria 1.1.0 or later.

## 1.3.2 — 2026-11-29

- Checked compatibility with Sephiria 1.1.4. No gameplay changes.

## 1.3.1 — 2026-10-11

- Fixed being chain-stunned by Lilith's drain attack with no way to escape. When two or more Liliths alternated, their stuns kept extending each other. A stun now lasts at most 2.5 seconds in total, and you cannot be grabbed again for 2 seconds after it ends.

## 1.3.0 — 2026-09-27

- Niflheim, The Ice Witch is now easier.
- Ice pillars no longer block the first 8 hits. They take damage from the first hit.
- After all pillars break, the damage window lasts 8 seconds instead of 6, and each window can remove 33% of her max HP instead of 25%. She can now be defeated after as few as three pillar breaks (previously four).
- Her straight ice spear now shows its path for 0.6 seconds, then flies along that line.
- Side attacks (ice spears, ice arrows and the teleporting hammer) pause while a main pattern such as a pillar barrage or icicle rain is running, and are used only between patterns.
- The pillars' aimed barrage fires 16 volleys instead of 24.
- Ice bullets fired by the pillars no longer inflict frostbite. Ice spears and icicles still do.

## 1.2.9 — 2026-09-18

- The LizardMan Centurion's roar no longer lands instantly. A circular warning covering its real damage radius appears first, and the roar follows 1.5 seconds later. Attack speed and other mods' pattern speed cannot shorten that warning.
- The gap between roars is now 1.5 times longer. Its melee attack keeps its old pace.
- The roar's damage, knockback, stagger and screen effect are unchanged.

## 1.2.7 — 2026-09-17

- Reduced the name text size on DE mini-boss health bars and enabled automatic shrinking to fit long names on one line. Vanilla mini-boss names and health numbers are unchanged.

## 1.2.6 — 2026-09-17

- Added six mini-bosses—Asterios, Naglfar, Squiata, Raiona, Impulsive Jumper and Livna—to their floors' natural encounter pools alongside vanilla mini-bosses. They use the floor's native mini-boss stats and rewards and integrate with EM's mini-boss bans and randomizer.
- Adapted mini-boss inertia, dashes, attack chains, teleports and summons to Sephiria's combat.
- Fixed invisible ice/fire projectiles, reflected shots failing to hit, and the Jumper's repeated jump poses, separated parts and rotated laser. Improved attack sounds, effects and damage timing.
- Boss circular warnings now match their actual damage areas. Refined Livna's teleport slash and the Jumper's overheat blast radius.
- Blood Festival now heals each DE enemy at most once every 2 seconds. The first eligible hit heals immediately; rapid hits and hits on multiple players share the cooldown. Healing amounts, boss/multiplayer scaling, vanilla enemies and other healing effects are unchanged.

## 1.1.6 — 2026-09-16

- Added monsters no longer fight Sephiria's own monsters. They now appear on the same side as the monsters that already belong to each room.
- Fixed the lizardman shaman renewing its invincibility support without a break when another mod raises attack or pattern speed, which could leave a room impossible to clear.


## 1.1.5 — 2026-09-16

- Updated the distribution files.


## 1.1.4 — 2026-09-16

- README and patch notes are available in the GitHub repository and are not included in release ZIPs.

- Updated the distribution files.


## 1.1.3 — 2026-09-16

- Updated the distribution files.


## 1.1.2 — 2026-09-16

- On entering the game, a notice shows the mod name and whether it is up to date. A new version displays a notice and an update prompt.
- Startup notices now wait until the chat display is ready. Update prompts from multiple mods appear in turn.

## 1.1.1 — 2026-09-15

- Release update history is available in the `patchlog` files.

## 1.1.0 — 2026-09-15

- Check for and download new releases in the game, or check manually with `/de update`.
- Updates include the monster and boss assets. The downloaded version applies after restarting the game.
