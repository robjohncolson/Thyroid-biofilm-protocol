# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A single static HTML page (`thyroid-biofilm-protocol.html`) documenting a personal thyroid optimization and biofilm disruption supplement/device protocol. No build system, no dependencies, no tests.

## Architecture

- **thyroid-biofilm-protocol.html** — Self-contained HTML document with all CSS inlined in a `<style>` block. No JavaScript. Uses Google Fonts (Instrument Serif, DM Sans, JetBrains Mono).
- **context.txt** — Conversation log that produced the protocol. Reference material, not code.

## Design System

The HTML uses CSS custom properties for theming. Each time-of-day block (morning, lunch, dinner, bedtime) and category (drink, device, ferment) has its own accent color pair (`--accent-*` / `--accent-*-bg`). Role tags use a separate color scheme (thyroid=purple, biofilm=red, cofactor=blue, lymph=green, gut=olive).

Key CSS classes:
- `.time-block--{am,lunch,dinner,bed,drink,device,ferment}` — Time-slot cards
- `.role--{thyroid,biofilm,cofactor,lymph,gut}` — Supplement role tags
- `.tag--{compete,caution,ok}` — Mineral interaction status badges

## Content Sections

Seven numbered sections: (01) Daily Supplement Schedule, (02) Cycling Protocol, (03) Gut Flora Recolonization, (04) Device Routine, (05) Vitamin D, (06) Key Mineral Separations, (07) Cautions & Notes.

## Working With This File

- Open directly in a browser — no server needed
- Print-friendly: has `@media print` styles
- Mobile-responsive: has `@media (max-width: 520px)` breakpoint
- When editing supplement entries, follow the existing `.supplement-item` template structure with dot, name, role tag, and form description

## Code Style

Write extremely easy to consume code. Optimize for how easy the code is to read. Make the code skimmable. Avoid cleverness. Use early returns.
