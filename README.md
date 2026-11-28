# CADENCE v3.1 — Passive & Active Autonomic Telemetry

A cross-platform Heart Rate Variability (HRV) monitor and daily autonomic synthesizer built for GitHub Pages.

> Wellness tool, not a medical device. Statuses are comparisons against your own history, not diagnoses.

## What's new in v3.1 (calculation fixes)
- **Simulation is never saved.** Simulation is a preview only; passive snapshots and sessions are stored only from a real BLE sensor.
- **True RR-based RMSSD.** Computed only from beat-to-beat RR intervals. Sensors that send heart rate only (most watches with *Broadcast Heart Rate*) show `--` instead of fake HRV.
- **Artifact correction.** Beats deviating >20% from the local 5-beat median are rejected; differences across rejected beats or signal gaps are excluded.
- **Real 5-minute snapshots.** RMSSD is computed once over each window's raw RR series (not an average of rolling values). Windows with <60% clean-beat coverage or >20% artifacts are discarded. 60 s washout after breathing sessions; changing the activity tag starts a new window. Window length uses wall-clock time.
- **Spectral coherence.** 64 s RR tachogram, 4 Hz resampling, detrend + Hann window; % of 0.04–0.40 Hz power within ±0.03 Hz of the dominant 0.04–0.26 Hz peak.
- **Resonance calibration.** 6.5 → 6.0 → 5.5 → 5.0 → 4.5 br/min, 2 min each (first 30 s discarded), picks the largest mean peak-to-trough HR swing per breath. Unforced sessions record the *measured* breathing cadence.
- **Individual baseline.** Daily value = geometric mean RMSSD of resting passive snapshots (Desk / Deep Work, Rest / Break). Normal range = mean ± 0.5 SD of ln(RMSSD) over the previous 14 days (≥5 days required). Breathing sessions, meetings, walking and post-meal windows are excluded from the status and shown as context only.
- **Local-time days** (fixes UTC day-boundary errors, e.g. in WIB).
- **Paired breathing lift** (session vs. resting snapshot ≤90 min before) instead of all-time averages.
- Non-medical, observational recommendations; HTML escaping of all user/imported/API text; safe CSV export; Europe PMC feed sorted by newest (`sort=P_PDATE_D desc`).

## Upgrading from v3.0
v3.0 logged simulated data as if it were real, so v3.0 entries are marked **Legacy** and excluded from statistics. Remove them with *Remove Legacy v3.0* on the Daily Synthesis tab (export a JSON backup first if you want to keep them).

## Sensors
- **HRV:** chest straps that stream RR intervals (Polar H10, Garmin HRM-Pro, Coospo).
- **HR only:** most watches in broadcast mode.
- **Browsers:** Chrome / Edge / Brave on Android & desktop over HTTPS; Bluefy on iOS. Recording pauses when the screen locks or the tab is hidden.
