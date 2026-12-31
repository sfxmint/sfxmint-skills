---
name: sfxmint-video-foley
description: "Score code-driven videos, motion graphics, and AI shorts (Remotion, Motion Canvas, FFmpeg, OpenClaw) using SFXMint CC0 sound effects, seamless BGM, exact peak_ms frame alignment, and video-to-audio AI foley."
metadata:
  ohmygame-title: SFXMint Video & Motion Foley
  ohmygame-title-zh-CN: SFXMint 视频与动效卡点配音
  ohmygame-description-zh-CN: 为 Remotion、FFmpeg 与 AI 短视频精准卡点配音效和 BGM：附动态能力发现、去静音峰值对齐、同源单流录屏与视频一键配音规范。
  ohmygame-categories: assets feel
---

# SFXMint Video & Motion Foley

Score programmatic videos, UI launch reels, and AI shorts cleanly using measured acoustics metadata (`trimmed_peak_ms`, `peak_ms`, `onset_ms`, `peak_dbfs`, `rms_dbfs`) and video-synced foley tools from [SFXMint](https://sfxmint.com).

## Live cloud capability discovery (auto-sync)

SFXMint continuously adds tools, sound sets, BGM collections, and video-audio workflows server-side. **Never treat this file as a complete catalog or tool list** — inspect live capabilities first:

- **Remote OAuth 2.1 MCP (recommended, no API key to copy)**: `https://sfxmint.com/mcp/oauth` (browser sign-in once; setup guide at `https://sfxmint.com/setup.md`). Trust live `tools/list` and read MCP resource `sfxmint://capabilities`.
- **Thin Dynamic CLI**: `npx sfxmint tools`, `npx sfxmint help <tool>`, `npx sfxmint call search_sounds '{"query":"air whoosh","max_duration_ms":1200}'`.
- **Keyless REST API**:
  - Capabilities manifest: `GET https://sfxmint.com/api/v1/capabilities`
  - SFX: `GET https://sfxmint.com/api/v1/search?q=air+whoosh&response=structured&via=skill`
  - BGM: `GET https://sfxmint.com/api/v1/music?loop_only=true&via=skill` (discover collections via `GET https://sfxmint.com/api/v1/music/collections?via=skill`)
  - Sets: `GET https://sfxmint.com/api/v1/sets?via=skill` (e.g. `video-editing`, `youtube-shorts`)

Downloads and AI video/voice/BGM tools work automatically over OAuth 2.1 (or with an API key from `https://sfxmint.com/dashboard/keys`). Ask the user before calling paid AI generation tools and relay any `pay_url` / `buy_url` verbatim.

## Pick the right workflow

- **Code-driven videos (Remotion, Motion Canvas, HTML reels)**: use `batch_search_sounds` (2–25 cues in one call) + `search_music` (`loop_only: true`) and align cues mathematically from animation frame constants — or pass your timed cues to **`export_video_timeline`** (0 AI sounds) to emit ready-to-paste **Remotion JSON + `<Sequence><Audio />` TSX**, **DaVinci Resolve / FCP FCPXML v1.10**, **Premiere Pro XMEML v5**, and an optional `peak_ms`-aligned 48 kHz stereo mixed **Stem WAV** (`-16 LUFS / -1 dBFS`, with optional `speech_windows` narration ducking).
- **Rendered/silent MP4 or WebM clips & AI video shorts**: ask the user before calling `spot_video_sfx` (detects layered visual moments, matches CC0 WAVs, and attaches measured `onset_ms`/`peak_ms` sync points ready for `export_video_timeline` or `/tools/video-to-sfx` Stem/NLE export) or `generate_video_audio` + `get_video_audio` (generates frame-synced stereo WAV foley directly from a clip):
  - **Over Remote HTTP / OAuth MCP**: remote servers cannot read local disk paths directly. First upload the clip via `POST https://sfxmint.com/api/v1/tools/video-upload` (`Authorization: Bearer <token>`) to obtain an `upload_token` and pass `upload_token` (or pass inline `video_data_url` <= 5 MB / timestamped `frames` to `spot_video_sfx`).
  - **Over local CLI (`npx sfxmint call` or stdio `npx sfxmint mcp`)**: you may pass a local `video_path` argument directly; the CLI uploads the file and injects `upload_token` automatically.
- **Zero-AI-cost polish & delivery (`export_video_timeline`, `layer_sounds`, `derive_variations`)**:
  - Pass `spot_video_sfx` cues (or any library/account-owned `order:` cues) to **`export_video_timeline`** (`render_stem: true` for up to 60 s server-rendered aligned stereo stem WAV + all 3 NLE/Remotion formats; `render_stem: false` for pure XML/JSON up to 300 s at zero download quota). Pass the returned `listen_refs` to `create_listen_page` if the user wants to audition the stem in-browser.
  - Use **`layer_sounds`** (0 AI sounds) to stack 2–4 impacts/whooshes/textures into one composite hit (`-16 LUFS / -1 dBFS`), and **`derive_variations`** (0 AI sounds) to avoid mechanical repeats on recurring transitions or pops.
  - For custom BGM via `generate_music`, default `url`/`ogg_url`/`?format=mp3` already deliver a verified seamless loop (with full ~30 s kept at `original_url`).

## Frame-accurate scoring rules

1. **Drive timing from code constants**: compute cue frames from exact animation frame constants (`HIT_FRAME`, `CARD_AT(i)`), never by eyeballing rendered video.
2. **Align the perceptual peak, not frame 0**: prefer `trimmed_wav_url` (`?trim=1`) when present and start each whoosh, riser, or hit early so its loudest moment lands on the visual impact:
   ```ts
   const peakMs = sound.trimmed_peak_ms ?? sound.acoustics.peak_ms;
   const startFrame = Math.max(0, hitFrame - Math.round((peakMs / 1000) * FPS));
   ```
   Use `trimmed_peak_ms` (for `?trim=1` cuts) or `acoustics.peak_ms` (20 ms perceptual RMS peak, not `attack_ms`), and prefer WAV over MP3 so encoder framing delay never shifts sync. For AI-generated takes, check `event_count` and `qc_warnings` before wiring single-hit cues (reject `multi_event` / `silent_or_quiet` takes).
3. **For HTML5 games & interactive demos, record same-source single-stream**: capture `canvas.captureStream(60)` + Web Audio / `HTMLAudioElement` into one `MediaRecorder` stream (with a `-90 dBFS` silent keep-alive carrier during muted spans) for physical `0 ms` A/V sync instead of post-hoc guessing.
4. **Accent key beats only**: sound cuts, reveals, landings, and metric milestones; avoid sounding every subtle tween. For fast staggers, compare one grouped swoosh against per-item clicks.
5. **Balance levels and prevent clipping**:
   - Keep BGM at `-18` to `-22 dB` relative to voiceover / foreground hits.
   - Use `acoustics.rms_dbfs` / `peak_dbfs` to set per-cue volume.
   - After rendering, verify headroom with `ffmpeg -i out.mp4 -af volumedetect -f null -` and reduce gain if `max_volume` exceeds `-1 dB`.
6. **Deliver a cue sheet**: return the rendered video with a compact table of `(event, frame, slug, peak_ms, volume)` plus any unfilled cues and CC0 provenance in `SOUNDS.md`.
