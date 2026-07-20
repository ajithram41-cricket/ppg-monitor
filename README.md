# 📷💓 PPG Vital Monitor — Camera Heart Rate

**🔗 Live demo:** https://ppg-monitore.netlify.app/

A browser-based **photoplethysmography (PPG)** tool that turns your phone's rear camera and flash into a contact heart-rate sensor. Place a fingertip over the camera and flash, hold still, and the app extracts a pulse signal from the subtle color changes in your skin to estimate BPM in real time — right in the browser, no app install needed.

> ⚠️ **Educational demo only — not a medical device.** A single-camera PPG signal can only estimate heart rate. It cannot measure SpO2, blood pressure, or temperature, and any pattern flags it shows are **not a diagnosis**. If you feel unwell, contact a clinician.

---

## 📚 Table of Contents

- [✨ Features](#-features)
- [🖥️ How It Works](#️-how-it-works)
- [🚀 Getting Started](#-getting-started)
- [📊 Understanding the Readout](#-understanding-the-readout)
- [🩺 NEWS2 Scoring Explained](#-news2-scoring-explained)
- [🦠 Sepsis-Pattern Check](#-sepsis-pattern-check)
- [📁 Exporting Your Data](#-exporting-your-data)
- [🧩 Tech Notes](#-tech-notes)
- [🚧 Limitations](#-limitations)
- [🛠️ Troubleshooting](#️-troubleshooting)
- [⚠️ Disclaimer](#️-disclaimer)

---

## ✨ Features

- 📸 **Camera-based pulse sensing** — uses the rear camera + torch (flash) as an optical heart-rate sensor.
- 🎯 **Baseline calibration** — learns a personal baseline signal before reporting readings, for better accuracy.
- 📶 **Live confidence indicator** — shows how reliable the current signal is in real time.
- 💓 **Live BPM readout** with clear signal status (waiting for signal → signal acquired → tracking).
- 🩺 **NEWS2 heart-rate component scoring** — scores each reading against the real NEWS2 heart-rate band (Royal College of Physicians).
- 📋 **Session log table** — a running log of `Time | BPM | NEWS2 | Status` for every reading in the session.
- 🦠 **Sepsis-pattern check** — an optional heuristic scan of the heart-rate trend after 10+ seconds of monitoring (⚠️ not diagnostic — see below).
- 📈 **Session graphs** — auto-generates charts of BPM and NEWS2 score over time.
- 🧾 **PDF report generation** — a shareable, printable summary of the session.
- 📤 **CSV export** — raw session data for your own analysis.
- 🔄 **Reset session** — wipe the log and start clean anytime.
- 🔦 **Graceful hardware fallback** — if the torch/flash is reported "unavailable" (a known Android Chrome quirk), heart-rate sensing keeps working, just with reduced accuracy in dim lighting.

---

## 🖥️ How It Works

1. 🎬 Tap **Start camera** and grant camera permission when prompted.
2. 👆 Place a fingertip flat over the rear camera lens *and* flash — cover both completely.
3. 🧍 Hold still. The app learns a baseline signal from the light absorption pattern of your fingertip.
4. 💓 Once calibrated, live **BPM** and a **confidence score** appear on screen.
5. 🩺 Each reading is automatically scored against the NEWS2 heart-rate band and appended to the session log.
6. ⏱️ After ~10+ seconds of monitoring, use **Generate graphs** or **Generate PDF report** to visualize or export the session.
7. 📤 Use **Export CSV** anytime to grab the raw data, or **Reset session** to start fresh.

---

## 🚀 Getting Started

No install required — it runs entirely in the browser:

1. Open 👉 https://ppg-monitore.netlify.app/ on your **phone**.
2. Use a Chromium-based mobile browser (e.g. **Chrome on Android**) for the most reliable torch/flash access.
3. Allow camera permissions when asked.
4. Find a well-lit room — extra ambient light helps if your device's flash/torch isn't accessible.
5. Follow the [How It Works](#️-how-it-works) steps above. 🎉

---

## 📊 Understanding the Readout

| Element | Meaning |
|---|---|
| 💓 **BPM** | Estimated beats per minute from the live PPG signal |
| 🔦 **Torch** | Whether the flash/torch is active (`n/a` if unavailable on your device) |
| 🎯 **Baseline** | Whether the sensor has finished learning your baseline signal |
| 📶 **Confidence** | How reliable the current reading is |
| 🚦 **Status** | Session/signal state (e.g. waiting for signal, tracking) |

---

## 🩺 NEWS2 Scoring Explained

The app scores each heart-rate reading against the **real heart-rate component** of the NEWS2 score (National Early Warning Score 2, Royal College of Physicians) — the same banding clinicians use to flag abnormal heart rates.

⚠️ **Important:** Full NEWS2 scoring requires **5 components**: heart rate, respiration rate, SpO2, blood pressure, and temperature. This app can only ever supply **one of five** (heart rate), since a phone camera has no way to measure the rest. Treat the on-screen score as a single-vital indicator, not a full clinical score.

---

## 🦠 Sepsis-Pattern Check

After at least 10 seconds of monitoring, you can run a heuristic check that looks for heart-rate *patterns* sometimes associated with early sepsis (e.g. sustained tachycardia trends).

🚫 This is **not** a sepsis diagnosis. Real sepsis screening needs temperature, blood pressure, respiration rate, and hands-on clinical assessment — none of which this tool can provide. Use it only as a curiosity/educational feature, never as a health decision-making tool.

---

## 📁 Exporting Your Data

- 📤 **Export CSV** — download the raw session log (`Time, BPM, NEWS2, Status`) for your own analysis in Excel/Sheets/Python.
- 🧾 **Generate PDF report** — a formatted report including the session log and graphs, good for sharing or archiving.
- 📈 **Generate graphs** — renders two charts: heart rate over session (bpm) and NEWS2 heart-rate score over session.

---

## 🧩 Tech Notes

- 🌐 Deployed on **Netlify** — fully client-side, runs in the browser.
- 🎥 Pipeline: camera feed → PPG signal extraction from color/luminance changes → BPM estimation → NEWS2 banding → session logging → export (CSV/PDF/graphs).
- 🔦 Torch access uses the browser's `MediaStreamTrack` capabilities where supported; degrades gracefully when unsupported.
- 🖼️ Framed in the UI as a "digital twin · sensor layer" demo of camera-based vital sign sensing.

---

## 🚧 Limitations

- 💓 Measures **heart rate only** — not a substitute for a pulse oximeter, ECG, or BP cuff.
- 💡 Accuracy depends heavily on **lighting, finger pressure, and motion** — stay still and press evenly but gently.
- 🔦 Torch/flash access is **inconsistent on some Android Chrome builds** — this is a known hardware/browser quirk, not a bug in the app.
- 🦠 The sepsis-pattern check is a **single-vital heuristic**, not a clinical tool.
- 📱 Best experienced on a phone with a working rear camera + flash; desktop/webcam use is not the intended use case.

---

## 🛠️ Troubleshooting

| Issue | Try this |
|---|---|
| 🔦 "Torch: n/a" shown | Normal on some devices — move to a brighter room; heart-rate sensing still works |
| 📵 Camera won't start | Check browser camera permissions in your phone's settings |
| 📉 Low confidence / noisy signal | Hold your finger still, cover the lens *and* flash completely, avoid pressing too hard |
| 🚫 No BPM after a while | Reset session and re-calibrate the baseline from scratch |

---

## ⚠️ Disclaimer

This project is an **educational demonstration** of camera-based PPG sensing and is **not a certified medical device**. It should never be used to make health, diagnostic, or treatment decisions. Single-camera PPG cannot measure SpO2, blood pressure, or temperature, and any pattern flags shown (including the sepsis-pattern check) are not diagnoses.

🩺 **If you feel unwell, please contact a qualified clinician.**
