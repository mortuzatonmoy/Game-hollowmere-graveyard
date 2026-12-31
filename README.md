# Hollowmere · 3D Horror Graveyard Walk

[এখনই খেলো · Play now](https://mortuzatonmoy.github.io/Game-hollowmere-graveyard/)

A third-person horror walking simulator in one HTML file, built with Three.js r170 (loaded from a CDN, so it needs an internet connection).

## Controls

| Key | Action |
|---|---|
| W A S D | Walk |
| Shift | Run (uses stamina) |
| Mouse | Look and aim the flashlight |
| F | Flashlight on / off |
| Esc | Pause |

## Adding sounds

The game is silent for now. The empty functions at the top of the script in `index.html` (`playFootstep`, `startAmbientNight`, `playFigureVanish` and others) are already called at the right moments. Put your audio files in a folder such as `sounds/` and fill those functions in; an example is in the comment above them.
