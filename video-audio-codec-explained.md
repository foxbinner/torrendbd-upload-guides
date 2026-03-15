# Video / Audio Codec Explained

> **Author:** eXcommunicado

A brief guide to popular video and audio codecs used in torrent titles, and how to identify which codec your file uses.

> Video codec is **mandatory** in every torrent title. Audio codec is not required but recommended — and if you include it, make sure it's correct.

---

## Table of Contents

- [Video Codecs](#video-codecs)
  - [AVC / x264 / H.264](#avc--x264--h264)
  - [HEVC / x265 / H.265](#hevc--x265--h265)
  - [Xvid](#xvid)
  - [VP9](#vp9)
- [Audio Codecs](#audio-codecs)
  - [AC-3 / Dolby Digital (DD)](#ac-3--dolby-digital-dd)
  - [E-AC-3 / Dolby Digital Plus (DD+ / DDP)](#e-ac-3--dolby-digital-plus-dd--ddp)
  - [AAC](#aac-advanced-audio-coding)
- [Audio Channels](#audio-channels)
- [Important Rules](#important-rules)

---

## Video Codecs

### AVC / x264 / H.264

H.264, also known as MPEG-4 Part 10 or AVC (Advanced Video Coding), is one of the most widely used video compression standards. It supports resolutions up to 8K UHD (8192×4320).

**`H.264` / `AVC` in the title** → file is **untouched / not encoded**
- Used for: Blu-ray Remux, WEB-DL, WEB-HD
- In MediaInfo: no encoding settings or x264 info present

**`x264` in the title** → file is **encoded**
- Used for: WEBRip, BluRay Encode, Re-encode, HDRip
- In MediaInfo: encoding settings will be visible

> **Notes:**
> - Some groups like RARBG incorrectly put `H.264` on re-encoded files — don't follow this practice.
> - All YTS releases are `x264`.
> - Netflix WEB-DLs are technically untouched, but Netflix recently added x264 settings to their encodes — so both `x264` and `H.264` are acceptable for NF WEB-DLs.

---

### HEVC / x265 / H.265

HEVC (High Efficiency Video Coding), also known as H.265 or MPEG-H Part 2, is a successor to H.264. It offers roughly **double the compression** at the same quality level, or significantly better quality at the same bitrate. Also supports up to 8K UHD.

**`H.265` / `HEVC` in the title** → file is **untouched / not encoded**
- Used for: Blu-ray Remux, WEB-DL, WEB-HD
- In MediaInfo: no encoding settings or x265 info present

**`x265` in the title** → file is **encoded**
- Used for: WEBRip, BluRay Encode, Re-encode, HDRip
- In MediaInfo: encoding settings will be visible

> The same `H.265`/`x265` distinction applies exactly as with `H.264`/`x264` — check MediaInfo to confirm.

---

### Xvid

Xvid is a video codec based on the MPEG-4 Part 2 ASP standard. It uses features like B-frames, global and quarter-pixel motion compensation, and trellis quantization.

- Primarily used for **SD content and DVD encodes**
- Files are typically in `.avi` format
- Check MediaInfo → Video format to confirm

---

### VP9

VP9 is an open, royalty-free video format developed by Google. It is the successor to VP8 and competes with HEVC/H.265. Widely used on **YouTube**. Google is also a contributor to its successor, AV1.

- Check full MediaInfo to confirm VP9
- Most YouTube downloads will be VP9

---

## Audio Codecs

### AC-3 / Dolby Digital (DD)

AC-3, commonly known as Dolby Digital, is a perceptual audio coding system designed for multichannel digital audio. It is the standard audio format for DVD, HDTV, DTV, and digital cable/satellite.

Use `AC-3` or `DD` in the title — no need to write "Dolby Digital" in full.

```
House of Cards (US) S06 NF WEB-DL DD5.1 x264-NTG
```

---

### E-AC-3 / Dolby Digital Plus (DD+ / DDP)

Dolby Digital Plus (Enhanced AC-3) is the successor to AC-3. Key improvements:
- Bitrate range: 32 Kbit/s to 6144 Kbit/s (vs AC-3's max 640 Kbit/s)
- Up to **15 full-bandwidth channels** (vs AC-3's 5)
- Multi-program support via substreams

Use `DD+` or `DDP` in the title for E-AC-3 audio. Check full MediaInfo to distinguish between AC-3 and E-AC-3.

```
The Little Mermaid 2018 1080p NF WEB-DL DD+5.1 H.264-NTG
```

---

### AAC (Advanced Audio Coding)

AAC is a lossy audio compression standard designed as the successor to MP3. It generally achieves better quality than MP3 at the same bitrate. It supports up to 48 full-bandwidth audio channels.

AAC is the default audio format for YouTube, iPhone, iPad, iTunes, PlayStation 3, and many other platforms.

- Check full MediaInfo to confirm AAC audio
- **Do not use `DD` or `Dolby Digital` in the title if your file has AAC audio**

> ⚠️ Some Indian release groups (DTone, Telly, Hon3y, TamilRockers, TMV, etc.) incorrectly label AAC audio as DD or Dolby Digital. Always verify with MediaInfo before uploading.

---

## Audio Channels

Check the **Channel(s)** field in MediaInfo under the audio track. Place the channel count directly after the audio codec tag.

| Channels in MediaInfo | Tag |
|-----------------------|-----|
| 1 channel | `1.0` |
| 2 channels | `2.0` |
| 3 channels | `2.1` |
| 4 channels | `3.1` |
| 5 channels | `4.1` |
| 6 channels | `5.1` |
| 7 channels | `6.1` |
| 8 channels | `7.1` |

**Examples:** `AAC2.0`, `DD5.1`, `TrueHD 5.1`

---

## Important Rules

- **Video codec is mandatory** for every Movie, TV, Anime, Award, and Sport torrent title.
- **Mixed codec packs are not allowed** — e.g., `x264+x265` or `x265+Xvid`. Upload them separately.
- Audio codec is optional but must be **correct** if included.
- Always verify codecs using **full MediaInfo** before uploading.
- Be especially careful with Indian release group content — mislabeled audio is common.
