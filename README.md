<div align="center">

**[🌐 English](README.md) · [🇮🇷 فارسی](README.fa.md)**

[![Cloudflare Pages](https://img.shields.io/badge/Cloudflare%20Pages-pimxcomp.pages.dev-F38020?style=flat-square&logo=cloudflare&logoColor=white)](https://pimxcomp.pages.dev)
[![Vercel](https://img.shields.io/badge/Vercel-pimxcomp.vercel.app-000000?style=flat-square&logo=vercel&logoColor=white)](https://pimxcomp.vercel.app)
![HTML5](https://img.shields.io/badge/HTML5-Single--File-E34F26?style=flat-square&logo=html5&logoColor=white)
![Three.js](https://img.shields.io/badge/Three.js-3D%20Scene-202330?style=flat-square&logo=threedotjs)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-CDN-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

</div>

# ⚛️ PIMXCOMP

**3D Complex Numbers Laboratory — آزمایشگاه سه‌بعدی اعداد مختلط**

An interactive, bilingual (**Persian / English**) 3D laboratory for exploring complex numbers, $n$-th roots, powers, and polar/trigonometric forms in real time—with step-by-step algebraic solutions, a built-in math keyboard, a trigonometric reference table, and a 3D Argand plane.

[🌐 Open on Cloudflare Pages](https://pimxcomp.pages.dev) · [▲ Open on Vercel](https://pimxcomp.vercel.app) · [💻 GitHub](https://github.com/MOHAMMADREZAABEDINPOOR/PIMX_COMP) · [🚀 PIMX Profile](https://github.com/MOHAMMADREZAABEDINPOOR)

## ✨ What makes it interactive

| Experience | Included behavior |
| :--- | :--- |
| 🧊 3D Argand & Root Viewer | Interactive Three.js 3D scene with orbit drag, zoom, root polygons, and vector inspection |
| 🧮 Step-by-Step Solutions | Detailed breakdown from Cartesian $a + bi$ to polar $(r, \theta)$ and $n$-th roots |
| ⌨️ Floating Math Keyboard | Anchored popover keypad with radicals, fractions, $\pi$, $i$, and operators |
| 📐 Trig Reference Table | Built-in quick-access trigonometric values table for standard angles |
| 🌐 Two Languages | Persian RTL and English LTR with instant switching |
| 🌗 Dark & Light Themes | Matte Obsidian (Dark) and Swiss Paper (Light) with radial View Transitions |
| 📱 Fully Responsive | Fluid layout engineered from `300px` mobile screens up to desktop displays |

## 🧭 How to use

1. Choose an operation mode (roots, powers, or complex arithmetic).
2. Enter real/imaginary parts or tap any input to open the floating math keyboard.
3. Inspect the live formatted equation and step-by-step solution.
4. Rotate, zoom, and select individual roots directly inside the 3D scene.

## 🚀 Run locally

No build step or package installation is required—the entire application runs from `index.html`.

```bash
git clone https://github.com/MOHAMMADREZAABEDINPOOR/PIMX_COMP.git
cd PIMX_COMP
```

Open `index.html` directly in any modern browser, or serve it with any static server:

```bash
npx --yes serve .
```

## 🗺️ Architecture

```mermaid
flowchart LR
    U[User Input] --> K[Floating Math Keyboard]
    U --> E[Complex Math Engine]
    K --> E
    E --> S[Step-by-Step Solver]
    E --> V[Three.js 3D Scene]
    T[Theme & i18n] --> U
```

## 🌍 Deploy

This repository is a zero-build static site (`index.html` at the root):

- **Cloudflare Pages:** `npx wrangler pages deploy . --project-name=pimxcomp` → [pimxcomp.pages.dev](https://pimxcomp.pages.dev)
- **Vercel:** `npx vercel --prod` → [pimxcomp.vercel.app](https://pimxcomp.vercel.app)

---

Built by **Mohammadreza Abedinpoor** · Part of **PIMX**.
