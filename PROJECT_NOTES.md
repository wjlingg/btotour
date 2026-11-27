# BTO Layout Project — what was done

Interactive 3D room tour + interior design studio for the **Chencharu Grove 5-Room, Unit 205**
(HDB BTO, Block 969A, 11th–12th storey). Built with Claude Code.

## Files
| File | Purpose |
|---|---|
| `bto_tour.html` | The whole app. Single file, three.js r160 from jsDelivr CDN (import map), everything procedural (no images). Open in a browser; no build step. |
| `unit205_floorplan.json` | Machine-readable floorplan extracted from the brochure (rooms, rects, doors, windows, adjacency). Reference only — the HTML embeds the same data. |
| `PROJECT_NOTES.md` | This file. |
| `CLAUDE.md` | Pointer so a fresh Claude session reads these notes. |

The source brochure `chencharu_grove.pdf` (HDB sales launch Oct 2025, ~9 MB) is **not committed** (see `.gitignore`).
Floorplan came from its **page 14** (Blk 969A 11th–12th storey plan, 5 ROOM UNIT 205) and **page 8** (5-room layout idea: 113 sqm incl. air-con ledge, 110 sqm internal).
Page 14 is not the highest storey in the brochure (13th–15th plans exist); page choice was the user's.

## Phase 1 — floorplan extraction (done, user confirmed)
Measured from the 10 m scale bar (~±0.2 m; measured internal polygon 107.3 m² vs official 110 m²).
Coordinates: metres, x = east, z = south (plan y), origin at unit west inner face / bedroom north wall. **Top of drawing assumed north.**

Rooms (m²): Living/Dining ≈41 (incl. 7.1 open "suggested study"), Kitchen 13.1 (open to living), Service Yard 3.7, Household Shelter 3.3,
Bedroom 1 9.1, Bedroom 2 9.4, Main Bedroom 12.8, Bath 1 3.3, Bath 2 4.1 (assumed en-suite to main bedroom), Air-con ledge 2.9 (outside internal area).
Overall ≈ 14.8 × 8.65 m. Ceiling height not on plan → assumed 2.74 m (9 ft, from the brief).
All windows W1 (three-quarter height, 550 mm parapet) except main-bedroom east window (assumed sill 0.9).
Door/window positions, widths and swings are approximate readings of the drawing.

## Phase 2 — `bto_tour.html` (done)
Sections in the file: 1 floorplan data (FP, RECT, WALLS, OPEN, DOORS) · 2 renderer · 3 procedural textures · 4 palettes/style material sets ·
5 architecture (walls with openings, floors, ceiling, windows, curtains, doors) · 6 furniture builders per room · 7 lighting · 8 design state/apply/undo ·
9 camera modes (dollhouse/walk/tour) · 10 UI panel · 11 boot + loop.

Features:
- Dollhouse (OrbitControls, roof cut away) → intro flies into the living room.
- **Walk** button: eye level 1.6 m, arrows/WASD + mouse look (pointer lock, drag fallback), circle-vs-AABB collision with walls and furniture, front door gated.
- **Tour** button: 30 s Catmull-Rom flight: front door → living → kitchen → Bedroom 1 → Bedroom 2 → main bedroom; room name at the bottom + progress bar. Waypoints in `TP`.
- **Style buttons**: Scandinavian / Modern Luxury / Family Friendly in the top bar, plus a "More styles" dropdown. Veil cross-fade, colour tweening, big style title for 2 s. Room sizes never change.
- **16 themes** (added after the first push): japandi, scandi, wabisabi, coastal, modern, minimalist, luxury, industrial, midcentury, boho (Bohemian), farmhouse, eclectic, family, tropical, artdeco, cream. Ids are keys in `PAL`/`STYLE_DEF`/`STY`/`ARCH`; groups in `STYLE_GROUPS` drive the dropdown optgroups.
  - `ARCH[id]` maps a theme to one of 5 furniture shape archetypes (the `k===...` branches in the builders read `MS.k`, which is the archetype); `ST.id` is the theme id (used for family-only play corner/toys). `STY` flags: `minimal` (skips plants/art), `layers` (boho layered rug), `plants` (extra plants), `mix` (eclectic mixed dining chairs).
  - New textures: shiplap, weave, deco, terrazzo; new floors: teak, whitewash, greige, blackwood, terracotta, terrazzo.
  - Validated: all 16 themes pass `BTO.validate()` with 0 blocked doors/windows, 0 overlaps, 0 tour collisions. Checked visually: Wabi-Sabi, Art Deco, Coastal.
  - Layout fixes made alongside: style bar wraps to two rows on portrait phones, drops under the mode buttons on mid-width windows, and the "Design studio" toggle hides while the panel is open.
- **Design studio panel**: per-room or whole-home style, wall colour/finish, floor, curtains; atmosphere (Cosy/Bright/Moody/Cool/Sunset), time of day, lamp warmth/brightness, kitchen unit colour; click any wall to restyle that wall; undo/redo/reset; save/load (localStorage) and JSON export/import; quality setting, cut-away walls, clearance-zone debug overlay, FPS counter.
- Performance design: furniture baked/merged per room by material, shadow map only updated when something changes (`autoUpdate=false`), adaptive pixel ratio, wall pieces use 3 draw groups.
- Sun direction is stylised (from NE) so every window gets daylight; ceiling casts shadows in walk/tour mode only.

