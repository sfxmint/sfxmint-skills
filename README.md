# SFXMint Official Agent Skills

Official audio workflow skills for [SFXMint](https://sfxmint.com) — **12,400+ CC0 1.0 sound effects**, **532 seamless looping BGM tracks**, **38 curated sound sets**, and optional AI generation for custom SFX, looping ambience, instrumental BGM, locked character voices, and video foley.

Compatible with **OhMyGame Skill Market**, **`npx skills`** (`skills.sh` across Claude Code, Codex, Cursor, OpenCode, Windsurf, OpenGame), and **ClawHub (OpenClaw)**.

## Skills included

| Skill | Best for |
| --- | --- |
| [`sfxmint-game-audio`](skills/sfxmint-game-audio/SKILL.md) | 2D/3D web & native games — CC0 SFX/BGM search, game sets, trimmed WAV, four-tier mixing, rapid-fire cooldown, optional AI voice/BGM |
| [`sfxmint-video-foley`](skills/sfxmint-video-foley/SKILL.md) | Code-driven videos & AI shorts (Remotion, Motion Canvas, FFmpeg, OpenMotion, OpenClaw) — frame-accurate `peak_ms` cue alignment & loudness balance |
| [`sfxmint-ui-sounds`](skills/sfxmint-ui-sounds/SKILL.md) | Web & desktop apps — crisp micro-interactions (`onset_ms < 50`, `<= 300ms`), mute persistence, zero-dependency Web Audio |

## Quick install

- **Universal Agent Skills CLI (`skills.sh`)**:
  ```bash
  npx skills add sfxmint/sfxmint-skills
  ```
- **OhMyGame**: search **SFXMint** in **Skills › Discover** (or install the full interactive panel via `omg plugin add sfxmint/sfxmint`).
- **Remote MCP** (zero API key for search & audition):
  ```
  https://sfxmint.com/mcp
  ```

## License

Apache-2.0 for skill definitions. SFXMint public library audio is CC0 1.0; AI-generated audio follows [SFXMint Terms](https://sfxmint.com/terms).
