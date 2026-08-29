<div align="center">

# ✦ CSS Animations Collection

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=6C63FF&center=true&vCenter=true&width=500&lines=100%2B+Pure+CSS+Animations;Copy.+Paste.+Animate.;Minimal+%C2%B7+Clean+%C2%B7+Ready+to+Use;No+Dependencies+%C2%B7+MIT+License" alt="Typing SVG" />

<br/>

[![Stars](https://img.shields.io/github/stars/MhmmdFaizal04/css-animations-collection?style=for-the-badge&color=6C63FF&labelColor=1a1a2e&logo=github)](https://github.com/MhmmdFaizal04/css-animations-collection/stargazers)
[![Forks](https://img.shields.io/github/forks/MhmmdFaizal04/css-animations-collection?style=for-the-badge&color=f72585&labelColor=1a1a2e&logo=github)](https://github.com/MhmmdFaizal04/css-animations-collection/network)
[![License](https://img.shields.io/github/license/MhmmdFaizal04/css-animations-collection?style=for-the-badge&color=4cc9f0&labelColor=1a1a2e)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=for-the-badge&labelColor=1a1a2e)](CONTRIBUTING.md)
[![Made with CSS](https://img.shields.io/badge/Made%20with-CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white&labelColor=1a1a2e)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![No JS](https://img.shields.io/badge/JavaScript-0%25-yellow?style=for-the-badge&labelColor=1a1a2e)](.)

<br/>

> **100+ production-ready CSS animations — pure CSS, no dependencies.**  
> Minimal. Clean. Animated. Copy, paste, ship.

<br/>

[🚀 **Live Demo**](https://mhmmdFaizal04.github.io/css-animations-collection/examples/) · [📦 Browse Files](#-file-structure) · [⚡ Quick Start](#-quick-start) · [🤝 Contribute](#-contributing)

</div>

---

## 🎬 Preview

<div align="center">

| Fade | Slide | Bounce | Shake |
|:----:|:-----:|:------:|:-----:|
| ![fade](assets/previews/fade.svg) | ![slide](assets/previews/slide.svg) | ![bounce](assets/previews/bounce.svg) | ![shake](assets/previews/shake.svg) |

| Rotate | Zoom | | |
|:------:|:----:|:-:|:-:|
| ![rotate](assets/previews/rotate.svg) | ![zoom](assets/previews/zoom.svg) | | |

> ✦ All previews above are **real SVG animations** — no external images

</div>

---

## ✨ What's Inside

```
100+ CSS Animations across 8 categories:

🔵 Fade       → fadeIn, fadeOut, fadeInUp, fadeInDown, fadeInLeft, fadeInRight
⚡ Slide      → slideInUp, slideInDown, slideInLeft, slideInRight, slideOut*
🔄 Rotate     → spin, spinOnce, rotateIn, flipX, flipY, rotateInDownLeft
📐 Scale      → zoomIn, zoomOut, zoomInUp, bounceIn, pulse, elasticPop
💡 Attention  → shake, wobble, jello, heartbeat, flash, rubberBand, swing, tada
🔤 Text       → typewriter, glitch, wave, gradientText, letterExpand, blurIn, neon
🎨 UI         → cardFlip, cardLift, buttonPress, ripple, skeleton, modalIn, toast, drawer
⏳ Loading    → spinner, spinnerDual, dotsBounce, dotsPulse, waveLoader, progressBar, skeleton
```

---

## 📁 File Structure

```
css-animations-collection/
│
├── 📂 animations/
│   ├── 📂 fade/
│   │   ├── fade-in.css          ← Fade In (+ duration & delay variants)
│   │   ├── fade-out.css         ← Fade Out
│   │   ├── fade-in-up.css       ← Fade In Up (+ sm/lg distance variants)
│   │   ├── fade-in-down.css     ← Fade In Down
│   │   ├── fade-in-left.css     ← Fade In Left
│   │   └── fade-in-right.css    ← Fade In Right
│   │
│   ├── 📂 slide/
│   │   └── slide.css            ← All 6 slide directions
│   │
│   ├── 📂 rotate/
│   │   └── rotate.css           ← Spin, RotateIn, FlipX, FlipY
│   │
│   ├── 📂 scale/
│   │   └── scale.css            ← Zoom, Bounce, Pulse, Elastic
│   │
│   ├── 📂 attention/
│   │   └── attention.css        ← Shake, Wobble, Jello, Heartbeat, Flash, Rubber Band, Swing, Tada
│   │
│   ├── 📂 text/
│   │   └── text.css             ← Typewriter, Glitch, Wave, Gradient, LetterExpand, BlurIn, Neon
│   │
│   ├── 📂 ui/
│   │   └── ui.css               ← CardFlip, CardLift, ButtonPress, Ripple, Skeleton, Modal, Toast, Drawer
│   │
│   └── 📂 loading/
│       └── loading.css          ← Spinner, DualRing, DotsBounce, DotsPulse, Wave, ProgressBar, Skeleton
│
├── 📂 dist/
│   └── animations.css           ← All animations bundled (39KB)
│
├── 📂 examples/
│   └── index.html               ← Interactive live demo page
│
└── README.md
```

---

## ⚡ Quick Start

### Option 1 — CDN (No download needed)

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/MhmmdFaizal04/css-animations-collection/dist/animations.css">
```

### Option 2 — Download single animation

Copy the CSS from any file in `/animations/` folder directly into your project.

### Option 3 — Clone the repo

```bash
git clone https://github.com/MhmmdFaizal04/css-animations-collection.git
```

---

## 📖 Usage Examples

### Basic — Fade In

```html
<div class="animate-fade-in">
  I will fade in!
</div>
```

### With Delay

```html
<!-- Elements stagger in one by one -->
<div class="animate-fade-in-up delay-100">First</div>
<div class="animate-fade-in-up delay-200">Second</div>
<div class="animate-fade-in-up delay-300">Third</div>
```

### Typewriter Effect

```html
<span class="animate-typewriter">Hello, World!</span>
```

### Glitch Effect

```html
<h1 class="animate-glitch" data-text="GLITCH">GLITCH</h1>
```

### Gradient Text

```html
<h1 class="animate-gradient-text">Beautiful</h1>
```

### Card Flip 3D

```html
<div class="card-flip" style="width:200px; height:120px;">
  <div class="card-flip__inner">
    <div class="card-flip__front">Front Side</div>
    <div class="card-flip__back">Back Side</div>
  </div>
</div>
```

### Button with Ripple

```html
<button class="btn-ripple btn-press" onclick="createRipple(event)">
  Click Me
</button>

<script>
function createRipple(e) {
  const btn = e.currentTarget;
  const r = document.createElement('span');
  r.className = 'ripple';
  r.style.left = e.clientX - btn.getBoundingClientRect().left + 'px';
  r.style.top  = e.clientY - btn.getBoundingClientRect().top  + 'px';
  btn.appendChild(r);
  setTimeout(() => r.remove(), 600);
}
</script>
```

### Loading Spinner

```html
<!-- Default -->
<div class="spinner"></div>

<!-- Sizes -->
<div class="spinner sm"></div>
<div class="spinner lg"></div>

<!-- Dual ring -->
<div class="spinner-dual"></div>
```

### Skeleton Loader

```html
<div class="skeleton skeleton-title"></div>
<div class="skeleton skeleton-text"></div>
<div class="skeleton skeleton-text" style="width:60%"></div>
<div class="skeleton skeleton-thumb"></div>
```

### Wave Loader

```html
<div class="wave-loader">
  <span></span>
  <span></span>
  <span></span>
  <span></span>
  <span></span>
</div>
```

---

## 🎛️ Modifier Classes

All animations support duration and delay modifiers:

```html
<!-- Duration -->
<div class="animate-fade-in duration-fast">Fast (0.3s)</div>
<div class="animate-fade-in">Default (0.6s)</div>
<div class="animate-fade-in duration-slow">Slow (1.2s)</div>

<!-- Delay -->
<div class="animate-fade-in delay-100">Delay 100ms</div>
<div class="animate-fade-in delay-200">Delay 200ms</div>
<div class="animate-fade-in delay-300">Delay 300ms</div>
<div class="animate-fade-in delay-500">Delay 500ms</div>
<div class="animate-fade-in delay-700">Delay 700ms</div>
<div class="animate-fade-in delay-1000">Delay 1s</div>
```

---

## ⚡ Performance Tips

```css
/* Always use for smooth animations — avoids repaints */
.your-animated-element {
  will-change: transform, opacity;
  transform: translateZ(0); /* GPU acceleration */
}

/* ✅ Use transform & opacity — no layout reflow */
@keyframes good { from { transform: translateY(20px); opacity: 0; } to { transform: translateY(0); opacity: 1; } }

/* ❌ Avoid animating layout properties */
@keyframes bad  { from { top: 20px; } to { top: 0; } }
```

---

## 🤝 Contributing

Contributions are welcome! Here's how to add a new animation:

1. **Fork** this repo
2. Create your animation in the appropriate `/animations/` subfolder
3. Follow naming convention: `animation-name.css`
4. Add the class with proper `@keyframes`
5. Include duration/delay variants
6. Submit a **Pull Request**

```bash
# Clone your fork
git clone https://github.com/YOUR_USERNAME/css-animations-collection.git

# Create a branch
git checkout -b add-my-animation

# Add your animation, then:
git add .
git commit -m "feat: add [animation-name] animation"
git push origin add-my-animation
```

---

## 📜 License

[MIT License](LICENSE) — free for personal and commercial use.

---

<div align="center">

**If this repo helped you, please give it a ⭐ — it really helps!**

[![GitHub followers](https://img.shields.io/github/followers/MhmmdFaizal04?style=for-the-badge&color=6C63FF&labelColor=1a1a2e&logo=github)](https://github.com/MhmmdFaizal04)

Made with ❤️ by [MhmmdFaizal04](https://github.com/MhmmdFaizal04) from Makassar, Indonesia 🇮🇩

</div>
