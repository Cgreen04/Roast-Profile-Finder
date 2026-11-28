ROAST PROFILE FINDER — iPhone / iPad web app
=============================================

This folder is a complete web app. Put it on any free static host, open it in
Safari on your iPhone, and add it to your Home Screen. It then opens full-screen
with its own icon, remembers your last selection, and works offline after the
first visit.

Files
-----
index.html               the app
manifest.webmanifest     app name, colours and icons
sw.js                    offline cache
apple-touch-icon.png     Home Screen icon (iOS)
icon-*.png               icons for other devices

STEP 1 — Put it online (pick one)
---------------------------------
Option A: GitHub Pages (free)
  1. Create a free account at github.com and make a new PUBLIC repository,
     e.g. "roast-finder".
  2. Click "Add file" > "Upload files" and drag in everything in this folder
     (not the folder itself — the files inside it). Commit.
  3. Go to Settings > Pages. Under "Build and deployment", choose
     "Deploy from a branch", branch "main", folder "/ (root)". Save.
  4. After a minute your app is at https://YOUR-NAME.github.io/roast-finder/

Option B: Netlify Drop
  1. Go to app.netlify.com/drop on a computer.
  2. Drag this whole folder onto the page.
  3. Sign up for a free account to keep the site, and you get a link like
     https://something.netlify.app (you can rename it in Site settings).

Option C: Cloudflare Pages
  Create a project, choose "Upload assets", and upload this folder.

The site must be served over https (all three options do this) for the
offline cache to work.

STEP 2 — Install on iPhone
--------------------------
  1. Open your link in Safari.
  2. Tap the Share button (square with an arrow).
  3. Scroll down and tap "Add to Home Screen". Keep the name "Roast Finder"
     or change it, then tap Add.
  4. Open it once while online so it can save itself for offline use.

Updating the app
----------------
Replace index.html on your host. The installed app picks up the new version
the next time it opens with a connection. If you change sw.js, bump
"roast-finder-v1" to "v2" so old caches are cleared.
