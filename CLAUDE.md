# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Structure

This repository contains standalone web projects — each in its own subdirectory with no build toolchain or package manager.

```
calculator/   — liner-style calculator (single HTML file, vanilla JS/CSS)
translator/   — Korean→English translator with tab UI and localStorage persistence
```

## Development

No build step or dependency installation required. Open any `index.html` directly in a browser, or serve locally:

```bash
# Quick local server (Python)
python -m http.server 8080 --directory calculator

# Or with Node
npx serve calculator
```

## Architecture

Each project is a **single-file HTML app** — markup, styles, and logic are all colocated in `index.html`. There are no external dependencies, frameworks, or bundlers.

### Calculator (`calculator/index.html`)

- **State**: `current` (string), `prev` (number|null), `op` (symbol|null), `justCalc` (boolean flag to reset input after an operator or equals press)
- **Input**: handled via event delegation on `.btn-grid` (click) and `document` (keydown)
- **Operator mapping**: display symbols (`÷ × − +`) are mapped to JS operators in `opMap` and evaluated via `Function()`

### Translator (`translator/index.html`)

- **API**: MyMemory free translation API (`api.mymemory.translated.net`) — no key required
- **Storage**: `localStorage` key `translator-entries`, array of `{ id, ko, en, date }`
- **Tabs**: `translate` tab (input + result) / `saved` tab (list) — switched via `switchTab(name)`
- **State**: `currentResult` holds the latest `{ ko, en }` until saved or cleared
- **Theme**: light (`--bg: #f5f5f0`, `--surface: #ffffff`) — differs from dark calculator theme

## Style Convention

Projects use `'Courier New', monospace` and border-only layouts with CSS custom properties for theming. Individual projects may use light or dark themes.
