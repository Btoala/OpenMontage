# Video Shotcraft: Provenance

- **Source**: https://github.com/Vincentwei1021/video-shotcraft
- **Commit**: `ab34074c46f78e9bce3ea8455203d5c684f136eb` (2026-12-24)
- **Licence**: Apache-2.0 (see `LICENSE`)
- **Vendored**: 2026-12-26

## Changes from upstream

- `SKILL.md` is new and in English. It replaces upstream's workflow so that OpenMontage's
  pipelines and approval gates stay in charge.
- `references/shots/` moved to `shots/`, `assets/lib/` to `lib/`, `assets/scripts/` to `scripts/`.
- All other copied files are unmodified.

## Left out

| Item | Why |
|---|---|
| `publish/` | Posts to social media; publishing here needs approval per video |
| `assets/audio/bgm/` | One track's origin cannot be traced upstream |
| `template/`, `workbench/`, `jianying-export/` | Separate apps with their own workflow |
| `demos/_textures/`, `demos/_legacy/` | Sample screenshots and retired shots |
| Autonomous and guided workflow docs | Compete with OpenMontage's pipelines |

## Review at vendoring

Read for network access, process launches, install hooks and hidden characters. The renderable
demos use neither network nor filesystem. `sfx-source.py` contacts Freesound only and runs
`ffmpeg`/`ffprobe`. The non-texture demos bundle with this repo's Remotion 4.0.484 and React 18.
One mid-point frame of each of the 137 demos that need no page screenshots was rendered: no errors,
no blank frames. Motion was not checked, and the 13 demos that need your own screenshots were not
rendered.
