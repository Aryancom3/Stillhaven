<div align="center">

<img src="icon.png" width="110" alt="Stillhaven application icon" />

# S T I L L H A V E N

### E T E R N A L &nbsp; P E A C E

*Somewhere you belong. Somewhere the world can wait.*

![Version](https://img.shields.io/badge/Version-13.1-b89a68?style=flat-square&labelColor=101b29)
![Time](https://img.shields.io/badge/Time-03%3A00_AM-8296ad?style=flat-square&labelColor=101b29)
![Engine](https://img.shields.io/badge/Engine-WebGL-58776b?style=flat-square&labelColor=101b29)
![Offline](https://img.shields.io/badge/Offline-Supported-b89a68?style=flat-square&labelColor=101b29)

[![Enter Stillhaven](https://img.shields.io/badge/ENTER_STILLHAVEN-%E2%86%92-b89a68?style=for-the-badge&labelColor=101b29)](https://aryancom3.github.io/Stillhaven/)

<sub>Headphones recommended · No account required · No objectives</sub>

</div>

---

## 03:00 AM — The world is asleep.

Beyond the noise of civilization lies a small village where time has forgotten to move. The winter air is cold, but the cottages are warm. Rain whispers against the windows, lanterns illuminate the empty streets, and four gentle giants keep watch while everyone sleeps.

There is a cottage waiting for you, too.

**Stillhaven is an interactive 3D relaxation world.** Not a game you need to win. Not a world you need to save. Just a place to walk, listen, explore, or do absolutely nothing.

> There is no rush here. Morning can wait.

## A little world of your own

<div align="center">

| 9 cottages | 15 sleeping residents | 4 guardians |
| :---: | :---: | :---: |
| **10 audio channels** | **7 weather modes** | **One eternal night** |

</div>

- **Explore freely:** Wander through the village in first person, cross the bridge, visit cottages or watch the water from the dock.
- **Feel the atmosphere:** Cool moonlight, amber windows, drifting clouds, animated rain, chimney smoke and gently moving vegetation.
- **Listen to the night:** Adjustable rainfall, fireplace, river, wind and surface-dependent footsteps, with procedural stereo ambience.
- **Find your own corner:** Rest in your cottage, enjoy dedicated relaxation views, or write in your private local journal.
- **Never walk alone:** Invite Haven to accompany you, or let the guardians continue their quiet patrols.
- **Make it yours:** Adjust weather, brightness, sound, graphics quality and sleep timer. Hide the interface whenever you wish.
- **A place with a name:** Rustic perimeter fencing and a golden Stillhaven entrance sign welcome you home, leaving the waterways unobstructed.

## The four gentle guardians

| Guardian | Where you will find them |
| :--- | :--- |
| **Aegis — The Protector** | Watching over the central village. |
| **Atlas — The Wanderer** | Patrolling the northern woodland edge. |
| **Solace — The Riverkeeper** | Keeping watch near the river and bridge. |
| **Haven — Your Companion** | Near your cottage, ready to accompany you. |

They are not enemies, and they are not quests. They are simply part of the world.

## Take a walk

| Control | Action |
| :--- | :--- |
| `W` `A` `S` `D` / arrow keys | Move in first-person mode |
| `Space` | Jump |
| Hold `Shift` | Sprint |
| Mouse drag | Look around |
| Mouse wheel | Zoom |
| `E` | Enter a nearby cottage |
| `H` | Hide or restore controls |

Choose **First-person walk** from the camera menu to explore on foot. Touch controls are available on mobile; landscape orientation is recommended. Enable sound manually after opening the application.

## Visit Stillhaven

**[Open the browser edition](https://aryancom3.github.io/Stillhaven/)** — available once GitHub Pages deployment succeeds.

### Run locally

```bash
git clone https://github.com/Aryancom3/Stillhaven.git
cd Stillhaven
```

Open `index.html` in a WebGL-capable browser such as Chrome. No build step or package installation is required.

### Install the browser edition

For local PWA testing, run:

```bash
python -m http.server 8000
```

Visit `http://localhost:8000/` and use your browser's installation option if available. The hosted HTTPS edition also supports service-worker caching. Offline installation requires a successful initial load and cache setup.

## Behind the midnight sky

Stillhaven is built with HTML, CSS, JavaScript, native WebGL and the Web Audio API. Its geometry, textures, animations and much of its audio are generated procedurally, keeping the project lightweight and self-contained.

```text
Stillhaven/
├── index.html             # The interactive world
├── manifest.webmanifest   # Browser application metadata
├── sw.js                  # Offline cache
├── icon.png               # Application icon
├── README.txt             # Quick local instructions
└── README.md              # You are here
```

| Development milestone | Focus |
| :--- | :--- |
| v1–v10 | The original isometric village and expanding world |
| v11 | Native 3D, architecture, guardians and midnight lighting |
| v12 | Exploration, animation, audio, personal comfort and optimization |
| v13.1 | Eternal Peace, browser installation and the village entrance |

## A note from the developer

Stillhaven began with a simple idea: what if a virtual world asked nothing of you? What if it existed only to offer a moment of quiet?

This project is an experimental release candidate. Full browser, mobile, visual and offline-installation testing remains incomplete. Lighting, acoustics and guardian navigation are simplified procedural systems rather than physically accurate simulations. WebGL support is required; use the lower graphics preset if performance is poor.

Journal entries and preferences are stored locally in the browser, not encrypted. Export important writing before clearing browser data. No open-source license has been specified yet.

Found a bug or have an idea? [Open an issue](https://github.com/Aryancom3/Stillhaven/issues).

---

<div align="center">

### The world can wait until morning.

*The lanterns are still burning. The village is still sleeping.*  
*And your cottage is still waiting for you.*

**Created by [Aryan Mhatre](https://github.com/Aryancom3)**

<sub>STILLHAVEN · ETERNAL PEACE · 03:00 AM</sub>

</div>
