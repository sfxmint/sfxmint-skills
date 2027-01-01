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

- **5-Bus Cinema Audio Mixer (`export_video_timeline` — primary tool for videos, trailers, Remotion reels & AI shorts)**: **do NOT hand-write local `ffmpeg`/`scipy`/`sox` mixing scripts**. Gather cues via `batch_search_sounds` (2–25 SFX & BGM cues in one call), `search_music` (`loop_only: true`), or `spot_video_sfx`, fill any missing cues in `gap_pack_draft` via `generate_sound_pack` (or `generate_sound`), and pass all SFX slugs, `bgm:<track_id>` tracks (on `layer: "bgm"`), and `order:<id>:<take>` takes directly into **`export_video_timeline`** with one **`mix_preset`**:
  - `shorts_cinema` (`-14 LUFS`, `-4 dB` `impact_ui -> bgm` sidechain, 8% foley / 16% action room glue)
  - `dark_fantasy` (`-14 LUFS`, `-4.5 dB` sidechain, 8% close foley / 19% temple hall action reverb, dry sub-bass)
  - `scifi_action` (`-14 LUFS`, `-4.5 dB` sidechain, tight 6% / 14% punchy room)
  - `clean_ui` (`-14 LUFS`, `-3 dB` sidechain, crisp `100–220 Hz` HPF, 3–6% studio sheen for SaaS/product reels)
  - `dry_raw` (`-16 LUFS`, transparent pass-through)
  - Fine-tune individual cues with optional `hp_hz` (cut mud), `lp_hz` (120–20000 Hz low-pass for muffled/distant/blur-to-clear transitions), `fade_in_s` / `fade_out_s` (smooth raised-cosine fades & seamless same-source crossfades), `pitch_semitones` (anti-repetition / combo risers), `reverb_wet` (7-tap early-reflection send; sub-bass `< 220 Hz` stays dry), `pan`, and `speech_windows` narration ducking. Set `export_bus_stems: true` (clips `<= 20s`) to also get 5 aligned per-bus WAV stems (`bgm`, `ambience`, `movement`, `action`, `impact_ui`) summing identically to the master.
  - Emits ready-to-paste **Remotion JSON + `<Sequence><Audio />` TSX**, **DaVinci Resolve / FCP FCPXML v1.10**, and **Premiere Pro XMEML v5** alongside the 48 kHz stereo master WAV (up to 60 s cloud master, up to 16 unique sources; `render_stem: false` exports pure XML/JSON up to 300 s free). Cloud mixing & iterative parameter re-mixing cost **0 AI sounds and 0 extra mixing credits** on any paid pack or Pro subscription (up to 20 renders/hour; only newly unlocked library SFX/BGM use standard download credits). Pass `listen_refs` to `create_listen_page` for instant browser auditioning.
- **Rendered/silent MP4 or WebM clips & AI video shorts**: ask the user before calling `spot_video_sfx` (detects layered visual moments, matches CC0 WAVs, attaches measured `onset_ms`/`peak_ms` sync points and `gap_pack_draft` ready for `export_video_timeline`) or `generate_video_audio` + `get_video_audio` (generates frame-synced stereo WAV foley directly from a clip):
  - **Over Remote HTTP / OAuth MCP**: remote servers cannot read local disk paths directly. First upload the clip via `POST https://sfxmint.com/api/v1/tools/video-upload` (`Authorization: Bearer <token>`) to obtain an `upload_token` and pass `upload_token` (or pass inline `video_data_url` <= 5 MB / timestamped `frames` to `spot_video_sfx`).
  - **Over local CLI (`npx sfxmint call` or stdio `npx sfxmint mcp`)**: you may pass a local `video_path` argument directly; the CLI uploads the file and injects `upload_token` automatically.
- **Single-cue layering & anti-repetition (`layer_sounds`, `derive_variations`)**:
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
