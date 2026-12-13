# 1erase
Open-source tools for **3D Parametric CAD Massing**, **Stereo-Photogrammetry GIS Building Extraction**, **Client-Side WebGL Inspection**, and **AI-Assisted Spatial QA**.
## Spatial & Engineering Toolchain
A lightweight, reproducible pipeline connecting elevation rasters and parametric geometry to browser visualization and LLM-assisted quality assurance:
|Repository|Description|Stack|Links|
|---|---|---|---|
|[**gf7-white-model**](https://github.com/1erase/gf7-white-model)|LOD1 3D building white-model extraction from stereo-photogrammetry DSM/DTM ASCII grids|Python (stdlib), GeoJSON/OBJ/DXF|[Repo](https://github.com/1erase/gf7-white-model)|
|[**cad-rapid-modeling**](https://github.com/1erase/cad-rapid-modeling)|Parametric 3D CAD massing & building block generator with strict watertight manifold mesh QA|Python (stdlib), OBJ/STL/DXF/OpenSCAD|[Repo](https://github.com/1erase/cad-rapid-modeling)|
|[**geo3d-quick-viewer**](https://github.com/1erase/geo3d-quick-viewer)|Zero-upload browser 3D inspector for `.glb`/`.obj`/`.stl` meshes and extruded GeoJSON footprints|Three.js, WebGL|[Live Demo](https://1erase.github.io/geo3d-quick-viewer/) · [Repo](https://github.com/1erase/geo3d-quick-viewer)|
|[**grok-geo-inspector**](https://github.com/1erase/grok-geo-inspector)|Hybrid deterministic GeoJSON geometry auditing paired with **xAI Grok API** diagnosis & spatial Q&A|Python (stdlib), xAI Grok API|[Repo](https://github.com/1erase/grok-geo-inspector)|
|[**doctidy-cli**](https://github.com/1erase/doctidy-cli)|Non-destructive CLI for normalizing Excel (`.xlsx`) engineering reports and Markdown deliverables|Python, openpyxl|[Repo](https://github.com/1erase/doctidy-cli)|
## Design Principles
- **Deterministic geometry first**: Exact manifold, volume, area, and coordinate checks run locally before export or LLM reasoning.
- **Zero-bloat dependencies**: Core spatial CLIs run on the Python standard library (>= 3.10) with automated test suites across Python 3.10–3.13.
- **Local-first privacy**: Browser inspection tools parse meshes and GeoJSON entirely client-side without server uploads.
