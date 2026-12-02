# Ecuador: A Country Shaped by Earth

A static, multi-page website for the PS 120 Earth Science country project. It explores how Ecuador's location, landforms, water, climate, and ecosystems shape natural hazards, livelihoods, and regional connections.

## Website pages

| Page | Contents |
| --- | --- |
| `index.html` | Project introduction, Ecuador's four natural regions, and links to the research sections |
| `about.html` | Personal connection to Ecuador and a reflection on the natural world |
| `maps-location.html` | Ecuador's location and coordinates, map set, projection notes, territorial history, and cartographer Pedro Vicente Maldonado |
| `tectonics.html` | Nazca–South American plate boundary, earthquakes, tsunamis, volcanoes, mountain ranges, and mineral resources |
| `weathering-erosion.html` | Weathering, the Alausí landslide, river erosion, the Río Coca crisis, drylands, glaciers, and related videos |
| `water-coasts.html` | Flood risk, rivers and transport, trade, ocean currents, coastal processes, tsunami risk, and related videos |
| `climate-biomes.html` | Atmospheric circulation, severe weather, Köppen–Geiger climates, biomes, native plants and animals, climate change, satellite imagery, and videos |
| `references.html` | Research references and attributions for images, maps, and media |

## Project files

- `assets/css/styles.css` — Shared layout, responsive styling, and visual components.
- `assets/js/navigation.js` — Mobile navigation and the optional music player.
- `assets/images/` — Local images used by the pages.
- `README.md` — Project overview and setup guidance.

The site uses plain HTML, CSS, and JavaScript. It has no package manager, build step, or required dependencies. Many maps, photographs, videos, and the optional music track are hosted by external services, so those resources need an internet connection.

## Run locally

You can open `index.html` directly in a browser. To test the site over HTTP, run a local static server from the project folder:

```powershell
py -m http.server 8000
```

Then open <http://localhost:8000>. Press `Ctrl+C` in the terminal to stop the server.

## Research and media

The pages cite research in context and collect sources and media attributions on `references.html`. The climate page labels its satellite images as dated 2024 observations and links to NASA Worldview for exploring imagery by date. NASA's VIIRS fire visualization is global, not an Ecuador-only dataset.

## Publish with GitHub Pages

1. Push the project files to a GitHub repository.
2. Open **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**.
4. Select the branch containing the site (usually `main`) and the `/ (root)` folder, then save.
5. Once deployment finishes, open the published URL, usually `https://<username>.github.io/<repository>/`.

Before sharing the site, check the published pages, navigation, responsive layout, image and video loading, and external links on both desktop and mobile-sized screens.
