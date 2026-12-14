# Yogeswaran M — Portfolio Website

Modern resume/portfolio website built with **Vite + TypeScript + HTML + CSS**.

## ✨ Features

- 🎨 Modern dark-first design with light theme toggle (persisted)
- ⌨️ Typing animation in hero
- 📱 Fully responsive with mobile hamburger menu
- 🔄 Scroll-reveal animations & active nav highlighting
- 🖼️ Profile photo with automatic "YM" initials fallback
- ♿ Reduced-motion friendly, semantic & accessible markup
- 📄 Download CV button + copy-email toast

## 🚀 Getting started

```bash
npm install
npm run dev      # start dev server (http://localhost:5173)
npm run build    # type-check + production build → dist/
npm run preview  # preview the production build
```

## 📁 Add your files

| File | Location |
|---|---|
| Profile photo | `public/assets/profile.jpg` (auto-falls back to initials if missing) |
| Resume PDF | `public/resume.pdf` (used by the "Download CV" button) |

## 🛠️ Tech

- TypeScript (strict mode) — `src/main.ts`
- Vanilla CSS with custom properties — `src/style.css`
- Vite 7 for dev/build
