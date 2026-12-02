# SENTRA website package

This is a static website package. `index.html` is the live browser app; the simulation, calibration, charts, and CSV tools run on the visitor's device. It does not need a backend or build step.

The web app can be hosted on any static HTTPS host. `manifest.webmanifest` and `service-worker.js` let the site cache its app shell after the first visit, so the simulator can be reopened offline in a supported browser.

Publishing needs a hosting account and a destination URL. A GitHub Pages deployment is prepared as an option, but no repository has been created or published yet. The simulation contains no secrets or external data connections; publishing would make the source and the simulated dashboard public.
