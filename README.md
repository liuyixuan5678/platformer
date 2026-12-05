# Platformer Games

Three browser-based platformer games, playable at **[liuyixuan5678.github.io/platformer](https://liuyixuan5678.github.io/platformer)**.

---

## Games

### 🏃 2D Platformer
A precision side-scrolling platformer with 22 levels across themed worlds — grasslands, storm ruins, void temples, lava depths, and more.

**Controls**

| Key | Action |
|-----|--------|
| `WASD` / Arrow keys | Move |
| `Space` / `W` / `↑` | Jump |
| `Shift` | Dash |
| `S` / `↓` | Crouch (or dive in mid-air) |
| `R` | Restart level |
| `Esc` | Menu |

**Features**
- Per-level timer with best-time tracking
- Energy bar for dash
- Death counter
- Level Editor

---

### 🌐 Parkour 3D
First-person 3D parkour across suspended platforms, built with Three.js. Race through 8 levels of increasing difficulty.



- **Levels:** Rookie Run · Park Walk · Gauntlet · Crossfire · Sky Trial · Speedrun · One Shot · Marathon  
- **Easy movement**
- **Secrets**

**Controls**

| Key / Input | Action |
|-------------|--------|
| `WASD` | Move |
| `Space` | Jump |
| Mouse | Look around |
| Click | Lock / unlock cursor |

**Features**
- Per-level best times
- Progress saved to `localStorage`
- Adjustable mouse sensitivity
- Mobile touch controls

---

### 🧌 Troll Platformer
A troll-style platformer designed to deceive. Fake platforms vanish when you step on them, invisible hazards lurk on clear ground, and an evil moving platform likes to push you into spikes. Three checkpoints across a long, brutal level.

**Controls**

| Key | Action |
|-----|--------|
| `A` / `D` / Arrow keys | Move |
| `W` / `Space` / `↑` | Jump |
| `R` | Restart |

**Features**
- Fake, crumbling, and invisible platforms
- Inverted safe/deadly zones (spiky = safe, clear = deadly)
- Moving evil platform
- Checkpoint system
- Death taunts

---

## Running locally

No build step needed — each game is a single HTML file.

```bash
# Serve from the repo root
python3 -m http.server 8080
# then open http://localhost:8080
```
