# Chamberlain Lofts 401 planner

A 3D planner for our apartment at Chamberlain Lofts (unit 401, Ames). It's one HTML file with no build step. Three.js loads from a CDN.

## Use it
- **Orbit** by dragging, **pan** by right-dragging, and **zoom** by scrolling. Keys **1–7** jump to views: plan, living, kitchen, catwalk, then Aden's, Thomas's and Pravin's rooms. **0** is the overview.
- **Walk around**: press **F** or the button. W A S D to move, drag to look, Shift to run, E to open a door or curtain, T to take the spiral stair, Esc to leave.
- **Add** furniture, posters, TVs, or your own piece with exact inches. Drag pieces to move them. Posters slide along walls.
- **No clipping** stops pieces at walls, counters and other furniture. Yellow **paths** (door swings, closet access, stair landing, walkways) turn a piece red if it's in the way.
- **Time** slider: daylight through to evening lamp light.
- **Doors and curtains**: click one to open or close it, or use "Close doors".

## Share rooms with roommates
1. Design your room, then go to **Share**, pick your room, and **Copy link** (or copy the code).
2. Your roommate opens the link (or pastes the code under *Import*). Only that room changes in their copy.
3. **Designs** saves named layouts in your browser.

Layouts are saved in each person's own browser (localStorage). Nothing is uploaded anywhere.

## Put it on GitHub Pages
1. Create a new repository (for example `chamberlain-401-planner`).
2. Upload `index.html`, `README.md` and `.nojekyll` to the root of `main`.
3. Go to **Settings → Pages → Build and deployment → Deploy from a branch**, then choose `main` and `/ (root)`, and save.
4. The site shows up at `https://<your-username>.github.io/chamberlain-401-planner/` after a minute or so.

All sizes are approximate, taken from the RES floor plan.
