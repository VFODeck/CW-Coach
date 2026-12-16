# CW4U
Projects  for Radio Amateurs  in HTML
fisrt  project in HTML  is 
⚡ Keyer, Decoder & Trainer CW"  also called   "Decoder, Keyer & Trainer CW Zero-Latency"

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
* **Signal Conditioning:**
  * Narrow **Bandpass Filter** automatically locked to your selected CW pitch (`400–900 Hz`).
  * **RX Gain** attenuator (`5%–150%`) to handle high-level USB line-in audio from radios without clipping.
  * Visual **Signal Level VU-meter** with adjustable **Threshold** slider (`15–250`).
* **Smart Tracking:**
  * **Auto-WPM (RX):** Dynamically measures incoming DIT/DAH durations and adjusts the WPM slider to match the sending station.
  * **Optional Local Sidetone:** Regenerates a clean local tone in your headphones while decoding weak or noisy signals.

### 3. Interactive CW Trainer
* **Practice Modes:**
  * **RX Copy:** Listen to generated Morse code and type what you hear.
  * **TX Practice:** Send the prompted characters using your paddle and get real-time decoding feedback.
* **Exercise Types:** Single letters, alphanumeric characters, amateur radio callsigns, 5-letter groups, mixed 5-character groups, and Q-codes / CW abbreviations (`QTH`, `RST`, `73`, etc.).
* **Smart Spaced Repetition:** Tracks missed or skipped characters and automatically increases their frequency in upcoming exercises, with a dedicated **Targeted Review** mode.

### 4. Persistent Settings & Export
* **Auto-Save:** Automatically saves your WPM, Farnsworth spacing, weight, pitch, RX gain, threshold, and language preference in browser `localStorage`.
* **Log Export:** Download your decoded QSO or practice session as a `.txt` file with one click.

---

## 🚀 How to Use

### Run Locally
1. Download the `.html` file (or rename it to `index.html`).
2. Double-click the file to open it in any modern browser (**Chrome, Edge, Firefox, Brave**).
3. Click **Enable Audio** to initialize the Web Audio engine.

### Host on GitHub Pages
1. Upload `index.html` and this `README.md` to a public GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, select **Deploy from a branch**, choose `main` (or `master`) and `/ (root)`, then click **Save**.
4. *(Note: Browser security requires `HTTPS` or `localhost` to access the microphone/USB audio input—GitHub Pages provides HTTPS automatically).*

---

## 🎙️ Tips for Decoding from a Transceiver (USB Audio)
1. Set the **Audio Pitch (Hz)** slider to match your radio's CW sidetone pitch (commonly `600 Hz` or `700 Hz`).
2. Click **Mic Decoder: OFF** to turn it **ON** and grant browser audio permission.
3. Adjust **RX Gain** so strong CW peaks reach about 75–85% on the meter without saturating.
4. Set the **Threshold** slider clearly above the background band noise (QRN).
5. Keep **Auto-WPM (RX)** checked to automatically track the speed of incoming stations.

---

## 📄 License
Open-source project released for the amateur radio community. Feel free to fork, modify, and share. **73!**
