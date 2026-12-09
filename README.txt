FELICIA BUKOLA WEBSITE - VERCEL PACKAGE
=======================================
index.html = the whole website (mobile, tablet and desktop responsive).   assets/ = photos, sample pages and videos.
IMPORTANT: always deploy THIS index.html. Do not upload systeme-code.html to Vercel (it has no mobile "viewport" tag, so phones show a zoomed-out desktop page).

DEPLOY ON VERCEL (free)
Option A - with GitHub (easiest to update later)
1. On github.com create a new Public repository. Click "uploading an existing file" and drag in index.html and the assets folder (the files must sit at the top level, not inside another folder). Commit.
2. On vercel.com click Add New > Project, choose your repository, keep "Framework Preset: Other", leave Build Command and Output Directory empty, click Deploy.
Option B - with Vercel CLI
1. Install Node.js, open a terminal inside this folder and run:  npx vercel --prod
2. Press Enter to accept the defaults.

After deploying, open your Vercel address on your phone to check it.
To change a photo or video later, replace the file in assets/ with a new file of the SAME name and redeploy.
