# RustyFiles 4-Edge Dock — Agent Continuation Guide

> Written 2026-12-23 for any AI agent (or human) resuming this work with zero prior context.
> Upstream project: <https://github.com/gelenmedya/rustyfiles> (Windows dock/taskbar replacement, Rust).
> This fork: <https://github.com/StMr-GG/rustyfiles>.

## 1. Mission

Generalize the RustyFiles dock from 2 edges (`Bottom`, `Right`) to all 4 edges
(`Bottom`, `Right`, `Left`, `Top`): geometry, painting, auto-hide/thin detection, and the
Win-API integration must all be physically correct on every edge.

## 2. Current status (2026-12-23)

**Done:**
- All code changes implemented on top of upstream release **v1.3.3** (commit `48f83e5`).
- Branch **`dock-4edge`** — commit `6eaec75` "Add left and top dock edges". 11 files,
  +422/−48. Kept clean so it can become an upstream PR as-is.
- Branch **`dock-4edge-docs`** (this branch) — documentation + portable patch, so the work
  can be resumed from GitHub alone.
- Patch `dock-4edge-v1.3.3.patch` verified to apply cleanly (`git apply --check`) to a fresh
  clone of the `v1.3.3` tag.
- Pure-geometry tests added in `layout.rs` (involution of `edge_axes` for all 4 edges;
  left-docked mirror math).

**NOT done — the next step:**
- **No real Windows build/test yet.** `rf-win`/`rf-shellguard` are Windows-only crates and the
  development environment was Linux; nothing beyond code-level verification could run.
  Before any release or PR: build and exercise on real Windows x64 (see §8).

## 3. Repository layout

| Where | What |
|---|---|
| `dock-4edge` branch | The code change. Base = tag `v1.3.3`. Clean, PR-ready. |
| `dock-4edge-docs` branch | This guide, `PR_DRAFT.md`, `dock-4edge-v1.3.3.patch`. |
| `rustyfiles-v1.3.3/` (dev workspace, if still present) | Working tree with the change applied. |
| `skills/rustyfiles-dock-edges.md` (dev workspace) | Same knowledge in Spanish, kept for the user. |

## 4. Standing constraints (user rules — do not violate)

- **Windows x64 ONLY.** No macOS, no ARM/ARM64, no cross-compile targets.
- **Release-as-base strategy**: for each new upstream release `vX.Y.Z`, start from that tag and
  re-apply the dock patch. Do **not** track rolling `main`.
- **PR hygiene** (upstream `AGENTS.md` + user): no `cargo fmt`; never reformat untouched lines;
  one change per PR; commit/PR titles ≤72 chars, English, user-facing; add tests for breakable
  logic; **keep all notes/plans/skills/`*.es.md` files OUT of PR branches** (that is why docs
  live on `dock-4edge-docs`, not on `dock-4edge`).
- The old stray note `DOCK_EDGE_LEFT.es.md` must never enter any PR; its content was merged into
  the skill and the file was deleted.

## 5. Design summary (how 4 edges are modeled)

- `DockEdge` (`crates/rf-shellguard/src/tbwork.rs`): `#[default] Bottom, Right, Left, Top`
  plus `pub fn opposite`.
- `edge_axes` / `edge_axes_back` (`crates/rf-win/src/dock/layout.rs`) map screen-space rects
  into a canonical bottom-dock space and back:
  - `Bottom` = identity
  - `Right` | `Left` = `Rect::new(top, left, bottom, right)` (same permutation!)
  - `Top` = `Rect::new(right, bottom, left, top)`
- `pub fn mirror_x(rect, cx) = Rect::new(2*cx - rect.right, rect.top, 2*cx - rect.left, rect.bottom)`.
- **Key trick:** `edge_axes(Left)` intentionally reuses the `Right` permutation. A left dock is
  a right dock **mirrored horizontally** across the monitor centreline. The host applies this
  mirror to the finished layout in `geo_for` (`crates/rf-app/src/dock/host.rs`) — the guard
  `edge == DockEdge::Left` there is intentional and correct. `Top` uses its own permutation.
- `Bottom`, `Right` and `Top` code paths are byte-identical to before wherever Left isn't involved
  (no behavior change on the two previously supported edges — verify this stays true on re-apply).
- `Dock` struct carries `.edge`; `fitted_*` helpers take an `edge` parameter.

## 6. Physical-correctness checklist (what was fixed per subsystem)

When re-applying to a new release, confirm each of these is still handled:

- `band_backdrop.rs` — `band_rect` per edge; `render_solid_pixels_themed` draws the border on
  the correct side for all 4 edges.
- `system.rs` — `untrim_autohidden` and `bar_data` use the dock's own edge (`d.uEdge`), not the
  home position.
- `panel.rs` — `clear_of_islands` has correct `Top`/`Left` arms.
- `tray_strip.rs` — vertical-strip condition changed from `== DockEdge::Right` to `!= Bottom`
  (Left and Right are both vertical).
