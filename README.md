# SagaShelf — short-series streaming shell

SagaShelf is an independently coded responsive short-series discovery PWA with its own branding and original vector poster artwork. It is a **frontend shell/demo**; it does not clone Pocket Saga's private source, protected videos, or backend.

## Features
- Browse shelves, genre filters, title search, series detail and episode list
- Browser-local My List
- Original SVG artwork included in `assets/`
- HTML5 video player controls and test clip
- PWA manifest, install prompt, service-worker caching

## Run
Serve this folder on localhost or HTTPS. For example: `python -m http.server 8000`.

## Deploy on Render
Create a Static Site, branch `main`, blank build command, publish directory `.`.

## Connect real content
In `app.js`, each series accepts `videoUrl:"https://your-authorized-host/video.mp4"` or per-episode `videoUrls:{1:"https://.../ep1.mp4"}`. The player currently uses a public sample MP4 only to test the player shell. Replace it with video files or an API you own or are licensed to use. Confirm media-host CORS; HLS streams require an HLS.js integration for browsers without native HLS.

This project does not yet have authentication, a content database, admin panel, payment system, or an episode-provider integration.
