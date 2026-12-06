# Unified DI-Geophysics (WinSev) PWA

A Progressive Web App (PWA) for georesistivity survey processing, 1D Vertical Electrical Sounding (VES) modeling, profile plotting, and geo-electrical cross-section visualization.

## Included PWA Files
- `index.html`: Main application interface, 1D/2D georesistivity logic, embedded toolbar logo, favicon links, and service worker registration.
- `manifest.webmanifest`: Web app manifest with standalone display mode and icon definitions (`./icons/icon-192.png` and `./icons/icon-512.png`).
- `sw.js`: Service worker (`unified-di-geophysics-logo7-v1`) for offline caching and asset updates.
- `favicon.ico` & `icons/app-icon.ico`: Multi-resolution Windows `.ico` icons (`16x16` to `256x256`) generated from `Unified DI-Geophysics Logo_7.png`.
- `icons/icon-*.png`: PNG app icons (`16x16` through `512x512`) generated from `Unified DI-Geophysics Logo_7.png`.
- `assets/logo.png`: Full-resolution **Unified DI-Geophysics** logo asset from `Unified DI-Geophysics Logo_7.png`.
- `.gitignore`: Standard ignore file for clean Git commits.

## Deploying & Installing as a Desktop App
1. Extract `Unified_DI_Geophysics_PWA_Logo7.zip` into a new folder and upload all extracted files and folders to the **root** of your GitHub repository.
2. Wait for GitHub Pages to finish deploying, then uninstall any old installed app in Chrome/Edge (`chrome://apps` or `edge://apps`), clear site data for your GitHub Pages URL, and re-install over HTTPS.
3. For a Windows `.url` shortcut on your Desktop, right-click it -> **Properties** -> **Change Icon...** -> **Browse...** -> select `icons/app-icon.ico` or `favicon.ico` -> **OK**.
