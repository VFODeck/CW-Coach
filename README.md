# CW4U
Project  for Radio Amateurs  in HTML  

# ⚡ CW Keyer, Decoder & Trainer (Zero-Latency Web App)

A lightweight, single-file, zero-latency **Morse Code (CW) Keyer, Audio/USB Decoder, and Interactive Trainer** built entirely with vanilla HTML5, CSS3, and the Web Audio API. No installation, backend, or external libraries required.

🌐 **Bilingual Interface:** Instant toggle between **English** and **Italian** (`🇬🇧 / 🇮🇹`).

---

## ✨ Key Features

### 1. Low-Latency CW Keyer
* **Keyer Modes:** Supports **Iambic Mode B**, **Iambic Mode A**, and **Straight Key**.
* **Flexible Input:**
  * **Mouse / USB Paddle Adapters (e.g., Vband):** Dedicated fixed-position *Active Paddle Zone* with Left/Right/Middle/Side button support.
  * **Keyboard:** Use `Left CTRL` / `Right CTRL` or `X` (DIT) / `Z` (DAH).
  * **Custom Mapping:** Built-in *Learn Paddles* wizard to assign any mouse button or keyboard key, plus instant paddle swap (`⇄`).
* **Full Timing & Tone Control:** Adjustable character speed (**8–45 WPM**), **Farnsworth spacing** (`1x–5x`), **Weight** (`30%–70%`), and **Sidetone Pitch** (`400–900 Hz`).

### 2. Live CW Audio & Radio USB Decoder
* **Mic / Line-In Decoding:** Decodes Morse code directly from your PC microphone or a **transceiver's USB audio interface**.
* **Dedicated Decoder Controls:**
  * Narrow **Bandpass Filter** automatically locked to your selected CW pitch (`400–900 Hz`).
  * **Synchronized Speed (WPM) Slider:** Adjusts decoding speed directly inside the decoder panel (synced in real time with the main character speed slider).
  * **RX Gain** quadratic attenuator (`5%–150%`) to handle high-level USB line-in audio from transceivers without clipping.
  * Visual **Signal Level VU-meter** with adjustable **Threshold** slider (`10–255`) and **MIC RX** LED indicator.
* **Smart Tracking & Audio Options (Off by Default):**
  * **Auto-WPM (RX):** Uses a 12-pulse median filter to ignore static crashes (QRN) and smoothly track the incoming station's speed.
  * **Auto-Threshold:** Optional dynamic squelch that adapts to changing band noise and QSB.
  * **Local Sidetone:** Optional clean local tone regeneration in your headphones while decoding weak or noisy signals.

### 3. Interactive CW Trainer
* **Practice Modes:**
  * **RX Copy:** Listen to generated Morse code and type what you hear.
  * **TX Practice:** Send the prompted characters using your paddle and get real-time decoding feedback.
* **Exercise Types:** Single letters, alphanumeric characters, amateur radio callsigns, 5-letter groups, mixed 5-character groups, Q-codes / CW abbreviations (`QTH`, `RST`, `73`, etc.), and **Free Text** (enter your own callsign, words, or custom QSO phrases).
* **Smart Spaced Repetition:** Tracks missed or skipped characters and automatically increases their frequency in upcoming exercises, with a dedicated **Targeted Review** mode.

### 4. Persistent Settings & Export
* **Auto-Save:** Automatically saves your WPM, Farnsworth spacing, weight, pitch, RX gain, threshold, and language preference in browser `localStorage`.
* **Log Export:** Download your decoded QSO or free-practice session as a `.txt` file with one click.

---

## 🚀 How to Use

### Run Online (GitHub Pages)
Open the live web app directly in any modern browser (**Chrome, Edge, Firefox, Brave**) over `HTTPS` and click **Enable Audio** to initialize the Web Audio engine.

### Run Locally / Download
1. Download `index.html` (or grab the latest versioned `.html` file from the **Releases** section on the right).
2. Double-click the file to open it locally in your browser.

---

## 🎙️ Quick Calibration Guide (Transceiver USB Audio)
For the cleanest decoding from a radio's USB audio interface, follow this quick procedure:
1. **Match the Pitch:** Set the **Audio Pitch (Hz)** slider to match your transceiver's CW sidetone pitch (commonly `600 Hz` or `700 Hz`).
2. **Set the Speed:** Set the **Speed (WPM)** slider within ±5 WPM of the incoming station (or enable **Auto-WPM (RX)**).
3. **Calibrate RX Gain & Threshold using the `MIC RX` LED:**
   * Click **Mic Decoder: OFF** to turn it **ON**.
   * Set **RX Gain** around **50%–60%** (so CW peaks reach ~75–85% on the level meter without saturating).
   * Start with **Threshold** low (around `30`, where the red **MIC RX** LED stays solidly lit on background band noise).
   * Slowly increase **Threshold** until the red LED turns **off** during pauses and **blinks cleanly** in sync with incoming DITs and DAHs.

---

## 📄 License
Open-source project released for the amateur radio community. Feel free to fork, modify, and share. **73!**
