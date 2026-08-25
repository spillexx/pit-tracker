# 🛢️ Brine Pit Tracker

A mobile-first PWA (Progressive Web App) for tracking truck load deliveries to a brine pit in oilfield operations. Works on Android and iPhone — no app store required.

---

## Features

- **Job Setup** — Define total loads required and target loads per driver
- **Driver Management** — Add/remove drivers, increment or decrement their load count with one tap
- **Live Progress** — Real-time progress bar, completion percentage, and deficit counter
- **Driver Coverage Analysis** — Automatically calculates how many more drivers are needed to meet the load target
- **Offline Support** — Works without internet once loaded (Service Worker cache)
- **Installable** — Installs to the home screen on Android and iPhone as a standalone app
- **Persistent Data** — All data saved locally on the device via `localStorage`

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Vanilla HTML / CSS / JavaScript |
| Fonts | Google Fonts (Rajdhani + Share Tech Mono) |
| Offline | Service Worker (Cache API) |
| Install | Web App Manifest (PWA) |
| Hosting | GitHub Pages |
| Storage | localStorage |

No frameworks. No dependencies. No build step.

---

## Installation (for users)

### Android (Chrome)
1. Open the app URL in Chrome
2. Tap the **"Install"** banner that appears at the top
3. Confirm — the app icon will appear on your home screen

### iPhone (Safari)
1. Open the app URL in **Safari** (not Chrome)
2. Tap the **Share button** (□↑) at the bottom of the screen
3. Tap **"Add to Home Screen"**
4. Tap **Add** — the app icon will appear on your home screen

> ⚠️ On iPhone, the app must be opened in Safari for installation to work.

---

## How to Use

1. Enter **Total Loads Required** and **Target Loads / Driver** → tap **Apply Setup**
2. Type a driver name in the field at the bottom → tap **+ ADD**
3. Use the **−** and **+** buttons to track each driver's load count
4. Monitor overall progress in the stats bar and progress bar at the top
5. When all loads are delivered, a **JOB COMPLETE** banner appears
6. Tap **Reset All Data** to start a new job

---

## Project Structure

```
pit-tracker/
├── index.html       # Main app (all UI + logic)
├── manifest.json    # PWA manifest (name, icons, display mode)
├── sw.js            # Service Worker (offline cache)
├── icon-192.png     # App icon (Android / PWA)
└── icon-512.png     # App icon (splash screen)
```

---

## Deployment (GitHub Pages)

1. Fork or clone this repository
2. Go to **Settings → Pages**
3. Set source to **main branch / root**
4. Your app will be live at:
   ```
   https://YOUR-USERNAME.github.io/pit-tracker/
   ```

---

## Local Development

No build tools needed. Just open `index.html` directly in a browser, or serve it with any static file server:

```bash
# Python
python3 -m http.server 8080

# Node (npx)
npx serve .
```

> Note: The Service Worker requires HTTPS or `localhost` to register. Use a local server rather than opening the file directly for full PWA functionality.

---

## License

MIT — free to use and modify.
