# Fluid Power Systems

[![MkDocs](https://img.shields.io/badge/Made%20with-MkDocs-526CFE?logo=materialformkdocs)](https://www.mkdocs.org/)
[![Material for MkDocs](https://img.shields.io/badge/Material%20for%20MkDocs-526CFE?logo=materialformkdocs)](https://squidfunk.github.io/mkdocs-material/)
[![Zensical](https://img.shields.io/badge/Also%20builds%20with-Zensical-1a1a2e)](https://zensical.org)
[![GitHub Pages](https://img.shields.io/badge/View%20on-GitHub%20Pages-blue?logo=github)](https://dmccreary.github.io/fluid-power-systems/)
[![GitHub](https://img.shields.io/badge/GitHub-dmccreary%2Ffluid--power--systems-blue?logo=github)](https://github.com/dmccreary/fluid-power-systems)
[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
[![p5.js](https://img.shields.io/badge/p5.js-ED225D?logo=p5.js&logoColor=white)](https://p5js.org/)
[![vis-network](https://img.shields.io/badge/vis--network-blue?logo=javascript)](https://visjs.org/)
[![Claude Code](https://img.shields.io/badge/Built%20with-Claude%20Code-DA7857?logo=anthropic)](https://claude.ai/code)

## View the Live Site

Visit the interactive textbook at: [https://dmccreary.github.io/fluid-power-systems/](https://dmccreary.github.io/fluid-power-systems/)

## Overview

This is an interactive, AI-generated intelligent textbook on **Fluid Power Systems** designed for technicians working with HVAC, vacuum, compressed air, cooling water, dust collection, hydraulics, pumping, and fan systems. Built using MkDocs with the Material theme (this project also builds with [Zensical](https://zensical.org), the Rust-based successor to MkDocs from the same team), the textbook integrates learning graphs, concept dependencies, interactive MicroSims (p5.js simulations), and AI-assisted content generation.

The course equips technicians with skills to install, maintain, and optimize fluid power systems while leveraging artificial intelligence (AI), advanced controls, data collection, and software tools. Students progress through all six levels of Bloom's Taxonomy, developing cognitive skills from basic recall to complex creation of optimized systems.

Through hands-on labs, software simulations, and real-world scenarios, students prepare for roles in smart, eco-conscious industries where AI-driven monitoring and predictive maintenance are becoming standard practice.

## Site Status and Metrics

| Metric | Count |
|--------|-------|
| Concepts in Learning Graph | 199 |
| Chapters | 12 |
| Markdown Files | 35 |
| Total Words | ~19,500 |
| MicroSims | 2 |
| Glossary Terms | 103 |
| References | 9 |
| Images | 5 |

## Getting Started

### Clone the Repository

```bash
git clone https://github.com/dmccreary/fluid-power-systems.git
cd fluid-power-systems
```

### Install Dependencies

This project uses MkDocs with the Material theme. Set up a conda environment:

```bash
conda create -n mkdocs python=3
conda activate mkdocs
pip install mkdocs "mkdocs-material[imaging]"   # the established builder
pip install zensical                            # the new one
```

On macOS, for social card image generation:

```bash
brew install cairo freetype libffi libjpeg libpng zlib
export DYLD_FALLBACK_LIBRARY_PATH=/opt/homebrew/lib
```

### Build and Serve Locally

Build the static site:

```bash
mkdocs build
# or: zensical build -s
```

Serve locally for development (with live reload):

```bash
mkdocs serve
# or: zensical serve
```

Open your browser to `http://localhost:8000`

### Deploy to GitHub Pages

This site builds and deploys automatically via GitHub Actions
(`.github/workflows/docs.yml`) on every push to `main`, using
[Zensical](https://github.com/zensical/zensical), the Rust-based successor to
MkDocs from the Material for MkDocs team. No manual `mkdocs gh-deploy` step is
needed.

## Repository Structure

```
fluid-power-systems/
├── docs/                          # MkDocs documentation source
│   ├── chapters/                  # 12 chapter directories (01-intro through 12-safety)
│   │   ├── 01-intro/
│   │   │   └── index.md          # Chapter content
│   │   └── ...
│   ├── sims/                      # Interactive MicroSims
│   │   ├── learning-graph/        # vis-network concept graph viewer
│   │   │   ├── graph-viewer.html
│   │   │   └── graph-viewer.js
│   │   └── pascals-law/           # p5.js Pascal's Law demonstration
│   │       ├── main.html
│   │       └── pascals-law.js
│   ├── prompts/                   # AI prompt templates for content generation
│   ├── glossary.md                # 103 ISO 11179-compliant definitions
│   ├── references.md              # Curated references
│   └── license.md                 # License information
├── src/
│   └── csv-to-jason/              # Python script for learning graph conversion
│       ├── csv-to-json.py         # Converts CSV to vis.js JSON format
│       └── fluid-power-systems.csv # Concept dependency data
├── mkdocs.yml                     # MkDocs configuration
└── README.md                      # This file
```

## Learning Graph Data Pipeline

The learning graph visualizes concept dependencies using vis-network:

```bash
cd src/csv-to-jason
python csv-to-json.py
```

CSV format: `ConceptID, ConceptLabel, TaxonomyID, Dependencies` (pipe-separated dependency IDs)

## Reporting Issues

Found a bug, typo, or have a suggestion for improvement? Please report it:

[GitHub Issues](https://github.com/dmccreary/fluid-power-systems/issues)

When reporting issues, please include:

- Description of the problem or suggestion
- Steps to reproduce (for bugs)
- Expected vs actual behavior
- Screenshots (if applicable)
- Browser/environment details (for MicroSims)

## License

This work is licensed under the [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/).

**You are free to:**

- **Share** — copy and redistribute the material in any medium or format
- **Adapt** — remix, transform, and build upon the material

**Under the following terms:**

- **Attribution** — Give appropriate credit with a link to the original
- **NonCommercial** — No commercial use without permission
- **ShareAlike** — Distribute contributions under the same license

See [license.md](docs/license.md) for full details.

## Acknowledgements

This project is built on the shoulders of giants in the open source community:

- **[MkDocs](https://www.mkdocs.org/)** — Static site generator optimized for project documentation
- **[Material for MkDocs](https://squidfunk.github.io/mkdocs-material/)** — Beautiful, responsive theme
- **[Zensical](https://zensical.org)** — the Rust-based successor to MkDocs, built by the Material for MkDocs team, which this project also builds with
- **[p5.js](https://p5js.org/)** — Creative coding library for interactive simulations
- **[vis-network](https://visjs.org/)** — Network visualization library for learning graphs
- **[Python](https://www.python.org/)** — Data processing and CSV-to-JSON conversion
- **[Claude AI](https://claude.ai)** by Anthropic — AI-assisted content generation
- **[GitHub Pages](https://pages.github.com/)** — Free hosting for open source projects

## Contact

**Peter Vinck** — Inflow Corp.

- LinkedIn: [linkedin.com/in/peter-vinck-0b97196](https://www.linkedin.com/in/peter-vinck-0b97196/)

Questions, suggestions, or collaboration opportunities? Feel free to connect on LinkedIn or open an issue on GitHub.
