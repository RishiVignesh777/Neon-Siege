# NEON SIEGE

A neon cyberpunk 2D arcade survival shooter. Dodge bullet patterns, graze past danger for bonus points, chain kills into a combo multiplier, and face down a boss every 5 waves — all backed by a local Top 5 leaderboard.

![screenshot](link-to-a-screenshot-or-gif)

## 🎮 Play it

👉 **[Play live here](https://rishivignesh777.github.io/Neon-Siege/)**

## 🕹️ Controls

| Action | Key |
|---|---|
| Move | `WASD` or Arrow Keys |
| Fire | `Space` |
| Pause | `P` or `Esc` |
| Mute | `M` |

## ⚡ Core loop

You're confined to the lower portion of the arena, firing upward at waves of enemies that drift down and fire aimed shots back. Survive, score, and climb the waves — difficulty ramps continuously rather than in hard jumps.

- **Graze system** — bullets that pass close without hitting you award bonus points, rewarding tight dodges over safe distance
- **Combo multiplier** — chain kills within 1.5 seconds of each other to climb the multiplier, up to ×10
- **3 lives**, with brief invulnerability after each hit
- **Splitter enemies** — appear from wave 4 onward; destroy one and it breaks into two smaller enemies that pop outward
- **Boss fights** — every 5th wave brings a boss with a ramping-speed bullet volley; defeating it drops a random power-up and advances the wave

## 💥 Power-ups

- **Shield** — absorbs the next hit entirely
- **Rapid Fire** — halves your fire cooldown for 10 seconds
- **Spread Shot** — fires a 3-bullet fan for 10 seconds

## 🏆 Scoring & leaderboard

Score comes from kills (scaled by wave and combo), survival time, and graze bonuses. Crack the local Top 5 and you'll be prompted to enter 3-letter initials, arcade-style.

## 🛠 Built with

- Google AI Studio
- React + TypeScript + Vite
- Hand-rolled Canvas2D rendering and simulation engine, with its own test suite (`engine.test.ts`, `leaderboard.test.ts`) covering movement, collisions, combos, bosses, and power-up timing

## 💻 Run it locally

```bash
git clone https://github.com/RishiVignesh777/Neon-Siege.git
cd Neon-Siege
npm install --legacy-peer-deps
npm run dev
```

## 📄 License

MIT
