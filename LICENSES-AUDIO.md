# Audio licenses — LP turntable music (v202)

The turntable / `#lpPopover` player in `index.html` plays four gentle seasonal tracks, one
per season: **Original Seasonal Instrumental · 4 Seasons**.

## Credits

All four tracks are **original, AI-generated instrumental recordings created for this app**
(v202, 2027-01-02). They are wordless instrumentals produced from text prompts by the app's
music-generation tool — **no external scores, no third-party recordings, no samples and no
other composers' works** were used, so the tracks carry no third-party license or attribution
obligation for this project.

- **Composition & performance**: original, AI-generated (instrumental, no vocals, no lyrics).
- **Production**: generated with the media-generation `music` tool, one prompt per season
  (Spring · Summer · Autumn · Winter), ~1 min 30 s each.
- **Content credentials**: each MP3 carries C2PA provenance metadata in its ID3 `GEOB`
  (`application/c2pa`) frame; there are no title/artist/album text tags.

### Season prompts (summary)

- **봄 Spring — 햇살 창가의 어쿠스틱 (Spring · Acoustic Folk)**: fingerstyle nylon-string
  acoustic guitar, soft felt piano accents, airy flute / warm shaker — bright, peaceful,
  unobtrusive, soft vinyl-like warmth.
- **여름 Summer — 오후의 보사노바 (Summer · Bossa & Cafe Jazz)**: breezy bossa nova and soft
  cafe jazz — warm nylon guitar, mellow Rhodes chords, very soft upright bass, whisper-light
  brushed percussion.
- **가을 Autumn — 노을 서재의 로파이 (Autumn · Lo-fi Jazz)**: mellow lo-fi jazz — warm
  vintage electric piano, gentle muted jazz guitar, walking upright bass, brushed snare, soft
  warm room ambience.
- **겨울 Winter — 눈 오는 밤의 피아노 (Winter · Felt Piano)**: slow, tender felt piano solo
  with a whisper-thin warm string pad — soft, mellow, no percussion.

## Files in this repository

| Season (KST month) | File in repo | Title / Subtitle | Length | Size (bytes) | SHA-256 |
|---|---|---|---|---|---|
| 봄 spring (3–5) | `lp-season-spring.mp3` | 봄 — 햇살 창가의 어쿠스틱 · Spring · Acoustic Folk | 89.304 s | 2,151,104 | `93949af5d46c200a25e3d87fc1fc845de68a927d6ca12afdf63f5a065d779b06` |
| 여름 summer (6–8) | `lp-season-summer.mp3` | 여름 — 오후의 보사노바 · Summer · Bossa & Cafe Jazz | 90.288 s | 2,174,720 | `025af561237192cc4f96c17932d5f80c3808abf663ac7bf6eea181145c37392a` |
| 가을 autumn (9–11) | `lp-season-autumn.mp3` | 가을 — 노을 서재의 로파이 · Autumn · Lo-fi Jazz | 89.232 s | 2,149,376 | `c0dceaf8de7ef63a01024b192d8bed8fe159c7cd19969363a5b37f85d88295a5` |
| 겨울 winter (12–2) | `lp-season-winter.mp3` | 겨울 — 눈 오는 밤의 피아노 · Winter · Felt Piano | 86.616 s | 2,086,592 | `6c88f30a4c2dff7477a56625769f9e18a5630dff3b5a86ee8ba1673278ff992e` |

Total: 4 files, 8,561,792 bytes (≈ 8.20 MiB), 355.4 s of audio.
Format: MP3, 192 kbps CBR, 48 kHz stereo.
(Working copies of the generated files live outside the repository at
`downloads/lp-season-{spring,summer,autumn,winter}-gentle.mp3`.)

### Where the attribution is shown

- `#lpPopover` footer in `index.html`:
  `Original Seasonal Instrumental · 4 Seasons`
- MP3 metadata: C2PA content credentials (ID3 `GEOB` `application/c2pa`).

## Removed tracks (pre-v202)

- The v199 Four Seasons electric-guitar arrangement tracks — `lp-vivaldi-spring.mp3`,
  `lp-vivaldi-summer.mp3`, `lp-vivaldi-autumn.mp3`, `lp-vivaldi-winter.mp3` (derived from
  Mutopia Project MIDI, CC BY-SA 3.0) — were removed from this repository when the turntable
  switched to the original seasonal instrumentals. Nothing in this repository references them.
- The earlier background tracks — `lp-music-1-sweet-acoustic.mp3`,
  `lp-music-2-cozy-jazz.mp3`, `lp-music-3-soft-piano.mp3` — were removed at v199 (a working
  backup stays outside the repository at `work/lp-backup-v195/`).
