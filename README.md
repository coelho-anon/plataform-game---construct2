# 2D Platform Game

A 2D platform adventure game developed with **Construct 2** as a **study project**, created in **2021** to practice game development concepts, logic, level design and web deployment.

## 🎮 Play Online

# **[▶️ PLAY THE GAME ONLINE](https://plataform-game-2d.netlify.app/)**

> Click the link above to open and play the game directly in your browser.

## Screenshots

<p align="center">
  <img src="screenshots/home.png" alt="Main Menu" width="23%">
  <img src="screenshots/lvl%201.png" alt="Level 1" width="23%">
  <img src="screenshots/lvl%202.png" alt="Level 2" width="23%">
  <img src="screenshots/lvl%203.png" alt="Level 3" width="23%">
</p>

## About the Project

This project was developed in **2021** as a **study project** using **Construct 2**, with the goal of practicing the fundamentals of 2D game development and putting programming and game design concepts into practice.

The gameplay is centered around navigating platforming sections, avoiding obstacles and reaching the end of each level.

The repository contains the exported web version of the game, including the Construct 2 runtime, game data, images, audio/media resources and files required to run the project in a browser.

## Technologies

- **Construct 2** — Game engine used for development
- **JavaScript** — Runtime and exported game logic
- **HTML5 Canvas** — Game rendering
- **jQuery 2.1.1** — Required by the Construct 2 export
- **Service Worker** — Resource caching and offline support

## Features

- 2D platform gameplay
- Multiple levels
- Obstacles and platforming challenges
- Trophy objective at the end of the level
- Browser-based gameplay
- Fullscreen support
- Touch/mobile-related support included in the web export
- Resource caching through a service worker

## Known Issue

Due to a screen-resolution issue in the original export, some lines from the sprite clipping may be visible during gameplay.

Fixing this completely would require adjusting the sprite designs and repeatedly exporting the game, so the issue remains as a known limitation of this version.

## Project Structure

The main files and directories include:

- `index.html` — Entry point of the web version
- `c2runtime.js` — Construct 2 runtime
- `data.js` — Game data
- `images/` — Image assets
- `media/` — Media assets
- `screenshots/` — Project screenshots
- `sw.js` — Service worker
- `offline.js` / `offlineClient.js` — Offline-related functionality
- `appmanifest.json` — Web app manifest

## Running Locally

Because this is an exported web game, it is recommended to run it through a local web server rather than opening `index.html` directly.

For example, with Python installed:

```bash
python -m http.server 8000
```

Then open:

```
http://localhost:8000
```

## Author

**coelho-anon**

[View the source code on GitHub](https://github.com/coelho-anon/plataform-game---construct2)
