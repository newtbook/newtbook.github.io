# Design

## Context

The previous mascot graphics featured external gill branches characteristic of an axolotl. A new 3-piece vector mascot system (`newtbook-logo.svg`, `newtbook-corner.svg`, `newtbook-peek.svg`) provides a smooth-headed green-and-amber newt with four-toed amphibian paws and transparent backgrounds.

## Decisions

### 1. Cohesive 3-Asset Mascot System
- **`newtbook-logo.svg` (`512x512`)**: Used across favicons, navigation headers/footers, watermarks, comparison table header, badges, and PNG exports.
- **`newtbook-corner.svg` (`320x320`)**: Anchored at `(172, 148)` inside its `320x320` viewBox (`translate(46.25%, -46.25%)` at `top-0 right-0`) so the newt's paws and torso drape cleanly across top-right container corners.
- **`newtbook-peek.svg` (`320x185`)**: Head base sits along `y = 156` (`-translate-y-[84.3%]` at `top-0`) while front paws extend down to `y = 173` to grip horizontal card borders.

### 2. Removal of Legacy Axolotl Pose Files
- Delete `newt-peeking.svg`, `newt-artist-diagrams.svg`, `newt-mobile.svg`, `newt-robot-ai.svg`, and `newt-pointing.svg` so no inconsistent gill-frilled illustrations remain in the repository or build output.
