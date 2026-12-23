# Fork no oficial / Unofficial fork

> **English summary:** This repository (`StMr-GG/rustyfiles`) is a personal,
> unofficial fork of [`gelenmedya/rustyfiles`](https://github.com/gelenmedya/rustyfiles)
> by Özer Güzel (@gelenmedya). It is **not** the original project and is not
> affiliated with or endorsed by the original author. Almost everything here
> is the original author's work under the MIT license. The fork's only change
> so far is commit `6eaec75` ("Add left and top dock edges"). See below for
> the full details in Spanish.

Este repositorio es un **fork personal y no oficial**. No es el proyecto
original, no está afiliado a su autor y no distribuye versiones oficiales.

## Proyecto original

| | |
|---|---|
| Repositorio upstream | <https://github.com/gelenmedya/rustyfiles> |
| Autor original | Özer Güzel (@gelenmedya) |
| Licencia | MIT — ver [`LICENSE`](LICENSE). El aviso `Copyright (c) 2026 Özer Güzel (gelenmedya)` se mantiene **sin cambios**, como exige la licencia; no se le atribuye este fork a StMr-GG. |
| Nombre y marca | "rustyfiles" es el nombre del proyecto original. Este fork lo conserva solo porque es un fork del mismo código (y la intención es aportar ese cambio aguas arriba), no para hacerse pasar por el original. |

Casi todo lo que contiene este repositorio — el código, este README (y sus
traducciones), las imágenes de `docs/readme/`, los temas, los instaladores y
los enlaces de descarga y patrocinio — es el trabajo del autor original.

A propósito, este fork **no** cambia:

- `LICENSE` — el copyright original queda intacto (requisito de la MIT).
- `.github/FUNDING.yml` y `.github/CODEOWNERS` — los sponsors y la revisión
  siguen apuntando a @gelenmedya / Özer Güzel, no a este fork.
- Los badges y enlaces de descarga del README — apuntan a las releases
  oficiales de `gelenmedya/rustyfiles`. Este fork no publica binarios.
- El nombre del paquete/carpeta (`Cargo.toml`, `crates/rf-app`, etc.) —
  renombrarlo rompería actualizaciones e impediría sincronizar con upstream.

Y, como dice el propio README original ("copies of this repository under
other accounts are not mine"), **no descargues binarios de este fork como si
fueran oficiales**: no hay releases propias y nada acá está firmado por el
autor original.

## Qué cambia en este fork

Un solo commit sobre el punto de fork `48f83e5` ("rustyfiles 1.3.3",
2026-12-22), en la rama `dock-4edge`:

- **`6eaec75` — "Add left and top dock edges"** (+422 / −48, 11 archivos):
  generaliza `DockEdge` a Bottom/Right/Left/Top en layout, geometría y
  código de Win-API (posición de banda, lateral de la barra de tareas,
  clearance del panel, bordes, dirección de deslizamiento y detección de
  auto-hide). Archivos: `crates/rf-app/src/dock/{band_backdrop,host,sys_menu,tray_strip}.rs`,
  `crates/rf-shellguard/src/tbwork.rs` y
  `crates/rf-win/src/dock/{band_backdrop,layout,panel,system,thin,zoomwatch}.rs`.

  Estado según el mensaje del commit: `rf-win`/`rf-shellguard` son solo
  Windows y **no se pudieron compilar** en el entorno de desarrollo (Linux);
  la geometría está cubierta por los tests de `layout.rs`, pero el build
  completo y el comportamiento en escritorio **no fueron verificados**.
  Hay que probarlo en Windows antes de darlo por bueno.

En la rama `dock-4edge-docs` hay además notas de continuación de ese trabajo
(`docs/dock-4edge/`); no forman parte del código del proyecto.

## Metadatos del repositorio en GitHub

GitHub ya marca este repo como fork ("forked from gelenmedya/rustyfiles").
Para que no se confunda en la portada, la descripción del repo se cambió a
"Fork no oficial de rustyfiles (@gelenmedya …)" y se quitó la homepage
`https://rustyfiles.com` (sitio oficial del proyecto original).

## Para usar el proyecto original o contribuir

- Descargar la versión oficial: <https://github.com/gelenmedya/rustyfiles/releases>
- Sitio oficial: <https://rustyfiles.com>
- Contribuir: lo correcto es un pull request contra `gelenmedya/rustyfiles`
  (ver su `CONTRIBUTING.md`), no contra este fork.
