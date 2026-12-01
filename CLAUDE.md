# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is an intelligent educational textbook on fluid power systems (HVAC, vacuum, compressed air, cooling water, dust collection, hydraulics, pumping, fans) built with MkDocs Material theme. The course integrates AI, advanced controls, and data collection concepts for technicians.

**Live site:** https://dmccreary.github.io/fluid-power-systems/

## Build Commands

```bash
# Local development server at http://localhost:8000
mkdocs serve

# Build static site to 'site/' directory
mkdocs build
```

This site also builds with [Zensical](https://github.com/zensical/zensical)
(`zensical build`/`zensical serve`, from a separate `zensical` conda env --
its `pymdown-extensions` requirement conflicts with mkdocs-material's pin).
Deployment is automatic via GitHub Actions (`.github/workflows/docs.yml`,
running `zensical build`) on every push to `main` -- there is no manual
`mkdocs gh-deploy` step anymore.

## Environment Setup

```bash
conda create -n mkdocs python=3
conda activate mkdocs
pip install mkdocs "mkdocs-material[imaging]"

# macOS only - for social card image generation
brew install cairo freetype libffi libjpeg libpng zlib
export DYLD_FALLBACK_LIBRARY_PATH=/opt/homebrew/lib
```

## Project Structure

- `docs/` - All content (chapters, simulations, glossary, prompts)
- `docs/chapters/` - 12 chapters (01-intro through 12-safety), each with an `index.md`
- `docs/sims/` - Interactive MicroSims using p5.js and vis.js
- `docs/prompts/` - AI prompt templates used to generate content
- `src/csv-to-jason/` - Python script to convert concept CSV to vis.js JSON format
- `mkdocs.yml` - Site configuration, navigation, and theme settings

## Key Conventions

- Chapter directories use numerical prefixes (`01-`, `02-`, etc.) for navigation ordering
- Each chapter contains an `index.md` file
- MicroSims are self-contained HTML/JS in `docs/sims/` subdirectories
- Learning graph data: CSV source → `csv-to-json.py` → JSON for vis.js visualization

## Learning Graph Data Pipeline

```bash
cd src/csv-to-jason
python csv-to-json.py
# Converts fluid-power-systems.csv → fluid-power-systems.json
```

CSV format: `ConceptID, ConceptLabel, TaxonomyID, Dependencies` (pipe-separated dependency IDs)

## MicroSim Libraries

- **p5.js** - Interactive simulations (e.g., Pascal's Law demo)
- **vis.js** - Network graph visualization (learning graph viewer)
