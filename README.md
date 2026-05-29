# 🧮 Math Monsters

**Collect monsters by solving math puzzles!**

Math Monsters is a kid-friendly math game that runs entirely in the browser. Solve counting, addition, subtraction, shapes, patterns, fractions, and telling-time puzzles to unlock and collect adorable monsters. Installable as a PWA, works offline, no ads, no tracking.

<p align="center">
  <img src="assets/icon-512.png" width="128" alt="Math Monsters icon">
</p>

---

## 🦕 Meet the Monsters

| # | Monster | Emoji | Skill |
|---|---|---|---|
| 1 | **Countasaurus** | 🦕 | Counting 1–20 |
| 2 | **Addigator** | 🐊 | Addition to 10 |
| 3 | **Subtractopus** | 🐙 | Subtraction |
| 4 | **Shapester** | 🔷 | Shape recognition |
| 5 | **Patternpuss** | 🐱 | Pattern completion |
| 6 | **Multiplybear** | 🐻 | Multiplication (×2, 5, 10) |
| 7 | **Fractionfox** | 🦊 | Halves & quarters |
| 8 | **Clockodile** | 🐊 | Telling time |
| 9 | **Measur-eel** | 🪱 | Size comparison |

**Sequential unlock:** Beat one monster → the next awakens. Earn up to 3 stars per monster (27 total).

---

## ✨ Features

| Feature | Description |
|---|---|
| 🎮 **10 Game Modes** | Counting, addition, subtraction, shapes, patterns, multiplication, fractions, time, sizes |
| 📊 **3 Difficulty Levels** | Easy (😊), Medium (😐), Hard (😈) — 5/8/10 questions per round |
| ⭐ **Star System** | Earn 1-3 stars based on accuracy. Collect all 27! |
| 🎵 **Sound Effects** | Web Audio API — satisfying chimes for correct answers, gentle buzz for mistakes |
| 😄 **Monster Reactions** | Happy dance on correct, sad shake on wrong, bounce animation during play |
| 🕰️ **Visual Questions** | Clock faces, fraction circles, shape displays, pattern sequences — not just text |
| 📱 **PWA** | Install on any device, fully offline |
| 🔒 **No Tracking** | Zero data collection. Stars saved in localStorage |

---

## 🚀 Quick Start

No build step. Serve the folder:

```bash
# Python
python3 -m http.server 8080 -d math-monsters

# Node
npx serve math-monsters

# Or just open index.html
```

Tap a monster to start playing!

---

## 🧩 Architecture

```
math-monsters/
├── index.html          # Complete game — all CSS + JS inline (single file)
├── manifest.json       # PWA manifest
├── sw.js               # Service worker (offline support)
├── assets/
│   ├── icon-192.png    # PWA icon
│   └── icon-512.png    # PWA icon
└── .well-known/
    └── assetlinks.json # Android TWA verification
```

The entire game is a single HTML file with inline styles and scripts — no build step, no dependencies, no framework. Just open and play.

---

## 🎮 Game Design

```
Monster Island → Pick a monster → Answer 5-10 questions → Earn stars → Unlock next
```

- Questions are **randomized** each round (no memorization)
- **Visual feedback** on every answer (correct/wrong highlighting)
- **Animated monster avatars** react to your performance
- **Star thresholds**: ≥50% = 1⭐, ≥75% = 2⭐, 100% = 3⭐
- **All progress persists** in localStorage

---

## 🛣️ Roadmap

- [ ] Monster evolution (earn all 3 stars → monster transforms)
- [ ] Boss battles (mixed-question rounds)
- [ ] Parent dashboard (progress reports)
- [ ] Voice narration for pre-readers
- [ ] Google Play / App Store TWA deployment
- [ ] More monsters (geometry, money, word problems)

---

## 📄 License

MIT — learn freely, monster freely.

---

<p align="center">
  <b>Built with ❤️ by <a href="https://github.com/Nezam-Seraj">Nezam Seraj</a></b>
</p>
