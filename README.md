# YouTube Dark Mode UI Clone

A static front-end replica of YouTube's dark-mode desktop interface built from scratch using **HTML5** and **CSS3**.

**Live Demo:** [tejaraman.github.io/youtube-ui-clone](https://tejaraman.github.io/youtube-ui-clone/)

---

## Approach & Learning Process

This project was built using a **top-down (reverse-engineering)** methodology. Rather than studying HTML elements and CSS properties in isolation, the YouTube desktop interface was deconstructed into structural layout components and recreated piece by piece, learning each layout and styling concept as required.

### 1. Semantic Structure (HTML5)
The interface was mapped to semantic landmarks prior to styling:
* `<header>` — Fixed top navigation bar
* `<aside>` — Fixed compact mini-sidebar
* `<main>` and `<section>` — Category filter bar and primary video feed grid

### 2. Layout & Styling Implementation (CSS3)
* **Theme & Typography:** Implemented YouTube's dark-mode palette (`#0f0f0f` background, `#f1f1f1` primary text) paired with Google Fonts (`Roboto` for UI labels and chips, `Oswald` for the condensed wordmark).
* **Flexbox Navigation Header:** Structured a three-section fixed header (menu and branding, centered search input with voice search button, and right-aligned action controls) using inline SVGs and circular hover states.
* **Fixed Positioning (`.mini-sidebar`):** Applied `position: fixed` with explicit `top`, `left`, and `bottom` offsets to anchor a `72px` sidebar beneath the `56px` header.
* **Horizontal Scrolling (`.chips-bar`):** Built a horizontally scrollable category bar with hidden native scrollbars to maintain a clean layout.
* **CSS Grid & Overlay Positioning (`.video-grid`):** Constructed a responsive three-column grid (`repeat(3, 1fr)`) with `16/9` aspect-ratio thumbnails and absolutely positioned `.duration` timestamp badges.

---

## Tech Stack
* **HTML5** — Semantic markup and inline SVGs
* **CSS3** — Flexbox, CSS Grid, positioning, and interactive hover states
* **Typography** — Google Fonts (`Roboto`, `Oswald`)
* **Deployment** — Git and GitHub Pages

---

## Roadmap
* Add **JavaScript** interactivity:
  * Collapsible/expandable sidebar navigation
  * Active state toggling for category filter chips
  * Client-side search filtering
  * Dynamic video card rendering from structured data
