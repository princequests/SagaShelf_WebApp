# SagaShelf — Short Drama Web App (PWA)

A standalone, responsive catalog prototype inspired by the *public layout patterns* of short-drama streaming websites. It is independently coded and branded; it does not reuse Pocket Saga's source code, logos, protected artwork, or video streams.

## Included features
- Home page with curated demo series shelves
- Genre chips, live title search, Browse and My List views
- Series detail modal and episode list
- Save-to-list using browser local storage
- Responsive poster artwork generated with CSS gradients (no duplicated external posters)
- PWA manifest, install prompt and service worker cache

## Demo limitations
The catalog is sample data and original demo descriptions. The episode player is a UI placeholder until you configure video URLs that you own or are licensed to distribute. This starter has no user accounts, server database, streaming backend, payments, or admin CMS.

## Run locally
Use a local static server (service workers require localhost or HTTPS):
`python -m http.server 8000`
Then open `http://localhost:8000`.

## Deploy to Render Static Site
- Repository branch: `main`
- Root directory: blank
- Build command: blank
- Publish directory: `.`
Upload the contents of this folder to the GitHub repository root and deploy as a Render **Static Site**, not a Docker Web Service.

## Add licensed video
In `app.js`, extend each series object with your own episode metadata and implement a `<video controls>` source using your authorized HTTPS MP4/HLS delivery URL. For HLS playback, add a compatible HLS player library and ensure CORS is enabled on your media host.
