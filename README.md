## One Line Home · New game from Silicon Signal

[Download home.html](https://github.com/ahmedfaizan931star-dev/vetra/raw/refs/heads/main/home.html) · [View source](home.html)

Open the downloaded file in a browser. Drag one line beneath the kitten and release to launch. Land on the pink bed across three rooftops. A miss lets you try again. Touch and mouse both work offline.

---

# VETRA II · Silvergate

**A time trial beneath the Alps** · Silicon Signal

The boat at the end of Vetra’s dock finally moves. Pilot it through Silver Falls, trace three rings across the crystal lake, and slip beneath the rising temple gate. The clock starts when you move.

[Download the game](https://github.com/ahmedfaizan931star-dev/vetra/raw/refs/heads/main/index.html) · [Silicon Signal](https://www.youtube.com/@siliconsignalpk)

## Start in under a minute

Save `index.html` and open it in a WebGL 2 browser. If your phone previews the source, serve the folder on a static website. For local testing run `python3 -m http.server 8000` and open http://localhost:8000. No package install, account or asset server is required.

| Action | Keyboard | Touch |
| --- | --- | --- |
| Throttle / reverse | W / S or ↑ / ↓ | ▲ / ▼ |
| Steer | A / D or ← / → | ◀ / ▶ |
| Sprint | Hold Space with W | Hold ⚡ with ▲ |
| Restart | Reset | Reset |

**First run tip** — Line up left, then right, then center. Each ring disappears when collected. Missed one? Reverse until the distance counter falls. Cross the portal after the gate rises. Try finishing under 12 seconds.

## Rendering

The standalone mission uses Three.js r160 with instanced scenery, a reduced-resolution reflection pass, animated water, seeded crystal formations and local Web Audio. Auto lowers resolution on slow frames. Eco uses a smaller buffer. High refreshes the reflection every frame. Sound starts muted.

This repo contains the lightweight boat mission. The separate combined edition also includes the original hiking world. The two scenes load independently.

## Credits

Game and concept by Silicon Signal with ChatGPT assistance. Three.js is bundled under the MIT license, reproduced in [THREE-LICENSE.txt](THREE-LICENSE.txt). No narration or video assets are required to play.
