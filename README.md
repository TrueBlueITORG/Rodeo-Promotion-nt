# Rodeo NT website redesign — entire project

This project’s pages, files, and uploads as this browser tab had them at export.
Anything left out is listed below.

## Contents

- `CLAUDE.md`
- `Contact.dc.html`
- `Events.dc.html`
- `FAQ.dc.html`
- `Gallery.dc.html`
- `Home.dc.html`
- `Past Rodeos.dc.html`
- `Rodeo NT v2.dc.html`
- `Rodeo NT v3.dc.html`
- `Rodeo NT.dc.html`
- `SiteFooter.dc.html`
- `SiteHeader.dc.html`
- `Sponsors.dc.html`
- `Venues.dc.html`
- `assets/logo-src.svg`
- `assets/rodeo-nt-logo-v3.png`
- `assets/rodeo-nt-logo.svg`
- `support.js`
- `uploads/Rodeo Promotions NT Logo.png`
- `uploads/logo+1-6c4b3dba.svg`
- `uploads/pasted-1796720823773-0.png`
- `uploads/pasted-1796793863368-0.png`
- `uploads/pasted-1796798617791-0.png`
- `_runtime/` — what runs the pages in a browser; not part of the design

## Home page design versions

`Home.dc.html` is the current design. Every earlier Home design is kept as its own page so you can open any of them and compare:

| Page | Design |
|---|---|
| `Home 7 Mundi layout.dc.html` | Current. Follows the Mundi Mundi Bash homepage: framed poster, ticket card, crew tools, countdown, sticky ticket bar |
| `Home 6 Event explorer.dc.html` | Editorial layout with a date strip in the hero, "How a rodeo night runs", event explorer and venue route |
| `Home 5 Show night sentence case.dc.html` | Show night layout in Big Shoulders, normal casing |
| `Home 4 Editorial.dc.html` | Clean schedule table, "What you'll see" event guide, venue list with directions |
| `Home 3 Show night.dc.html` | Entertainment layout with giant RODEO wordmark, crossing tickers and tour dates (Anton) |
| `Home 2 Modern refresh.dc.html` | Modern rounded cards, stats row, scroll animations |
| `Home 1 Rodeo themed.dc.html` | First rodeo-themed version: lineup poster, event cards, rider quiz |
| `Home 0 Original.dc.html` | The Home page as first exported from Claude Design |

To make an earlier version the live Home page, copy its contents into `Home.dc.html`.

## Viewing

Unpack the zip, then double-click a page to open it. Each page has one added script tag, which loads `_runtime/open-from-disk.js`.
`_runtime/` holds copies of the text files as they were at export, so a page opened this way doesn’t show later edits to them. Files over 8 MB have no copy, and copies stop at 128 MB in all.
After editing, or if a page looks empty or broken, start a local web server in this folder (for example `python3 -I -m http.server`) and open the page through it.
A page that relies on the editor, or calls Claude, may not run from a folder.

## Left out of this export

This export leaves out files the editor keeps for its own use. It also leaves out hidden files
(files whose names start with a dot), except the ones a page saves for itself.
