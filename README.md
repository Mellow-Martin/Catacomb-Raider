# Catacomb Raider

An endless-wave survivors-like set in a cursed graveyard. Pick a raider, walk into the dark, and see how many waves of the dead you can outlast. Your weapons fire on their own; your job is where you stand and when you dash.

Free to play in the browser, on desktop and mobile.

**Play:** [mellow-martin.github.io/Catacomb-Raider](https://mellow-martin.github.io/Catacomb-Raider/) · itch.io: _link coming soon_

![Title screen](docs/title-screen.jpg)

## Controls

| | Desktop | Mobile |
|---|---|---|
| Move | Point the cursor | Drag anywhere |
| Dash | Click or Space | Tap **DASH** |
| Pause | Esc | Pause button |

Landscape or portrait both work: the play area stays the same and the layout switches when a phone rotates.

## The game

- **Three raiders.** The Catacomb Raider hits harder (+15% damage), the Grave Warden takes less (+2 armor), the Bone Collector moves faster (+15% speed).
- **Endless waves.** Your score is the highest wave you reach. Waves run 45 seconds with a short lull between them, with swarm rings and elites mixed in. Elites drop chests with rarer cards.
- **Four bosses, one every 5 waves:** the Gravekeeper, the Weeping Widow, the Bone Hound Matriarch and the Skeleton King. Each drops a unique relic. Past wave 20 the Blood Moon rises: enemy health, damage and speed climb every wave, and the bosses return stronger with new attacks.
- **Build your run.** 4 weapons, 8 passives and 4 weapon evolutions, chosen from 3 cards on every level-up, chest and boss kill. Cards roll common, rare, epic or legendary.
- **Skill tree.** Gold carries over between runs into a 14-node tree of permanent upgrades. Press and hold a node to unlock it.
- **Achievements.** 8 of them, which unlock new weapons and passives.

![Choose your raider](docs/characters.jpg)
![Gameplay](docs/gameplay.jpg)
![The Skeleton King](docs/boss.jpg)

## Running it locally

Open `index.html` in any modern browser. Everything (code, sprites, fonts, music and sound) is inside that one file: no build step, no install, no network needed.

## Deploying

**GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / root.

**itch.io:** zip `index.html` on its own and upload it as an HTML game (see `docs/ITCH.md` for the page settings).

## Project layout

```
index.html          the whole game (HTML, CSS, JS, embedded sprites and fonts)
art/sprites/        cleaned pixel-art sprite sheets (the copies embedded in index.html)
art/ui/             card frames, icons, plaques, key art
docs/               screenshots, social image, itch.io page notes
licenses/           font licenses
```

## How the art is made

Sprites and key art start as image generations (Nano Banana via Higgsfield), then get downscaled and snapped to each character's palette on the game's pixel grid. Boss animations come from short image-to-video clips (Seedance via Higgsfield) of each sprite, converted frame by frame back into pixel art in the sprite's own colours. Raw generations stay local in `art/gen/`, which git ignores.

## Saves

Gold, skill tree, achievements, best wave and settings live in the browser's localStorage. A run itself is never saved: dying ends it.

## Dev shortcuts

On the title screen, press `~` (or tap the version number 5 times) to show the playtest buttons. They start at a chosen wave with catch-up level-ups and earn no gold or achievements.

## Credits

Design, art direction and game by Martin Rodriguez. Fonts: [Silkscreen](https://github.com/googlefonts/silkscreen) and [Space Mono](https://github.com/googlefonts/spacemono), both under the SIL Open Font License 1.1 (see `licenses/`).
