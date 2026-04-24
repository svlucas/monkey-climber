# 🍌 Monkey Climber

A procedural pixel-art platformer built with Phaser 3. Climb as high as you can, collect fruits, swing on vines, and grab power-ups along the way.

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)

---

## 🎮 Play

Open `index.html` in any modern browser — no build step required.

### Run locally

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

---

## 🕹️ Controls

| Input | Action |
|---|---|
| **← →** / **A D** | Move left / right |
| **↑** / **W** / **Space** | Jump |
| **P** / **Esc** | Pause |
| **Mobile** | Swipe left/right to move, swipe up or tap to jump |

---

## 🎯 How to Play

- Platforms scroll down — if you fall off the screen, it's game over
- Collect **fruits** on platforms to score points
- **Vines** let you swing across gaps; dry vines snap and drop you
- Reach a **Bonus Zone** to choose a power-up
- Your best height and score are saved locally

---

## 🍎 Fruits

| Fruit | Points |
|---|---|
| 🍌 Banana | 10 pts |
| 🥭 Manga | 20 pts |
| 🍍 Abacaxi | 20 pts |
| 🍒 Pitanga | 10 pts (spawns in clusters) |
| 🫐 Jabuticaba | rare bonus |

---

## ⭐ Power-ups

Collected in the **Bonus Zone** — a separate section that pauses the main game while you climb for rewards.

| Power-up | Effect |
|---|---|
| **×2 Frutas** | Doubles fruit score for a limited time |
| **Slow Time** | Slows down the scroll speed temporarily |
| **Pulo Duplo** | Grants a double jump |
| **Chicote de Cipó** | Lets you whip-swing from any point |

---

## 🎚️ Difficulty

| Mode | Scroll speed | Platforms | Vines |
|---|---|---|---|
| **Casual** | Slow | Wide | Frequent |
| **Clássico** | Medium | Varied | Normal |
| **Hardcore** | Fast | Narrow | Frequent dry vines |

---

## ★ Achievements

Progress is tracked across sessions. Achievements are split into categories:

- **Frutas** — collect cumulative amounts of each fruit type
- **Altura** — reach height milestones (100 m, 500 m, 1000 m)
- **Cipós** — use vines a set number of times
- **Dificuldade** — complete a run on Hardcore

---

## ⚙️ Settings

| Option | Description |
|---|---|
| **Idioma** | PT-BR / EN / ES |
| **Dificuldade** | Casual / Clássico / Hardcore |
| **Dados** | Erase all saved progress |

---

## 🛠 Tech

- [Phaser 3.60](https://phaser.io/) — game engine
- Procedural pixel art — all graphics generated at runtime via Canvas 2D API
- Single HTML file — no dependencies, no build tools, no assets

---

## 🤖 AI Assistance

Parts of this project were developed with the assistance of AI tools (Claude by Anthropic). The code has been reviewed and integrated by the author.

---

## 📜 License

Copyright (C) 2024 svlucas

This program is free software: you can redistribute it and/or modify it under the terms of the **GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version**.

This program is distributed in the hope that it will be useful, but **without any warranty**; without even the implied warranty of merchantability or fitness for a particular purpose. See the GNU General Public License for more details.

You should have received a copy of the GNU General Public License along with this program. If not, see <https://www.gnu.org/licenses/>.
