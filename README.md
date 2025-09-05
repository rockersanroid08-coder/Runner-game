# SmartEditorHub — Static site for APK download

This repository hosts:
- `index.html` — download page linking to the APK.
- `downloads/SmartEditorHub.apk` — place your APK here before deploy.
- `game.html` — web version of runner game (optional).

## How to deploy to Netlify

1. Create a GitHub repository and push this project.
2. In Netlify, click "New site from Git" → connect GitHub → choose this repo.
3. Set build settings:
   - Build command: (leave empty)
   - Publish directory: `/` (or `.`)
4. Deploy site.

**If your APK is large (≥ 100MB):**
- GitHub blocks files >100MB. Netlify deploy size per file also has limits. Recommended:
  - Upload APK to **GitHub Releases** (attach binary to a release) and link that release URL on `index.html`, **or**
  - Host the APK on a file-hosting service (Google Drive / Amazon S3 / Firebase Storage) and put the direct link on the page.
  - Or use Netlify Large Media (requires setup) or an external CDN.

## Updating APK
- If APK is small: place file in `downloads/` and push to GitHub.
- If big: upload to GitHub Release and update `index.html` link.
