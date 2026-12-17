# Free Music & Sound-Effects Library

OpenMontage's free-audio catalog is maintained in [`data/audio/free_audio_sources.json`](../data/audio/free_audio_sources.json). It is a searchable directory of external libraries, not a redistribution pack of audio files.

## Recommended starting points

| Source | Free content | Commercial / monetized use | Credit | Best use |
|---|---|---|---|---|
| [Pixabay Music](https://pixabay.com/music/) and [Sound Effects](https://pixabay.com/sound-effects/) | Music + SFX | Generally permitted under the Pixabay Content License | Not required | Fast first stop for video projects |
| [Mixkit Music](https://mixkit.co/free-stock-music/) and [Sound Effects](https://mixkit.co/free-sound-effects/) | Music + SFX | Free License assets may be used commercially; Restricted License assets are not | Not required for Free License assets | Polished transitions, impacts, music beds |
| [Freesound](https://freesound.org/search/) | Music, SFX, ambience, Foley | CC0 and CC BY can be commercial; CC BY-NC cannot | Depends on each file | Specific real-world sounds and Foley |
| [YouTube Audio Library](https://www.youtube.com/audiolibrary) | Music + SFX | For YouTube videos under YouTube's terms; don't assume off-platform rights | Depends on track | YouTube-first productions |
| [ZapSplat](https://www.zapsplat.com/) | Primarily SFX, plus music | Allowed under its Standard License subject to conditions | Free/basic tier requires credit | Broad SFX selection |
| [Sonniss GDC Bundles](https://sonniss.com/gameaudiogdc) | Large SFX packs | Commercial use under the current bundle license | Generally no, verify current terms | High-quality offline SFX collections |

## Search categories

**Music:** cinematic, orchestral, ambient, documentary, corporate, lo-fi, electronic, acoustic, comedy, tension, uplifting, dark.

**Sound effects:** whoosh, transition, riser, impact, drone, room tone, nature, weather, Foley, footsteps, vehicles, crowds, UI, machinery, fire, water.

## Existing OpenMontage integration

- `pixabay_music` — free music search/download without an API key. Experimental: it scrapes Pixabay's site, so it may break when the site changes.
- `freesound_music` — free Freesound music search/download; requires a free Freesound API key and per-file license review.
- `music_library` — discovers audio files supplied locally by the user.
- Sound-effect discovery should use an SFX-specific tool if one is available; otherwise use the source links above. Do not claim a web search result has been downloaded or imported.

## Required rights check

A free download is not automatically cleared for a monetized channel or client project. Check the individual asset's license, retain the exact asset URL and required credit, and exclude non-commercial licenses from monetized, advertising, or client work. Never redistribute raw source files as a standalone sound pack unless the license explicitly allows it.

For agent behavior and license gates, see [`skills/core/free-audio-library.md`](../skills/core/free-audio-library.md).
