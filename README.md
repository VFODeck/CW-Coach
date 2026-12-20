<img width="522" height="296" alt="image" src="https://github.com/user-attachments/assets/e6029532-dc7f-40a3-94bf-a0244405eab5" />

# ⚡ CW-Coach & Decoder

🌐 **English** | [🇮🇹 Italiano](#-italiano)

👉 **Live Web App: **[https://github.io](https://vfodeck.github.io/CW-Coach/)** 

A lightweight, single-file, zero-latency **Interactive Morse Code (CW) Coach, Virtual TX Keyer, and Audio/USB Decoder** built entirely with vanilla HTML5, CSS3, and the Web Audio API. Runs smoothly on **Windows, Mac, Linux, Android, and iOS/iPadOS** with no installation, backend, or external libraries required.

---

## ✨ Key Features

### 1. Interactive CW Coach & Trainer
Designed to build real-world sending and head-copying skills at your own pace:
* **Dual Training Modes:**
  * **🎧 RX Copy (Listen & Type):** Listen to crisp, click-free Morse code generated at your chosen speed and type what you hear with instant character-by-character feedback.
  * **⚡ TX Practice (Send with Paddle):** Practice sending the prompted characters using your paddle or keyboard while keeping the mouse inside the *Active Paddle Zone* for real-time decoding verification.
* **Comprehensive Exercise Library:**
  * Single letters, alphanumeric characters (`A–Z`, `0–9`), realistic amateur radio callsigns, 5-letter code groups, mixed 5-character groups, and essential Q-codes / CW abbreviations (`QTH`, `RST`, `QRZ`, `73`, etc.).
  * **Free Text Mode:** Enter your own callsign, QTH, name, or custom QSO phrases. You can use it in **TX Practice** to build muscle memory on your own callsign, or switch to **RX Listen-Only mode** to train your ear to instantly recognize the rhythm and melody of your callsign and key contest/QSO words without looking at the screen.
* **Smart Spaced Repetition:** Automatically tracks missed or skipped characters and increases their frequency in upcoming drills, with a dedicated **🎯 Targeted Review** mode focused exclusively on your weak characters.

### 2. Virtual TX Keyer (Local Practice & Sidetone Engine)
A responsive virtual keyer engineered for zero-latency local practice and training (generates clean local sidetone without keying a physical transceiver):
* **Keyer Modes:** Supports **Iambic Mode B**, **Iambic Mode A**, and **Straight Key**.
* **Flexible Input:**
  * **Mouse / USB Paddle Adapters (e.g., Vband):** Dedicated fixed-position *Active Paddle Zone* supporting Left, Right, Middle, and Side mouse buttons.
  * **Keyboard:** Use `Left CTRL` / `Right CTRL` or `X` (DIT) / `Z` (DAH).
  * **Custom Mapping:** Built-in *Learn Paddles* wizard to assign any mouse button or keyboard key, plus one-click paddle swap (`⇄`).
* **Full Timing & Tone Control:** Adjustable character speed (**8–45 WPM**), **Farnsworth spacing** (`1x–5x` to learn characters at full speed with wider gaps), **Weight** (`30%–70%`), and **Sidetone Pitch** (`400–900 Hz`).

### 3. Live CW Audio & Radio USB Decoder
A visual backup and reading aid for monitoring band activity or verifying callsigns during QSOs and contests:
* **Mic / Line-In Decoding:** Decodes Morse code directly from your PC's USB transceiver audio interface or microphone, automatically hiding the paddle zone and expanding the log window while active to maximize readability.
* **Real-Time Syntax Highlighting:** Automatically color-codes key QSO elements in the decoded log window as they arrive (while keeping `.txt` exports plain text):
  * 🟡 **Gold Yellow:** Amateur radio callsigns (e.g., `I1ABC`, `DL4XYZ`, `W1AW/P`, automatically separated if joined after `CQ` or `DE`).
  * 🟠 **Coral Orange:** RST signal reports (e.g., `599`, `5NN`, `579`, `559`).
  * 🔵 **Sky Blue:** Q-codes (`QTH`, `QRZ`, `QSL`, `QRM`, `QSB`, etc.) and common CW prosigns/abbreviations (`CQ`, `DE`, `TU`, `73`, `BK`, etc.).
  * 🟢 **Phosphor Green:** General text, punctuation, and bracketed prosigns (`<AR>`, `<BK>`).
* **Dedicated RX Controls:**
  * **Synchronized Filter (Hz) & Speed (WPM) Sliders:** Adjust center frequency (`400–900 Hz`) and decoding speed (`8–45 WPM`) directly inside the decoder panel (synced in real time with the top sliders).
  * **RX Gain** quadratic attenuator (`5%–150%`) to handle high-level transceiver audio without clipping.
  * Visual **Signal Level VU-meter** with wide-throw **Threshold** slider (`10–255` for 1-point precision) and **MIC RX** LED indicator.
* **Smart Tracking & Calibration Tools:**
  * **Auto-Threshold (ON by default):** Asymmetric Peak-Hold dynamic squelch that locks quickly onto incoming CW peaks while decaying slowly during pauses—delivering near-manual accuracy while adapting to weaker stations and QSB.
  * **Auto-WPM (RX) (ON by default):** Uses a 12-pulse median filter to ignore static crashes (QRN) and smoothly track the incoming station's speed.
  * **Pitch-Test (OFF by default):** Temporarily scans the `400–900 Hz` audio band to measure and center the incoming CW tone; once the frequency stabilizes, uncheck it to lock the filter in place.
  * **Local Sidetone (OFF by default):** Optional clean local tone regeneration in your headphones while monitoring weak or noisy signals.
* **Live RBN Spots Integration (`📡 RBN`):** Built-in band selector (`All Bands`, `160m`–`10m`) that opens a side-by-side window on the **Reverse Beacon Network** pre-filtered for CW spots on your chosen band over the last 15 minutes.

### 4. Persistent Settings & Log Export
* **Auto-Save:** Automatically saves your WPM, Farnsworth spacing, weight, pitch, RX gain, threshold, and language preference in browser `localStorage`.
* **Log Export:** Download your decoded log or practice session as a clean `.txt` file with one click.

---

## 🚀 How to Use (PC, Mac, Tablet & Smartphone)

### 1. Run Locally (Recommended – Works Offline)
1. Download `index.html` (or grab the latest versioned `.html` file from the **Releases** section on the right).
2. Double-click the file to open it directly in your browser (**Chrome, Edge, Safari, Firefox, Brave**) on **Windows, Mac, Linux, or Android**. No installation or internet connection required.

### 2. Try Online (Instant Live Demo)
Launch the app directly in your browser without downloading anything:
👉 **[https://github.io](https://vfodeck.github.io/CW-Coach/)**

---

## ⛰️ Portable Field Aid (POTA / SOTA & Non-USB Radios)
While true CW proficiency always comes from ear training, having a lightweight visual backup can be a helpful field aid during busy **POTA / SOTA activations** or when operating older/QRP transceivers without a built-in USB soundcard or embedded decoder:
* **Wireless Acoustic Coupling (Tablet / Smartphone):** Open the live HTTPS link on an Android tablet or smartphone (granting microphone permission in your browser) and place it ~15–20 cm from your portable transceiver's speaker at moderate volume—no cables needed.
* **3.5 mm Audio Cable (Radios without USB):** Connect a standard 3.5 mm audio cable from the transceiver's `Phones` / `Ext Spkr` jack to your PC's `Line-In` (or `Mic-In` via a TRRS splitter on laptops). Keep the radio's AF volume low and adjust **RX Gain** around `30%–50%` so peaks stay clean without clipping. *(Optional: a small 3.5 mm ground-loop isolator prevents hum between radio and PC).*

---

## 🎙️ Quick RX Calibration Guide
**Auto-Threshold** and **Auto-WPM (RX)** are active out of the box so you can start right away:
1. **Measure & Lock the Pitch (`🎯 Pitch-Test`):**
   * Click **Mic Decoder: OFF** to turn it **ON**.
   * Check **🎯 Pitch-Test** while a station is transmitting: the **Filter (Hz)** slider will automatically center on the incoming CW tone.
   * **Uncheck 🎯 Pitch-Test** after 2–3 seconds once the frequency stabilizes—this locks the filter on that exact frequency so nearby signals (QRM) or fading (QSB) won't pull it off-frequency.
2. **Set RX Gain:**
   * Adjust **RX Gain** around **60%–80%** (for USB audio) or **30%–50%** (for `Phones` cable) so CW peaks drive the level meter cleanly without saturating.
3. **Check Active Stations with `📡 RBN`:**
   * Select your current operating band (e.g., `40m` or `20m`) in the decoder panel and click **📡 RBN** to view live CW spots on that band in a side-by-side window.

---

## 📄 License
Released under the **MIT License** for the amateur radio community. Free to use, modify, and share. **73!**

---
---

# 🇮🇹 Italiano

👉 **Live Web App: **[https://github.io](https://vfodeck.github.io/CW-Coach/)** 

Un **Trainer Interattivo per il Codice Morse (CW), Keyer Virtuale TX e Decoder Audio/USB** leggero, a singolo file e a latenza zero, sviluppato interamente in HTML5, CSS3 e Web Audio API. Funziona su **Windows, Mac, Linux, Android e iOS/iPadOS** senza alcuna installazione, server o libreria esterna.

---

## ✨ Caratteristiche Principali

### 1. Coach & Trainer CW Interattivo
Progettato per sviluppare una reale padronanza nell'ascolto a orecchio e nella trasmissione con il paddle:
* **Doppia Modalità di Esercitazione:**
  * **🎧 Ascolto (RX Copy):** Ascolta il codice Morse generato in modo pulito alla velocità impostata e digita ciò che senti con verifica immediata carattere per carattere.
  * **⚡ Trasmissione (TX Practice):** Manipola i caratteri proposti usando il tuo paddle o la tastiera mantenendo il cursore nella *Zona Paddle Attiva* per la decodifica e correzione in tempo reale.
* **Libreria Completa di Esercizi:**
  * Lettere singole, caratteri alfanumerici (`A–Z`, `0–9`), nominativi radioamatoriali realistici, gruppi da 5 lettere, gruppi misti da 5 caratteri, codici Q e abbreviazioni CW essenziali (`QTH`, `RST`, `QRZ`, `73`, ecc.).
  * **Modalità Testo Libero (Free Text):** Inserisci il tuo nominativo, il tuo QTH, il tuo nome o frasi QSO personalizzate. Puoi usarla in **Trasmissione (TX)** per memorizzare i movimenti sul tuo nominativo, oppure impostarla in **solo Ascolto (RX)** per abituare l'orecchio a riconoscere al volo la melodia e il ritmo del tuo nominativo e delle parole chiave di traffico senza guardare lo schermo.
* **Ripetizione Mirata Intelligente:** Memorizza automaticamente i caratteri sbagliati o saltati aumentandone la frequenza negli esercizi successivi, con una modalità dedicata al **🎯 Ripasso Mirato** concentrata solo sui caratteri più ostici.

### 2. Keyer Virtuale TX (Pratica Locale & Motore Sidetone)
Un keyer virtuale reattivo progettato per l'addestramento locale a latenza zero (genera un tono sidetone pulito senza mandare in trasmissione un ricetrasmettitore reale):
* **Modalità Keyer:** Supporta **Iambic Mode B**, **Iambic Mode A** e **Tasto Verticale**.
* **Ingressi Flessibili:**
  * **Mouse / Adattatori Paddle USB (es. Vband):** *Zona Paddle Attiva* dedicata a posizione fissa con supporto per tasto sinistro, destro, centrale e tasti laterali.
  * **Tastiera:** Usa `CTRL Sinistro` / `CTRL Destro` oppure i tasti `X` (DIT) e `Z` (DAH).
  * **Mappatura Personalizzata:** Funzione *Impara Palette* per assegnare qualsiasi tasto del mouse o della tastiera, più inversione rapida delle palette (`⇄`).
* **Controllo Completo di Tempi e Tono:** Velocità caratteri regolabile (**8–45 WPM**), **spazio Farnsworth** (`1x–5x` per imparare i caratteri alla velocità reale con pause più ampie), **Peso / Weight** (`30%–70%`) e **Tono Audio** (`400–900 Hz`).

### 3. Decoder CW Live da Microfono / Interfaccia USB Radio
Un supporto visivo per monitorare l'attività in banda o verificare nominativi durante QSO e contest:
* **Decodifica da Mic / Line-In:** Decodifica il codice Morse direttamente dall'interfaccia audio USB del ricetrasmettitore o dal microfono, nascondendo automaticamente la sezione del paddle ed espandendo la finestra nera del log quando è attivo per offrire la massima leggibilità.
* **Evidenziazione Intelligente a Colori in Tempo Reale:** Colora automaticamente gli elementi chiave del QSO nella finestra di decodifica mentre scorrono (mantenendo pulito il testo esportato in `.txt`):
  * 🟡 **Giallo Oro:** Nominativi radioamatoriali (es. `I1ABC`, `DL4XYZ`, `W1AW/P`, staccati automaticamente se attaccati dopo `CQ` o `DE`).
  * 🟠 **Arancione Corallo:** Rapporti RST (es. `599`, `5NN`, `579`, `559`).
  * 🔵 **Azzurro Cielo:** Codici Q (`QTH`, `QRZ`, `QSL`, `QRM`, `QSB`, ecc.) e abbreviazioni/comandi CW principali (`CQ`, `DE`, `TU`, `73`, `BK`, ecc.).
  * 🟢 **Verde Fosforo:** Testo normale, interpunzione e prosigns tra parentesi angolari (`<AR>`, `<BK>`).
* **Controlli RX Dedicati:**
  * **Slider Sincronizzati Filter (Hz) e Speed (WPM):** Permettono di regolare la frequenza centrale del filtro (`400–900 Hz`) e la velocità di decodifica (`8–45 WPM`) direttamente nel pannello del decoder (sincronizzati in tempo reale con gli slider principali in alto).
  * **Guadagno RX** con curva quadratica (`5%–150%`) per attenuare con precisione i segnali audio provenienti dalla radio senza saturare.
  * **Indicatore visivo Livello Segnale** con barra **Threshold** allungata (`10–255` per regolazione precisa al singolo punto) e LED rosso **MIC RX**.
* **Automatismo & Strumenti di Taratura:**
  * **Auto-Threshold (ON di default):** Squelch dinamico asimmetrico (*Peak-Hold*) che aggancia rapidamente i picchi CW e scende molto lentamente durante le pause, offrendo una pulizia paragonabile alla soglia manuale ma adattandosi anche a segnali più deboli o con QSB.
  * **Auto-WPM (RX) (ON di default):** Usa un filtro mediano su 12 impulsi per ignorare gli scarichi statici (QRN) e seguire in modo stabile la velocità del corrispondente.
  * **Pitch-Test (OFF di default):** Scansiona temporaneamente la banda audio `400–900 Hz` per misurare e centrare la nota CW in arrivo; una volta stabilizzata la frequenza, va disattivato per bloccare il filtro sul valore trovato.
  * **Sidetone Locale (OFF di default):** Rigenera opzionalmente un tono audio pulito in cuffia durante l'ascolto di segnali deboli o disturbati.
* **Integrazione Spot RBN Live (`📡 RBN`):** Selettore rapido di banda (`All Bands`, `160m`–`10m`) che apre una finestra affiancata sul **Reverse Beacon Network** già filtrata sugli spot CW della banda scelta negli ultimi 15 minuti.

### 4. Salvataggio Automatico ed Esportazione Log
* **Auto-Save:** Salva automaticamente nella memoria del browser (`localStorage`) velocità WPM, spazio Farnsworth, peso, frequenza Hz, guadagno RX, soglia e lingua preferita.
* **Esportazione Log:** Scarica il testo decodificato o la sessione di pratica libera in un file `.txt` pulito con un solo clic.

---

## 🚀 Come Utilizzarlo (PC, Mac, Tablet e Smartphone)

### 1. Uso in Locale (Consigliato – Funziona anche Offline)
1. Scarica il file `index.html` (oppure l'ultima versione numerata dalla sezione **Releases** a destra).
2. Fai doppio clic sul file per aprirlo direttamente nel tuo browser (**Chrome, Edge, Safari, Firefox, Brave**) su **Windows, Mac, Linux o Android**. Non richiede installazione né connessione Internet.

### 2. Prova Online (Demo Immediata)
Avvia l'applicazione direttamente dal browser senza scaricare nulla:

👉 **[https://github.io](https://vfodeck.github.io/CW-Coach/)**

---

## ⛰️ Supporto Portatile sul Campo (POTA / SOTA e Radio senza USB)
Sebbene la vera padronanza del CW nasca sempre dall'allenamento dell'orecchio, disporre di un piccolo riscontro visivo può rappresentare un utile aiuto sul campo durante le attivazioni **POTA / SOTA** più affollate o quando si utilizzano apparati datati / QRP sprovvisti di scheda audio USB o decoder integrato:
* **Accoppiamento Acustico Senza Cavi (Tablet / Smartphone):** Apri il link live HTTPS su un tablet o smartphone Android (consentendo l'accesso al microfono nel browser) e posizionalo a circa 15–20 cm dall'altoparlante del ricetrasmettitore portatile a volume moderato: nessun cavo necessario.
* **Cavo Audio da 3,5 mm (Radio senza porta USB):** Collega un normale cavo audio da 3,5 mm dall'uscita `Phones` / `Ext Spkr` della radio all'ingresso `Line-In` del PC (oppure `Mic-In` tramite sdoppiatore TRRS sui portatili). Mantieni basso il volume AF della radio e regola il **Guadagno RX** intorno al `30%–50%` affinché i picchi non saturino. *(Opzionale: un piccolo isolatore di massa audio da 3,5 mm elimina eventuali ronzii tra radio e PC).*

---

## 🎙️ Guida Rapida alla Taratura RX
**Auto-Threshold** e **Auto-WPM (RX)** sono già attivi all'avvio per permetterti di iniziare subito:
1. **Misura e Blocca il Pitch (`🎯 Pitch-Test`):**
   * Clicca su **Decoder Microfono: OFF** per attivarlo (**ON**).
   * Spunta **🎯 Pitch-Test** mentre una stazione sta trasmettendo: lo slider **Filter (Hz)** si centrerà automaticamente sulla frequenza della nota CW ricevuta.
   * **Togli la spunta a 🎯 Pitch-Test** dopo 2–3 secondi non appena il valore si stabilizza: in questo modo blocchi il filtro su quella frequenza esatta evitando che segnali vicini (QRM) o cali di segnale (QSB) spostino la sintonia.
2. **Regola il Guadagno RX:**
   * Imposta il **Guadagno RX** intorno al **60%–80%** (per audio USB) oppure **30%–50%** (per cavo da presa `Phones`) in modo che i picchi CW muovano con decisione la barra del livello senza saturare.
3. **Controlla le Stazioni Attive con `📡 RBN`:**
   * Seleziona la banda su cui stai ascoltando (es. `40m` o `20m`) nel pannello del decoder e clicca su **📡 RBN** per visualizzare in tempo reale gli spot CW sulla banda in una finestra affiancata.

---

## 📄 Licenza
Rilasciato sotto **Licenza MIT** per la comunità radioamatoriale. Libero da usare, modificare e condividere. **73!**






