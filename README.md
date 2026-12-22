# Qiita Atlas

[![The Qiita Atlas colored by MONDO disease: thousands of microbiome papers as glowing points, grouped into labeled regions such as digestive, respiratory and nervous system disorders](screenshot.jpg)](https://qiita-atlas.vercel.app)

An interactive map of 7,236 full-text human microbiome papers published from 2010 to 2026. Papers that use similar language sit near each other, so the map groups the literature by what it studies.

**[Open the live atlas](https://qiita-atlas.vercel.app)** · [3D view](https://qiita-atlas.vercel.app/3d) · [Qiita Atlas explorer](https://github.com/saleemsabeer/qiita-atlas-explorer), the 3D presentation with a guided tour

## What you can do

- Color the map by MONDO disease, body site (7 sites), disease class (8 curated groups) or topic cluster (58 clusters).
- Slide the MONDO hierarchy depth from organ systems down to specific diseases.
- Find papers by title or journal, and narrow the publication years.
- Turn the density haze, constellation lines and constellation labels on or off, and choose whether to include loosely placed papers.
- Scroll to zoom, drag to pan, and click any paper to open it on PubMed.

## Files

| File | What it is |
|---|---|
| `index.html` | Page shell, styles and the data loader |
| `app.js` | Rendering and interaction, in plain JavaScript on a canvas |
| `data.json` | Paper coordinates and labels, mapped to MONDO with confidence tiers |
| `3d/index.html` | An early 3D view built with Three.js, with a cinematic tour you can record |
| `screenshot.jpg` | The image above |

## Run it locally

It's a static site with no build step. The page loads `data.json` with `fetch`, so serve the folder instead of opening the file directly:

```sh
python3 -m http.server
```

Then open http://localhost:8000. The live copy is hosted on Vercel.

## Credits

Built by Saleem Sabeer during a research internship with UC San Diego's Knight Lab (MMC2 project). Data from the Qiita Atlas project (S. DeGregori and S. Sabeer).
