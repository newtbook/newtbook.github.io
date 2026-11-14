# Proposal

## Why

Newtbook is an offline-first, browser-native markdown note-taking environment featuring an Obsidian-compatible live preview editor, Git sync, plugin system, MCP server, and client-side diagramming. To introduce Newtbook to the public, communicate its key selling points, and highlight its distinct architectural advantages over competitors (such as Obsidian, Notion, Logseq, and Joplin), a fast, modern static documentation/landing site is required that can be hosted on GitHub Pages.

## What Changes

- Initialize an 11ty (Eleventy) project configured for GitHub Pages static site generation.
- Design a clean, modern landing page introducing Newtbook, its core mission, and primary selling points:
  - 100% Offline-first, self-contained single binary/container.
  - Obsidian-compatible markdown & frontmatter with WYSIWYG live preview.
  - Integrated Git version control and background sync without paid third-party sync subscriptions.
  - Built-in multi-engine client-side diagrams (Mermaid, Graphviz DOT, Chart.js, Excalidraw).
  - Native Model Context Protocol (MCP) server for local AI assistant integration.
  - Extensible plugin architecture and live file-system watching.
- Include a comprehensive, structured feature comparison matrix comparing Newtbook against:
  - **Obsidian** (proprietary desktop app with paid sync)
  - **Notion** (cloud-only, proprietary SaaS)
  - **Logseq** (outliner-focused open source)
  - **Joplin** (database-backed open source markdown)
- Provide GitHub Pages automated deployment workflow (`.github/workflows/deploy.yml`).

## Capabilities

### New Capabilities
- `marketing-site`: Static site generation, responsive product presentation, feature highlights, and competitive comparison matrix.

### Modified Capabilities
<!-- None: new project repository -->

## Impact

- Creates the initial web presence in `newtbook-site`.
- Uses `@11ty/eleventy`, Tailwind CSS for modern aesthetics, and standard Node.js tooling.
- Configures GitHub Actions for automated static build and GitHub Pages deployment.