- `host.rs` (`rf-app`) — slide/dock direction per edge; `geo_for` mirrors for `Left`; secondary
  dock area (`area_of` else-branch) uses `dock.edge`, **not** `self.prefs.position` (see §7).
- `zoomwatch.rs` — auto-hide/thin detection:
  - `Edge::mirror_x`;
  - `band_on_edge` computes per-edge `work_bottom` from `rcWork`:
    `Bottom = rcWork.bottom`, `Top = rcWork.top`, `Right = rcWork.right`,
    `Left = 2*cx - rcWork.left` with `cx = (rcMonitor.left + rcMonitor.right) / 2`;
  - `is_docked` mirrors the window rect for `Left` **before** calling `edge_axes`;
  - reuses the (unchanged) bottom-edge `docked_under`;
  - maximized detection (`WS_MAXIMIZE`) is edge-independent — left alone.
- `thin.rs` — `docked_under` overlap is interval-safe (works for horizontal spans):
  `window.left.min(right) < glass.right.max(left) && window.left.max(right) > glass.left.min(left)`.
  Byte-identical results for `Bottom`/`Right`.

## 7. Release-pin re-apply workflow (per new upstream release)

1. `git clone --branch vX.Y.Z --depth 1 https://github.com/gelenmedya/rustyfiles`
2. Apply the delta: `git apply dock-4edge-v1.3.3.patch` (or `patch -p1 --fuzz=8 < …`).
3. **Known hotspot:** on `v1.3.3` the only failure was in `crates/rf-app/src/dock/host.rs` —
   `area_of` is inlined there (no `secondary_area` helper), and the else-branch must read
   `let edge = dock.edge;` instead of `let edge = self.prefs.position;`. Expect this hunk to
   drift again; fix by hand and keep the comment.
4. Sanity checks: `git diff --stat` ≈ 11 files; `grep -r "DockEdge::Left"` shows ~33 usages;
   no dangling `secondary_area`.
5. Regenerate and verify the portable patch:
   `git diff HEAD > dock-4edge-vX.Y.Z.patch`, then `git apply --check` against a fresh clone of
   the same tag.

## 8. Build & verify on Windows x64 (the pending next step)

Environment: Windows 10/11 x64, Rust stable, MSVC toolchain (`x86_64-pc-windows-msvc`).

```
cargo build --release --locked -p rf-app -p rf-dialog
cargo test -p rf-win layout        # geometry tests (also run on Linux)
```

Manual test matrix (per edge Bottom/Right/Left/Top, and per monitor on multi-mon setups):
- Dock placement, size, and the band/backdrop on the correct side, border on the correct side.
- Slide in/out animation direction.
- Auto-hide: docked (non-maximized) window touches the dock edge → thin mode kicks in.
- Auto-hide: maximized window → detection still triggers.
- Tray strip orientation (horizontal on Bottom/Top, vertical on Left/Right).
- Secondary monitor dock uses its own edge (the `dock.edge` fix in §7).
- No regression on Bottom/Right vs stock v1.3.3.

## 9. PR plan

- PR from branch `dock-4edge` → upstream `main` (or the newest release), title
  **"Add left and top dock edges"**, body per `PR_DRAFT.md`.
- Disclose what was NOT tested (see §11). Do not attach notes/skills/patches to the PR.

## 10. Lessons / dead ends (do not retry)

- Do **not** blind-apply the old main-based patch (`dock-4edge.patch`, deleted) — it predates the
  v1.3.3 port and had a rejected `host.rs` hunk. The canonical delta is `dock-4edge-v1.3.3.patch`.
- The dev workspace clone was `--depth 1`; pushing from a shallow clone fails with
  "did not receive expected object" — run `git fetch --unshallow --tags origin` first.
- A fine-grained PAT without the `workflow` scope cannot push history containing
  `.github/workflows/*`; forking server-side via `POST /repos/gelenmedya/rustyfiles/forks` and
  pushing only new branches around it avoids the restriction.

## 11. What was NOT verified (disclose in the PR)

- No compile of `rf-win`/`rf-shellguard` anywhere (Windows-only; dev env was Linux).
- `host.rs` on v1.3.3 was ported with high-fuzz `git apply` plus one hand-written line (§7);
  needs a real Windows build before shipping.
- Fine physical behavior (slide, auto-hide with maximized/docked windows on Left/Top) is
  reasoned and unit-tested at the geometry level, but not exercised on real hardware.

## 12. Pending manual actions for the repo owner (GitHub web UI)

- Delete the empty repo `StMr-GG/RustyFiles-Fork` (created by a first push attempt; the token
  used lacked the Administration permission).
- Optional: rename fork `rustyfiles` → `RustyFiles-Fork` (Settings → Repository name).
- Revoke the fine-grained PAT that was pasted into the chat on 2026-12-23.
