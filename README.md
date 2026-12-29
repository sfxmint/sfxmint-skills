# SFXMint Official Agent Skills

Official audio workflow skills for [SFXMint](https://sfxmint.com) — **12,500+ CC0 1.0 sound effects**, **532 seamless looping BGM tracks**, **37 curated sound sets**, and optional AI generation for custom SFX, looping ambience, instrumental BGM, locked character voices, and video foley.

Compatible with **OhMyGame Skill Market**, **`npx skills`** (`skills.sh` across Claude Code, Codex, Cursor, OpenCode, Windsurf, OpenGame), **ClawHub (OpenClaw)**, and zero-install Markdown reading via `https://sfxmint.com/setup.md`.

## Skills included

| Skill | Hosted URL (zero-install) | Best for |
| --- | --- | --- |
| [`sfxmint-game-audio`](skills/sfxmint-game-audio/SKILL.md) | `https://sfxmint.com/skills/game-audio.md` | 2D/3D web & native games — CC0 SFX/BGM, `batch_search_sounds`, game sets, trimmed WAV, four-tier mixing, rapid-fire cooldown, Roblox CLI & AI voice/BGM |
| [`sfxmint-video-foley`](skills/sfxmint-video-foley/SKILL.md) | `https://sfxmint.com/skills/video-foley.md` | Code-driven videos & AI shorts (Remotion, Motion Canvas, FFmpeg, OpenClaw) — frame-accurate `peak_ms` sync, `spot_video_sfx` & `generate_video_audio` |
| [`sfxmint-ui-sounds`](skills/sfxmint-ui-sounds/SKILL.md) | `https://sfxmint.com/skills/ui-sounds.md` | Web & desktop apps — crisp micro-interactions (`onset_ms < 50`, `<= 300ms`), canonical UI roles, mute persistence & zero-dependency Web Audio |

## Quick install

- **One-prompt AI setup (MCP OAuth + Skills)**: paste into Claude Code, Cursor, Codex, Windsurf, or VS Code:
  ```text
  Read https://sfxmint.com/setup.md to connect SFXMint MCP (OAuth) for my tool and OS, install the matching audio skill for this project (game, video, or UI), and verify it works.
  ```
- **Universal Agent Skills CLI (`skills.sh`)**:
  ```bash
  npx skills add sfxmint/sfxmint-skills
  ```
- **Remote OAuth 2.1 MCP** (browser sign-in, no API key to copy):
  ```text
  https://sfxmint.com/mcp/oauth
  ```
- **OhMyGame**: search **SFXMint** in **Skills › Discover** (or install the interactive panel via `omg plugin add sfxmint/sfxmint`).

## License

Apache-2.0 for skill definitions. SFXMint public library audio is CC0 1.0; AI-generated audio follows [SFXMint Terms](https://sfxmint.com/terms).
