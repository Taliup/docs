# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Before cross-repo work, read CLAUDE.md and architecture.md in the taliup-agents repo, which is cloned next to taliuphq-modules (../taliup-agents from the main checkout, ~/Sites/Taliup/taliup/taliup-agents on this machine).

## Overview

A [Mintlify](https://mintlify.com) documentation site for the Taliup payments platform. Content is MDX files with YAML frontmatter; navigation, theming, and redirects are declared entirely in `docs.json`. There is no application code to compile. Project-specific terminology, style, and content rules (changelog format, POS navigation structure, public/internal boundaries) live in `AGENTS.md` — read it alongside this file.

## Commands

- `npm i -g mint` — install the Mintlify CLI (one-time)
- `mint dev` — serve the site locally at `http://localhost:3000`; run from the repo root, where `docs.json` lives
- `mint update` — update the CLI if the dev server won't start
- There is no build, lint, or test suite. Validate changes by running `mint dev` and checking the page renders; a broken page path in `docs.json` or a dead internal link is the main failure mode to watch for.

## Architecture

### Navigation is config-driven; content is file-driven
`docs.json`'s `navigation.languages` array drives the sidebar: each language (`en` default, `fr-CA`) has its own `products` → `tabs` → `groups` → page-path list. An MDX file only appears in the site if its path is listed somewhere in this tree — a file can exist on disk and still be unreachable from navigation (used deliberately, see below). When adding, renaming, or moving a page, update both the file and its entry in `docs.json`.

### Four products share one repo
- `taliup-hq/` — Merchant Onboarding, Admin Operations, and Merchant Portal tabs (internal admin + partner-facing portal)
- `taliup-pos/` — the merchant-facing POS app, organized to mirror the app's Home screen (Register, Tables, Menu/Catalog, Orders, Transactions, Clients, Link To Pay, Analytics, Calendar, Settings), plus a separate WEB-SRM tab for Quebec sales-recording-module compliance
- `php-sdk/` — public PHP SDK reference docs; a distinct developer audience from the HQ/POS product docs
- `changelog/` — one page per release, plus `index.mdx` as the overview/index

### Bilingual mirror
`fr-CA/` mirrors the English tree path-for-path (e.g. `fr-CA/taliup-pos/register/...`) and is a second, independently-maintained `products` entry in `docs.json` with its own tab/group labels. A structural change to an English page (new page, renamed group, moved path) needs the matching change in both the `fr-CA/` file tree and both language entries in `docs.json`. A moved path usually needs paired redirects — see the parallel `/taliup-...` and `/fr-CA/taliup-...` entries in `docs.json`'s `redirects` array.

### Hidden-but-reachable pages
Some pages exist on disk but are intentionally left out of `docs.json`'s nav (e.g. `taliup-pos/devices/**`) to keep old URLs resolving without surfacing them in the sidebar. Check `docs.json` before assuming a directory under `taliup-pos/` or `taliup-hq/` is unused.

### Public vs. internal docs
`internal/` holds QA/CS-only release guides (`noindex: true`, `hidden: true` frontmatter, not referenced in `docs.json`). The public `changelog/` entries are a short distillation of these guides, not a copy — see AGENTS.md's Changelog section for the exact authoring format.
