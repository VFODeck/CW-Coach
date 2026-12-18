CW4U
Projects for Radio Amateurs 


# ⚡ CW Keyer, Decoder & Trainer (Zero-Latency Web App)

🌐 **English** | [🇮🇹 Italiano](#-italiano)

A lightweight, single-file, zero-latency **Morse Code (CW) Keyer, Audio/USB Decoder, and Interactive Trainer** built entirely with vanilla HTML5, CSS3, and the Web Audio API. No installation, backend, or external libraries required.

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
* **Mic / Line-In Decoding:** Decodes Morse code directly from your PC microphone or a **transceiver's USB audio interface**, automatically hiding the paddle section while active to maximize log visibility.
* **Dedicated RX Controls:**
  * **Synchronized Filter (Hz) & Speed (WPM) Sliders:** Adjust both center frequency (`400–900 Hz`) and decoding speed (`8–45 WPM`) directly inside the decoder panel (synced in real time with the main top sliders).
  * **RX Gain** quadratic attenuator (`5%–150%`) to handle high-level USB line-in audio from transceivers without clipping.
  * Visual **Signal Level VU-meter** with adjustable **Threshold** slider (`10–255`) and **MIC RX** LED indicator.
* **Smart Tracking & Audio Options (Off by Default):**
  * **Auto-Pitch:** Scans the `400–900 Hz` audio band to quickly lock onto the incoming CW note.
  * **Auto-WPM (RX):** Uses a 12-pulse median filter to ignore static crashes (QRN) and smoothly track the incoming station's speed.
  * **Auto-Threshold:** Optional dynamic squelch that adapts to changing band noise and QSB.
  * **Local Sidetone:** Optional clean local tone regeneration in your headphones while decoding weak or noisy signals.
* **Live RBN Spots Integration (`📡 RBN`):** Built-in band selector (`All Bands`, `160m`–`10m`) that opens a dedicated side-by-side window on the **Reverse Beacon Network** pre-filtered for CW spots on your chosen band over the last 15 minutes—making it easy to identify active callsigns while decoding.

### 3. Interactive CW Trainer
* **Practice Modes:**
  * **RX Copy:** Listen to generated Morse code and type what you hear.
  * **TX Practice:** Send the prompted characters using your paddle while keeping the mouse inside the *Active Paddle Zone* for real-time decoding feedback.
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
1. **Find & Lock the Pitch:**
   * Click **Mic Decoder: OFF** to turn it **ON**.
   * Check **🎯 Auto-Pitch** while the station is transmitting: the **Filter (Hz)** slider will automatically move to match the incoming CW tone.
   * **Uncheck 🎯 Auto-Pitch** once the frequency stabilizes—this locks the filter on that exact frequency so nearby signals (QRM) or fading (QSB) won't pull it off-frequency.
2. **Set the Speed:**
   * Set the **Speed (WPM)** slider within ±5 WPM of the incoming station, or briefly check **🔄 Auto-WPM (RX)** until the speed stabilizes and then uncheck it to lock the value.
3. **Calibrate RX Gain & Threshold using the `MIC RX` LED:**
   * Set **RX Gain** around **50%–60%** (so CW peaks reach ~75–85% on the level meter without saturating).
   * Start with **Threshold** low (around `30`, where the red **MIC RX** LED stays solidly lit on background band noise).
   * Slowly increase **Threshold** until the red LED turns **off** during pauses and **blinks cleanly** in sync with incoming DITs and DAHs.
4. **Check Active Stations with `📡 RBN`:**
   * Select your current operating band (e.g., `40m` or `20m`) in the decoder panel and click **📡 RBN** to view live CW stations spotted on that band in a side-by-side window.

---

## 📄 License
Open-source project released for the amateur radio community. Feel free to fork, modify, and share. **73!**

---
---

# 🇮🇹 Italiano

Un **Keyer CW, Decoder Audio/USB e Trainer Interattivo** leggero, a singolo file e a latenza zero, sviluppato interamente in HTML5, CSS3 e Web Audio API. Non richiede installazioni, server o librerie esterne.

---

## ✨ Caratteristiche Principali

### 1. Keyer CW a Bassissima Latenza
* **Modalità Keyer:** Supporta **Iambic Mode B**, **Iambic Mode A** e **Tasto Verticale**.
* **Ingressi Flessibili:**
  * **Mouse / Adattatori Paddle USB (es. Vband):** *Zona Paddle Attiva* dedicata con supporto per tasto sinistro, destro, centrale e tasti laterali.
  * **Tastiera:** Usa `CTRL Sinistro` / `CTRL Destro` oppure i tasti `X` (DIT) e `Z` (DAH).
  * **Mappatura Personalizzata:** Funzione *Impara Palette* per assegnare qualsiasi tasto del mouse o della tastiera, più inversione rapida delle palette (`⇄`).
* **Controllo Completo di Tempi e Tono:** Velocità caratteri regolabile (**8–45 WPM**), **spazio Farnsworth** (`1x–5x`), **Peso / Weight** (`30%–70%`) e **Tono Audio** (`400–900 Hz`).

### 2. Decoder CW Live da Microfono / Interfaccia USB Radio
* **Decodifica da Mic / Line-In:** Decodifica il codice Morse direttamente dal microfono del PC o dall'**interfaccia audio USB del ricetrasmettitore**, nascondendo automaticamente la sezione del paddle quando è attivo per offrire il massimo spazio alla finestra di lettura.
* **Controlli RX Dedicati:**
  * **Slider Sincronizzati Filter (Hz) e Speed (WPM):** Permettono di regolare la frequenza centrale del filtro (`400–900 Hz`) e la velocità di decodifica (`8–45 WPM`) direttamente nel pannello del decoder (sincronizzati in tempo reale con gli slider principali in alto).
  * **Guadagno RX** con curva quadratica (`5%–150%`) per attenuare con precisione i segnali USB ad alto livello provenienti dalla radio senza saturare.
  * **Indicatore visivo Livello Segnale** con soglia **Threshold** regolabile (`10–255`) e LED rosso **MIC RX**.
* **Funzioni Smart & Audio (Spente di default):**
  * **Auto-Pitch:** Scansiona la banda audio `400–900 Hz` per agganciare rapidamente la nota CW in arrivo.
  * **Auto-WPM (RX):** Usa un filtro mediano su 12 impulsi per ignorare gli scarichi statici (QRN) e seguire in modo stabile la velocità del corrispondente.
  * **Auto-Threshold:** Squelch dinamico opzionale che si adatta al rumore di fondo e al QSB.
  * **Sidetone Locale:** Rigenera opzionalmente un tono audio pulito in cuffia durante la decodifica di segnali deboli o disturbati.
* **Integrazione Spot RBN Live (`📡 RBN`):** Selettore rapido di banda (`All Bands`, `160m`–`10m`) che apre una finestra affiancata sul **Reverse Beacon Network** già filtrata sugli spot CW della banda scelta negli ultimi 15 minuti, ideale per verificare i nominativi attivi in frequenza durante la decodifica.

### 3. Trainer CW Interattivo
* **Modalità di Esercitazione:**
  * **Ascolto (RX Copy):** Ascolta il codice Morse generato e digita ciò che senti.
  * **Trasmissione (TX Practice):** Manipola i caratteri proposti tenendo il mouse nella *Zona Paddle Attiva* per ricevere la correzione in tempo reale.
* **Tipi di Esercizio:** Lettere singole, lettere + numeri, nominativi radioamatoriali, gruppi da 5 lettere, gruppi misti da 5 caratteri, codici Q e abbreviazioni CW (`QTH`, `RST`, `73`, ecc.) e **Testo Libero (Free Text)** per esercitarsi con il proprio nominativo, parole o frasi QSO personalizzate.
* **Ripetizione Mirata Intelligente:** Memorizza i caratteri sbagliati o saltati aumentandone la frequenza negli esercizi successivi, con una modalità dedicata al **Ripasso Mirato**.

### 4. Salvataggio Automatico ed Esportazione
* **Auto-Save:** Salva automaticamente nella memoria del browser (`localStorage`) velocità WPM, spazio Farnsworth, peso, frequenza Hz, guadagno RX, soglia e lingua preferita.
* **Esportazione Log:** Scarica il testo decodificato o la sessione di pratica libera in un file `.txt` con un solo clic.

---

## 🚀 Come Utilizzarlo

### Online (GitHub Pages)
Apri l'applicazione direttamente in un browser moderno (**Chrome, Edge, Firefox, Brave**) su connessione sicura `HTTPS` e clicca su **Attiva Audio** per avviare il motore audio.

### In Locale / Download
1. Scarica il file `index.html` (oppure l'ultima versione numerata dalla sezione **Releases** a destra).
2. Fai doppio clic sul file per aprirlo nel browser.

---

## 🎙️ Guida Rapida alla Taratura (Audio USB da Ricetrasmettitore)
Per ottenere una decodifica pulita dall'uscita audio USB della radio, segui questi 4 passaggi:
1. **Trova e Blocca il Pitch (Frequenza):**
   * Clicca su **Decoder Microfono: OFF** per attivarlo (**ON**).
   * Spunta **🎯 Auto-Pitch** mentre la stazione sta trasmettendo: lo slider **Filter (Hz)** si sposterà automaticamente sulla frequenza della nota CW ricevuta.
   * **Togli la spunta a 🎯 Auto-Pitch** non appena il valore si stabilizza: in questo modo blocchi il filtro su quella frequenza esatta evitando che segnali vicini (QRM) o cali di segnale (QSB) spostino la sintonia.
2. **Imposta la Velocità:**
   * Regola lo slider **Speed (WPM)** entro ±5 WPM rispetto alla stazione ricevuta, oppure spunta temporaneamente **🔄 Auto-WPM (RX)** finché la velocità non si stabilizza e poi disattivalo per bloccare il valore.
3. **Taratura di Guadagno RX e Threshold tramite il LED `MIC RX`:**
   * Imposta il **Guadagno RX** intorno al **50%–60%** (in modo che i picchi CW raggiungano circa il 75–85% sulla barra senza saturare).
   * Parti con la **Threshold** bassa (intorno a `30`, dove il LED rosso **MIC RX** resta acceso fisso sul rumore di fondo della banda).
   * Aumenta gradualmente la **Threshold** finché il LED rosso **si spegne nelle pause** e **lampeggia in modo netto** a ritmo dei punti e delle linee ricevute.
4. **Controlla le Stazioni Attive con `📡 RBN`:**
   * Seleziona la banda su cui stai ascoltando (es. `40m` o `20m`) nel pannello del decoder e clicca su **📡 RBN** per visualizzare in tempo reale gli spot CW sulla banda in una finestra affiancata.

---

## 📄 Licenza
Progetto open-source rilasciato per la comunità radioamatoriale. Libero da usare, modificare e condividere. **73!**


