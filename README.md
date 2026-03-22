# 🚀 MARS ODYSSEY — Journey to the Red Planet

> *An immersive interactive storytelling experience — Frontend Odyssey Challenge*

**Live Demo:** *(add your Netlify/Vercel URL here)*

---

## 🌍 Theme
**Theme 1: Journey to Mars** — An immersive scroll-driven experience narrating humanity's first crewed mission to Mars in 2047, from Earth launch to surface exploration.

---

## ✅ Mandatory Requirements Met

| Requirement | Implementation |
|---|---|
| **5+ Narrative Sections** | Earth Hero → Launch → Deep Space → Orbital Approach → Landing → Exploration (6 sections) |
| **Scroll Interactions (2+)** | Earth parallax on scroll, Mars planet CSS scale from tiny → full-screen driven by scroll position |
| **Interactive Elements (3+)** | Custom cursor, 6 clickable POI exploration cards, CTA button, keyboard nav (↑↓), hover micro-interactions on all cards |
| **Animations (3+)** | Preloader countdown, animated starfield canvas with shooting stars, rocket hover float, flame particles, nebula breathe, astronaut orbit, orbital rings, Mars atmosphere pulse, Earth cloud rotation, scroll reveals |
| **Responsive Design** | Fully responsive — mobile (320px+), tablet, desktop. Nav collapses, grids reflow. |

---

## 🎨 Design Choices

- **Aesthetic:** Cinematic NASA mission-control meets deep space horror — dark, vast, awe-inspiring
- **Typography:** `Orbitron` (display/headers) + `Rajdhani` (body) + `Share Tech Mono` (data/labels)
- **Color Palette:** Space black, electric cyan (#4DD8FA), Mars orange/red (#F07830 → #B83A0C)
- **Differentiator:** Mars planet that scales from a microscopic dot to full-screen as you scroll through the approach section — a single unforgettable interaction

---

## ✨ Bonus Features

- 🎯 **Custom animated cursor** with trailing ring and context-aware tinting (blue in space → orange on Mars)
- 📡 **Live telemetry HUD** (bottom-right) showing mission elapsed time and distance traveled based on scroll
- ⬆️ **Keyboard navigation** — use Arrow Up/Down or Page Up/Down to jump between sections
- 💫 **Shooting stars** on canvas starfield (randomized)
- 🔊 **Countdown preloader** (3…2…1…LAUNCH) with system-initialization messages
- 🌾 **Film grain noise overlay** for cinematic atmosphere
- 📐 **Mission progress bar** at the top of the screen

---

## 🛠️ Tech Stack

- **HTML5 / CSS3 / Vanilla JavaScript** — zero frameworks, maximum performance
- **GSAP 3 + ScrollTrigger** (via CDN) — scroll-driven animations
- **Canvas API** — live animated starfield with shooting stars
- **CSS Custom Properties** — cohesive theming system
- **Intersection Observer API** — reveal animations & counter triggers
- **Google Fonts** — Orbitron, Rajdhani, Share Tech Mono

---

## 🚀 Deploy in 60 Seconds

### Netlify Drop
1. Drag the project folder onto [netlify.com/drop](https://netlify.com/drop)
2. Done — live URL generated instantly

### GitHub Pages
```bash
git init
git add .
git commit -m "🚀 Mars Odyssey — Frontend Odyssey submission"
git remote add origin https://github.com/YOUR_USERNAME/mars-odyssey.git
git push -u origin main
```
Then enable Pages in repo Settings → Pages → Branch: `main` → `/root`

### Vercel
```bash
npx vercel --prod
```

---

## 📁 Project Structure

```
mars-odyssey/
├── index.html     # Everything — HTML, CSS, JS in one production file
└── README.md
```

---

## 🧑‍🚀 Narrative Structure

1. **EARTH** — Mission briefing, animated Earth globe, launch CTA
2. **LAUNCH** — Rocket liftoff with flame animation, mission statistics
3. **DEEP SPACE** — 259-day transit, astronaut floating, animated counters
4. **MARS APPROACH** — Mars planet grows from dot to full-screen on scroll
5. **LANDING** — Seven-minutes-of-terror timeline (EDL sequence)
6. **EXPLORATION** — Interactive surface sites: Olympus Mons, Jezero Crater, and more

---

*Built for the Frontend Odyssey Challenge — 2025*
