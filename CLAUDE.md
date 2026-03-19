# CLAUDE.md — MacroWire

## Project Overview

MacroWire is a live macroeconomic newsfeed/dashboard — a web application that displays real-time macro news headlines, market data snapshots, and multi-horizon investment analysis. The project is in early prototype stage.

**Copyright**: © 2025 MacroWire
**Disclaimer**: Information only — not investment advice.

## Repository Structure

```
MacroWire/
├── CLAUDE.md          # This file — AI assistant guide
├── index.html         # Empty placeholder (unused)
└── macrowire          # Main application file (HTML)
```

### Key Files

- **`macrowire`** — The entire application UI as a single HTML file. Contains markup, inline styles, and Tailwind CSS classes. This is the primary file to edit.
- **`index.html`** — Empty file from initial upload. Not currently used.

## Tech Stack

- **HTML5** — Semantic markup
- **Tailwind CSS** — Via CDN (`cdn.tailwindcss.com`), used for all layout and utility styling
- **Google Fonts** — Merriweather (serif, headings) and Inter (sans-serif, body)
- **No JavaScript framework** — Pure static HTML currently
- **No build system** — No bundler, package manager, or compilation step

## Design System & Conventions

### CSS Variables

```css
--mw-accent: #c71f24;   /* Brand red — used for logo highlight, tags, links */
--mw-border: #e5e5e5;   /* Divider lines */
```

### CSS Class Naming

Custom classes use the `mw-` prefix:
- `.mw-divider` — Bottom border divider
- `.mw-accent` — Accent text color
- `.logo` — Logo hover effect

### Typography

- **Headings**: Merriweather (serif) via `.font-serif`
- **Body text**: Inter (sans-serif), set on `body`

### Color Scheme

Dark mode by default:
- Background: `bg-gray-950` (page), `bg-gray-900` (panels/cards), `bg-gray-800` (data cells)
- Text: `text-gray-100` (primary), `text-gray-300` (secondary), `text-gray-400` (muted)
- Positive indicators: `text-green-400`
- Negative indicators: `text-red-400`

### Layout

Three-column responsive layout:
1. **Left sidebar** (264px) — Market Snapshots — hidden below `lg` breakpoint
2. **Center content** (flex) — Live Headlines with article cards
3. **Right sidebar** (288px) — Deep Dives — hidden below `xl` breakpoint

### Article Card Structure

Each news article follows this pattern:
1. **Header** — Category tag (colored badge) + headline + timestamp
2. **Event Rundown** — Summary paragraph
3. **Market Data Grid** — 2x2 / 4-column grid of affected instruments
4. **Time Horizon Analysis** — Three columns: 0–5 days, 1–3 months, 6–12 months
5. **Footer** — Like/dislike buttons + "Read full analysis" link

## Development Workflow

### Running Locally

No build step required. Open `macrowire` directly in a browser:

```bash
# Option 1: Direct open
open macrowire          # macOS
xdg-open macrowire     # Linux

# Option 2: Simple HTTP server
python3 -m http.server 8000
# Then visit http://localhost:8000/macrowire
```

### Making Changes

1. Edit the `macrowire` file directly
2. Refresh the browser to see changes
3. Test responsive behavior at `lg` (1024px) and `xl` (1280px) breakpoints

### No Build/Test/Lint Commands

There are currently no automated tests, linters, or build steps configured. Changes are verified by visual inspection in the browser.

## Git Conventions

- **Default branch**: `main` (remote) / `master` (local)
- **Commit style**: Short descriptive messages (e.g., "Create macrowire")
- **No CI/CD pipeline** configured

## Guidelines for AI Assistants

1. **Keep it simple** — This is a static HTML prototype. Don't introduce build tools, frameworks, or unnecessary complexity unless explicitly asked.
2. **Preserve the design system** — Use existing CSS variables (`--mw-accent`, `--mw-border`) and the `mw-` class prefix for custom styles.
3. **Tailwind-first** — Use Tailwind utility classes for styling. Avoid adding custom CSS unless it needs to be reused via a class.
4. **Dark mode default** — All UI should use the dark color palette (`gray-950`/`900`/`800` backgrounds).
5. **Responsive layout** — Respect the existing breakpoint behavior (sidebars hidden on smaller screens).
6. **Semantic HTML** — Use proper `article`, `section`, `header`, `footer`, `aside` elements.
7. **No emoji in code** unless the user requests it (existing emoji in the UI like 🌗 👍 👎 are part of the design).
8. **Single-file architecture** — All changes go in the `macrowire` file unless the project structure evolves.
