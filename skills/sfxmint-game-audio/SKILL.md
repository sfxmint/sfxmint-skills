---
name: sfxmint-game-audio
description: "Add real CC0 1.0 game sound effects, seamless looping BGM, curated game sound sets, and optional AI SFX/music/character voices via SFXMint instead of raw oscillator beeps."
metadata:
  ohmygame-title: SFXMint Game Audio
  ohmygame-title-zh-CN: SFXMint 游戏音效与无缝 BGM
  ohmygame-description-zh-CN: 用 SFXMint 免费 CC0 音效库、无缝循环 BGM 与游戏套装替代蜂鸣合成，附动态能力发现、四级混音、收短长尾、防叠音与按需 AI 现做工作流。
  ohmygame-categories: assets feel
---

# SFXMint Game Audio

Replace raw oscillator beeps with real CC0 1.0 sound effects, verified seamless looping BGM, and curated game sound sets from [SFXMint](https://sfxmint.com).

## Live cloud capability discovery (auto-sync)

SFXMint continuously adds tools, curated sound sets, BGM collections, and AI audio workflows server-side. **Never treat this file as a complete catalog or tool list** — always inspect live capabilities first:

1. **Remote OAuth 2.1 MCP (recommended, no API key to copy)**: connect `https://sfxmint.com/mcp/oauth` (browser sign-in once; cross-client setup at `https://sfxmint.com/setup.md`). Trust live `tools/list` and read MCP resource `sfxmint://capabilities` for the current catalog, sets, collections, and enabled tools.
2. **Thin Dynamic CLI (zero idle MCP context tokens)**: `npx sfxmint tools` (lists live remote + local tools), `npx sfxmint help <tool>`, `npx sfxmint call <tool> '<json>'`, `npx sfxmint add --set platformer --out public/sounds`, or `npx sfxmint roblox-upload` (Roblox Open Cloud `rbxassetid://` + `SoundConfig.luau`).
3. **Keyless REST API (live discovery & audition)**:
   - Capabilities manifest: `GET https://sfxmint.com/api/v1/capabilities`
   - Sets & BGM collections: `GET https://sfxmint.com/api/v1/sets?via=skill`, `GET https://sfxmint.com/api/v1/music/collections?via=skill`
   - SFX search: `GET https://sfxmint.com/api/v1/search?q=coin+pickup&response=structured&via=skill`
   - BGM search: `GET https://sfxmint.com/api/v1/music?loop_only=true&via=skill`
4. **OhMyGame plugin**: install `sfxmint/sfxmint` and use its live `sfxmint_*` tools.

Never invent slugs, set IDs, collection slugs, or download URLs; always use values returned live.

## Evergreen workflow rules

1. **Free CC0 library first (batch before looping)**:
   - **Whole-game bootstrap**: check live sets via `get_sound_set` (or `GET /api/v1/sets?via=skill` — e.g. `platformer`, `fantasy-rpg`, `fps-shooter`, `cozy-farming`, `horror-game`, `retro-game`, `roblox-game`, `ui-crisp`) before searching cues one by one.
   - **Multi-event search**: use `batch_search_sounds` to query 2–25 SFX and BGM events in one call (returns ready-to-use `listen_events_draft` and `gap_pack_draft`) instead of looping `search_sounds`.
   - **Individual SFX**: search by what the sound *is* (`"sword slash"`, `"wooden door creak"`), not the scene around it.
   - **BGM loops**: call `search_music` with `loop_only: true` (discover current collections via `GET /api/v1/music/collections?via=skill` or the live tool schema) and prefer `loop_wav_url` (`/dl/music/loop/<slug>.wav`) for gapless loops.
   - **Tight hits**: prefer `trimmed_wav_url` (`/dl/<slug>.wav?trim=1`) when present; inspect `trimmed_peak_ms` (and `trimmed_lead_cut_ms` where returned) to eliminate leading silence and MP3 encoder framing delay.
2. **Scale auditioning to project size**: for 1–3 events, pick and download one best cue per event directly; for 4+ events, create one zero-credit `/listen` page (`create_listen_page` / `POST /api/v1/listen`) with ~3 candidates per event so the user can pick, tune pitch/tail/gain or toggle on-demand `+3` anti-repetition variations on short SFX (counted as the same single sound), and press `Done · save & copy for AI` (or reply `"you decide"` / `"use your picks"`). Any in-page DSP tweaks and variations saved on `/listen` are automatically server-baked into `get_picks` downloads (`?tw=`, header `X-SFXMint-Tweaks-Baked: 1`), and `get_picks` also returns a one-shot `project_zip_url` (or `covered_project_zip_url` when partially covered) bundling all picked WAVs, variations, and repo-safe `sounds.json` with zero local `ffmpeg` pass needed.
3. **Zero-AI-cost layering & anti-repetition pools (with API key / OAuth)**:
   - Use `derive_variations` (0 AI sounds) to generate 2–4 deterministic micro-perturbed variations (`subtle` / `medium` / `wide`) from any single library SFX or account-owned take for repeated actions (footsteps, impacts, shots, pickups, UI clicks), complete with Godot/Unity randomizer files and `listen_refs`.
   - Use `layer_sounds` (0 AI sounds) to deterministically mix 2–4 WAV layers with per-layer `offset_ms`, `gain_db`, `pitch_semitones`, and `trim_end_s` at `-16 LUFS / -1 dBFS` (optionally deriving 2–4 variations from the mix) and pass `listen_refs` straight into `create_listen_page`.
   - Call `search_my_sounds` (free, read-only) anytime to find and reuse previously generated SFX, voices (including `reference_order_id`), ambience, and BGM on the account instead of regenerating.
   - **Game runtime vs video/trailer routing**: keep real-time game audio as individual trimmed files + `layer_sounds` / `derive_variations` mixed by your game engine; when scoring a **game trailer, gameplay short, or Remotion/video edit**, use **`export_video_timeline`** (5-bus cinema mixer with `mix_preset`, `bgm:<track_id>`, auto sidechain ducking, `-14 LUFS` master WAV + optional aligned 5-bus stems & NLE XML; see `sfxmint://skills/video-foley`) instead of hand-writing local `ffmpeg`/`scipy` mixing scripts.
4. **Never silently fall back to oscillator beeps**: if a keyless download hits a `429` / `connect_url` / `pay_url` gate, relay the link verbatim. For web/HTML prototypes awaiting local download auth, wire the permanent CORS-enabled `trimmed_mp3_url` or `mp3_url` directly in the browser (browser playback is free and uncounted).
5. **Ask before paid AI generation & check take QC**: when bespoke SFX, themed packs, custom BGM, ambience, or character dialogue are needed, check live generation tools from MCP `tools/list` (or `capabilities`) and ask the user before spending credits (`generate_sound`, `generate_sound_pack`, `generate_music` — defaults `url`/`ogg_url`/`?format=mp3` to a seamless loop while preserving the full ~30 s track at `original_url` — `generate_ambience`, `generate_voice`, `generate_voice_pack`, or newer server tools). Inspect `peak_ms`, `event_count`, and `qc_warnings` on generated takes (reject `multi_event` or `silent_or_quiet` takes for single-hit cues). For multi-line character dialogue, use `generate_voice_pack` or reuse the first line's `order_id` as `reference_order_id` to lock the voice.
6. **Provenance & disclosure**: keep downloaded originals, `page_url` (never temporary signed URLs with `g=`), license (`CC0-1.0` for library, commercial license for AI takes), and SHA-256 hashes in `SOUNDS.md`. Note AI audio disclosure for Steam/itch.io releases.

## Game audio wiring checklist

- **Unlock on first user gesture**: never play on mount; resume `AudioContext` on first click/tap/keypress and guard `audio.play().catch(() => {})`.
- **Tame long tails & slow attacks (critical for game feel)**:
  - **Prefer `?trim=1` WAV (`trimmed_wav_url`)** to strip leading silence, then align `trimmed_peak_ms` (or `peak_ms`) to the action:
    - **Windup actions (sword swings, throws)**: trigger on the windup start frame so `trimmed_peak_ms` lands on impact.
    - **Instant clicks / rapid hits / footsteps**: keep cues tight (`UI <= 220ms`, `footstep <= 260ms`, `instant hit <= 380ms`, `pickup <= 420ms`, `heavy impact <= 1200ms`). Cap long tails with a `40–60ms` fade-out at runtime via Web Audio (`source.start(now, offsetSec, maxDurSec)` + exponential gain ramp) or offline trimming.
  - **Multi-event files**: never wire a recording containing multiple bursts (`event_count > 1`) directly to a single-hit action; split into variants or pick a single-event take.
- **Voice limiting & state-exit interruption (prevent muddy tail stacking)**:
  - Cap concurrent voices per rapid cue (`maxVoices = 2–3`); fade out the oldest voice over `25ms` (`choke`) rather than hard-stopping.
  - For sustained hold/state cues (charging, dash, engine), use a seamless loop (`loop_wav_url`) and fade out over `50–60ms` the instant the player exits the state.
- **Four-tier mix**: BGM `0.25–0.35`, ambience `0.20–0.30`, UI/footsteps `0.35–0.50`, impacts/pickups/voice `0.70–0.90`.
- **Prevent rapid-fire fatigue**: enforce `>= 50 ms` cooldown per cue on footsteps, coin streams, and gunfire; vary `playbackRate` (`0.94–1.06`) or rotate 2–4 variants (use zero-AI `derive_variations` to build a variation pool from any single WAV).
- **Mute toggle**: persist mute state in `localStorage`.

### Minimal anti-fatigue cue player (Web / HTML5)

```ts
const lastPlayed = new Map<string, number>();

export function playCue(
  ctx: AudioContext,
  buffer: AudioBuffer,
  { id, volume = 0.75, cooldownMs = 55, pitchJitter = 0.05 }: { id: string; volume?: number; cooldownMs?: number; pitchJitter?: number },
) {
  const nowMs = performance.now();
  if (nowMs - (lastPlayed.get(id) ?? 0) < cooldownMs) return;
  lastPlayed.set(id, nowMs);
  if (ctx.state === "suspended") void ctx.resume();
  const src = ctx.createBufferSource();
  const gain = ctx.createGain();
  src.buffer = buffer;
  src.playbackRate.value = 1 + (Math.random() * 2 - 1) * pitchJitter;
  gain.gain.value = volume;
  src.connect(gain).connect(ctx.destination);
  src.start();
}
```
