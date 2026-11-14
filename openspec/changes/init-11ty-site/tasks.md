# Tasks

## 1. Project Scaffolding and Build Setup

- [x] 1.1 Initialize `package.json` with `@11ty/eleventy`, `tailwindcss`, `autoprefixer`, and build scripts; verify `npm install` completes cleanly.
- [x] 1.2 Configure `.eleventy.js` and `tailwind.config.js` for template scanning and asset pass-through.
- [x] 1.3 Create base layout templates (`src/_includes/base.njk`) with responsive styling, navigation header, and footer.

## 2. Content and Feature Sections

- [x] 2.1 Create Hero section in `src/index.njk` with headline, value propositions, and quickstart commands (`docker run` / `cargo run`).
- [x] 2.2 Create Core Features section with cards for WYSIWYG live preview, offline-first architecture, multi-engine diagrams, Git versioning, and MCP server.
- [x] 2.3 Implement the Comprehensive Feature Comparison Matrix comparing Newtbook, Obsidian, Notion, Logseq, and Joplin across all key technical and licensing criteria.

## 3. GitHub Pages Deployment and Verification

- [x] 3.1 Create `.github/workflows/deploy.yml` configuring static build and deployment using `actions/deploy-pages`.
- [x] 3.2 Execute `npm run build` and verify static distribution files (`_site/index.html`, `_site/css/style.css`) are generated with zero errors.
