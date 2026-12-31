---
name: sfxmint-ui-sounds
description: "Add crisp, restrained CC0 1.0 UI micro-interaction sound effects to web, Electron, and Tauri apps using SFXMint roles, UI sound sets, and zero-dependency Web Audio."
metadata:
  ohmygame-title: SFXMint UI Micro-Sounds
  ohmygame-title-zh-CN: SFXMint 应用 UI 微交互音效
  ohmygame-description-zh-CN: 为 Web 与桌面应用挑选克制干脆的 CC0 UI 音效（按钮、开关、保存、通知、报错），附动态能力发现、零依赖播放、首次手势解锁与静音持久化规范。
  ohmygame-categories: assets feel
---

# SFXMint UI Micro-Sounds

Add tactile, restrained interface feedback to web apps, dashboards, and desktop tools using CC0 1.0 cues from [SFXMint](https://sfxmint.com).

## Live cloud capability discovery (auto-sync)

SFXMint continuously expands roles, UI sound sets, and tools server-side. **Never treat this file as a complete catalog** — inspect live capabilities first:

- **Remote OAuth 2.1 MCP (recommended, no API key to copy)**: `https://sfxmint.com/mcp/oauth` (browser sign-in once; setup guide at `https://sfxmint.com/setup.md`). Trust live `tools/list` and read MCP resource `sfxmint://capabilities`.
- **Capabilities & live directories (keyless REST)**: `GET https://sfxmint.com/api/v1/capabilities`, `GET https://sfxmint.com/api/v1/sets?via=skill`, `GET https://sfxmint.com/api/v1/roles?via=skill`.
- **Whole app UI kit**: call `get_sound_set` (or `GET https://sfxmint.com/api/v1/sets/<id>?via=skill`) for live UI sets such as `ui-crisp` (dry, bright, for developer tools & dashboards), `ui-soft` (warm, gentle, for consumer & chat apps), `saas-app`, or `chat-app`.
- **Single interaction role**: call `get_role_sound` (or `GET https://sfxmint.com/api/v1/roles/<role>?via=skill`) with canonical role IDs (e.g. `click`, `toggle`, `pop`, `notification`, `error`, `purchase-success`, `modal-open`, `modal-close`; query `/api/v1/roles` for the full live list).
- **Batch or custom search**: use `batch_search_sounds` for multiple UI states in one call, or `search_sounds` with `max_duration_ms: 300` (REST: `GET https://sfxmint.com/api/v1/search?q=soft+click&max_duration_ms=300&response=structured&via=skill`).
- **Thin Dynamic CLI**: `npx sfxmint tools`, `npx sfxmint add --set ui-crisp --out public/sounds`.

## UI audio quality bar

- **Short and crisp**: prefer `acoustics.onset_ms < 50`, `peak_ms < 120`, and audible duration `<= 300 ms`.
- **Restrained volume**: default master volume `<= 0.5`, UI cues `0.3–0.45`, success/alert accents `0.5–0.65`.
- **Zero annoyance**: one sound per meaningful action; never trigger on every keystroke; disable hover cues on touch devices (`matchMedia('(hover: hover)')`). For frequently repeated taps/scrolls/ticks, use zero-AI `derive_variations` (2–4 subtle variations) or `layer_sounds` (e.g., soft body + crisp click) to prevent repetition fatigue.
- **Autoplay & mute**: unlock audio only on user gesture (`audio.play().catch(() => {})`), preload the top 3–5 cues, and ship a persisted mute toggle in `localStorage`.
- **Zero-dependency browser use & no plastic synth fallback**: permanent CC0 URLs (`trimmed_mp3_url` / `/dl/<slug>.mp3`) support CORS `*` and immutable caching, and browser playback is free and uncounted — wire them directly in web prototypes awaiting local download auth instead of falling back to improvised Web Audio oscillator beeps. Bundle local `?trim=1` WAV files (`trimmed_wav_url`, checking `trimmed_peak_ms`) for offline/Electron/Tauri builds.

## Minimal zero-dependency UI player (React / Web)

Replace URLs with live URLs or bundled local files returned by SFXMint:

```ts
const MUTE_KEY = "app:sfx-muted";
const cache = new Map<string, HTMLAudioElement>();

export function isMuted(): boolean {
  try { return localStorage.getItem(MUTE_KEY) === "1"; } catch { return false; }
}

export function setMuted(muted: boolean) {
  try { localStorage.setItem(MUTE_KEY, muted ? "1" : "0"); } catch {}
}

export function playUiSound(url: string, volume = 0.4) {
  if (typeof window === "undefined" || isMuted()) return;
  let audio = cache.get(url);
  if (!audio) {
    audio = new Audio(url);
    audio.preload = "auto";
    cache.set(url, audio);
  }
  audio.currentTime = 0;
  audio.volume = volume;
  audio.play().catch(() => {});
}
```
