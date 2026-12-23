# PR draft — upstream (gelenmedya/rustyfiles)

**Branch to PR:** `StMr-GG/rustyfiles:dock-4edge` → upstream `main`
**Title (≤72 chars, user-facing):**

```
Add left and top dock edges
```

**Body draft:**

---

## What

Adds `Left` and `Top` as dock positions, completing 4-edge support (`Bottom`/`Right` keep
their exact previous behavior).

## How

- `DockEdge` gains `Left` and `Top` (plus `opposite`).
- Geometry is normalized through `edge_axes`/`edge_axes_back` into a canonical bottom-dock
  frame. A left dock is handled as a right dock mirrored across the monitor centreline
  (`mirror_x`); a top dock uses its own permutation.
- Physical correctness per edge: band position, backdrop border side, slide direction,
  island clearance, tray-strip orientation, and auto-hide/thin detection for both docked and
  maximized windows (window/glass mirrored for `Left`, glass spans compared as intervals so
  `Top` works).
- Secondary-monitor docks now use their own edge (`dock.edge`) instead of the primary
  position setting.

## Testing

- Added unit tests in `layout.rs`: `edge_axes` is an involution on all four edges; mirroring a
  left-docked window across the centreline satisfies the docked condition.
- **Not verified:** the Windows-only crates (`rf-win`, `rf-shellguard`) were developed in a
  Linux environment and have not been compiled or run on Windows yet — a real build and a
  manual pass over the auto-hide matrix (docked/maximized windows on each edge) are required
  before merge.

---
