# Spec Delta

## Purpose

Provides a responsive, static product marketing website for Newtbook to present its core capabilities, selling points, and comprehensive competitive comparison matrix.

## ADDED Requirements

### Requirement: Responsive 11ty static site generation
The system SHALL generate a fully static, fast-loading marketing website using Eleventy (11ty) deployable to GitHub Pages.

#### Scenario: Build produces static distribution
- **WHEN** the static build command `npm run build` is executed
- **THEN** the system outputs valid HTML, CSS, and static assets to the target output directory without server runtime dependencies.

### Requirement: Newtbook introduction and feature showcase
The website SHALL clearly introduce Newtbook, defining it as an offline-first, browser-native markdown notebook with live preview, Git sync, and local AI capabilities.

#### Scenario: Hero section and value propositions displayed
- **WHEN** a visitor loads the landing page
- **THEN** the hero section displays the core headline, value proposition, quick-start instructions (Docker / binary), and links to the repository.

#### Scenario: Key features highlight grid
- **WHEN** a visitor explores the features section
- **THEN** cards highlighting WYSIWYG Live Preview, integrated Git sync, offline-first client-side diagrams (Mermaid, Graphviz, Chart.js, Excalidraw), and the Model Context Protocol (MCP) server are visibly displayed.

### Requirement: Comprehensive feature comparison matrix
The website SHALL provide a detailed, structured comparison matrix comparing Newtbook with Obsidian, Notion, Logseq, and Joplin across essential technical and privacy dimensions.

#### Scenario: Comparison dimensions clearly presented
- **WHEN** the user views the comparison table
- **THEN** the matrix compares licensing (Open Source vs Proprietary), hosting model (self-hosted web/desktop vs cloud SaaS), offline capability, local file format (plain Markdown vs database/proprietary), sync mechanism (built-in Git vs paid subscription/cloud), AI extensibility (native MCP server), and diagram support.

### Requirement: GitHub Pages continuous deployment workflow
The repository SHALL contain an automated GitHub Actions workflow configured to build and deploy the static site to GitHub Pages on every push to the default branch.

#### Scenario: Deployment workflow triggers on push
- **WHEN** changes are pushed to `main`
- **THEN** the workflow installs dependencies, runs the 11ty build, and deploys the generated output to GitHub Pages.
