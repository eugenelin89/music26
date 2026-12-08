# Keeping Music26 organized

[Home](../README.md) · [Lyrics & prompts](../songs/README.md) · [Recordings](../mp3/README.md) · [Artwork](../artwork/README.md)

## Where things belong

| Material | Location | Naming convention |
| --- | --- | --- |
| Lyrics and Suno prompts | `songs/` | Two-digit draft number plus a short descriptive name, such as `15-new-song-title.md` |
| Finished MP3 recordings | `mp3/` | Lowercase descriptive name, such as `new-song-title.mp3` |
| PNG artwork | A theme folder under `artwork/` | Lowercase descriptive name, such as `christmas/new-concert-poster.png` |
| Collection documentation | `docs/` | Short descriptive Markdown or CSV filename |

Use lowercase ASCII letters, numbers, and hyphens in new paths. Keep the full display title, including its original language, in the relevant catalog. Include a language or version in the filename when needed to distinguish recordings.

The numbered lyric documents have stable paths. Add the next number rather than renumbering existing drafts. MP3 filenames use recording titles independently, because a recording's relationship to a draft may still be unconfirmed.

## Adding a song

1. Add a Markdown file under `songs/` using the next unused number.
2. Include the title, collection, language, style, a Lyrics section, and a Suno style prompt section. Use text code blocks for the lyrics and prompt.
3. Include any translations or relevant notes with that draft.
4. Add a row to the [song catalog](../songs/README.md) and update the draft count in the [main README](../README.md) and song catalog introduction.

## Adding a recording

1. Add the MP3 directly to `mp3/`, using a short descriptive filename.
2. Add its full title, file link, and size to the [MP3 catalog](../mp3/README.md). Update the recording count and total there and the count on the home page.
3. If the recording uses an archived draft, listen and compare before marking the association confirmed. Until then, label any proposed link as unconfirmed.
4. For another take or version, use a distinct suffix, such as `-v2` or `-instrumental`, rather than overwriting the existing recording.

## Adding artwork

1. Put the image in the closest existing theme folder: `christmas`, `neon-kpop`, `rock`, `mariachi`, `bollywood`, or `romance-manga`.
2. Add its thumbnail, title, and file link to the [artwork gallery](../artwork/README.md).
3. Retain genuinely different variants with descriptive filenames. If two files have identical contents, use a single canonical file.
4. Update the artwork count in the gallery and main README. Label an image as a specific song's cover only after that choice has been made.

## Cleanup record — December 7, 2026

This organization starts from [commit `41c5940`](https://github.com/eugenelin89/music26/commit/41c5940810eb031a837d04c482ab9a6f6d84d103).

- Kept all 14 numbered lyric/prompt documents at their existing paths, with their contents unchanged.
- Flattened the 8 MP3 paths and shortened their filenames without modifying audio bytes or embedded metadata.
- Grouped the artwork into 6 theme folders and normalized its filenames.
- Consolidated the two identical `Neon K-Pop Stage with Dr. Chi-Hwa Yeh` images into one canonical file. All 16 unique image contents remain.
- Replaced outdated folder descriptions and added catalogs and navigation.

The [file map](file-map.csv) records all 25 original media paths, their 24 current canonical paths, original Git blob hashes, sizes, and actions. Both names of the duplicate image appear in the map. This is the record of this cleanup; new uploads only need to be added to their relevant catalog.

The original filenames and folder layout are also available in Git history at the commit above. Existing numbered song links continue to work. Direct links to moved media on `main` need their new paths; use the file map to locate them.

## Quick check before committing

Open the relevant catalog, follow the new links, and confirm the displayed title and file are correct. Update the counts when adding or removing material. Commit the files and their catalog changes together so the overview reflects what is actually uploaded.
