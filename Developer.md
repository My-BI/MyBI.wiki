# Developer guide

MyBI is built on a small set of composable ideas.

## Architecture
- **Shell** — one global workbench: a left activity rail, an optional left panel, the
  centre, and an optional right dock. Every area and plugin composes these same
  regions instead of building their own chrome.
- **Blocks & the event bus** — features (Data, Canvas, Charts, AI…) are blocks that
  talk only through a typed pub/sub event bus; they never import each other's
  internals.
- **Areas** — each built-in area declares the shell regions it uses in one registry.

## Plugins
Plugins extend MyBI without forking it. They are **signed** artifacts, run in a
sandboxed iframe, and contribute surfaces / right-rail panels through the same
contribution system the built-in areas use. The detail page is plain structured text
plus toggles — a plugin can't inject arbitrary UI into the host.

## Colour palettes
A palette is a shareable GIMP `.gpl` file: plain swatches build the chart series, and
swatches named with a mode + role (e.g. `Dark Accent`, `Light Surface`) fill the
per-mode app-theme token sets. Publish one by adding a repo with the `colour-palette`
topic and a `.gpl` release.

## Building locally
Front end is React + Vite + TypeScript; the host is Rust (Tauri). Verify with
`tsc --noEmit`, the test suite, and a production build before shipping.