## Mobile / touch support (added after the first push; see git log)
- `TOUCH` (pointer:coarse, or `?touch=1` to force) and `SMALL()` (width ≤820 or height ≤520) drive the behaviour.
- Virtual joystick `#joy` (`JOY` vector feeds `walkUpdate`), touch look-drag on the canvas, tap-to-pick walls, no pointer lock on touch.
- CSS: compact top bars, Design studio as bottom sheet (portrait) or right drawer (landscape phones), 16 px form fields, safe-area insets, no page zoom/scroll.
- Portrait gets wider FOV (`walkFov`/`dollFov`) and a farther dollhouse camera (`dollPos`); phones default to Low quality; ⛶ fullscreen button where supported.
- Tested only in the browser pane's emulated phone sizes (375×812 portrait, 760×340 landscape) with synthetic pointer events: joystick moved the camera, drag turned it, tap selected a wall, no layout overlaps, desktop unchanged. **Not tested on a physical phone.**

- Desktop regression check after the mobile work: `body.touch` false, quality `balanced`, joystick/fullscreen hidden, `BTO.validate()` all zeros. The only console errors seen came from synthetic pointer events dispatched by the test script (OrbitControls `setPointerCapture`), not from real input.
- Layout rule: compact/bottom-sheet UI keys off window size (≤820 px wide or ≤520 px tall), touch controls key off the device. Possible follow-up: a touch laptop with a large window gets the joystick but the desktop layout — adjust if that feels wrong.

## Bug fix: dollhouse frozen after load
The intro fly-in finished without re-enabling OrbitControls or setting `mode='dollhouse'`, so zoom/rotate only worked after switching modes and back. Fixed in `boot()`. The intro now holds the overhead view for ~3.5 s, then glides into the living room, and cancels itself if the user touches the view or presses Dollhouse/Walk/Tour. Verified: zoom works immediately after load; a wheel zoom cancels the auto-walk.

## Status
All work so far (desktop app, mobile/touch support, dollhouse-freeze fix, 16 style themes, docs) is committed and pushed to `main` on https://github.com/wjlingg/btotour. Working rule from the user: **do not push until they explicitly say so** — build and test first, commit locally, then ask. GitHub Pages is live (verified): https://wjlingg.github.io/btotour/bto_tour.html serves the same file as `main`. Pages/browsers cache for ~10 min, so after a push a phone may show an old copy — add a throwaway query like `?v=3` to the URL (the user confirmed `?v=2` fixed it once). Offered but not built: a visible version label in the page to make stale copies obvious.
Mobile caveat: the post-load dollhouse fix was verified on desktop (mouse wheel) and with a phone-sized emulated viewport (intro sequence ran), but real finger pinch/drag was not tested on a physical phone.

## Testing done
Run in the Claude desktop browser pane (software rendering, ~30 fps there — real GPU not tested):
- Loads with no console errors; all style presets switch correctly.
- `window.BTO.validate()` reports **0** blocked door zones (0.9 m each side), **0** blocked windows, **0** tour-path collisions, **0** furniture overlaps in **all 16 themes**.
- Screenshots reviewed of dollhouse, living room, kitchen, luxury, family, Wabi-Sabi, Art Deco, Coastal, Bohemian and a mid-tour frame. The other themes were validated numerically but not eyeballed.
Debug handle for sessions: `window.BTO` (state, validate, toWalk, toDollhouse, startTour, styleSwitch, ...). Set `window.__noIntro = true` to stop the auto intro walk.

### How to test in a fresh session (what worked here)
- Serve over http from a **scratchpad copy**, not the project folder (serving the project folder was blocked): copy `bto_tour.html` to a temp dir, run `python -m http.server 8765 --directory <dir>` in the background, open `http://localhost:8765/bto_tour.html` with the built-in browser (`preview_start` with a url). `pkill` is not available in the shell.
- The browser tab must be **fronted** (`tabs_select`) or requestAnimationFrame pauses and everything looks frozen.
- Emulate phones with `resize_window` (preset mobile = 375×812; use `?touch=1` to force the touch UI). The pane screenshot only shows the top part of tall viewports, so check portrait layout by reading `getBoundingClientRect()` values via the JS tool.
- Synthetic `PointerEvent`s make OrbitControls log `setPointerCapture` errors — expected, not a bug.
- A tab opened with `file://` can't be navigated; use the http URL.
- Local autosave (`localStorage`) restores the last design, so after changing style defaults you may see an old style on reload.

## Known caveats / ideas
- Plan orientation (north) is assumed; sun angles are stylised.
- Not benchmarked on a real GPU — use the Quality dropdown (Low) if slow.
- Dining chairs are tucked; kitchen has no stools (kept ≥0.9 m paths).
- Possible next steps: unique furniture shapes per theme (today 16 themes share 5 shape families), more themes, a mini-map, door open/close interaction, accurate hinge sides from the plan, measured (not scaled) dimensions if HDB provides a CAD plan, a version label, real-phone tuning of touch controls, arrow-key look up/down and optional turn-with-arrows for desktop walk mode, eyeball-check the remaining themes' colours.
- Done already (don't redo): walk touch controls, mobile layout, 16 themes, intro fix.
- Local test tip: serve the folder over http (`python -m http.server`) rather than file:// if module loading is blocked.
