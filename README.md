<p align="center">
  <img src="assets/prodlog-logo.svg" alt="prodlog logo" width="72" />
</p>

<h1 align="center">prodlog</h1>

<p align="center"><em>Track it. Build it. Share it.</em></p>

**prodlog** is a progress log for solo founders — a lightweight place to track ideas from inception to execution, log what you actually did, and share a curated portfolio when something is worth showing.

**Status:** Early build — designed, built and documented; not yet publicly launched

![prodlog landing page](assets/screenshots/landing.png)

## Why prodlog

Founders document ideas constantly — notebooks, markdown files, voice memos. But ideas stall at the same point: moving from *notion* to *execution*. There is no lightweight tool that tracks this journey. Existing tools (Linear, Aha!, Productboard) assume you have a team, a shipped product, and a roadmap. prodlog is for the phase **before** that — the solo, pre-product-market-fit stage where most ideas live and die.

## What it does

- **Ideas dashboard** — every idea at a glance, grouped by stage
- **A timeline, not a kanban board** — each idea carries a log of entries: what happened, what changed, how you feel about it
- **Conviction score** — track how strongly you believe in an idea over time
- **Stack, bugs and links** — capture the tools, problems and resources around a build
- **One-click sharing** — publish a curated portfolio with a slug and visibility layer; the reader needs no account
- **Tags and search** — find ideas, keep the dead ones searchable

## The idea lifecycle

| Stage | You do | What changes |
|---|---|---|
| **Capture** | Type a title, press Enter | An idea lands in **Inbox** with conviction 5 |
| **Validate** | Move it to **Validating**, log what you learn | Entries accumulate; conviction moves |
| **Build** | Move it to **Building**, log daily | Stack, bugs and links fill in around the log |
| **Launch** | Move it to **Launched**, publish a link | A share profile with a slug and a layer |
| **Rest or retire** | Move it to **Dead** | Kept and searchable, no longer active |

## Screens

| | |
|---|---|
| ![Dashboard](assets/screenshots/dashboard.png) | ![Idea detail](assets/screenshots/idea-detail.png) |
| *Dashboard — every idea and its stage* | *An idea's timeline of entries* |
| ![Ideas index](assets/screenshots/ideas-index.png) | ![Share manager](assets/screenshots/share-manager.png) |
| *Searchable ideas index* | *Curate what you share* |

## Design principles

- **Frictionless capture** — adding an idea should take less than 15 seconds
- **Beautiful but minimal** — pleasant to look at, nothing unnecessary
- **Log over status** — the progress log is the heart of the app, not a board
- **Local-first optional** — works well as a single-user app; multi-user is a stretch goal

## Tech at a glance

Next.js 15 (App Router) on Cloudflare Pages, talking to a hosted PocketBase backend. Reads run in Server Components; writes go directly from the browser so collection rules enforce ownership. Tailwind CSS UI, MkDocs Material manual, Vitest unit tests and a Playwright smoke suite.

## Roadmap

- **v0 — single-user MVP:** dashboard, quick-add, idea timeline, stages, conviction, tags
- **v1 — multi-user & polish:** auth, landing page, opt-in public sharing, markdown entries, export, dark mode, keyboard shortcuts
- **v2 — founder extras:** weekly digest, conviction trends, stale-idea nudges, external resource links, mobile app
- **v3 — stretch:** team mode, AI summaries and suggestions, public "idea graveyard", API

## Documentation

The product manual — lifecycle, daily use, sharing, architecture and testing — is published at **<https://prodlogonlinedocs.atensa.com>**.

## Source code

The source code for prodlog is **private**. This repository is a public preview containing documentation and screenshots only.

For a demo or walkthrough, open an issue here or reach [@jidemobell on GitHub](https://github.com/jidemobell).

---

© 2026 Olajide Olaniyan (Atensai). All rights reserved. See [LICENSE](LICENSE).
