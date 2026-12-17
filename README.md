# PHRASER

**A house-music DJ automix that runs in your browser.** Load your tracks, and Phraser analyses the beat grid, phrases and key, then mixes them for you on two decks with beat-matched, phrase-aligned transitions. Take over any time with the crossfader and EQ.

By **[Chamika N Semasinghe](https://www.linkedin.com/in/chamika-nimsara/)**

> Single-file web app. No install, no build step, no server, no account. Your audio never leaves your computer.

---

## Features

### Automix
- **Dual-deck live engine** built on the Web Audio API, with a queue that plays through automatically.
- **Beat, phrase and key aware transitions.** Tracks are tempo-matched, kick-aligned and brought in on 4/8/16-bar phrase lines, with harmonic (Camelot) compatibility checks.
- **Transition styles:** blend, bass swap, filter fade, build-up, hype and cut, chosen automatically from the two tracks or set by hand.
- **Mix feel:** *Ultra smooth* (default), *Extra smooth* or *Standard*. Ultra smooth uses the longest blends, no hard cuts, and eases tempo and level back slowly.
- **Staggered 3-band handover.** Incoming highs, then mids, then the bass swap. The outgoing track loses bass, then mids, then highs last. The Low / Mid / High sliders move on screen while it happens.
- **Auto EQ and Auto filter** can each be switched off. Filter sweep strength is set with the Filt slider.
- **Drops:** optional filter build, riser, gap and impact before a drop.
- **Session modes and arrangement:** warm-up → hype → cool-down ordering for the queue, energy graph, presets and export.

### Manual control
- **Mix now** (`M`) starts a smooth blend into the next track at the next phrase line.
- **Take Over** (`T`) hands the crossfader to you.
- **Drag and drop** files into the library, and drag tracks from the library or queue onto Deck A or B.
- **Click a waveform** to jump (beat-aligned, with a short crossfade so it never clicks). On a deck that is waiting, a click sets where the next mix comes in.
- **Set start / end by hand** (`S` / `E`, or the buttons). Press the key, then click a waveform. The point snaps to the best nearby mixing point (section starts and 16/8/4-bar phrase starts, ranked by low/mid/high energy change), and the local beat grid is re-fitted to the kicks there.
- **Double-click any slider** to glide it slowly back to its original position.
- Headphone cue, nudge and sync.

### Display
- One-page layout with no scrolling on a normal desktop screen.
- **3-band waveform:** low = blue, mid = amber, high = white, or a single deck colour.
- Cover art from MP3 (ID3v2), M4A, FLAC and WAV/AIFF files, with a generated tile when a file has none.

## Keyboard shortcuts

| Key | Action |
|---|---|
| `Space` | Play / pause |
| `M` | Mix now |
| `T` | Take Over |
| `S` then click waveform | Set start point |
| `E` then click waveform | Set end point |
| `Q` | Auto EQ on / off |
| `F` | Auto filter on / off |
| `Esc` | Cancel set-start / set-end |

Shortcuts are ignored while you are typing in a text box.

## Getting started

1. Download `index.html` (the Phraser file) and open it in a current desktop browser. Chrome, Edge and Firefox are the best choices.
2. Drop audio files onto the library (MP3, M4A, FLAC, WAV and anything else your browser can decode). Wait for each to finish analysing.
3. Add tracks to the queue, pick a mode, and press play.
4. Press `M` whenever you want to move on, or `T` to take over by hand.

There is a built-in demo set if you just want to hear it work.

## How it works

1. **Analysis.** Each file is decoded, and a kick-band onset envelope is built at about 2.5 ms resolution. A whole-track beat grid is fitted with an outlier-rejecting line fit, with local per-beat offsets for drift. Downbeat and phrase position are detected, then intro, build, drop and outro sections.
2. **Planning.** For each pair of tracks the planner picks the transition type, the length in bars, where the outgoing track leaves and where the incoming one enters. Everything is quantised to bars and phrases. The incoming tempo is matched over the measured bar positions so both tracks cover exactly the same number of bars.
3. **Playback.** Each deck is a source feeding a chain of trim, 3-band EQ, filter and crossfade gain. Transitions are scheduled as Web Audio automation curves (equal-power by default), so they stay sample-accurate regardless of what the page is doing.

## Limitations

- Tempo changes are not key-locked, so a large tempo difference shifts pitch slightly.
- Results were verified with synthetic test tracks and measurements. Beat alignment stayed within about 3.4 ms in those tests, but real music varies, so use your ears and the manual controls.
- Beat detection suits four-on-the-floor house and techno best. Breakbeat, ambient or heavily swung music may need the grid fixed by hand.
- Streaming-service tracks (Apple Music, Spotify and so on) are DRM-protected and cannot be loaded. Use your own audio files.
- The layout needs a desktop-size window (about 1000 × 600 px or larger) to fit on one page. Smaller windows scroll.

## Tech

Plain HTML, CSS and JavaScript in one file. Web Audio API (`AudioBufferSourceNode`, `BiquadFilterNode`, `GainNode`, `OfflineAudioContext`), Canvas for waveforms. No dependencies and no build tooling.

## Author

**Chamika N Semasinghe**, computing student at General Sir John Kotelawala Defence University.

LinkedIn: [linkedin.com/in/chamika-nimsara](https://www.linkedin.com/in/chamika-nimsara/)

## License

Add a license of your choice before publishing (for example MIT) and put its text in a `LICENSE` file.
