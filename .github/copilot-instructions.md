# Mona Mayhem — Copilot Workspace Instructions

## Development Checklist (mandatory)
1. `npm run lint` — static analysis and style checks
2. `npm run build` — ensure project compiles
3. `npm run test` — run automated tests
4. `npm run dev` — verify dev server runs without errors

## Project Summary
- Retro arcade-themed GitHub Contribution Battle Arena built with Astro v5 and the Node.js adapter (SSR).
- Single-page battle UI at `src/pages/index.astro` compares GitHub contribution graphs for two users.
- Server-side API at `src/pages/api/contributions/[username].ts` proxies GitHub contribution data with caching.

## Conventions
- Use TypeScript for all new files.
- Scope styling within Astro components or dedicated CSS files; no external UI frameworks.
- Keep API routes under `src/pages/api/`.
- Prefer semantic HTML and accessible markup.
- Maintain the retro arcade visual style (pixel fonts, neon colors, scanline effects).
