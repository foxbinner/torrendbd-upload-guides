# Proper Naming Convention - Movie/TV

> **Author:** MrReMuX

A comprehensive guide to torrent title standards for **Movies** and **TV Series**. This guide explains naming conventions, formatting, and common scene/P2P tags. Anime, Music, and other categories are covered separately.

> **Note:** This guide is about torrent *titles*, not filenames.

---

## Table of Contents

- [Movies](#movies)
  - [Blu-rays / Remuxes](#blu-rays--remuxes)
  - [Encodes](#encodes)
- [TV Series](#tv-series)
  - [Season Packs](#season-packs)
  - [Single Episodes](#single-episodes)
- [Streaming Service Tags](#streaming-service-tags)
- [Scene / P2P Release Tags](#scenep2p-release-tags)
- [Edition Tags](#edition-tags)
- [Group Tag Notes](#group-tag-notes)

---

## Movies

### Blu-rays / Remuxes

**Format:**
```
[Movie-Title] [Year] [Resolution] [Source/Rip-Type] [Video-Codec] [Audio-Codec] [Audio-Channels] [Group]
```

**Examples:**
```
Predestination 2014 1080p BluRay Remux AVC DTS-HD MA 5.1-HDAccess
The Matrix 1999 1080p Blu-ray AVC TrueHD 7.1-COASTER
The Gentlemen 2019 2160p UHD BluRay Remux HEVC Atmos-EPSiLON
```

> **Why is there no channel count after Atmos?**
> Dolby TrueHD supports up to 8 channels (2D surround), so the channel count is relevant. Dolby Atmos expands on that with height channels and supports up to 128 audio objects — so a fixed channel count doesn't apply.

---

### Encodes

**Format:**
```
[Movie-Title] [Year] [Resolution] [Source/Rip-Type] [Audio-Codec] [Audio-Channels] [Video-Codec] [Group]
```

**Examples:**
```
Extraction 2020 720p NF WEB-DL DD+5.1 H.264-NTG
Retroactive 1997 1080p BluRay DD5.1 x264-SbR
Training Day 2001 1080p BrRip x264-YIFY
```

> **Order difference:** For encodes, the video codec comes *after* the audio codec. For Blu-rays/Remuxes, it comes *before*.
>
> Scene encodes and single HDTV episodes often omit the audio codec entirely (e.g., `Frozen II 2019 1080p BluRay x264-YOL0W`). Good uploaders add the audio codec and channels manually when missing.

---

## TV Series

### Season Packs

**Format:**
```
[TVShow-Title] [Year] [S##] [Resolution] [Source/Rip-Type] [Video-Codec] [Audio-Codec] [Audio-Channels] [Group]
```

**Examples:**
```
The Flash 2014 S04 1080p BluRay Remux AVC DTS-HD MA 5.1-EPSiLON
Devs S01 1080p AMZN WEBRip DD5.1 x265-TorrentBD
Victoria S03 1080p BluRay DTS 5.1 x264-ROVERS
Dracula 2020 S01 720p NF WEB-DL DDP5.1 x264-NTG
The Thin Blue Line S01-S02 DVDRip AAC2.0 x264-BOB
```

---

### Single Episodes

**Format:**
```
[TVShow-Title] [Year] [S##E##] [Resolution] [Source/Rip-Type] [Audio-Codec] [Audio-Channels] [Video-Codec] [Group]
```

**Examples:**
```
Billions S05E01 1080p AMZN WEB-DL DD+5.1 H.264-GHOSTS
Blue Bloods 10E19 720p HDTV DD5.1 x264-AVS
```

> - Season packs use `S##` format; single episodes use `S##E##`.
> - The year tag is added when multiple shows share the same name — e.g., *The Flash* (1990) vs *The Flash* (2014), and *Dracula* (2020).
> - DVDRip releases typically omit resolution since it is variable.

---

## Streaming Service Tags

These tags are placed after the `[Resolution]` tag to identify the content source.

| Tag | Service |
|-----|---------|
| `NF` | Netflix |
| `AMZN` | Amazon Prime Video |
| `ATVP` | Apple TV+ |
| `DSNP` / `DSNP+` | Disney Plus |
| `HULU` | Hulu |
| `CR` | Crunchyroll |
| `HS` | HotStar |
| `HoiChoi` | HoiChoi |
| `CBS` | CBS Corporation |
| `FOX` | Fox Broadcasting Company |
| `MTV` | MTV Networks |
| `Zee5` | Zee5 |
| `Jio` | JioCinema |
| `MX` | MXPlayer |
| `SNXT` | Sun NXT |
| `SonyLIV` | SonyLIV |
| `Eros` | ErosNOW |
| `GPLAY` | Google Play |

---

## Scene/P2P Release Tags

### `HC` — Hard-Coded Subtitles
Subtitles are burned into the video. Appears before or after `[Resolution]` on WEB-DL/HDRips.
```
Give Me Liberty 2019 HC 1080p WEB-DL H264 AC3-EVO
```

### `Hybrid`
Encoded/remuxed from multiple sources to improve quality — this includes both video and audio. For example, combining frames from several sources or taking video from one source and audio from another. A Hybrid release is generally the best quality version of a title.

### `Open Matte`
A version not matted to its proper 1.85:1 aspect ratio, revealing more of the frame than intended.
```
Avengers: Endgame 2019 Open Matte Hybrid 1080p DD+7.1 x264-TeamHD
```

### `PROPER`
A new release by a *different* group to replace the original, fixing flaws such as sync issues. A third fix is called **Real-PROPER**. The reason must always be stated in the NFO file.

### `REPACK`
A fixed version released by the *same* group. Similar to PROPER but internal.

### `RERIP`
The same content is ripped again from the source. Similar to REPACK.

### `MULTi`
The release contains multiple audio languages.

### `READNFO`
Something important is noted in the NFO file. Also used as a replacement for the PROPER tag.

### `iNTERNAL`
For internal group use only — the release doesn't meet certain standards, or too many rips already exist from other groups.

---

## Edition Tags

| Tag | Meaning |
|-----|---------|
| `RATED` | Censored version |
| `UNRATED` | Uncensored — usually contains more footage than the rated cut |
| `LIMITED` | Movie was shown in fewer than 500 theaters |
| `Director's Cut` | The director's preferred version, may differ from the theatrical cut |
| `Extended Edition` / `Extended Cut` / `Uncut` | Includes additional scenes not in the theatrical release |
| `Remastered (YEAR)` | Technically improved re-release, with the remaster year noted |
| `Special Edition` | A special version, often including bonus content or alternate cuts |

---

## Group Tag Notes

| Tag | When to Use | Example |
|-----|-------------|---------|
| `NoGroup` | No release group found, not listed on torrentz2 or PreDB | `One Piece: Stampede 2019 1080p Blu-ray Remux AVC TrueHD 5.1-NoGroup` |
| `SCENE` | TV Pack made up of multiple scene groups | `Little Fires Everywhere S01 2160p HULU WEB-DL DD+5.1 HEVC-SCENE` |
| `P2P` | TV Pack made up of multiple P2P groups | `Atypical S01-S03 1080p NF WEB-DL DD5.1/DD+5.1 x264-P2P` |
| `MiXED` | TV Pack with both scene and P2P releases, or mixed sources | `Whose Line Is It Anyway (UK) S01-S10 SD WEBRip PDTV x264-MiXED` |
