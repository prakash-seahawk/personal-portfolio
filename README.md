# Prakash Kadiya — Personal Portfolio

Personal site for Prakash Kadiya, WordPress expert and PHP developer, built with [Astro](https://astro.build).

## Features
- Intro reveal and custom cursor
- Hero with an animated, exploded 3D technology stack
- About section with a 3D tilt card and orbiting skills
- WordPress services list (hacked site repair, optimization, updates, maintenance & support)
- Scroll-driven story of a hacked site being repaired
- Stacked skill layers that settle as you scroll
- Respects `prefers-reduced-motion`

## Getting started
Requires Node.js 18.20.8 or newer (see `.nvmrc`).

```bash
npm install
npm run dev       # http://localhost:4321
npm run build     # static site in dist/
npm run preview   # preview the production build
```

## Editing content
All text lives in `src/data/site.ts`: name, intro, services, skill layers, scrolling strip, habits and email.
To add a photo, put it in `public/` (e.g. `public/me.jpg`) and set `photo: '/me.jpg'`.

## Project structure
```
src/
  data/site.ts        # all site content
  layouts/Base.astro  # page shell, fonts, theme colours
  pages/index.astro   # page assembly + interaction scripts
  components/
    Loader.astro      # intro reveal + cursor
    Nav.astro
    Hero.astro        # isometric stack
    Marquee.astro
    About.astro
    Systems.astro     # WordPress services
    Repair.astro      # scroll-driven repair story
    Stack.astro       # stacked skill layers
    Contact.astro
    BackToTop.astro   # floating back-to-top button with scroll progress ring
```

## Deploying
`npm run build` produces a fully static site in `dist/`. Upload the contents of `dist/` to any static host, or connect this repository to a host that runs `npm run build` and serves `dist/`.
