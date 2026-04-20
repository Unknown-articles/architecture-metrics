### Architecture Smell Detector

A single-page browser tool that analyses JavaScript/TypeScript projects for architecture smells. Upload a project folder, and the tool builds a dependency graph and runs a suite of detectors — no build step, no server required.

🌐 **Access it online:** https://unknown-articles.github.io/architecture-metrics/  
Or open `index.html` directly in any modern browser.

---

## Features

- Zero dependencies to install — runs entirely in the browser via ES modules and D3.js (loaded from CDN)
- Interactive dependency graph — force-directed visualization with color-coded smell highlighting
- Six architecture smell detectors (see below)
- Configurable thresholds — all numeric limits are editable via the settings modal and persisted to `localStorage`
- Optional commit history analysis — upload a `commits.txt` alongside your project to enable hotspot detection

---

## Getting Started

1. Clone or download this repository  
   **OR** simply use the hosted version: https://unknown-articles.github.io/architecture-metrics/
2. Open `index.html` in a browser (no server needed)
3. Click **Select Folder** and choose the root of a JS/TS project
4. Optionally include a `commits.txt` in the project root for hotspot analysis (see *Commit History*)
5. Explore the results across the smell tabs and the dependency graph

---

## Architecture Smells

| Tab | Color | Description |
|-----|------|-------------|
| ⟳ Cyclic Dependency | Red | Files that form import cycles, detected via Tarjan's SCC algorithm |
| ◎ Hub-Like Dependency | Orange | Files with high fan-in AND fan-out — overly central connectors |
| ⊕ God Component | Teal | Files that are too large, have too many functions, or export too much |
| ⇄ Chatty Component | Yellow | Files that import excessive named symbols from their dependencies |
| 🔥 Hotspot | Coral | Files that are both large and change frequently |
| ⬡ Arch Hotspot | Magenta | Files with high change frequency + high dependency centrality + large size |

> ⚠️ **Hotspot** and **Arch Hotspot** require a `commits.txt` file (see below).

---

## Configurable Thresholds

Click ⚙ **Configure Thresholds** on the upload screen to open the settings modal. All numeric thresholds can be adjusted per smell:

| Smell | Key thresholds |
|------|----------------|
| Hub | Minimum fan-in, fan-out, and total connections |
| God Component | LOC, function count, export count, import count; minimum score to flag |
| Chatty Component | Total named imports, max imports from one dependency; minimum score to flag |
| Hotspot | Commit count, LOC; minimum score to flag |
| Arch Hotspot | Commit count, centrality, LOC; minimum score to flag |

Changes are saved to `localStorage` and applied on the next analysis. Use **↺ Restore Defaults** to reset all values.

---

## Commit History

To enable hotspot analysis, generate a `commits.txt` file at the root of your project:

```bash
git log --pretty=format:"%H %ai %an" --numstat > commits.txt
