# Free Music & Sound-Effects Library

Use this skill whenever a user asks for free music, sound effects, ambience, Foley, transitions, or audio assets for a video.

## Source of truth

Read `data/audio/free_audio_sources.json` for the machine-readable catalog of sources, asset types, category tags, license notes, and search links. This catalog is a directory of external libraries; it does not mean the files are bundled with OpenMontage.

## Search workflow

1. Identify the asset type and describe the sound in concrete terms (for example: "dark cinematic drone, 20-30 seconds" or "short reverse whoosh into a deep impact").
2. Discover tools at runtime from the registry. For music, prefer available tools in the `music_search` capability family:
   - `pixabay_music`: no API key, free music search/download; experimental because it scrapes the website.
   - `freesound_music`: free Creative Commons audio, requires `FREESOUND_API_KEY`; inspect the returned per-file license.
   - `music_library`: local files supplied by the user.
3. For sound effects, use an installed SFX search/download tool if one is available. Otherwise provide the relevant source's search page from the catalog and let the user choose/download the asset; do not claim a sound was downloaded or imported.
4. Prefer Pixabay or Mixkit for a fast first pass on commercial/monetized video. Use Freesound for unusual real-world recordings and detailed Foley. Use YouTube Audio Library when the deliverable is specifically for YouTube. Use Sonniss for large offline SFX packs.
5. Search by both category and descriptive query. Useful tags include:
   - Music: cinematic, orchestral, ambient, documentary, corporate, lo-fi, electronic, acoustic, comedy, tension, uplifting, dark.
   - SFX: whoosh, transition, riser, impact, drone, room tone, nature, weather, Foley, footsteps, vehicles, crowds, UI, machinery, fire, water.

## License gates (mandatory)

- "Free download" is not equivalent to "free commercial use." Confirm the asset's actual license before adding it to a project.
- For monetized YouTube videos, client work, advertising, or other commercial use, reject CC BY-NC and any other non-commercial license.
- Freesound: CC0 requires no credit; CC BY requires attribution; CC BY-NC is not suitable for commercial work. Check the license on every individual file, not just the site.
- Mixkit: verify whether the specific item is under its Free License or Restricted License. Do not use Restricted License assets commercially.
- Pixabay: follow the Pixabay Content License and do not redistribute the audio as a standalone file.
- YouTube Audio Library: follow each track's attribution requirement and do not assume cross-platform clearance.
- ZapSplat: include the exact attribution required by the free/basic tier.
- Sonniss: follow the current bundle license; do not redistribute or resell the raw files as a sound library.
- If the license is missing, ambiguous, or not verifiable, do not use the asset. Offer another source.

## Provenance

Before accepting an external asset into a project, record:
- title and creator (when available)
- provider/source name
- exact asset page URL (not only the search page)
- download date
- license name and license URL
- required attribution text
- whether commercial use was explicitly confirmed

Keep provenance with the project asset manifest or adjacent metadata. Do not put downloaded audio into a shared/public pack unless the license expressly permits redistribution.

## Production defaults

- For narration-led videos, prefer instrumental music without vocals.
- Keep background music below speech and apply the existing audio ducking guidance in `skills/creative/sound-design.md`.
- Use short, intentional SFX: transition whooshes, risers before reveals, restrained impacts, and subtle ambience. Do not clutter every cut.
- Preview the downloaded asset and verify duration, format, and audible quality before rendering.
