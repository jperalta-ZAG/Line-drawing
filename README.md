# Line Drawing Engineering Layout Tool

This repository contains the extracted React + TypeScript + Vite tool described in `ARCHITECTURE.md`. It generates orthogonal serpentine wire circuits inside a rectangular part boundary while routing around a Field of View (FoV) region.

## Project focus

- Geometry correctness over visual decoration.
- All internal geometry uses millimeters (mm).
- Wire paths are orthogonal: horizontal and vertical SVG segments only.
- Horizontal return paths stay outside the FoV and inside the part boundary; vertical runs may cross the FoV.
- Geometry logic is isolated in `src/geometry/engine.ts`; React/SVG rendering lives under `src/components/`.

## Features

- Interactive SVG plotting for part dimensions, FoV, generated circuits, and terminal points.
- Sidebar-driven parameter editing with deterministic layout regeneration.
- P1/P2 point selection and dragging using standard DOM pointer events.
- Multi-circuit serpentine generation with calculated wire lengths.
- Validation for geometry constraints and terminal placement.
- Export to SVG and DXF.

## Setup

Install dependencies:

```bash
npm ci
```

Start the development server:

```bash
npm run dev
```

Run tests:

```bash
npm test
```

Run lint checks:

```bash
npm run lint
```

Build for production:

```bash
npm run build
```

## Usage

1. Modify parameters in the sidebar to define part, FoV, clearances, and circuit constraints.
2. Click **Select P1** and click inside the part boundary to place the start terminal.
3. Click **Select P2** and click inside the part boundary to place the end terminal.
4. Click **Generate Circuit** to calculate the layout.
5. Drag P1 or P2 to regenerate the circuit dynamically when the updated geometry is valid.
6. Export the generated result as SVG or DXF.

## Deployment

The extracted project includes GitHub Actions workflows under `.github/workflows/` for GitHub Pages deployment. The Vite configuration uses a relative base path so built assets work from a Pages subdirectory.
