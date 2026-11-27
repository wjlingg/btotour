# BTO layout project

Interactive 3D tour / interior-design tool for Chencharu Grove 5-room Unit 205 (single file `bto_tour.html`, three.js via CDN).
Read `PROJECT_NOTES.md` first: floorplan assumptions, file structure, features, test procedure, known caveats, next-step ideas. `README.md` is the user-facing feature list.

Working rules from the user:
- Build and test first; **do not `git push` until the user explicitly says so** (commit locally, then ask). Remote: https://github.com/wjlingg/btotour.git (branch `main`; GitHub Pages is live).
- Keep room sizes identical across styles; units are metres; keep ≥0.9 m clearance at doors/windows (run `BTO.validate()` after layout or style changes).
- After changes, update `README.md` and `PROJECT_NOTES.md` so a fresh session knows the state.
- Don't commit the brochure PDF (see `.gitignore`).
