---
name: Modrinth
colors:
  primary: "#1bd96a"
  primary-light-mode: "#30b27b"
  background-dark: "#0d1015"
  surface-dark: "#16181c"
  background-light: "#f8f9fa"
  text-primary: "#f5f6f7"
  text-secondary: "#9199a3"
  black: "#000000"
  danger: "#f5426c"
  warning: "#ffc94a"
typography:
  h1:
    fontFamily: Inter
    fontWeight: 700
    fontSize: 2.5rem
  h2:
    fontFamily: Inter
    fontWeight: 700
    fontSize: 1.75rem
  body-md:
    fontFamily: Inter
    fontWeight: 400
    fontSize: 1rem
  label-sm:
    fontFamily: Inter
    fontWeight: 600
    fontSize: 0.8125rem
rounded:
  sm: 4px
  md: 8px
  lg: 12px
  pill: 999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 40px
---

## Overview

Modrinth is an open-source Minecraft mod distribution platform (web app + Tauri/Vue desktop launcher, codename "Theseus"). The visual identity reads as **utilitarian-friendly developer tool**: dark-mode-first, high information density, card-based content grids, and a single loud accent color doing all the emotional work against an otherwise quiet, neutral UI. It sits stylistically between a package registry (npm, crates.io) and a game-community site — functional and fast, not glossy or cinematic.

## Colors

The palette is almost monochrome except for one accent.

- **Primary green** (`#1bd96a` in dark mode, `#30b27b` in light mode) is the single brand color — used for primary buttons, active nav states, links, download counts, and the logo. It appears sparingly and always signals the "main action" or "positive/official" thing on a screen.
- **Backgrounds** are dark charcoal/near-black by default (Modrinth is dark-mode-first), with a light theme available using off-white (`#f8f9fa`) surfaces.
- **Text** uses a near-white primary color on dark surfaces and a muted gray secondary for metadata (download counts, timestamps, descriptions).
- **Semantic colors** (red for danger/incompatible, yellow/amber for warnings) appear only in status badges, mod-loader compatibility tags, and destructive-action confirmations.
- Category/loader tags (Fabric, Forge, NeoForge, Quilt, etc.) each get their own small accent color as pill badges, but these are decorative metadata, not part of the core UI palette.

## Typography

Inter (a geometric-humanist sans-serif) is used throughout for both UI chrome and body text — no serif, no display font, no separate monospace treatment except in code/log panels. Headings are bold and compact rather than large and airy; the type scale favors density over drama, since most screens (search results, mod pages, instance lists) are optimized for scanning many items quickly.

## Layout & Spacing

- **Card grids** are the dominant pattern: mod/modpack/resource-pack listings render as rows of compact cards (icon + title + author + short description + stats), whether on the homepage, search/discover pages, or inside the desktop launcher's content browser.
- **Left sidebar navigation** is used in both the web app (project sub-pages, settings) and the desktop launcher (Home / Browse / Library / Servers).
- Spacing is tight and efficient (base unit ~8px) rather than generously whitespaced — consistent with a tool used by people managing dozens of mods/instances at once.
- Rounded corners are small-to-medium (4–12px) on cards, buttons, and inputs — soft but not pill-shaped except for tags/badges.

## Components

- **Buttons**: solid green fill for primary actions, outlined/ghost gray for secondary actions, text-only for tertiary/cancel actions. Icon-only buttons are common in toolbars (launcher instance actions, mod page action rows).
- **Badges/tags**: small rounded-pill labels for mod loaders, categories, and environment (Client/Server) — muted background, colored text or icon.
- **Stat rows**: download count, follower count, and "last updated" are shown as a compact icon+number row under every project card — this pattern repeats everywhere content is listed.
- **Modals**: used for confirmations (delete, install), settings, and multi-step flows (creating an instance) — dark surface, centered, minimal chrome.
- **Progress indicators**: the desktop launcher leans on granular progress bars/percentages for downloads and installs (Java, mod files, Minecraft itself) rather than indeterminate spinners.

## Iconography & Imagery

Project icons are small square/rounded-square thumbnails (mods, packs, resource packs) supplied by creators — the UI doesn't impose a single illustration style, so visual consistency comes from the chrome around the icons (consistent size, rounding, spacing) rather than the icons themselves. System icons are simple line/outline icons (search, settings, download, heart/follow) rather than duotone or filled illustrative icons.

## Voice & Tone

Interface copy is short, direct, and slightly playful in marketing copy ("Discover, play, and share Minecraft content") but plainly functional in-app ("Install", "Update all", "Delete instance"). No corporate jargon; community/creator-facing language (creators, teams, monetization) is straightforward rather than salesy.

## Notes

These tokens and observations were reverse-engineered from Modrinth's public site (modrinth.com) and open-source repo (github.com/modrinth/code), since Modrinth has not published an official DESIGN.md or formal brand guideline document. Treat exact hex values as close approximations — verify against `apps/frontend` or `apps/app` source (SCSS/CSS variables) in the repo if you need pixel-exact tokens for a real integration.
