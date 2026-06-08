# Understanding MyBI

A quick tour of the ideas that make MyBI work.

## Projects, dashboards & data
A **project** is a workspace. It holds one or more **dashboards** and the **datasets**
they use. Datasets are imported copies — your original files are never modified.

## The Calc Engine — one source for every number
This is the heart of MyBI. Every figure on a dashboard is resolved by a **single Calc
Engine**: it compiles each request to one canonical query, resolves your measures, and
joins tables along the relationships in your model. Charts never compute their own totals,
so the same number reads identically in every visual — **checked, never assumed**.

## Block-first
MyBI is assembled from focused **blocks** — Importer, Semantic model, Calc Engine,
Charts, Canvas and Analytics. Each does one job well and talks to the others through a
shared event bus, so the app stays small and every part is replaceable.

## The canvas
Dashboards are built on a fixed 16:10 page. Cards are placed freely, snap to a grid, and
keep their exact position when published. The **page builder** adds optional header /
footer / nav bars you author by dragging elements onto them.

## Analytics & maps
Beyond charts, the **Analytics** tools surface trends, forecasts, anomalies and
clustering, and **map charts** answer geospatial questions — turning raw rows into
intelligence, not just pictures.

## Colour palettes
A palette recolours your **charts** and the **app chrome**. Install one from the
marketplace, then open its **Settings** to choose independently whether it applies to
buttons/accents and/or charts, and to pick a specific accent colour.

## The assistant
The optional AI assistant can only do what you switch on, and it can't read a dataset's
values without a per-dataset, user-approved access key — the host enforces this, not the
model. See the **[API reference](API)** and the in-app **AI API map**.
