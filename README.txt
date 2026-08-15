My Ledger — Personal Finance Tracker (PWA build)
=================================================

This folder is your finished, ready-to-host app. Every file in here
needs to go into your GitHub repo, at the TOP LEVEL (not inside a
subfolder).

HOW TO USE:
1. Unzip this file if you downloaded it as a zip.
2. Go to your GitHub repo (create one if you haven't: github.com -> +
   -> New repository -> public).
3. Click "uploading an existing file" and drag in every file/folder
   from inside this dist folder (index.html, manifest.webmanifest,
   sw.js, registerSW.js, workbox-*.js, favicon.png, the assets/
   folder, and the icons/ folder).
4. Commit the upload.
5. In the repo: Settings -> Pages -> Source -> Deploy from a branch
   -> main -> / (root) -> Save.
6. Wait ~1 minute, refresh that Settings page, and you'll see your
   live URL (https://yourusername.github.io/your-repo-name/).
7. Open that URL on your phone in Chrome -> ⋮ menu -> "Add to Home
   screen" or "Install app".

NOTE ON DATA: This build uses your phone's local browser storage
to save everything (localStorage), scoped to that URL. It's private
to your device and won't sync across phones/browsers — if you clear
Chrome's site data for that URL, your entries reset. This is the
same trade-off any local-only app has without a backend.
