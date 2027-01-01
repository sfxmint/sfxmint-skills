# SFXMint Official Agent Skills

Evergreen audio workflow skills for [SFXMint](https://sfxmint.com) — CC0 1.0 sound effects, seamless looping BGM collections, curated sound sets, and optional AI generation for custom SFX, looping ambience, instrumental BGM, locked character voices, and video foley.

All volatile catalog details (live sound counts, current sets, BGM collections, roles, and newly added MCP tools) are discovered dynamically at runtime via Remote MCP (`tools/list` + `resources`), `npx sfxmint tools`, or [`https://sfxmint.com/api/v1/capabilities`](https://sfxmint.com/api/v1/capabilities) so installed skills never go stale when cloud features upgrade.

Compatible with **OhMyGame Skill Market**, **`npx skills`** (`skills.sh` across Claude Code, Codex, Cursor, OpenCode, Windsurf, OpenGame), **ClawHub (OpenClaw)**, **MCP Resources**, and zero-install Markdown reading via `https://sfxmint.com/setup.md`.

## Skills included

| Skill | Hosted URL (zero-install) | MCP Resource URI | Best for |
| --- | --- | --- | --- |
| [`sfxmint-game-audio`](skills/sfxmint-game-audio/SKILL.md) | `https://sfxmint.com/skills/game-audio.md` | `sfxmint://skills/game-audio` | 2D/3D web & native games — CC0 SFX/BGM, `batch_search_sounds`, game sets, trimmed WAV, zero-AI `layer_sounds` & `derive_variations`, tail taming, voice choke, four-tier mixing, Roblox CLI & AI voice/BGM |
| [`sfxmint-video-foley`](skills/sfxmint-video-foley/SKILL.md) | `https://sfxmint.com/skills/video-foley.md` | `sfxmint://skills/video-foley` | Code-driven videos, trailers & AI shorts (Remotion, Motion Canvas, DaVinci, Premiere, FFmpeg) — 5-bus cinema mixer `export_video_timeline` (`-14 LUFS` master + optional 5-bus stems, `mix_preset`, `bgm:<track_id>` sidechain, FCPXML / Premiere XML / Remotion JSON), `peak_ms` sync, `spot_video_sfx` & `generate_video_audio` |
| [`sfxmint-ui-sounds`](skills/sfxmint-ui-sounds/SKILL.md) | `https://sfxmint.com/skills/ui-sounds.md` | `sfxmint://skills/ui-sounds` | Web & desktop apps — crisp micro-interactions (`onset_ms < 50`, `<= 300ms`), canonical UI roles, zero-AI `derive_variations`, mute persistence & zero-dependency Web Audio |

## Quick install

- **One-prompt AI setup (MCP OAuth + Skills)**: paste into Claude Code, Cursor, Codex, Windsurf, or VS Code:
  ```text
  Read https://sfxmint.com/setup.md to connect SFXMint MCP (OAuth) for my tool and OS, install the matching audio skill for this project (game, video, or UI), and verify it works.
  ```
- **Universal Agent Skills CLI (`skills.sh`, non-interactive single-skill or full install)**:
  ```bash
  npx -y skills add sfxmint/sfxmint-skills --skill sfxmint-game-audio -y
  # or install all 3: npx -y skills add sfxmint/sfxmint-skills -y
  ```
- **Remote OAuth 2.1 MCP** (browser sign-in, no API key to copy; exposes live tools & skill resources automatically):
  ```text
  https://sfxmint.com/mcp/oauth
  ```
- **Live Cloud Capabilities JSON** (zero-auth, auto-updated every release):
  ```text
  https://sfxmint.com/api/v1/capabilities
  ```
- **OhMyGame**: search **SFXMint** in **Skills › Discover** (or install the interactive panel via `omg plugin add sfxmint/sfxmint`).

## License

Apache-2.0 for skill definitions. SFXMint public library audio is CC0 1.0; AI-generated audio follows [SFXMint Terms](https://sfxmint.com/terms).
