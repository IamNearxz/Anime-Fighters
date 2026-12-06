# Anime Fighters — Android Web Game

A playable browser-based 3D arena fighter starter. It uses Three.js from jsDelivr, so an internet connection is required to load the 3D engine the first time.

## Play on Android (quick local preview)
1. Extract the ZIP using your Android Files app.
2. Open `index.html` in Chrome.
3. If your file manager opens it as a local file, the game may run, but PWA installation and offline caching will not work from `file://`.

## Install as a home-screen app (recommended)
A Progressive Web App must be served over HTTPS. You can host this folder for free using GitHub Pages:
1. In Chrome, go to https://github.com and sign in or create an account.
2. Create a new public repository named `anime-fighters`.
3. Upload `index.html`, `manifest.webmanifest`, and `sw.js` from this folder (GitHub mobile site may offer Add file > Upload files; desktop site mode can help).
4. In the repository, open Settings > Pages.
5. Under Build and deployment, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
6. Wait for the Pages URL, usually `https://YOUR-USERNAME.github.io/anime-fighters/`.
7. Open that URL in Android Chrome. Use the browser menu ⋮ > Install app or Add to Home screen.

## Controls
- Touch: left joystick moves; M1 punches; Q energy blast; E dash; R ultimate.
- Keyboard: WASD / arrows move; J or Space punch; Q blast; E dash; R ultimate.
- Defeat shadow enemies to earn coins and XP. After 5 KOs, the Shadow Emperor boss appears.

## Notes
- This is a single-player browser prototype with AI enemies, not online multiplayer. PvP, online accounts, cloud saves, original animated character models, sound effects, and a real boss moveset would require a backend and additional development.
- The game is an original anime-inspired design and does not use copyrighted anime characters.
- Three.js is loaded from a CDN, so first load requires internet. The service worker caches the app shell, but not the third-party engine module.
