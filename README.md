# CADENCE — Cardiorespiratory Resonance & Autonomic Telemetry

A cross-platform, offline-capable Heart Rate Variability (HRV) biofeedback and autonomic readiness instrument designed for 8-hour workday spot-checks, Garmin/BLE chest straps, and adaptive resonance breathing.

## Features
- **Universal BLE / Garmin Connectivity:** Connects directly via Web Bluetooth (`0x180D` Heart Rate Service) to Garmin HRM-Pro, Polar H10, Coospo, or Garmin Watch HR Broadcast, plus built-in realistic physiological simulation mode.
- **Adaptive Biofeedback Loop:** Automatically tracks Peak-to-Trough Respiratory Sinus Arrhythmia (RSA) across breath cadences (6.5 to 4.5 br/min) and locks onto your personal resonance sweet-spot.
- **Eyes-Closed Audio & Haptic Cues:** Harmonic singing-bowl synthesis that shifts to a warm major-fifth resonance chord when Coherence >= 75%, paired with subtle mobile vibration pulses.
- **8-Hour Workday Shift Spot-Checks:** Scheduled 3–5 minute checkpoints (*Shift Start*, *Midday Reset*, *Post-Lunch Check*, *Shift Off*) with browser notifications and `.ics` calendar export.
- **Cross-Device Sync & Vault:** Zero-server encrypted-style compressed Sync Key (`CADENCE:...`) with automatic deduplication, plus `.json` backup and `.csv` raw telemetry export.
- **1-Page Clinical PDF Report:** Clean print layout (`@media print`) summarizing 14-day baseline RMSSD, shift impact, recovery velocity, and session ledger.
- **Live Science Literature Feed:** Connects directly to the Europe PMC / PubMed REST API with offline fallback caching.

## Quick Deploy to GitHub Pages
1. Create a new public repository on GitHub (e.g. `cadence-hrv`).
2. Upload all files in this folder (`index.html`, `manifest.json`, `sw.js`, `icon.svg`, `README.md`) to the root of the repository.
3. Go to **Settings -> Pages**, select `main` branch and `/ (root)` folder, then click **Save**.
4. Open your HTTPS URL (`https://<your-username>.github.io/cadence-hrv/`) on Desktop, Android, or iOS.

## Cross-Platform Notes
- **Android & Desktop (Chrome / Edge / Brave):** Supports full Web Bluetooth, Screen Wake Lock, Vibration Haptics, and **Install App (PWA)** directly from the browser.
- **iPhone / iPad (iOS):** Safari does not natively expose Web Bluetooth; open your GitHub Pages URL inside the free **Bluefy** browser to pair Garmin/BLE straps, or use Safari for simulation, logs, and analytics.
