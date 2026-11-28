# Proposal

## Why

The initial mascot illustrations included external feathery gill frills that made the character resemble an axolotl rather than a smooth-headed newt. Replacing the mascot set with clean, flat geometric newt illustrations (`newtbook-logo.svg`, `newtbook-corner.svg`, and `newtbook-peek.svg`) establishes an authentic amphibian silhouette that scales crisply from 16x16 favicons up to hero artwork.

## What Changes

- Replace `src/assets/img/newtbook-logo.svg` (and `mascot.svg` / `newtbook-logo.png`) with the smooth-headed newt notebook logo.
- Add `src/assets/img/newtbook-corner.svg` (corner-clinging pose) and `src/assets/img/newtbook-peek.svg` (horizontal-edge peeking pose).
- Remove legacy axolotl-frilled decorative SVGs (`newt-peeking.svg`, `newt-artist-diagrams.svg`, `newt-mobile.svg`, `newt-robot-ai.svg`, `newt-pointing.svg`).
- Update `src/index.njk` mascot placements to anchor `newtbook-corner.svg` on the Hero showcase corner and `newtbook-peek.svg` along card top edges.
- Sync updated logo SVG and high-resolution PNG avatars to the organization profile repository (`../newtbook-readme`).

## Capabilities

### New Capabilities
<!-- None -->

### Modified Capabilities
- `marketing-site`: Update brand mascot vector assets and showcase placements to use smooth-headed newt illustrations.

## Impact

- Updates static SVG/PNG assets in `src/assets/img/` and `src/index.njk`.
- Triggers GitHub Pages rebuild on push to `main` and updates `newtbook/.github` profile assets.
