# BioInnovate 2026 — Product Requirements (PRD)

## Original Problem Statement
Build a polished, international-grade single-page marketing website for **BioInnovate 2026**, an international biotechnology conference (July 16–18, 2026 at Kalasalingam Academy of Research and Education (KARE), Tamil Nadu, India, in association with Arizona State University & IAAM). Goal: conversion — make researchers/students/founders want to register. Prominently feature two Blude TechX experiences: the **AI Builder's Workshop** and the **Startup Landscape Track**.

## User Choices (locked)
- Registration: **Google Form embed only** (no custom backend / DB).
- Design: **Elevated premium direction** (Swiss high-contrast — paper base, ink-navy, crimson-magenta accent).
- Partner logos: **text-based badges** for now (KARE, Arizona State University, IAAM, Blude TechX). User will share official logos later.

## Architecture
- **Frontend-only** React (CRA + craco) single-page scrolling site. No backend, no API, no auth, no DB.
- Tailwind CSS + framer-motion (on-scroll reveals). lucide-react icons.
- Fonts: Clash Display / Cabinet Grotesk (headings), Outfit (body), JetBrains Mono (mono).
- Hero background video served locally from `/public/hero.mp4` (user upload) with poster fallback.

## Key Files
- `src/App.js` — assembles all sections.
- `src/data/content.js` — single source of all conference content.
- `src/components/` — Navbar, Countdown, Reveal, FloatingRegister.
- `src/sections/` — Hero, About, ThrustAreas, WhatToExpect, AIWorkshop, StartupTrack, Speakers, ImportantDates, Registration (+ Abstracts), OrganizingTeam, Footer.

## Implemented (2026-06-15)
- Sticky nav w/ smooth scroll + active-section highlight + mobile hamburger menu.
- Hero: autoplay/muted/loop video, animated countdown to July 16 2026, dual CTAs, partner badges.
- About (stats), Thrust Areas (14), What to Expect (8), AI Workshop (3-step ARC + walk-out checklist), Startup Track (prize callout + 3 sessions), Speakers (15, grayscale→color), Important Dates timeline, Registration (fee table + Google Form iframe + Call for Abstracts), Organizing Team, Footer with final Register CTA + contacts.
- Mobile floating Register button. Fully responsive. 100% frontend test pass (iteration_1), 0 console errors.

## Backlog / Next
- **P1**: Drop in official partner logo image files (replace text badges) once user provides them.
- **P1**: Add speaker headshots (currently styled stock placeholders) when official photos arrive.
- **P2**: OG/social share image, favicon, sitemap for SEO.
- **P2**: Optional — add a "Venue & Travel" section + Google Map embed.
- **P2**: Optional — Campus Ambassador mini-form.
