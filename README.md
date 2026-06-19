# ☕ Driftwood — Artisan Coffee Landing Page

A single-page, animation-rich landing site for a fictional specialty coffee shop. Built with plain HTML, CSS, and vanilla JavaScript — no frameworks, no build step, just open it in a browser.

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![No Dependencies](https://img.shields.io/badge/dependencies-none-success)
![License](https://img.shields.io/badge/license-MIT-blue)

---

## ✨ Highlights

- **Animated page load** — a coffee-cup preloader with rising steam, fading into a staggered letter-by-letter hero reveal.
- **🥤 Build-Your-Own-Brew** — a drag-and-drop drink builder. Drag espresso or oat milk into the glass to pour, then layer on ice, cream, caramel, cherry, cocoa, or a wafer stick — each with its own physics-style drop animation.
- **Scroll-triggered reveals** — sections, words, and menu cards animate into view using `IntersectionObserver`, with alternating left/right slide-ins on the menu grid.
- **Fully responsive** — fluid type scales (`clamp()`/`vw`), a mobile-friendly nav pill, and a single-column menu/footer layout under 768px.
- **Accessible by default** — visible focus rings on every interactive element and full support for `prefers-reduced-motion`.
- **Zero dependencies** — everything runs from one HTML file plus two Google Fonts. No npm install, no bundler.

## 🖼️ Preview

> Open `driftwood_coffee.html` directly in any modern browser — there's nothing to build or install.

## 🛠️ Tech Stack

| Layer | Choice |
|---|---|
| Structure | Semantic HTML5 |
| Styling | Vanilla CSS3 (custom properties, Grid, Flexbox, `clamp()`) |
| Interactivity | Vanilla JavaScript (`IntersectionObserver`, Pointer Events) |
| Typography | [Lora](https://fonts.google.com/specimen/Lora) (body/display) + [Instrument Serif](https://fonts.google.com/specimen/Instrument+Serif) (italic accents), via Google Fonts |

## 📂 Project Structure

```
driftwood-coffee/
└── driftwood_coffee.html   # everything — markup, styles, and scripts in one file
```

## 🚀 Getting Started

No build tools required.

```bash
git clone https://github.com/your-username/driftwood-coffee.git
cd driftwood-coffee
open driftwood_coffee.html      # macOS
# or just double-click the file / drag it into a browser tab
```

Want to serve it locally instead of opening the file directly (recommended, since some browsers restrict local font/animation behavior on `file://`):

```bash
python3 -m http.server 8000
# then visit http://localhost:8000/driftwood_coffee.html
```

## 🎨 Customizing

All theme colors live in CSS custom properties at the top of the `<style>` block:

```css
:root {
    --bg: #1A120B;          /* page background */
    --card-bg: #2B1D12;     /* section card background */
    --accent: #C97B43;      /* burnt-orange accent */
    --primary: #E8D5B5;     /* cream text */
}
```

Menu items live in the `.menu-grid` section as repeated `.menu-card` blocks — copy one and edit the image, title, price, and tags to add a new drink. Drink-builder ingredients work the same way: duplicate an `.ingredient` block in the `#shelf` div and give it a `data-type` the script already understands (`coffee`, `milk`, `ice`, `cream`, `cherry`, `wafer`, `cocoa`, `caramel`), or extend `applyLayer()` in the script to support a new one.

## ♿ Accessibility

- Keyboard-focusable controls show a visible accent-colored outline.
- All scroll/load animations are disabled automatically when the OS-level "reduce motion" setting is on.
- Images use descriptive `alt` text.

## 📝 License

MIT — use it, fork it, build your real coffee shop's site on top of it.

---

<sub>Built as a design exploration in warm, tactile dark-mode UI for the specialty coffee space.</sub>
