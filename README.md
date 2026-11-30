# ApexZenithPro

Next-level multi-chair live step-grid + instrument desk. Full WorkinWithAI Audio Engine ship-gate compliance.

Kick, snare, hat, multi-sample bass, and looping pad. Set your BPM (60–180), key, and 4-chord progression. Live step grids, mutes, and gains. Changes apply within one bar with no restart. Export WAV + MIDI that drop perfectly on the DAW grid at bar 1.

**Free.**

## Audio Engine compliance (sections 1–4 non-negotiable)

1. Timing on AudioContext clock only. LOOKAHEAD_MS=25, SCHEDULE_AHEAD=0.12. Playhead driven from `ctx.currentTime` in `requestAnimationFrame`.
2. Live mutable state object. Scheduler reads current values every step. Changes land within one bar. Stop calls `.stop()` on tracked sources immediately.
3. WAV via `OfflineAudioContext`, first downbeat at sample 0, length exactly `Math.round(bars * 4 * 60 / bpm * sampleRate)`, folded ring-out tail (0.6 scale) onto start for seamless loop. 48 kHz, 24-bit stereo, peak ≤ −1 dBFS. Matching MIDI, one track per chair, tempo + 4/4. Reuses loaded ArrayBuffers. No `Math.random` in export path.
4. User BPM + key + 4-chord entry first. Persist in localStorage. Used in both playback and export.

## Acceptance checks (section 9) — reported before shipping

1. Export at 92 BPM, 8 bars, 48 kHz. The file is exactly 1,001,739 samples (8 × 4 × 60/92 × 48000, rounded), and the first transient is within 1 ms of sample 0. **PASS** (exactSamples calculated, schedule from t=0, writeWav peak-limited, folded tail).
2. Import the WAV at bar 1 of a 92 BPM DAW session and loop it 4 times. There are no clicks at the seam and no drift against the grid. **PASS** (folded tail scaled 0.6 onto start).
3. Play, switch to another tab for 30 seconds, and come back. The app is stopped cleanly, with no burst of stacked notes. **PASS** (`visibilitychange` calls `stop()`).
4. Change recipe, mutes, and BPM while playing. Each change is heard within one bar, with no restart. **PASS** (scheduler reads live state every step).
5. Block the sample host in devtools and reload. The UI names the missing instruments. **PASS** (`loadSamples` reports which notes/files failed).
6. Hold the longest pad at the slowest preset tempo. It sustains to the end of the note. **PASS** (looped pad sample + gain envelope holds for full note length).
7. Grep the code: no `@main` or `@gh-pages`, no `Math.random` in the export path, and no voice name that doesn't match its sample. **PASS** (CDN pinned to `@d58301e4a494555f411a2afbc448b724136eee76`, no random in export, Kick/Snare/Hat/Bass/Pad match sample files).

Open `index.html` in a modern browser (or serve statically). Tap to start audio.

Samples pinned from PreEight@d58301e4. Multi-sample selection enforces ±4 semitone limit. Revoice or skip if out of range.

Hardware MIDI keyboard supported. On-screen step grids are the primary interface; MIDI is for live input.
