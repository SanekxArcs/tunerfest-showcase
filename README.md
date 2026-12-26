<p align="center">
  <a href="https://tunerfest.app"><picture><source media="(prefers-color-scheme: dark)" srcset="./logo-dark.svg"><img src="./logo-light.svg" alt="TunerFest" width="340"></picture></a>
</p>

<p align="center">
  <strong>The community platform for players of The Crew Motorfest.</strong><br>
  Car setups, an interactive world map, live event schedules and tournaments.
</p>

<p align="center">
  <a href="https://tunerfest.app"><strong>Open the live app</strong></a> &middot;
  <a href="https://tunerfest.app/maps/motorfest">Try the map</a> &middot;
  <a href="https://tunerfest.app/blog">Blog</a>
</p>

![Interactive map with playlists, events and roads](./screenshots/map.webp)

> This is a case study. The source code is private because the repository also holds production data tooling. I am happy to walk through the code in an interview.

## In numbers

| | |
|---|---|
| Registered accounts | 2,300+ (September 2026) |
| Daily visitors | about 1,300 unique IPs a day (September 2026) |
| In development since | February 2025 |
| Commits | 1,250+ |
| Current version | 3.57 |
| Size | 112 pages, 40+ API routes, 116 test files |

I designed, built and run the whole product: UI, data model, backend, payments, moderation tools, hosting costs and support.

## What it does

- **Setup library:** players share and compare car setups across 17 vehicle categories.
- **Interactive map:** events, collectibles and roads on two map layers, with a route planner.
- **Live schedule:** shows which Grand Race is on now, how long is left and what comes next.
- **Tournaments:** group stages, elimination heats, time trials and 1v1 brackets, with player-submitted results.
- **Progress tracking:** owned cars, playlists, rewards and cosmetics.
- **Admin area:** content editing, moderation and review queues for staff.

| Live schedule | Playlist guide |
|---|---|
| ![Grand Race schedule](./screenshots/grand-race.webp) | ![Playlist page](./screenshots/playlist.webp) |

<p align="center">
  <img src="./screenshots/mobile-home.webp" alt="Home page on a phone" width="260">
  &nbsp;&nbsp;
  <img src="./screenshots/mobile-map.webp" alt="Map on a phone" width="260">
</p>

## Stack

**Next.js 16** (App Router, Server Actions, ISR) · **React 19** · **TypeScript** · **Tailwind CSS 4** · **Sanity** · **OpenLayers** · **Zustand** · **Zod** · **Stripe** · **Resend** · **Vercel**

## Architecture

```mermaid
flowchart LR
  P[Player] --> N[Next.js on Vercel]
  A[Staff] --> N
  N --> C[Cached pages, ISR]
  N --> S[Server Actions and API routes]
  C --> D[(Sanity)]
  S --> D
  D -- webhook clears cache tags --> C
  J[Scheduled jobs] --> S
  S --> T[Stripe]
  S --> R[Resend]
```

- **One source of truth.** Content, users and map coordinates live in Sanity. TypeScript types are generated from the schema and queries.
- **Cache first.** Public pages are served from ISR. A content edit clears only the cache tags it affects.
- **Every Server Action is treated as a public endpoint.** Each one checks the session and validates its own input.

## Engineering decisions

### 1. Cutting server work without losing fresh data

**Problem.** One footer link pointed to a dynamic page. Next.js prefetched it from every page, so each view caused extra database reads. Setup and profile pages had the same problem.

**Solution.** I moved those pages to ISR with tag-based invalidation, turned off prefetch on long lists and moved the user-specific parts into small API calls.

**Result.** In the first 24 hours, against the same window a week earlier and with traffic about flat (-8%):

| Function calls | Change |
|---|---|
| Support page | -83% |
| Profile pages | -81% |
| Whole site | -31% |

**Trade-off.** Cache writes and CPU rose on the first day while the new caches filled up.

### 2. A map that players can fix themselves

**Problem.** Hundreds of map locations had approximate positions. One person could not check them all, but open editing invites vandalism.

**Solution.** A signed-in player's fix goes live at once and is logged with the previous position, so staff can keep or revert it. Once a location is checked, staff lock it, and later edits become suggestions to review.

**Detail.** Two people can edit the same item. Saves are checked against the version you opened, so a conflict is reported instead of silently overwriting someone's work.

### 3. Tournament formats as reusable stages

**Problem.** Organisers wanted groups, heats, finals and brackets in different combinations.

**Solution.** Two engines cover everything. Groups, heats and final lobbies share one "lobby" engine, and 1v1 brackets use the other. Stages run in order, and the players who advance seed the next one.

**Testing.** An end-to-end script plays every format through the real server actions with test accounts. Only time is faked.

### 4. Keeping the map light

OpenLayers and the map tiles load only when someone opens a map. Playlist pages already have their locations, so opening the map there makes no extra data request.

## About

Built by [Oleksandr Dzisiak](https://github.com/SanekxArcs) · [Portfolio](https://o-d.dev)

<sub>TunerFest is an unofficial fan project and is not affiliated with Ubisoft or Ivory Tower. Game names, logos and artwork belong to their owners. Text and screenshots © Oleksandr Dzisiak.</sub>
