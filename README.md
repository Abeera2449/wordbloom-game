# WordBloom — Word Search Game

A responsive, browser-based word search puzzle with 100 selectable levels, categories, timer, hints, sound effects, daily challenge, local leaderboard, and local save progress.

## Run locally
1. Extract the ZIP.
2. Open `index.html` in Chrome, Edge, Firefox, or Safari.
3. No Python installation, server, or build step is required.

## Publish free with GitHub Pages
1. Sign in to GitHub and create a new **public** repository, for example `wordbloom-game`.
2. Upload `index.html` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Choose branch **main** and folder **/(root)**, then click **Save**.
6. Wait for GitHub Pages to publish. Your link will look like:
   `https://YOUR-USERNAME.github.io/wordbloom-game/`

## Important notes
- Progress, scores, and leaderboard are stored in the visitor's browser using LocalStorage. They do not sync between devices or users.
- The leaderboard is local to each browser, not a global online leaderboard.
- Daily challenge uses the current date to select a challenge.
- GitHub Pages hosts the game as a static website. This version uses HTML/CSS/JavaScript; Python is not needed to host it.
