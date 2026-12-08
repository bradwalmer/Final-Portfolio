BRAD WALMER · AI 101 PORTFOLIO
==============================

HOW TO OPEN
1. Unzip this folder.
2. Double-click index.html. It opens in any modern browser (Chrome, Edge, Firefox or Safari).

WHAT'S INSIDE
index.html        The portfolio home page
viewer.html       Opens each project inside the portfolio
assets/           Portfolio styles and project screenshots
projects/         A full copy of each project's website:
  philadelphia-tour/   Historic Philadelphia Tour  (github.com/bradwalmer/Jenkins)
  golden-wolf-run/     Golden Wolf Run             (github.com/bradwalmer/AI-101-Game-Project)
  explore-alvernia/    Explore Alvernia            (github.com/bradwalmer/Alvernia-Redesign)
  tax-finder/          Overlooked Tax Finder       (github.com/bradwalmer/Tax-Finder)

LIVE VS. INCLUDED COPY
Each project page has a "Version" menu.
- Live site (default): the published GitHub Pages version, which works exactly as it does online.
- Copy included in this folder: the same files, stored in projects/.

Golden Wolf Run and Overlooked Tax Finder work fully from the included copy, even offline.
The two map projects (Historic Philadelphia Tour and Explore Alvernia) load their 3D globe
from Cesium's servers, so they need an internet connection, and some map features (such as the
3D model) don't load when a page is opened by double-clicking. The live version is the one to
use for those two. To run them locally
with full features, serve the folder instead of double-clicking, e.g.:
    python -m http.server 8000      then open http://localhost:8000
