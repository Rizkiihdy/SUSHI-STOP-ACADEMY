# Sushi Stop Academy

Mobile-first, link-accessible short-video learning portal for Sushi Stop operational tutorials.

> **Repository status: foundation / migration preparation.** The product requirements and migration notes are documented here. The complete, verified source code of the currently running Google Apps Script deployment has not yet been imported. Do not deploy this repository as an application until the runtime source and configuration are added and tested.

## Product goal

Provide a clean Shorts/TikTok-style learning experience for mobile users. People with the shared application link can watch tutorials without signing in.

## Product requirements

- Mobile-first, vertical short-video browsing.
- Dark, clean Sushi Stop Academy visual identity.
- Videos grouped into Drive folders/categories (for example, Kasir and Kitchen).
- Upload new videos to Google Drive; the web app discovers and lists them.
- Hamburger menu lists video titles grouped by folder; selecting a title opens that video.
- Autoplay when a video is selected. Playback starts muted where browser policy requires it; sound becomes available after user interaction.
- Minimal player chrome: controls do not permanently cover the video; pause/play controls appear only when needed; hide duration overlays during normal viewing.
- Double-tap right side: seek forward 5 seconds. Double-tap left side: seek backward 5 seconds.
- Replay from the beginning after a video ends.
- Download video action.
- Requested maximum upload size: 200 MB per video.
- Fast perceived startup and next-video transitions; prepare/buffer the next video where feasible.
- Progressive/segmented playback was explored using MP4Box.js and Media Source Extensions (MSE). This implementation is **not yet verified**: the last reported deployment displayed “Mesin video belum siap” because the MP4Box library failed to load. Treat progressive streaming as a pending engineering task, not a working feature.

## Current and target architecture

### Existing deployment

- Google Apps Script web app.
- Google Drive stores source video files in category folders.
- Apps Script discovers Drive files and supplies the web app with metadata/playback access.
- Frontend is an HTML/JavaScript single-page experience.

### Migration direction

Keep the user experience and Drive-based upload workflow, while separating the application into replaceable layers:

1. **Frontend** — responsive Shorts-style player and navigation.
2. **Catalog API** — categories, titles, metadata, ordering.
3. **Video delivery adapter** — stream/range delivery, seeking, and download.
4. **Storage adapter** — initially Google Drive; replaceable later if a different object-storage provider is selected.
5. **Configuration** — environment-specific values kept out of source control.

Do not assume that Google Apps Script is the final hosting platform. A new host must be selected and its video delivery limits tested before migration.

## Repository layout

```text
.
├── README.md
├── docs/
│   ├── PRODUCT-SPEC.md
│   ├── ARCHITECTURE.md
│   └── DEPLOYMENT-CHECKLIST.md
├── src/
│   └── README.md
└── .gitignore
```

## Important deployment and privacy notes

- “Anyone with the link, no login” means the URL is unlisted access, not strong authentication. Anyone who receives or forwards the URL may access the learning portal.
- Never commit Google OAuth tokens, API keys, service-account JSON, deployment secrets, or private Drive credentials.
- Verify the actual Drive sharing model and video endpoint permissions before sharing the portal.
- A 200 MB upload limit is a product requirement; it must be enforced by the upload path and tested on the chosen host.
- Progressive playback, range requests, seeking, and mobile autoplay behavior must be tested on real Android and iOS devices.
- This repository currently contains documentation only; it is not yet a deployable build.

## Next required input

Import the exact, latest working `Code.gs` and `Index.html` from the current Apps Script project. The latest discussed version was called **2.3**; a subsequent MP4Box module-loading correction was proposed, but the resulting playback has not been confirmed working. Preserve a copy of the known-good pre-streaming version before replacing the active deployment.

## Development status

See [Product specification](docs/PRODUCT-SPEC.md), [Architecture](docs/ARCHITECTURE.md), and [Deployment checklist](docs/DEPLOYMENT-CHECKLIST.md).
