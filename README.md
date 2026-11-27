# Webclock
# ⏱️ Chronos Studio

A sleek, responsive, single-file HTML clock and countdown timer web application featuring live theme customization, typography controls, analog/digital displays, custom time syncing, and synthesized audio alerts.

## ✨ Features

- **Dual Analog & Digital Display:** Smooth 60fps sweep-second analog dial synchronized with a high-contrast digital readout.
- **Custom Time & System Sync:** Set any custom starting time (`HH:MM:SS`) to run forward from that point, switch between **12H / 24H** formats, or snap back to your device's system clock with one click.
- **Countdown Timer Mode:**
  - Customizable hours, minutes, and seconds inputs.
  - One-click quick presets (`1m`, `5m`, `10m`, `15m`, `25m Pomodoro`, `1h`).
  - Synchronized analog dial and linear progress bar.
  - Synthesized Web Audio API completion chime with a dismissible alert banner (no external audio files required).
- **Live Customization Drawer:**
  - **4 Themes:** *Neon Cyber*, *Minimal Dark*, *Classic Light*, and *Warm Amber*.
  - **4 Font Styles:** *JetBrains Mono*, *Modern Inter*, *Space Grotesk*, and *Editorial Serif*.
  - **Layout Toggles:** Show or hide the analog dial and seconds counter on the fly.
- **Zero Dependencies:** Built entirely with vanilla HTML, CSS, and JavaScript in a single portable file.

## 🚀 Getting Started

### Run Locally
1. Download or clone this repository.
2. Open `index.html` (or `chronos_clock.html`) directly in any modern web browser. No build tools, servers, or installations required.

### Host on GitHub Pages
1. Upload `index.html` to a public GitHub repository.
2. Go to **Settings** → **Pages**.
3. Under **Build and deployment** → **Branch**, select `main` and click **Save**.
4. Your live app will be available at `https://<your-username>.github.io/<repository-name>/`.

## 🛠️ Built With

- **HTML5 & CSS3** (CSS Custom Properties for instant theme switching, Flexbox/Grid responsive layout)
- **Vanilla JavaScript** (`requestAnimationFrame` for smooth analog sweep, Web Audio API for synthesized timer alerts)

## 📄 License

This project is open source and available under the [MIT License](https://opensource.org/licenses/MIT).

