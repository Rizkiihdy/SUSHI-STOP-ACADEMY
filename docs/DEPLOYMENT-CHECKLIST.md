# Deployment checklist

This is a planning checklist. The repository is not deployable until the source code and runtime configuration are added.

## A. Before migration

- [ ] Export the currently deployed Apps Script source: `Code.gs`, `Index.html`, and any other HTML/JS files.
- [ ] Save a copy of the last known-good deployment before streaming experiments.
- [ ] Record Apps Script project ID and deployment settings privately (do not commit secrets).
- [ ] Record Drive folder IDs and category mapping privately.
- [ ] Confirm whether all current Drive videos are still accessible.
- [ ] Confirm the exact source version that currently plays successfully.

## B. Repository

- [ ] Add the complete source code.
- [ ] Add setup instructions and supported runtime versions.
- [ ] Add a sample environment/configuration file containing placeholders only.
- [ ] Ensure credentials, tokens, private IDs, and local files are excluded.
- [ ] Add automated lint/build/test checks where applicable.

## C. Hosting and storage

- [ ] Select a host that supports the chosen backend runtime.
- [ ] Check maximum request body size for uploads up to 200 MB.
- [ ] Check execution timeout and memory limits.
- [ ] Check byte-range support for MP4 playback and seeking.
- [ ] Check CORS and MIME type behavior.
- [ ] Decide whether Google Drive remains the storage provider.
- [ ] Keep credentials in the host's secret/environment-variable manager.

## D. Functional tests

- [ ] Open the app URL without signing in.
- [ ] Confirm category folders load.
- [ ] Confirm the hamburger menu lists video titles under the correct category.
- [ ] Select a title and verify the correct video plays.
- [ ] Verify autoplay behavior on Android Chrome.
- [ ] Verify audio can be enabled after a user gesture.
- [ ] Verify controls do not obscure the video.
- [ ] Double-tap right seeks forward 5 seconds.
- [ ] Double-tap left seeks backward 5 seconds.
- [ ] Replay works after the video ends.
- [ ] Download returns the intended file.
- [ ] Upload a file below 200 MB.
- [ ] Reject a file larger than 200 MB with a clear message.
- [ ] Test a slow or interrupted mobile connection.
- [ ] Test the next-video transition and bounded prefetch.
- [ ] Test Android Chrome and iOS Safari.

## E. Streaming-specific tests

- [ ] Confirm MP4Box library loads successfully if MSE streaming is enabled.
- [ ] Confirm the video endpoint returns valid range responses.
- [ ] Confirm the browser receives the expected codec/container metadata.
- [ ] Confirm the first frame appears before the full file is downloaded.
- [ ] Confirm seek and replay work after partial loading.
- [ ] Confirm a native MP4 fallback works if MSE is unavailable.

## F. Release

- [ ] Deploy to a staging URL first.
- [ ] Test with a small set of representative videos.
- [ ] Verify the shared-link access model.
- [ ] Verify no credentials appear in frontend bundles or repository history.
- [ ] Only then publish the production URL to outlet teams.
- [ ] Keep rollback instructions and the previous deployment available.
