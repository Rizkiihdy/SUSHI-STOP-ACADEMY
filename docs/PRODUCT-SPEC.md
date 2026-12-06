# Product specification — Sushi Stop Academy

## 1. Purpose

A private-by-distribution tutorial portal for Sushi Stop teams: users open a shared URL and watch short operational training videos on a phone. No account sign-in should be required for viewers.

## 2. Audience and primary device

- Primary audience: Sushi Stop outlet team members.
- Primary device: Android and iPhone browsers.
- Secondary device: desktop browser for administration and testing.
- Interaction model: vertical, one-video-at-a-time browsing inspired by short-video apps.

## 3. Information architecture

- Home / Shorts feed.
- Category or folder filters.
- Hamburger navigation containing all available video titles, grouped under their Drive folder/category.
- Search action for locating a tutorial by title.
- Video detail/playback surface.
- Download action.

Example categories already discussed include **03 - Kasir** and **01 - Kitchen**. Actual category names must come from the Drive folder configuration, not be hard-coded to this example.

## 4. Playback requirements

| Requirement | Expected behavior | Status |
|---|---|---|
| Mobile-first player | Video uses available mobile viewport cleanly | Previously implemented; preserve |
| Autoplay | Selected video starts automatically when browser permits | Previously requested |
| Audio | Start muted if required by browser policy; enable sound after user gesture | Requested |
| Minimal controls | No persistent oversized pause button or center duration overlay | Requested |
| Double tap right | Seek +5 seconds | Requested |
| Double tap left | Seek -5 seconds | Requested |
| End-of-video replay | Show replay affordance and restart from 0 | Requested |
| Download | User can download the selected video | Requested |
| Fast next video | Prepare next video's initial data before navigation where feasible | Requested |
| Progressive playback | Play while later media data is fetched in chunks | Experimental; not verified |

### Playback acceptance tests

- A video begins without requiring the entire file to be downloaded first, if the selected delivery implementation supports progressive playback.
- Seeking works in both directions and does not leave the player stuck.
- Double-tap zones do not interfere with normal single-tap play/pause.
- End-of-video replay restarts the same video.
- Audio state is visible and controllable.
- Moving to the next video does not leave the previous video's audio playing.
- Playback recovers from network errors with a useful retry action.

## 5. Video management and upload

- Admin workflow: upload a video to the correct Google Drive category folder.
- The application should discover new videos and display their title/category.
- Requested maximum file size: **200 MB per video**.
- Validate file type and size before upload.
- Show upload progress and a clear error if the limit is exceeded.
- Avoid exposing private Drive credentials in frontend JavaScript.
- Existing Drive folders and video IDs should be preserved during migration where possible.

## 6. Access model

- Viewers open the shared URL without signing in.
- The URL is intended to be shared with the audience; anyone who obtains it may use it.
- This is link-based access, not user-specific access control.
- Do not publish the portal URL broadly unless that is intended.
- Confirm whether Drive video files themselves must be shared as “anyone with the link” or served through a controlled backend endpoint.

## 7. Design principles

- Retain the existing Sushi Stop Academy dark visual style and branding.
- Prioritize phone screens; avoid desktop-only layouts.
- Keep player controls subtle and away from the central viewing area.
- Category navigation and video titles must remain easy to reach.
- Do not introduce a redesign that changes the familiar look without explicit approval.

## 8. Non-functional requirements

- Fast first-frame time.
- Stable playback on mobile networks.
- Reasonable memory use on phones.
- Clear loading, retry, and playback-error states.
- No secrets committed to Git.
- Logs should avoid exposing private access tokens or sensitive user data.

## 9. Current known issue

The latest discussed 2.3 revision attempted MP4Box.js/MSE progressive streaming. The deployed page later showed **“Mesin video belum siap — Tidak dapat memuat library pemutar MP4.”** A module-import correction was proposed, but playback success was not confirmed. The streaming feature must remain marked experimental until tested end-to-end.
