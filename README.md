# aathish — portfolio

> **Beyond Models. Into Systems.**

My personal portfolio — a retro, pixel-art one-page site built with **vanilla HTML, CSS & JS**. No frameworks, no build step, no dependencies beyond two web-font CDNs. Just open `index.html` and it runs.

## ✦ What's inside

| Section | Highlights |
|---|---|
| **Hero** | Hand-lettered SVG wordmark with a stroke draw-on animation, draggable & throwable pixel stickers, animated cat 🐱 + dog 🐶 pets that dance when you idle and follow your mouse |
| **About** | Scroll-drawn pencil doodle (laptop, paw sticker, coffee mug) — the mug is clickable |
| **Stats** | Count-up numbers with pixel XP bars |
| **Work** | A pixel desktop: folders you hover to peek and click to open as draggable retro windows |
| **Process** | Taped notebook cards — Talk → Sketch → Build → Launch |
| **Tools** | A game-style inventory with keyboard shortcuts (`1`–`6`) |
| **Contact** | mailto form + links to GitHub / Instagram / email |

Plus: an 8-bit **WebAudio sound engine** (toggle with ♪), a **7-coin hidden hunt** with a confetti finale, toasts, a scroll meter, and full `prefers-reduced-motion` support.

## 🕹️ Easter eggs

- **7 hidden coins** — nav counter tracks them; find all 7 for confetti 🎉
- Click the **coffee mug** in the About doodle
- Click the **cat** or **dog** to start a dance party
- Drag stickers around the hero and **throw** them
- Pick up the **pixel cursor** sticker
- Open `secret.txt` on the Work desktop

## 🛠️ Tech

- Pure HTML + CSS + JavaScript (single `index.html`, ~2k lines, zero build tooling)
- Pixel sprites & icons are **generated at runtime** on `<canvas>` from code-defined pixel maps
- Fonts: Instrument Serif, Gaegu, Silkscreen, Press Start 2P (Google Fonts) + Satoshi (Fontshare)
- Project thumbnails: hand-drawn SVG mockups in `assets/work/`

## 🚀 Run locally

```bash
# just open it
start index.html        # Windows
open index.html         # macOS
xdg-open index.html     # Linux

# or serve it
python -m http.server 8000
```

## 📁 Structure

```
├── index.html          # the entire site: markup, styles, and logic
├── README.md
└── assets/
    └── work/           # project thumbnail SVGs (demo-01…08)
```

## 📬 Contact

- Email: [aathi.shhh@gmail.com](mailto:aathi.shhh@gmail.com)
- GitHub: [@Aathish14](https://github.com/Aathish14)
- Instagram: [@_.aathish_](https://www.instagram.com/_.aathish_)

---

© 2026 aathish · built with curiosity and too much coffee ☕
