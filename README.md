# Hi, I'm `1erase`
Building lightweight, zero-bloat open-source tools across **3D/CAD Parametric Modeling**, **Remote Sensing GIS (GF-7)**, **xAI Grok AI Spatial Workflows**, and **Privacy-First Web Utilities**.
## Featured Open-Source Projects
### 3D Spatial Modeling, GIS & xAI Grok Pipeline
A cohesive, zero-dependency toolchain from satellite stereo DSM & parametric CAD to browser 3D inspection and Grok-assisted spatial QA:
|Project|Focus|Stack|Live / Repo|
|---|---|---|---|
|[**grok-geo-inspector**](https://github.com/1erase/grok-geo-inspector)|Hybrid deterministic GeoJSON geometry QA + **xAI Grok API** reasoning & spatial Q&A CLI|Python, xAI Grok API|[Repository](https://github.com/1erase/grok-geo-inspector)|
|[**gf7-white-model**](https://github.com/1erase/gf7-white-model)|LOD1 3D building white-model extraction from Gaofen-7 (GF-7) stereo DSM/DTM rasters|Python, GIS, GeoJSON/OBJ/DXF|[Repository](https://github.com/1erase/gf7-white-model)|
|[**cad-rapid-modeling**](https://github.com/1erase/cad-rapid-modeling)|Parametric 3D CAD massing & building modeling CLI with built-in watertight mesh QA|Python, OBJ/STL/DXF/OpenSCAD|[Repository](https://github.com/1erase/cad-rapid-modeling)|
|[**geo3d-quick-viewer**](https://github.com/1erase/geo3d-quick-viewer)|Client-side browser viewer for `.glb`/`.obj`/`.stl` meshes & auto-extruded 3D GeoJSON buildings|Three.js, WebGL, HTML/JS|[Live Demo](https://1erase.github.io/geo3d-quick-viewer/)|
### Developer & Privacy Utilities
|Project|Focus|Stack|Live / Repo|
|---|---|---|---|
|[**doctidy-cli**](https://github.com/1erase/doctidy-cli)|CLI for normalizing Excel (`.xlsx`) styling & cleaning Markdown formatting safely|Python, openpyxl|[Repository](https://github.com/1erase/doctidy-cli)|
|[**devkit-lite**](https://github.com/1erase/devkit-lite)|Offline-first browser dev toolbox (JSON Diff, Regex, Timestamp, Codec/SHA, Cron)|Vanilla JS, Web Crypto|[Live Demo](https://1erase.github.io/devkit-lite/)|
|[**cf-mail-studio**](https://github.com/1erase/cf-mail-studio)|Zero-backend Cloudflare Email Routing (Catch-all) alias generator & leak tracker|Vanilla JS, localStorage|[Live Demo](https://1erase.github.io/cf-mail-studio/)|
## Engineering Principles
- **Zero-bloat & deterministic first**: Prefer Python stdlib and vanilla web APIs where practical, pairing deterministic validation with LLM reasoning.
- **Privacy by default**: Client-side web apps keep user data strictly local in the browser without backend tracking.
- **Reproducible workflows**: Every CLI ships with unit tests, sample datasets, and automated GitHub Actions CI.
