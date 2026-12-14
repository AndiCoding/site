# AGENTS.md

Shared guide for every coding agent working in this repo (Claude Code, Antigravity and others).
Read it before you change anything.

## Stack

- Next.js 16 (App Router), React 19, TypeScript
- Tailwind CSS 4
- GSAP and Lenis for animation and smooth scrolling; lucide-react for icons
- Content from Sanity (`sanity.ts`); Firebase client (`firebase.js`) and admin (`firebase.admin.ts`)

## Layout

- `app/`: routes, layout and global CSS. Server actions live in `app/actions/`.
- `features/<name>/`: one folder per page section (header, hero, about-me, experience, projects, skillsBanner, footer, lenisWrapper).
- `repos/`: data access. `types/`: shared TypeScript types.
- `public/`: static assets.

## Before you open a PR

Run these and make sure they pass:

```bash
npm ci
npm run lint
npm run build
```

`npm run build` needs `NEXT_PUBLIC_SANITY_PROJECT_ID` and `NEXT_PUBLIC_SANITY_DATASET` in `.env.local`. Without them it fails with "Configuration must contain `projectId`". In CI they come from GitHub repo variables; the Firebase values come from repo secrets.

`npm run lint` currently fails on `master` (in `features/about-me/AboutMe.tsx` and `features/header/Header.tsx`). Don't add new lint errors; fixing the old ones is a separate issue.

## Conventions

- New UI goes in a feature folder under `features/`, not in `app/`.
- Keep GSAP animations on refs (`useRef`), not React state.
- Scroll listeners use `{ passive: true }`.
- Match the style of the code around your change. Keep PRs small and about one issue.

## Workflow

- Work comes from Linear issues only (team `AND`). Do not start work that has no issue.
- Branch name: use the issue's git branch name from Linear (it contains the issue ID, for example `and-12`).
- PR title starts with the issue ID, for example `AND-12: Redesign hero`.
- Never push to `master`. Every push to `master` deploys to production.
- Move the issue to In Progress when you start. GitHub moves it on when the PR opens and merges.

## Handoff between agents

- The label on the issue says who builds it: `agent:claude` or `agent:antigravity`.
- The other agent reviews the PR against this file and the issue's "Done when" list.
- A human merges.

## Deploy

- `.github/workflows/deploy.yml` builds a multi-arch image to GHCR on every push to `master`.
- The image is deployed by ArgoCD from the `portfolio-site` folder in the `AndiCoding/infra` repo.
- `.github/workflows/azure-static-web-apps-*.yml` is an older Azure deploy. It still runs on pushes and PRs to `master`. Do not remove it without an issue for that.

## Secrets

- Never commit Firebase, Sanity or other keys. Environment files (`.env*`) are git-ignored; keep it that way.
