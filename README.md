# Loft Lab

A 3D planner for a two-level loft. No build step, and Three.js loads from a CDN.

## Use it
- **Orbit** by dragging, **pan** by right-dragging, and **zoom** by scrolling. Keys **1–7** jump to views: plan, living, kitchen, catwalk, then bedrooms 1, 2 and 3. **Home** (or **H**) always brings back the whole apartment.
- **Move pieces** by dragging them, or use the handles: the red and blue arrows slide a piece along one direction, and the green ring turns it. For exact placement, type X, Z and Turn in the piece's panel. Arrow keys nudge 1" (Shift for 6"), and [ ] turn it 1°.
- **Walk around**: press **F**. Use W A S D to move, drag to look, and Shift to run. Click a piece to pick it up, Q and E turn it, and click again to set it down. T takes the spiral stair, and Esc leaves.
- **Add** furniture from the catalog, which is color-coded by rough price, or add your own piece with exact inches. Posters slide along walls.
- **Settings** (gear icon) covers render quality, grid and snap, rotation snap, color vibrance, wall fading, the handles, clipping, your height and bedroom names.
- **Design one room** takes a single room out of the apartment and puts it on a turntable: the three bedrooms, living room, kitchen or upstairs landing. Orbit around it, hit **Spin**, and walls facing you disappear. Anything you add lands in that room. The Designs tab shows looks for just that room, so you can mix a gamer living room with a cozy bedroom, and Save keeps only that room.
- **Ready-made designs** on the Designs tab: Cheapest that works, Smart budget, Gamer den, Fun house, Cozy warm, Clean minimal and Hangout. All of them are built around furniture that's already owned. **Preview** shows one without touching your layout. Then use it for the whole place or for one room. Undo brings back your old layout.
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

The **History** tab keeps a version with a picture every time you change something. Click one to look around it in 3D, then bring back the whole thing or just one room. Star the ones you never want to lose; the rest are trimmed after 80. **Download backup** saves everything to one file you can restore later. Saves carry a version number, so older saves keep loading after the planner is updated.

## Experimental extras
Both are off until someone turns them on in **Settings**, and the choice is remembered. Until then their files are never downloaded, so the normal planner stays quick.
- **Living apartment** (`fun.js`): faucets, toilet, shower, fridge, oven, stove, dishwasher, cabinets, TV, lamps and music all work. Click them, or press **E** while walking. A capybara wanders around. Put down a PC, monitor or laptop and use it to play Capy Run offline. Add a Wi-Fi router and it opens the arcade; walls and distance weaken the signal.
- **Outside** (`outside.js`): a view out the windows, plus a hallway, stairs, elevator, lobby and street. The building is made up. It can also show a real place from an address you type. That address goes to OpenStreetMap to be looked up, and it is saved only in that browser.

### Adding games to the in-game PC
The PC only opens games that live on this site. To add one, put its files in `games/yourgame/` and list it in `games.json`:
```json
[{"name": "Your Game", "file": "games/yourgame/index.html"}]
```
Use games whose license lets you host them, and keep the license file next to them.

## Files
Keep these together in the same folder.
- `index.html` is the app.
- `fun.js`, `arcade.js`, `outside.js` and `games.json` are the experimental extras.
- `share.jpg` is the picture shown when the link is posted somewhere.
- `favicon.svg` is the tab icon.
- `robots.txt` and the page's `noindex` tag ask search engines to stay away.
- `.nojekyll` tells GitHub Pages to serve the files as they are.

## Going public later
The title, description, link preview and structured data are already in `index.html`. To let search engines in:
1. In `index.html`, delete the line `<meta name="robots" content="noindex, nofollow">`.
2. In `robots.txt`, change `Disallow: /` to `Allow: /`.
3. If the address isn't `https://loftlab.bosatek.com/`, replace it near the top of `index.html`.
4. Add the site to Google Search Console and request indexing.

Aerial photos come from the USGS (public domain). Building outlines are © OpenStreetMap contributors.

All sizes are approximate. Prices are US list prices from late 2026 and change often; used prices are a guess at half of new.
