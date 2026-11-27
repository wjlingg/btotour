# Chencharu Grove 5-Room · Interactive Room Tour & Design Studio

A single-file 3D walkthrough of the **5-room Unit 205** (Blk 969A, 11th–12th storey) from HDB's Chencharu Grove BTO launch. Walk through the home, take a guided tour, and restyle every wall, floor, colour and mood from your browser.

- No install, no build step, no image files. Open `bto_tour.html` in Chrome, Edge or Firefox.
- Uses [three.js](https://threejs.org) r160 from the jsDelivr CDN, so an internet connection is needed.
- If a browser blocks module loading from `file://`, serve the folder instead: `python -m http.server`, then open `http://localhost:8000/bto_tour.html`.
- To host it online, see **Deploying** below.

## Accuracy

Room sizes were scaled from the brochure floorplan (±0.2 m, 107 m² measured vs 110 m² official). Door and window positions, swings and the ceiling height (assumed 2.74 m / 9 ft) are approximate, and the top of the drawing is assumed to be north. This is a visualisation, not a survey. See `PROJECT_NOTES.md` for details.

## The home

Living / Dining (with open study corner), open Kitchen, Service Yard, Household Shelter, Bedroom 1, Bedroom 2, Main Bedroom, and two Bath/WCs. Walls are 9 ft high with real gaps for every door and window. Room sizes never change between styles.

## Features

### Three camera modes
| Mode | How it works |
|---|---|
| **Dollhouse** | Overhead view with the roof cut away. Left-drag rotates, scroll zooms, right-drag pans. You can't go below the floor. |
| **Walk** | Eye-level (1.6 m) first-person view. Walls and furniture block you, and the front door is closed off. |
| **Tour** | A 30-second automatic flight: front door → living room → kitchen → Bedroom 1 → Bedroom 2 → Main Bedroom. The room name shows at the bottom with a progress bar. |

On load you see the dollhouse first, then after a few seconds the camera glides into the living room. Touch or zoom the view (or press any mode button) to cancel the glide and stay where you are.

### Controls
| Input | Action |
|---|---|
| `↑ ↓` or `W S` | Walk forward / back |
| `← →` or `A D` | Slide left / right |
| `Q` / `E` | Turn left / right |
| Mouse | Look around (click the view to capture it; `Esc` releases it). If the capture fails, click-drag to look. |
| `Shift` | Run |
| Click a wall | Select it (dollhouse view; in walk mode aim the dot and click while captured) |
| `Esc` | Stop the tour / release the mouse |

### Mobile & touch
The app is touch-friendly and adapts to phones and tablets (portrait and landscape):

| Touch input | Action |
|---|---|
| **Dollhouse:** one-finger drag / pinch / two-finger drag | Rotate / zoom / pan |
| **Walk:** on-screen joystick (bottom left) | Move; push further to walk faster |
| **Walk:** drag anywhere else on the view | Look around |
| **Tap a wall** (any view) | Select it to restyle |
| ⛶ button | Full screen (where the browser supports it, e.g. Android; not iPhone Safari) |

- On small screens the style buttons sit in a compact row at the top, and the **Design studio** becomes a bottom sheet (portrait) or a right-hand drawer (landscape phones).
- Phones default to **Low** quality for battery and frame rate; raise it in the panel if your device copes.
- The camera field of view widens in portrait so the whole home and rooms stay in frame.
- Desktop is unchanged: the joystick and full-screen button stay hidden without a touch screen, and quality starts on Balanced.
- The compact layout (bottom-sheet studio) applies to any window narrower than 820 px or shorter than 520 px, including a squeezed desktop browser window. Touch controls (joystick, tap-to-look) depend on the device reporting a touch screen.
- Test the touch layout on a desktop by adding `?touch=1` to the URL.
- Not yet verified on a physical phone — real-device feel and frame rate may need tuning.

### Style buttons (top of screen)
**Scandinavian**, **Modern Luxury** and **Family Friendly**. Each changes colours, materials, furniture shapes and lighting for the whole home at once, with a smooth fade and the style name in big letters for 2 seconds.

- **Scandinavian:** light oak floors, soft white walls, light green kitchen cabinets, linen curtains.
- **Modern Luxury:** dark wood, marble, brass, a slatted feature wall, moody warm lamps.
- **Family Friendly:** brighter colours, rounded furniture, a play corner with a teepee, toy box and foam mat.

### 16 style themes ("More styles" dropdown next to the buttons, and the Room style dropdown)
Every theme restyles colours, materials, floors, wall finishes, furniture shapes and lighting mood. Pick one for the whole home (top bar) or for a single room (Design studio → Room style).

| Group | Themes |
|---|---|
| **Calm & Natural** | Japandi, Scandinavian, Wabi-Sabi (limewash plaster, raw clay tones, weathered wood), Coastal (shiplap, whitewashed oak, sea blues) |
| **Sleek & Modern** | Modern / Contemporary (greys, walnut slats, chrome, bold orange accent), Minimalist (clutter-free, white and pale oak), Modern Luxury, Industrial (brick, concrete, black metal) |
| **Warm & Expressive** | Mid-Century Modern (teak, mustard and teal, tapered legs), Bohemian (terracotta, layered rugs, many plants), Farmhouse (shiplap, cream shaker cabinets, black hardware), Eclectic (mixed chairs, bold colour per room, striped feature wall) |
| **More themes** | Family Friendly, Tropical Resort (dark teak, greenery, rattan weave), Art Deco (emerald and gold fan pattern, marble, herringbone), Soft Cream (rounded, creamy Korean-style) |

New wall finishes: shiplap boards, rattan weave, Art Deco pattern and terrazzo. New floors: teak, whitewashed oak, grey oak, ebonised wood, terracotta tile and terrazzo. Each theme reuses one of five furniture shape families (Scandinavian, Luxury, Family, Industrial, Japandi) with its own palette, so room layouts and clearances stay identical.

### Furniture (built from simple shapes in code, at real sizes)
Sofa, coffee table, TV unit, rug, dining table for 6 with chairs, pendant light, full kitchen (base and wall units, sink, hob, hood, fridge, island), study desk and chair, bookshelf, beds with bedding and headboards, nightstands and lamps, wardrobes, bench, bathroom fixtures, washing machine, plants, books, vases, a bowl of fruit, framed art and linen curtains with voile. At least 0.9 m (3 ft) of clear space is kept around every door and window.

### Lighting
Warm daylight with soft shadows through every window (sun direction is stylised so all windows get light), plus warm lamps that glow in the evening. Choose Morning, Noon, Golden hour or Evening, and the lamps follow.

### Design studio panel (right side)
| Control | What it changes |
|---|---|
| **Edit** | Whole home or a single room |
| **Room style** | Any of the 16 themes above (furniture, colours and floor for that room) |
| **Wall colour** | 12-colour palette or any custom colour |
| **Wall finish** | Paint, wallpaper stripes, wood panelling, subway tile, marble, limewash plaster, brick |
| **Floor** | Light oak, natural oak, dark walnut, herringbone oak or walnut, white or black marble, polished concrete, grey or white tile |
| **Curtains** | Palette or custom colour |
| **Mood** | Cosy warm, Bright & airy, Moody evening, Cool minimal, Sunset glow |
| **Time of day** | Morning, Noon, Golden hour, Evening |
| **Lamp warmth / brightness** | Slider from 2000 K to 5500 K; 0–200 % brightness |
| **Kitchen units** | Style default or a colour of your choice |
| **Selected wall** | Click any wall; change just that wall's colour or finish, or reset it |
| **Undo / Redo / Reset** | Step through your changes; Reset returns to the current style's defaults |
| **Save / Load** | Keeps your design in this browser |
| **Export / Import** | Download or load a design as a `.json` file to share |
| **Quality** | High, Balanced or Low (fastest) |
| **Cut-away walls** | Lowers walls in dollhouse view for a clearer look inside |
| **Show clearance zones** | Draws furniture footprints and door and window zones |
| **Show FPS** | Frame-rate counter |

Your last design is also restored automatically when you reopen the page in the same browser.

### Performance
Furniture is merged per room, shadows are only recalculated when something changes, wall pieces use few draw calls, and the render resolution adapts to your frame rate. Use the **Quality** dropdown if it feels slow. Tested only in a software-rendered browser (about 30 fps there); real-GPU performance has not been measured.

## Files

| File | Purpose |
|---|---|
| `bto_tour.html` | The whole app |
| `unit205_floorplan.json` | Extracted floorplan data (reference) |
| `PROJECT_NOTES.md` | What was built, assumptions, testing, ideas |
| `CLAUDE.md` | Pointer so a fresh Claude session reads the notes |

The HDB brochure PDF is not included in the repository.

## Customising

All data sits at the top of `bto_tour.html`:
- Room sizes, walls, doors, windows: `FP`, `RECT`, `WALLS`, `OPEN`, `DOORS`
- Colours and materials per style: `PAL`, `STYLE_DEF` (room defaults); add a theme by adding entries to `PAL`, `STYLE_DEF`, `ARCH` (which of 5 furniture shape families it borrows), `STY` (corner radius and optional flags) and `STYLE_GROUPS` / `STYLE_NAME`
- Floors and finishes: `FLOORS`, `FINISHES`
- Furniture positions: the room builders (`roomLiving`, `roomKitchen`, `roomBed`, …), in metres
- Tour path: `TP`

For debugging, open the browser console: `BTO.validate()` checks for blocked doors and windows, furniture overlaps and tour collisions.

## Deploying

The app is static, so GitHub Pages works: **Settings → Pages → Deploy from a branch → `main` / root**. It will then be served at `https://<user>.github.io/<repo>/bto_tour.html`. Rename the file to `index.html` for a shorter link.
