# Apartment Loft planner

A 3D planner for a future apartment. It's one HTML file with no build step. Three.js loads from a CDN.

## Use it
- **Orbit** by dragging, **pan** by right-dragging, and **zoom** by scrolling. Keys **1–7** jump to views: plan, living, kitchen, catwalk, then bedrooms 1, 2 and 3. **0** is the overview.
- **Move pieces** by dragging them, or use the handles: the red and blue arrows slide a piece along one direction, and the green ring turns it. For exact placement, type X, Z and Turn in the piece's panel. Arrow keys nudge 1" (Shift for 6"), and [ ] turn it 1°.
- **Walk around**: press **F**. Use W A S D to move, drag to look, and Shift to run. Click a piece to pick it up, Q and E turn it, and click again to set it down. T takes the spiral stair, and Esc leaves.
- **Add** furniture from the catalog, which is color-coded by rough price, or add your own piece with exact inches. Posters slide along walls.
- **Settings** (gear icon) covers render quality, grid and snap, rotation snap, wall cutaway, the handles, clipping, your height and bedroom names.
- **Rough cost** on the Designs tab adds up prices by room and splits shared spaces three ways.

## Share with roommates
1. Go to **Share**, choose a room or the whole apartment, and use **Copy link** (or copy the code).
2. Your roommate opens the link, or pastes the code under *Import*. Only that room changes in their copy.
3. **Designs** saves named layouts in your browser.

Layouts are saved in each person's own browser. Nothing is uploaded.

## Files
- `index.html` is the app.
- `favicon.svg` is the tab icon.
- `robots.txt` and the page's `noindex` tag ask search engines to stay away.
- `.nojekyll` tells GitHub Pages to serve the files as they are.

All sizes are approximate.
