# Exotica Landing Pages

Static landing pages for Exotica campaigns. Hosted via GitHub Pages, build artifacts of work done in the Nasos Project workspace.

## Live pages

| Campaign | URL | Source |
|----------|-----|--------|
| Open Nursery Day 2026 (May 23-24) | `/open-day-2026/` | `open-day-2026/index.html` |

## How this is built

Source of truth lives in the Nasos Project repo at `clients/exotica/<campaign>/landing-page.html`. This repo is the deployment target - changes flow from Nasos Project -> here -> GitHub Pages.

## Backend

Forms POST to n8n workflows on `n8n.nasos.io`. See the Nasos Project for the n8n workflow specs.

## Hosting

GitHub Pages serves from `main` branch root. Each campaign in its own subfolder so URLs stay clean.
