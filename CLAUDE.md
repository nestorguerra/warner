# CLAUDE.md

## Project Overview

**Plan Parque Warner** is a static single-page web application for displaying a suggested itinerary for Warner Bros. Park (Madrid). It is a self-contained HTML app with no build system, no framework, and no external dependencies beyond CDN-hosted libraries.

- **Author:** Néstor Guerra
- **License:** MIT (2025)
- **Language:** All user-facing content and code comments are in **Spanish**

## Repository Structure

```
warner/
├── index.html   # The entire application (HTML + CSS + JS in one file, ~305 lines)
├── README.md    # Project documentation (Spanish)
├── LICENSE      # MIT License
└── CLAUDE.md    # This file
```

This is a single-file application. All markup, styles, and logic live in `index.html`.

## Tech Stack

- **HTML5** with semantic markup
- **Tailwind CSS** via CDN (`https://cdn.tailwindcss.com`) — utility-first styling
- **Google Fonts** — Inter font family (weights 400, 500, 600, 700)
- **Vanilla JavaScript** — no frameworks, no transpilation
- DOM manipulation via standard APIs and template literals

## Architecture & Key Patterns

### UI Structure
- iPhone frame mockup (390×844px) wrapping the entire app
- Splash screen with logo animation (1.5s)
- Bottom tab navigation with three sections:
  - **Agenda del Día** — timeline-based itinerary
  - **Recomendaciones** — tips and advice
  - **Espectáculos** — show schedule

### Data Model
Two in-memory arrays drive the content:
- `itineraryData[]` — items with `{ time, title, details, icon }`
- `showsData[]` — items with `{ name, times[] }`

### Icon System
Custom SVG icons stored in a JS object (`icons`), keyed by type: `gate`, `rollercoaster`, `food`, `water-ride`, `show`, `walk`, `attraction`.

### Styling Conventions
- Dark/gray color palette with blue accents for interactive elements
- Mobile-first design rendered inside a simulated phone frame
- Tailwind utility classes for layout; custom `<style>` block for animations and scrollbar hiding

## Development

### Running Locally
Open `index.html` directly in any browser, or serve it:
```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

### No Build Tools
There is no package manager, bundler, test runner, linter, or CI/CD pipeline. Changes are made directly to `index.html`.

### Deployment
Static hosting via GitHub Pages (Settings > Pages > Deploy from branch). No build step required.

## Conventions for AI Assistants

1. **Keep it simple.** This is intentionally a zero-dependency, single-file app. Do not introduce build tools, frameworks, or package managers unless explicitly requested.
2. **Write in Spanish.** All user-facing text, comments, and variable names should remain in Spanish to match the existing codebase.
3. **Use camelCase** for JavaScript variables and functions.
4. **Tailwind via CDN.** Continue using Tailwind utility classes for styling. Do not add a local Tailwind build.
5. **Inline everything.** Keep HTML, CSS, and JS in `index.html` unless the user requests splitting.
6. **Preserve the phone mockup.** The app renders inside a simulated iPhone frame — maintain this visual structure.
7. **Test visually.** There are no automated tests. Verify changes by opening in a browser.
