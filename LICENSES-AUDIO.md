# Audio licenses — LP turntable music (v199)

The turntable / `#lpPopover` player in `index.html` plays four tracks of Antonio Vivaldi's
*The Four Seasons* (Le quattro stagioni), one per season, rendered as an electric-guitar
arrangement (v6 — "creamy overdrive Les Paul"). Composition, score source, arrangement and
rendering each have their own terms:

## Credits

- **Composer**: Antonio Vivaldi — *The Four Seasons*, Op. 8 (composed 1723, published 1725) —
  **public domain**.
  - 봄 Spring — Concerto No. 1 in E major, RV 269 — I. Allegro
  - 여름 Summer — Concerto No. 2 in G minor, RV 315 — I. Allegro non molto
  - 가을 Autumn — Concerto No. 3 in F major, RV 293 — I. Allegro
  - 겨울 Winter — Concerto No. 4 in F minor, RV 297 — I. Allegro non molto
- **MIDI score**: Mutopia Project (https://www.mutopiaproject.org/) — typeset score / MIDI,
  **Creative Commons Attribution-ShareAlike 3.0 Unported (CC BY-SA 3.0)**.
- **Electric guitar arrangement & audio rendering**: produced in-house for this app
  (AI-generated, **v6**), derived from the Mutopia Project MIDI — one octave down (−12
  semitones) on a creamy overdrive Les Paul lead over a clean string backing. Offered under
  **CC BY-SA 3.0** as a derivative of the Mutopia score.

## Files in this repository

| Season (KST month) | File in repo | Movement | Length | Size (bytes) | Measured BPM | SHA-256 |
|---|---|---|---|---|---|---|
| 봄 spring (3–5) | `lp-vivaldi-spring.mp3` | Spring RV 269 — I. Allegro | 90.247 s | 2,168,745 | 85.09 | `d6439776f63f658b571cd4d726b086173798d3c447f33dc6294692a8c30a5d8c` |
| 여름 summer (6–8) | `lp-vivaldi-summer.mp3` | Summer RV 315 — I. Allegro non molto | 90.000 s | 2,163,106 | 101.96 | `7b9eb99218d5c01074a845f387f8e393e170eeb108d30e2b4d9b1eb7dd7461ee` |
| 가을 autumn (9–11) | `lp-vivaldi-autumn.mp3` | Autumn RV 293 — I. Allegro | 89.189 s | 2,143,667 | 88.78 | `0deec1d8a1418cc00f01c0e1e7cba5542caa8c02f8eb81a638a65484fa324847` |
| 겨울 winter (12–2) | `lp-vivaldi-winter.mp3` | Winter RV 297 — I. Allegro non molto | 90.476 s | 2,174,408 | 100.74 | `85ee43a6cdd6278be37ff9ce1e2ba3f079595ae9c298b47a637a1fcae4f260f0` |

Total: 4 files, 8,649,926 bytes (≈ 8.65 MB), 359.9 s of audio.
Format: MP3, 192 kbps CBR, 44.1 kHz stereo.

### How the v6 tracks were made (what changed from the MIDI)

- Excerpt: the opening 38 measures, tempo scaled (measured 85–102 BPM), lead transposed one
  octave down (−12 semitones).
- Lead guitar: GeneralUser GS SoundFont — GM 29 Overdrive Guitar (75%) + GM 30 Distortion
  Guitar (25%) RMS blend; two-stage valve-amp overdrive (pre-HPF 110 Hz → tanh drive 2.4,
  bias +0.08 → 900 Hz +2.0 dB mid push → tanh drive 1.55 → 15% dry parallel); cabinet EQ
  (HP 75 Hz, 230 Hz +1.5, lowshelf 260 Hz +2.5, 350 Hz −1.0, 1050 Hz +2.0, 2400 Hz +2.0–3.0
  pick, 3000 Hz +1.5–2.5 presence, LP 5000 Hz 12 dB/oct); light chorus, eighth-note delay
  (294–353 ms), warm room reverb (wet ~0.14).
- Backing: Slow Strings + Cello at original register, −6.5 dB relative to the lead.
- Master: loudness −15 LUFS (true peak ≈ −6 to −7 dBTP), fade-in 0.5 s / fade-out 3.0 s;
  rendered with TinySoundFont + GeneralUser GS SoundFont, encoded with ffmpeg/libmp3lame at
  192 kbps, 44.1 kHz stereo.
- ID3 tags carry title, artist (`Vivaldi / Electric Guitar Arr. (MIDI render)`), album and a
  description of the arrangement.

### Where the attribution is shown

- `#lpPopover` footer in `index.html`:
  `Vivaldi: The Four Seasons (Electric Guitar Arr.)`
- MP3 ID3 tags (`title`, `artist`, `album`, `comment`).

## Removed tracks (pre-v196)

The three previously used background tracks — `lp-music-1-sweet-acoustic.mp3`,
`lp-music-2-cozy-jazz.mp3`, `lp-music-3-soft-piano.mp3` — were generated for the app in earlier
versions (v131/v184) and were removed from this repository when the turntable switched to the
Four Seasons. Nothing in this repository references them (a working backup stays outside the
repository at `work/lp-backup-v195/`).
