# Portfolio — Partish Palkritwar

> Personal developer portfolio featuring an interactive generative wave backdrop, pixel-art mascot companions, custom cursor, and scroll-snap single-page navigation.

**Live Site:** https://main-portfolio-olive-chi.vercel.app

---

## Overview

Built with React, Vite, Tailwind CSS v4, and Framer Motion, this portfolio presents my background, technical stack, featured engineering projects, and direct contact workflow inside a full-viewport scroll-snap layout (`#home`, `#about`, `#skills`, `#projects`, `#contact`).

## Key Features

- **Interactive Wave Backdrop (`Waves.jsx`):** Full-screen animated canvas field reacting smoothly to cursor movement.
- **Custom Cursor & Pixel Companion Theme:** Custom cursor styling paired with custom pixel-art mascot sprites (`question-pixel`, `crazy-pixel`, `heart-pixel`, `naughty-pixel`, and walking animation frames) and display typography (`Bebas Neue`, `Boldonse`, `Pixelify Sans`).
- **Scroll-Snap Section Architecture:** Dedicated full-screen sections for Landing, About, Skills (Frontend, Backend, Tools & DevOps, Languages), Projects, and Contact.
- **Filterable Project Showcase (`portfolioData.js`):** Filter featured builds across `All`, `Professional`, and `Personal` categories, including ARES, Laya, Orators Society, The Archivist, and Driver Drowsiness Detector.
- **Direct Contact Form:** Integrated contact submission powered by Web3Forms.

## Tech Stack

- **Frontend:** React 19, Vite, Tailwind CSS v4 (`@tailwindcss/vite`), Framer Motion
- **Deployment:** Vercel

## Project Structure

```text
Main-Portfolio/
├── public/                 # Favicon, OG preview, touch icons
├── src/
│   ├── assets/             # Pixel-art sprites and character frames
│   ├── components/         # Navbar, Landing, About, Skills, Projects,
│   │                       # Contact, Footer, Waves, CustomCursor
│   ├── constants/          # portfolioData.js, animations.js
│   ├── hooks/              # useIsMobile.js
│   └── styles/             # index.css, landing.css, theme.css
└── package.json
```

## Quick Start

```bash
npm install
npm run dev      # Start development server
npm run build    # Production build
npm run lint     # Run ESLint
```
