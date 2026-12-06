# Architecture and migration plan

## Current system (known from project history)

```text
Mobile / Desktop Browser
        |
        v
Google Apps Script Web App
  - HTML user interface
  - video/category listing
  - Drive integration
        |
        v
Google Drive
  - category folders
  - uploaded tutorial MP4 files
```

This diagram records the known integration pattern. The exact current source implementation still needs to be imported and reviewed.

## Recommended separation for portability

```text
Browser UI
   |
   v
Application API
   |---------------- Catalog service
   |                    |
   |                    v
   |                Metadata store
   |
   |---------------- Video delivery service
   |                    |
   |                    v
   |                Storage adapter
   |                    |
   |                    v
   |                Google Drive (initial provider)
   |
   |---------------- Upload service
                        |
                        v
                  Google Drive (initial provider)
```

### Frontend

Responsibilities:
- Render the existing Sushi Stop Academy design.
- Load categories and video metadata from an API.
- Handle vertical navigation, search, title list, playback, audio, replay, double-tap seek, and download.
- Display loading and retry states.
- Never contain server-side credentials.

### Catalog API

Suggested conceptual endpoints (not implemented yet):

- `GET /api/categories`
- `GET /api/videos?category={id}`
- `GET /api/videos/{id}`

Return only the metadata needed by the client: stable video ID, title, category ID/name, duration (if known), thumbnail (if available), and playback/download endpoint.

### Upload API

Suggested conceptual endpoint:

- `POST /api/videos`

Responsibilities:
- Validate file size (maximum 200 MB).
- Validate supported media formats.
- Store the file through the configured storage adapter.
- Save metadata and category association.
- Return a clear upload result.

The upload implementation must account for hosting request-body limits and execution timeouts. A browser-to-storage resumable upload may be preferable to proxying a 200 MB body through a small serverless function.

### Video delivery

The player needs reliable byte-range or segmented delivery for efficient startup and seeking. Confirm the selected host and storage provider support:
- HTTP range requests (206 Partial Content, Content-Range, Accept-Ranges) or an equivalent segmented streaming protocol.
- Correct CORS headers for the frontend origin.
- Correct MIME type for MP4.
- Stable URLs or authorized short-lived URLs, depending on the access model.
- Efficient caching without accidentally making private content public.

### Progressive playback experiment

The project explored MP4Box.js and Media Source Extensions (MSE). Before adopting this:
1. Verify the exact MP4Box package entry point and browser loading mode.
2. Verify supported codecs and MP4 container layout.
3. Confirm the server supports byte-range requests.
4. Confirm MSE SourceBuffer MIME/codec compatibility.
5. Test on Android Chrome and iOS Safari.
6. Add fallback playback using a standard MP4 URL when MSE is unavailable.

Do not treat “prefetch next video” as a substitute for a working streaming endpoint. Prefetch should be bounded to avoid wasting mobile data.

## Migration stages

1. **Source capture** — import and tag the known-good Apps Script version.
2. **Audit** — identify Apps Script services, Drive IDs, folder mapping, and client/server calls.
3. **Compatibility layer** — define catalog, upload, and playback interfaces.
4. **Frontend extraction** — preserve the current visual design while replacing Apps Script-specific calls.
5. **Backend selection** — choose hosting and storage after checking 200 MB upload and range-delivery constraints.
6. **Data migration** — keep existing Drive folders/files initially; avoid duplicating large video assets.
7. **Acceptance testing** — mobile playback, upload, access, download, and error recovery.
8. **Deployment** — configure environment variables and domain/URL; never commit secrets.

## Decisions still open

- Final hosting provider.
- Whether Google Drive remains the permanent video store.
- Metadata store (Drive folder scan vs database).
- Whether viewers should have truly public link access or a stronger access gate.
- Whether progressive MSE streaming is necessary after testing native MP4 range playback.
