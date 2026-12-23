# Skill: bordes de dock Left/Top y mantenimiento del fork en rustyfiles

Reutilizable cuando: se añada otro borde de dock, se corrija la geometría de un borde, o se
rebasee el cambio de 4 bordes sobre una nueva release de `gelenmedya/rustyfiles`.

El repo original solo soportaba Bottom/Right. El cambio generaliza `DockEdge` a
`{ Bottom, Right, Left, Top }` preservando la corrección física de cada borde (posición de la
banda, borde de la taskbar, clearance del panel, borde sólido, dirección del slide, auto-hide).

## Arquitectura y decisión de diseño (clave para no romper nada)

- `DockEdge` vive en `crates/rf-shellguard/src/tbwork.rs` (deriva `Copy, Default`). `Bottom` es
  el default. Tiene `pub fn opposite` (Right<->Left, Bottom<->Bottom, Top<->Top).
- En `crates/rf-win/src/dock/layout.rs`, `edge_axes`/`edge_axes_back` son **permutaciones propias
  inversas** (idempotentes) que llevan coords de pantalla al "espacio lógico" del borde Bottom:
  - `Bottom` = identidad.
  - `Right | Left` = `Rect::new(r.top, r.left, r.bottom, r.right)` (la MISMA transposición).
  - `Top` = `Rect::new(r.right, r.bottom, r.left, r.top)`.
- **Por diseño, `Left` NO es una permutación distinta de `Right`**: un dock a la izquierda es el
  **espejo horizontal** de uno a la derecha sobre la línea central del monitor. Por eso `edge_axes`
  trata `Left` como `Right`, y el host aplica `mirror_x` (en `geo_for`) al layout ya terminado
  cuando `edge == Left`. Esto mantiene `Bottom`/`Right`/`Top` **byte a byte** y deja `edge_axes`
  como permutación pura (su propia inversa).
- `mirror_x(rect, cx) = Rect::new(2*cx - rect.right, rect.top, 2*cx - rect.left, rect.bottom)`
  (espejo sobre `x = cx`; el eje Y queda igual). `mirror_y` equivalente no se necesitó.

Consecuencia importante: en cualquier sitio que use `edge_axes` SIN el espejo del host (p.ej.
`zoomwatch`), un dock izquierdo cae en el **borde lógico superior**, no en el inferior. Hay que
mirror antes o comparar la cara correcta.

## Checklist de corrección física por borde (las trampas)

Al añadir brazos `Top`/`Left` a un `match` exhaustivo sobre `DockEdge`:
- **Funciones en espacio rotado** (`morph_rect`, gradientes, `inset_start_rect`, recorte/clip
  progresivo): un duplicado literal del brazo de `Right`/`Bottom` suele ser correcto.
- **Funciones físicas** (NO rotadas): el brazo `Left`/`Top` debe escribirse con geometría real:
  - `band_rect`: Top reserva el borde superior; Left reserva el borde izquierdo de verdad.
  - `system.rs` `bar_data` `d.uEdge`: Top -> `ABE_TOP`, Left -> `ABE_LEFT` (no `ABE_BOTTOM`/`ABE_RIGHT`).
  - `untrim_autohidden`: corte Top = `asked.top - got.top`, Left = `asked.left - got.left`; el
    `Rect` final usa `asked.top` / `asked.left` respectivamente.
  - `panel.rs` `clear_of_islands`: Top mueve el panel **hacia abajo** (`o.bottom + gap`, fold
    `i32::max`, `.min(work.bottom - 1)`); Left lo mueve **a la derecha** (`o.right + gap`, fold
    `i32::max`, `.min(work.right - 1)`). No copiar invertido los brazos de Bottom/Right.
  - `band_backdrop.rs` `render_solid_pixels_themed` (tema sólido): borde Top va en la **última
    fila** (`pixels[(height-1)*width ..]`), borde Left en la **última columna**
    (`pixels[y*width + width - 1]`). No en el borde superior/izquierdo.
  - `tray_strip.rs`: los chequeos `== DockEdge::Right` que significan "es borde vertical" deben
    pasar a `edge != DockEdge::Bottom` (un dock Left también es vertical).
- **`zoomwatch.rs` (auto-hide / thin cuando hay ventana acoplada debajo de la banda):**
  - `Edge.work_bottom` debe ser por borde: Bottom->`rcWork.bottom`, Top->`rcWork.top`,
    Right->`rcWork.right`, **Left->`2*cx - rcWork.left`** (espejo de la arista izquierda sobre el
    centro del monitor `cx = (rcMonitor.left + rcMonitor.right)/2`).
  - `Edge` lleva `mirror_x: Option<i32>`; `is_docked` hace `mirror_x(raw, cx)` para `Left` antes
    de `edge_axes` (igual que el host), para reusar el test "docked under" del borde inferior.
  - `thin.rs` `docked_under`: la superposición a lo largo del eje debe ser por intervalos
    (`min`/`max`), porque el transpone de `Top` **invierte** left/right del glass. Para Bottom/Right
    es idéntico al original.

