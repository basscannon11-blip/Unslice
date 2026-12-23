# UnSlice

**Lost the STL but still have the G-code? UnSlice recovers the model.**

UnSlice turns 3D-printer G-code back into an STL you can open, edit, and
re-slice. It is a single HTML file: no install, no account, no upload.
Your file never leaves your device — everything runs locally in your
browser, and it works fully offline.

Free for everyone, always. MIT licensed.

## Use it

1. Open `index.html` in any modern browser (phone works too), or use the
   hosted version if one is linked from this repo.
2. Pick or drop your `.gcode` file (`.bgcode` and `.3mf` also supported).
3. Wait for the preview, check the dimensions, then tap
   **Download recovered STL**.

Want to try it first? Run the included `test-model.gcode` through it.

## How it works

UnSlice reads the slicer config embedded in the G-code comments (layer
height, extrusion widths per feature), drops support/skirt/brim moves,
stamps every remaining extrusion bead into a voxel grid, flood-fills
enclosed voids so infill cavities become solid, then extracts a
watertight mesh with marching cubes.

## Measured accuracy

Test model: 63.27 × 40 × 18 mm part with a Ø8.0 through-hole, pocket,
cantilever arm (supports on), and a 35° slope. Sliced in PrusaSlicer,
0.2 mm layers, 15% grid infill.

| Metric | Original | Recovered | Error |
|---|---|---|---|
| Bounding box X | 63.271 mm | 63.2 mm | 0.071 mm |
| Bounding box Y | 40.0 mm | 40.0 mm | 0 |
| Bounding box Z | 18.0 mm | 18.0 mm | 0 |
| Volume | 26,365 mm³ | 26,364 mm³ | ~0.0% |
| Ø8 hole | 8.0 mm | 8.0 mm | 0 |
| Surface distance (mean / p95) | — | — | 0.135 / 0.262 mm |

Phone recovery of the same model: 63.15 × 40.05 × 18.00 mm, volume
within +0.8%.

## Supported slicers

G-code from **PrusaSlicer, OrcaSlicer, Bambu Studio, and Cura**,
including `.bgcode` (binary G-code) and `.3mf` files containing G-code.
Support material, skirt, and brim are detected and removed.

## Honest limits

- Fine surface detail below the layer height / extrusion width is gone
  for good — the G-code never contained it.
- Internal infill structure is recovered as solid, not as the original
  infill pattern.
- Original model origin/placement on the bed is not recoverable in
  general; the recovered part is aligned to its bounding box.

## Privacy

No server, no upload, no tracking, no network calls. Open the file,
disconnect from the internet, it still works. Your models stay yours.

## License

MIT — use it, fork it, sell prints made with it, build on it. Keep the
copyright notice. See [LICENSE](LICENSE).

## How this was built

Yes, I coded this with AI. I figured the rest out on my own beforehand — the problem, the approach, the accuracy testing, and whether it actually worked. The AI wrote code; I directed it, tested it against real slicer output, and verified the numbers above. Chain of custody matters: I can explain every step of how this tool works, end to end.
