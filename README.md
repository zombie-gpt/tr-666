# TR-666 ZED

Hybrid Remixed Step Drum Synthesizer, **THE AMEN BREAK** Sliced Oneshot Sampler (`AKAI MPC-1000` / `SP-1200` / `S950` / `Amiga 8-bit`), Ambient Space Drone, and `REC SESSION` 16-bit Mono 44.1kHz WAV Workstation.

## Core Architecture
1. **10-Track Hybrid Sequencer Matrix (4-State Steps):**
   - `1x` = Standard Hit, `2x` = Accented Hit (`+Drive`), `3x` = **IDM Ratchet Burst** (micro-subdivided 3x/4x trigger inside a single 16th step), `4x` = Off.
   - Per-track hybrid emulation selector (`TR-808`, `TR-909`, `Machinedrum FM`, `AKAI MPC-1000`, `DX7 Inharmonic`, `E-mu SP-1200`, `AKAI S950`).
2. **THE AMEN BREAK Sliced Oneshots:**
   - Pre-baked zero-GC-overhead `AudioBuffer` pool of 8 classic Amen Break chops (`SL-01` Kick 1 through `SL-08` Reverse Snare Pull) playable both on Tracks 09–10 and directly via the 8 MPC-style trigger pads.
3. **Master Output Chain (`3-BAND EQ -> COMPRESSOR -> -6.0dB BRICKWALL LIMITER`):**
   - Low Shelf (`110 Hz`), Peaking Mid (`1.4 kHz`), and High Shelf (`6.8 kHz`) feeding a Bus Compressor and `-6.0 dB` Brickwall Limiter with live Gain Reduction & Peak telemetry.
4. **REC SESSION & 16-Bit Mono 44.1kHz WAV Export:**
   - Captures 1, 2, 3, or 4 exact tempo-locked bars post-limiter and exports uncompressed 16-bit PCM mono `44100 Hz` `.wav` files.