## Mantenimiento basado en release (release-pin) — lo preferido

No seguir `main` (se mueve; `host.rs` ya divergía entre `main` y `v1.3.3`). Fijar una tag estable:

1. Base: tag **`v1.3.3`** (commit `48f83e57`). `v1.3.4-beta.1` es la más nueva si se quiere beta.
2. Aplicar el delta: `git apply dock-4edge-v1.3.3.patch` sobre un checkout limpio de `v1.3.3`
   (verificado: aplica limpio, sin rejects).
3. **Reaplicar en una release nueva** (`v1.4.0`): clonar la tag, `git apply` el patch. El único
   hotspot conocido de reject es **`crates/rf-app/src/dock/host.rs`** (el archivo más tocado y el
   que más se mueve entre releases). Patrón de divergencia: en algunas releases `area_of` está
   **inlineado** (sin helper `secondary_area`); ahí el fix es UNA línea dentro de la rama `else` de
   `area_of`:
   `let edge = self.prefs.position;`  ->  `let edge = dock.edge;`
   (un dock secundario debe usar su propio `dock.edge`, no la posición del home).
   Rehacer solo el/los hunk(s) reject, regenerar `git diff HEAD > dock-4edge-vN.M.P.patch` y retirar
   el anterior.
4. `cargo test -p rf-win` para los tests puramente aritméticos de `layout.rs` (corren en cualquier
   SO); `thin.rs`/`zoomwatch.rs` son Windows-only y corren en Windows/local.

## Build — Windows x64 (sin Mac, sin ARM)

Prerrequisitos en Windows x64 nativo: Rust stable (`rustup`), VS 2022 Build Tools con carga
**MSVC** + Windows SDK, Git. El host ya es `x86_64-pc-windows-msvc`, así que **no** es cross-compile:

```
cargo build --release --locked -p rf-app -p rf-dialog
```

Solo añadir `--target x86_64-pc-windows-msvc` si se compila desde otro SO. **No** compilar
`aarch64-pc-windows-msvc` ni macOS.

Probar en Windows (nunca con la config real del usuario):
```
RUSTYFILES_CONFIG_DIR=<carpeta vacia> RUSTYFILES_MULTI_INSTANCE=1 rustyfiles.exe --dock
```
En Ajustes -> Dock, posición = Derecha; con dos monitores, el dock del secundario debe aparecer a
la **izquierda**.

## Higiene de PR (AGENTS.md del repo)

- Un solo cambio lógico por PR.
- **Nunca** `cargo fmt`; no reformatear líneas sin tocar.
- Título <= 72 chars, inglés, orientado al usuario (p.ej. `Add left and top dock edges`).
- Mantener fuera del PR: notas/planes/skills (este archivo, el `.patch`, cualquier `*.es.md`).
- Añadir tests para la lógica rompible (geometría `edge_axes`/`mirror_x` en `layout.rs`).
- En el cuerpo del PR: enlazar el issue y declarar qué **no** se probó.

## Artefactos en el workspace

- **Remoto GitHub (subido 2026-12-23):** fork público https://github.com/StMr-GG/rustyfiles con la
  rama `dock-4edge` (commit `6eaec75`, autor StMr-GG) sobre la historia upstream completa de `v1.3.3`.
  Ojo: los forks de repos públicos en GitHub **no pueden hacerse privados**.
- `rustyfiles-v1.3.3/` — árbol de la release `v1.3.3` ya con los 4 bordes (entregable; 11 archivos,
  +422/-48). Es de aquí de donde se generó el patch.
- `dock-4edge-v1.3.3.patch` — delta portátil contra la tag `v1.3.3` (aplica limpio a un checkout
  fresco). Este es el artefacto que se mantiene y se reaplica por release.
- Este skill (`skills/rustyfiles-dock-edges.md`) — conocimiento reutilizable.

## Qué NO se verificó (decirlo en el PR)

- El crate no compila en Linux (rf-win/rf-shellguard son Windows-only; usan el crate `windows` sin
  `cfg` que permita Linux). Verificado solo a nivel de código: el patch aplica limpio y los símbolos
  clave existen (`DockEdge::Left/Top`, `opposite`, `mirror_x`, uso de `dock.edge`, sin `secondary_area`
  colgando).
- `host.rs` sobre `v1.3.3` se portó con `git apply` de alto fuzz + 1 línea manual: requiere un
  **build + test real en Windows** antes de soltar.
- Corrección física fina en hardware (slide, auto-hide con ventana maximizada/acoplada en Left/Top)
  está razonada pero no ejercida aquí.
