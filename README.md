# Chinonso Iwuchukwu — Personal Portfolio

> **Live site → [chinonso-iwuchukwu.vercel.app](https://chinonso-iwuchukwu.vercel.app)**

A personal portfolio website showcasing my work as a Data & Security Engineer and Co-Founder of [Middul](https://github.com/Middul) — a privacy-first digital identity verification platform built for the UK market.

The site is designed to feel technical and interactive without relying on any frontend framework. Everything — styles, animations, and 3D graphics — lives in a single self-contained HTML file.

---

## What's Inside

### Hero — Interactive 3D Shape
The landing section features a metallic icosahedron rendered with Three.js. It has a wireframe shell, an inner glowing core, two orbiting satellite shapes, a particle field, and an orbit ring. The shape responds to mouse movement in real time and pulses on click.

### Work History — Interactive Rubik's Cube
Instead of leaving an empty column next to the timeline on desktop, the Work History section features a fully interactive 3×3×3 Rubik's cube built with Three.js. Every individual sticker on the cube displays a logo from my actual tech stack — Python, JavaScript, React, FastAPI, Flask, PostgreSQL, MySQL, Git, scikit-learn, pandas, NumPy, Tableau, Tailwind CSS, GitHub, and JWT. Drag it to rotate freely in any direction. Click to trigger a random layer scramble.

### Projects
Three live projects are featured — [Middul](https://github.com/Middul) (identity verification platform), a [COVID-19 Data Tracker](https://pychrono.github.io/covid19-frontend/) dashboard, and a [Fraud Detection System](https://fraud-detector-vuz6.onrender.com) built with scikit-learn.

### Contact
A clean contact form powered by Formspree. No backend, no server — submissions go straight to email.

---

## Built With

| | |
|---|---|
| **3D graphics** | Three.js r128 (CDN) |
| **Fonts** | JetBrains Mono + Inter via Google Fonts |
| **Animations** | CSS transitions + IntersectionObserver API |
| **Contact form** | Formspree |
| **Hosting** | Vercel (auto-deploys on push to `main`) |
| **Build tool** | None — single `.html` file, zero dependencies |

---

## Running Locally

No installation or build step needed. Just open the file:

```bash
# Clone the repo
git clone https://github.com/pychrono/portfolio.git

# Open directly in browser
open index.html
```

Or use VS Code's Live Server extension for hot reload while editing.

---

## Activating the Contact Form

1. Sign up at [formspree.io](https://formspree.io) and create a new form
2. Copy your form ID
3. In `index.html`, replace `YOUR_FORM_ID`:

```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

---

## Deploying Updates

The site auto-deploys on every push to `main` via Vercel.

```bash
git add .
git commit -m "describe your change"
git push
```

---

## About Me

I'm a data and security engineer focused on digital identity, encryption, and fraud prevention. I co-founded [Middul](https://github.com/Middul) where I own the full security architecture — AES-256 biometric storage, tokenisation workflows, and GDPR-aligned data protection.

- **GitHub** — [github.com/pychrono](https://github.com/pychrono)
- **LinkedIn** — [Chinonso Iwuchukwu](https://linkedin.com/in/chinonso-iwuchukwu-1a81b61b5)
- **Location** — London, UK
