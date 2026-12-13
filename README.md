# DDF Funders Network Demo

An exact static copy of the two publicly served artifacts requested for this classroom demo:

- `index.html`: https://ddf-constellation.vercel.app/
- `how-claude-built-this.html`: https://ddf-constellation.vercel.app/how-claude-built-this.html

Both HTML files are copied byte-for-byte, including embedded styles, JavaScript, network data, source links, and the walkthrough transcript. Their original titles, attribution, wording, and no-index directives are preserved. Statements in the walkthrough describe the original artifact and its authoring history, not work performed for this copy. The copied data and factual claims have not been independently reverified.

`source-manifest.json` records the original URLs, copy date, and SHA-256 hashes. The main page retains its original external dependency on D3 7.8.5 from cdnjs, so an internet connection is needed to load the visualization. External source and historical deployment links intentionally still point to their original destinations. The relative navigation between the graph and walkthrough works under GitHub Pages.

## Run locally

No Node.js installation, package manifest, or build step is needed.

```sh
cd /Users/tj/ddf_funders_network_demo
python3 -m http.server 8000
```

Open http://localhost:8000/ for the network, or http://localhost:8000/how-claude-built-this.html for the walkthrough.

## Deployment

Pushes to `main` deploy the two HTML files through GitHub Actions to GitHub Pages. The workflow publishes only the site files, without modifying their content.
