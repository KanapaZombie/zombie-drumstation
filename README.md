# ZOMBIE DRUMSTATION · 808 / 909 / ZMB DSP

A zero-dependency, browser-based **8-channel hybrid DSP & sample drum machine step sequencer** built with vanilla HTML, CSS, and the Web Audio API. Inspired by classic analog drum machines (TR-808, TR-909), industrial FM percussion synthesis, and custom sample kits—wrapped in a high-contrast brutalist interface.

![Web Audio API](https://img.shields.io/badge/Web_Audio_API-DSP_&_PCM-yellow?style=flat-square) ![Zero Dependencies](https://img.shields.io/badge/Dependencies-None_\(Single_File\)-black?style=flat-square) ![WAV Export](https://img.shields.io/badge/WAV_Export-16--bit_%7C_Mono_%7C_44.1kHz-red?style=flat-square)

---

## Key Features

### 1\. Four Switchable Sound Engines Per Channel

Each of the **8 percussion channels** (`01 BD`, `02 SD`, `03 LT`, `04 MT`, `05 HT`, `06 CH`, `07 OH`, `08 CP`) can be switched independently—or globally—between four distinct synthesis and playback engines:

- **`TR-808` (Analog Modeling):** Bridge-T style sine sub-bass kick with long pitch decay, dual-triangle snare body, cross-coupled rimshot, 6-oscillator inharmonic square metallic hats, and 4-burst bandpass handclap.  
- **`TR-909` (Hybrid Punch):** Punchy triangle/sine pitch-sweep kick with sharp beater transient click, twin-oscillator snare with crisp high-pass wire noise, and bright airy cymbals.  
- **`ZMB` (ZombieDrums FM):** Inharmonic FM carrier/modulator percussion, wavefold saturation, laser FM zaps, and metallic clangs.  
- **`SMP` (Zombie Drumkit Sample Engine):** Pre-loaded with 8 custom synthesized PCM percussion samples (`ZMB_KICK_01` through `ZMB_CLAP_08`), plus a **Load WAV** button to import your own `.wav`, `.mp3`, or `.ogg` audio files onto any channel.

### 2\. Per-Channel DSP Sculpting & Insert FX

- **6 Real-Time Parameters:** Fine-tune **Tune / Pitch**, **Decay / Tail**, **Snap / Click**, **Tone / FM**, **Drive / Grit**, and **Channel Level** for any selected channel.  
- **7 Per-Channel Insert Effects:** Cycle through `RING MOD`, `FOLDBACK`, `BITCRUSH`, `COMB METAL`, `STUTTER`, `SLAP ECHO`, and `SHIMMER`, or randomize across all channels with **FX Chaos**.  
- **DSP Mutation:** One-click **Mutate DSP** subtly randomizes synthesis parameters across all 8 channels for instant industrial and IDM variations.

### 3\. 16-Step Sequencer & Groove Engine

- **3-State Step Triggers:** Click once for a standard hit, twice for an **Accent** (+Drive & Snap), and three times to clear.  
- **Channel Controls:** Individual **Mute (`M`)**, **Solo (`S`)**, click-to-audition headers, and global **Shuffle / Swing** control (`0%–50%`).  
- **Built-in Beat Presets:** Instant grooves for **808 Electro**, **909 Techno**, and **Zombie IDM**.

### 4\. Master Bus Dynamics & Metering

- All 8 channels route through a **Bus Saturator → Bus Compressor → Auto Makeup Gain → Brickwall Limiter**.  
- Live real-time meters display **Compressor Gain Reduction (GR)**, **Limiter GR**, and **Master Peak (dB)**.

### 5\. Sample-Accurate WAV Loop Recorder

- Record **1, 2, 3, or 4 bars** synced cleanly to the sequencer downbeat and tempo (`60–200 BPM`).  
- Automatically sums to mono, resamples to **44,100 Hz**, encodes a **16-bit PCM `.wav`** file, and downloads it directly to your device.

### 6\. Dual Brutalist Themes

- Toggle instantaneously between **Acid Yellow** (yellow on pitch black) and **Zombie Red** (crimson on pitch black), persisted automatically via `localStorage`.

---

## Quick Start & Hosting

Because the entire application lives inside a single self-contained `index.html` file with zero external libraries or build tools required:

1. **Run Locally:** Clone or download this repository and double-click `index.html` to open it in any modern browser (Chrome, Firefox, Edge, Safari).  
2. **Deploy on GitHub Pages:**  
   - Push `index.html` and `README.md` to your GitHub repository.  
   - Go to **Settings → Pages**.  
   - Under **Build and deployment**, select **Deploy from a branch**, choose `main` (`/root`), and click **Save**.

---

## Controls & Shortcuts

| Control | Action |
| :---- | :---- |
| **`Spacebar`** | Play / Stop sequencer transport |
| **Step Grid Click** | `1x` \= Hit · `2x` \= Accent · `3x` \= Off |
| **Engine Badge (`808`/`909`/`ZMB`/`SMP`)** | Cycle sound engine for that channel |
| **Channel Name Click** | Select channel in DSP Inspector & audition sound |
| **`● REC WAV`** | Capture 1–4 bars as `16-bit / Mono / 44.1kHz` `.wav` |

---

## License

MIT License — free to use, modify, remix, and sample in your own productions.