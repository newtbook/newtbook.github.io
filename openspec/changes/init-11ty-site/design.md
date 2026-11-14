# Design

## Context

`newtbook-site` is an empty git repository intended to host the public marketing and documentation website for Newtbook on GitHub Pages. The site must be completely static, fast, responsive, and visually modern, matching Newtbook's dark, developer-focused aesthetic.

## Goals / Non-Goals

**Goals:**
- Use Eleventy (`@11ty/eleventy` v3) with Tailwind CSS for rapid, maintainable static compilation.
- Deliver a high-converting landing page with:
  - Hero header with tagline, primary call-to-actions, and quick docker launch snippet.
  - Architecture and selling points (Offline-first, Rust Axum backend, Svelte 5 frontend, Git sync, MCP server, Client-side diagrams).
  - Feature comparison table (Newtbook vs Obsidian vs Notion vs Logseq vs Joplin).
  - Getting Started / Quickstart documentation.
- Implement GitHub Actions workflow (`.github/workflows/deploy.yml`) using GitHub Pages official action (`actions/deploy-pages`).

**Non-Goals:**
- Complex multi-page blog engine or CMS backend at this phase.
- Dynamic backend services or authentication.

## Decisions

### 1. Static Site Generator: 11ty (Eleventy)
- **Choice**: Eleventy v3 with Nunjucks/Markdown templates.
- **Rationale**: Minimal build overhead, zero client-side JavaScript runtime required for static presentation, and natively outputs to `_site/` which integrates smoothly with GitHub Pages.

### 2. Styling: Tailwind CSS
- **Choice**: Tailwind CSS v3 compiling to a single minified `style.css` in the build pipeline.
- **Palette**: Dark theme matching Newtbook's UI (`#0c0a09`, `#1c1917`, `#292524`, accented with emerald `#10b981` and cyan `#06b6d4`).

### 3. Comparison Dimensions & Competitors
The comparison matrix will contrast Newtbook with:
1. **Obsidian**: Local markdown files, but closed-source proprietary app; sync requires paid subscription ($4-8/mo) or unofficial community sync plugins.
2. **Notion**: Proprietary cloud SaaS; non-markdown storage, completely dependent on vendor servers, zero offline-first capability.
3. **Logseq**: Open source, but heavily outliner/block-based rather than standard document-oriented markdown; mobile/sync has known edge cases.
4. **Joplin**: Open source, but uses SQLite database storage rather than raw human-readable markdown folder hierarchies.

Key comparison rows:
- Open Source (MIT/Apache)
- Offline-First Architecture
- Storage Format (Raw `.md` files vs Database/SaaS)
- Git-Native Sync (Built-in auto-commit & push)
- Client-Side Diagrams (Mermaid, Graphviz, Chart.js, Excalidraw)
- Native AI Integration (Model Context Protocol / MCP)
- Web Browser Accessible (Self-hostable container)
- Cost / Paid Sync Subscription

### 4. Deployment Structure
- Directory layout:
  ```text
  newtbook-site/
  ├── .github/workflows/deploy.yml
  ├── src/
  │   ├── _includes/
  │   │   ├── base.njk
  │   │   └── comparison.njk
  │   ├── index.md
  │   ├── css/
  │   │   └── tailwind.css
  │   └── assets/
  ├── .eleventy.js
  ├── tailwind.config.js
  └── package.json
  ```

## Risks / Trade-offs

- **[Risk] GitHub Pages Base Path / Custom Domain**: If hosted at `username.github.io/newtbook-site/` instead of a custom root domain, asset URLs can break if hardcoded.
  → *Mitigation*: Use relative paths or 11ty's `htmlBaseUrl` plugin / pathPrefix configuration.
