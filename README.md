# WordBloom — Word Search Game

Responsive purple-and-white word search game with 100 sequential levels.

## Player introduction
On first visit, each browser asks the player for a display name and an optional short introduction. The name appears in the game header and the introduction appears in the welcome message. Click the name chip to edit the profile later.

The player profile and game progress are saved in that browser's LocalStorage. No account or password is required. This is a local profile, not a secure account system, and profiles/progress do not sync across devices.

## Features
- 100 sequential levels with level unlocking
- Difficulty-based countdown timer
- Trophy, confetti and victory sound at level completion
- Retry screen when time runs out
- Challenging target words and hidden decoy words
- Eight word directions, hints and sound effects
- Daily challenge, score, local leaderboard and saved progress
- Responsive desktop and mobile layout

## Run locally
Extract the ZIP and open `index.html` in a browser. No Python or server is required.

## Publish on GitHub Pages
1. Create a public GitHub repository named `wordbloom-game`.
2. Upload `index.html` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Choose **Deploy from a branch**, branch `main`, folder `/(root)`, then Save.
5. Your public URL will be `https://YOUR-USERNAME.github.io/wordbloom-game/`.

## Important
Progress, profile and leaderboard are stored locally in each browser. A global account system or shared online leaderboard would require a backend/database.
