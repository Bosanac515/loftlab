# Apartment Loft planner

A 3D planner for a future apartment. It's one HTML file with no build step. Three.js loads from a CDN.

## Use it
- **Orbit** by dragging, **pan** by right-dragging, and **zoom** by scrolling. Keys **1–7** jump to views: plan, living, kitchen, catwalk, then bedrooms 1, 2 and 3. **0** is the overview.
- **Move pieces** by dragging them, or use the handles: the red and blue arrows slide a piece along one direction, and the green ring turns it. For exact placement, type X, Z and Turn in the piece's panel. Arrow keys nudge 1" (Shift for 6"), and [ ] turn it 1°.
- **Walk around**: press **F**. Use W A S D to move, drag to look, and Shift to run. Click a piece to pick it up, Q and E turn it, and click again to set it down. T takes the spiral stair, and Esc leaves.
- **Add** furniture from the catalog, which is color-coded by rough price, or add your own piece with exact inches. Posters slide along walls.
- **Settings** (gear icon) covers render quality, grid and snap, rotation snap, wall cutaway, the handles, clipping, your height and bedroom names.
- **Design one room** takes a single room out of the apartment and puts it on a turntable: the three bedrooms, living room, kitchen or upstairs landing. Orbit around it, hit **Spin**, and walls facing you disappear. Anything you add lands in that room. The Designs tab shows looks for just that room, so you can mix a gamer living room with a cozy bedroom, and Save keeps only that room.
- **Ready-made designs** on the Designs tab: Cheapest that works, Smart budget, Gamer den, Cozy warm, Clean minimal and Hangout. All of them are built around furniture that's already owned. Undo brings back your old layout.
- **Measure** (or **M**) rolls out a tape measure between two spots. It grabs onto walls and furniture edges. Tap a finished tape to put it away.
- **Compare** shows two designs in the same view with a slider between them, plus cost and what's different.
- **Plan** makes a printable floor plan of both floors with sizes, numbered pieces, and how far each piece sits from the walls. Print it or save it as a PDF.
- **Photo** (or **P**) renders a clean picture with soft shadows and background blur. Pick a shape, a color look and the time of day, then click something to focus on it.
- **Budget** (or **B**) is the cost calculator. For each piece, pick buy new, buy used, already own or skip, fix the price, choose who pays, and tick it off once bought. It adds sales tax on new items and delivery, totals each person's share, links to IKEA and Marketplace, and copies a shopping list or downloads a spreadsheet.
- **Layout check** on the Designs tab lists anything that overlaps or blocks a door, closet or walkway, and anything upstairs that probably won't fit up the spiral stair in one piece.

## Share with roommates
1. Go to **Share**, choose a room or the whole apartment, and use **Copy link** (or copy the code).
2. Your roommate opens the link, or pastes the code under *Import*. Only that room changes in their copy.
3. **Designs** saves named layouts in your browser.

Layouts are saved in each person's own browser. Nothing is uploaded.

The Designs tab also keeps copies of your last 10 sessions, and **Download backup** saves everything (layout, designs, sessions, your own pieces, settings) to one file you can restore later. Saves carry a version number, so older saves keep loading after the planner is updated.

## Files
- `index.html` is the app.
- `favicon.svg` is the tab icon.
- `robots.txt` and the page's `noindex` tag ask search engines to stay away.
- `.nojekyll` tells GitHub Pages to serve the files as they are.

All sizes are approximate. Prices are US list prices from late 2026 and change often; used prices are a guess at half of new.
