# WEB-DL 101

> **Author:** eXcommunicado

A complete guide to understanding, identifying, and verifying WEB-DL files — covering what they are, how to spot a proper rip, and detailed specs for every major streaming platform.

---

## Table of Contents

- [What is a WEB-DL?](#what-is-a-web-dl)
- [How to Identify a WEB-DL](#how-to-identify-a-web-dl)
- [WEB-DL vs WEBRip](#web-dl-vs-webrip)
- [Platform Specs](#platform-specs)
  - [Amazon (AMZN)](#amazon-amzn)
  - [Netflix (NF)](#netflix-nf)
  - [Disney Plus (DSNP)](#disney-plus-dsnp)
  - [HBO Max (HMAX)](#hbo-max-hmax)
  - [iTunes (iT)](#itunes-it)
  - [Apple TV Plus (ATVP)](#apple-tv-plus-atvp)
  - [HotStar (HS / HSTR)](#hotstar-hs--hstr)
  - [Zee5](#zee5)
- [Streaming Service Directory](#streaming-service-directory)

---

## What is a WEB-DL?

A WEB-DL is a video file downloaded directly from a streaming or digital distribution website — not ripped from a physical disc like DVD or Blu-ray. Key characteristics:

- Resolution up to **2160p (4K)**, and in extremely rare cases 8K
- Common audio formats: `DD/AC3`, `DDP/E-AC3`, `DDP Atmos`, `DTS`, `DTS-Express`, `AAC`, and in rare cases `HE-AAC`
- Most major streaming services now support **HDR10**, **HDR10+**, and **Dolby Vision** alongside 8-bit and 10-bit SDR
- Default container is **MKV** (`.mkv`)
- File format is typically `.mkv` or `.mp4`

---

## How to Identify a WEB-DL

### ✅ Signs of a Proper WEB-DL

- **Cross-reference with other sites.** Check public trackers (note: RARBG often labels WEB-DLs as "WEBRip" in the folder name — always check the actual filename and MediaInfo). Private trackers like *Filelist, TorrentLeech, Beyond-HD, HD-Torrents* are more reliable for cross-checking.
- **Video stream consistency.** If a WEB-DL is properly ripped, the video stream will be identical across all release groups who ripped from the same source. Audio format, bitrate, and subtitles may differ between groups.
- **Naming convention.**
  - P2P group releases will always have `WEB-DL` in the file/folder name.
  - Scene group releases will always have `WEB` in the name.
- **Encoding settings in MediaInfo don't always mean it's fake.** Some platforms (Netflix new-gen, HBOMax, HotStar) include encoding settings by design — this is expected and normal.
- **Container.** MKV is the proper container for a WEB-DL. The MP4 container was previously used for Dolby Vision files when mkvtoolnix didn't support DV metadata.

### ❌ Red Flags — Avoid These

| Issue | What It Means |
|-------|---------------|
| `.ts` or `.mp4` container (non-DV) | Likely improperly ripped with a free downloader (e.g. IDM) |
| Constant glitching / stuttering | Not properly ripped |
| Mismatched audio format vs. what the platform offers | Potentially mislabeled or re-encoded |
| `DSNP` tag on a clearly HotStar rip | Mislabeled — should be `HS` or `HSTR` |

---

## WEB-DL vs WEBRip

A **WEBRip** today typically means the file was **encoded or re-encoded from a WEB-DL source**. A proper WEBRip will always contain encoding settings in MediaInfo — unlike a WEB-DL, where encoding settings may or may not be present.

### Quality Comparison

| Source | Quality |
|--------|---------|
| 1080p WEBRip from 1080p WEB-DL | Usually **worse** than the WEB-DL |
| 1080p WEBRip from 2160p WEB-DL | Usually **better** than a 1080p WEB-DL (downscale advantage) |

**Example:**

```
The Pale Blue Eye 2022 1080p NF WEB-DL DDP5.1 Atmos H.264-TBD
  └─ Proper WEB-DL. Best base source.

The Pale Blue Eye 2022 1080p WEBRip AAC 6CH x264-MkvHub
  └─ Re-encoded from the 1080p WEB-DL. Noticeably worse quality.

The.Pale.Blue.Eye.2022.1080p.WEBRip.DDP5.1.Atmos.x264-CMRG
  └─ Re-encoded from the 4K WEB-DL. Superior to the 1080p WEB-DL.
```

> A 1080p HEVC/H.265 WEB-DL is typically **worse** than its H.264 counterpart for most platforms and will be considered an improper/duplicate release.

---

## Platform Specs

---

### Amazon (AMZN)

Amazon offers two types of video streams: **CBR** (Constant Bitrate) and **VBR** (Variable Bitrate).

| Property | CBR | VBR |
|----------|-----|-----|
| Max bitrate (1080p) | 10,000 Kb/s | 15,000 Kb/s |
| Picture quality | Generally better, even at lower bitrates | Usually worse than CBR |
| Crop/dimension | May vary from VBR but same aspect ratio | May vary from CBR |

**Audio (most common / highest available):**
- `DDP 5.1` @ 640 Kb/s
- `DDP 2.0` @ 224 Kb/s
- `DDP Atmos 5.1` @ 448–576 Kb/s *(rare, select originals only)*

**MediaInfo References:**

| Release Type | Link |
|---|---|
| 1080p CBR | [View MediaInfo](https://gist.githubusercontent.com/720pixel/198d2b31af2a56d4be8ffd0a517baf06/raw/4ae9ccca01cb9441da3d8564da5398e01a18c154/gistfile1.txt) |
| 1080p VBR | [View MediaInfo](https://gist.githubusercontent.com/720pixel/e61d3898d6a42323a831203b5c69bac8/raw/4d27a4b49be381801bb3697f8967b0a47e2c5331/vbr) |
| 1080p Old VBR *(has encoding settings — rare)* | [View MediaInfo](https://gist.githubusercontent.com/720pixel/2852a3d13ba21ce35ceefac23d3363c6/raw/4687cc0891dcb86f3e5b41576885db7b8e04223f/old%2520vbr) |
| 720p CBR | [View MediaInfo](https://gist.github.com/720pixel/ba77406b5e73f72f575602784fd05758/raw/7576976fb47ad08a3d33dc2c35216418bd60a960/720p%2520CBR) |
| 2160p HDR *(always HDR10+)* | [View MediaInfo](https://gist.github.com/720pixel/90059be47df1c82ce2f865d546df96a5/raw/32115dab35a71f1c01d8e5be4c9207be1b5dda52/2160p%2520Amazon%2520HDR) |
| 2160p CBR SDR | [View MediaInfo](https://gist.github.com/720pixel/7467255340d8a5c94d655a65f23bd45b/raw/bf6672fbd39ad36ab100192cebba45da795be14d/2160p%2520CBR%2520SDR%2520Amazon) |
| 2160p VBR SDR *(has encoding settings — usually worse than 1080p CBR, avoid)* | [View MediaInfo](https://gist.githubusercontent.com/720pixel/4bc01696e42c62535b9e7708f0c8d9b8/raw/cf99c1129fa307522dbe055c9358b0f3c2fcf9f9/2160p%2520VBR%2520SDR%2520AMZN) |

> **Note:** A 1080p HEVC Amazon WEB-DL is typically worse than its H.264 counterpart and will be treated as improper/duplicate.

---

### Netflix (NF)

Netflix provides two AVC/H.264 profiles for 1080p: **Main@L4** and **High@L4**.

| Property | Details |
|----------|---------|
| Max bitrate (1080p AVC) | ~7,500 Kb/s |
| Encoding settings | Always present on new-gen SD/720p/1080p H.264 streams |
| HEVC streams | Typically **no** encoding settings |

**Audio (most common / highest available):**
- `DDP 5.1` @ 640 Kb/s
- `DDP Atmos 5.1` @ 768 Kb/s

**MediaInfo References:**

| Release Type | Link |
|---|---|
| 1080p H.264 Main Profile | [View MediaInfo](https://gist.github.com/720pixel/ab549ae6390f8873e972f37add831112/raw/b8669ad71fb884aa9cc08fc772ccce439b756495/gistfile1.txt) |
| 1080p H.264 High Profile | [View MediaInfo](https://gist.github.com/720pixel/659eb7833606d69944e0498c564404f4/raw/6d930a6b46c2a7bed72122a051e146df48dfe647/gistfile1.txt) |
| 1080p H.265 | [View MediaInfo](https://gist.github.com/720pixel/ca00f840c9a7f1e9c4bd562467c47f3c/raw/d6d06b9536781eea20e8ba1b9e6c2b855aa8064e/gistfile1.txt) |
| 720p H.264 | [View MediaInfo](https://gist.github.com/720pixel/a915893d8f48985daf2c369ce58f0ffd/raw/cefad5db2fd7b106aa83d05c9d77c99bc980c5a3/gistfile1.txt) |
| 2160p SDR *(always 10-bit)* | [View MediaInfo](https://gist.github.com/720pixel/03ca68fd3ad87f936c88ccb273d8f961/raw/1c18ee946bbbb20d534ff9602fb5d974bc8c4e80/gistfile1.txt) |
| 2160p HDR | [View MediaInfo](https://gist.github.com/720pixel/2de3a53daf11234ade210186a11f43fa/raw/c0bb1aff864e9f02a6435d42786711d0c2edc072/gistfile1.txt) |
| 2160p DV | [View MediaInfo](https://gist.github.com/720pixel/06fc280ae5c2832c9c546b805c17645f/raw/828713cecda36e90b16d4bb8df931ab6735d859e/gistfile1.txt) |
| 2160p DV+HDR Hybrid *(user-made — Netflix does not officially offer DV Profile 8 with HDR10)* | [View MediaInfo](https://gist.github.com/720pixel/e3581eaad0cbfff2690ad8395d33986d/raw/04febd51cf1f64fdb52fab6bb1ceced4df44e815/gistfile1.txt) |

> **Note:** A 1080p HEVC Netflix WEB-DL is typically worse than its H.264 counterpart and will be treated as improper/duplicate.

---

### Disney Plus (DSNP)

Disney Plus provides a **consistent bitrate stream per resolution** — no need to worry about CBR vs VBR or Main vs High profiles like with Netflix or Amazon.

| Property | Details |
|----------|---------|
| Stream consistency | Uniform bitrate per resolution across all titles |
| Encoding settings | Never present |
| 4K SDR | **Not available** — any 4K SDR labeled DSNP is fake or from HotStar |

**Audio (most common / highest available):**
- `DDP 5.1` @ 256 Kb/s
- `DDP Atmos 5.1` @ 768 Kb/s

**MediaInfo References:**

| Release Type | Link |
|---|---|
| 1080p | [View MediaInfo](https://gist.github.com/720pixel/42c2488162c8284662d611d6231433a0/raw/8760bb6f99a73f6d3a9e0d5806032ab641c72143/gistfile1.txt) |
| 720p | [View MediaInfo](https://gist.github.com/720pixel/cf47e0e49d65a63ced38bf1774c49c2e/raw/a50454c90f8a915e6efc9dd230bad5b76db3ce58/gistfile1.txt) |
| 2160p HDR | [View MediaInfo](https://gist.github.com/720pixel/daa50164d8435ae6da3448de909363e9/raw/975e7921fe0019b5c2be2484fb0e8b8dafae6dfc/gistfile1.txt) |
| 2160p DV | [View MediaInfo](https://gist.github.com/720pixel/63f52f90ea9d5ae54573a84c79d44297/raw/9ff3a7ddfac015e1e5b141ffc0ec4a94a6a0e600/gistfile1.txt) |
| 2160p DV+HDR Hybrid *(user-made — Disney Plus does not officially offer DV Profile 8 with HDR10)* | [View MediaInfo](https://gist.github.com/720pixel/024debff069b165d7805babbd143592f/raw/1f77f8c704639c086d9801540bab2655d9967006/gistfile1.txt) |

> **Note:** A 1080p HEVC Disney Plus WEB-DL is typically worse than its H.264 counterpart and will be treated as improper/duplicate.

---

### HBO Max (HMAX)

HBO Max provides a **consistent bitrate stream per resolution**, similar to Disney Plus.

| Property | Details |
|----------|---------|
| Stream consistency | Uniform bitrate per resolution across most titles |
| Encoding settings | Usually present |
| Framerate | May vary by region — EU region typically streams at **25 FPS** |
| 2160p SDR | Extremely rare |

**Audio (most common / highest available):**
- `DD 5.1` @ 384 Kb/s
- `DDP Atmos 5.1` @ 768 Kb/s

**MediaInfo References:**

| Release Type | Link |
|---|---|
| 1080p | [View MediaInfo](https://gist.github.com/720pixel/ac3fa28720946c4c666f2e36fc21b061/raw/de8e8a5244c99a7a2eacb63507f79e2cd8e7d413/gistfile1.txt) |
| 720p | [View MediaInfo](https://gist.github.com/720pixel/16a643cbaa5efc0d16f87741ebdb2101/raw/b109a8395d4133fec388044500b0d11e27de855e/gistfile1.txt) |
| 2160p HDR | [View MediaInfo](https://gist.github.com/720pixel/5c199271bbbbf3459af99eb4da6c19a5/raw/e124b68f70402ca51d6a00f17c9f8d872917cd86/gistfile1.txt) |
| 2160p DV | [View MediaInfo](https://gist.github.com/720pixel/1c96d0202c7f87db972011c776eb3e7c/raw/d20c457ba16a5517809be7ce7fc4978916a59a53/gistfile1.txt) |
| 2160p DV+HDR Hybrid *(user-made — HBOMax does not officially offer DV Profile 8 with HDR10)* | [View MediaInfo](https://gist.github.com/720pixel/e2c613161872c4cc31bfdd8851de7b2e/raw/34d7e3cc5944b9a63fdd931038cd9c338a5ae14d/gistfile1.txt) |
| 2160p SDR *(extremely rare)* | [View MediaInfo](https://gist.github.com/720pixel/9d2c788433cbee2fd96d0ff6efce5a11/raw/a20150496c8b4adfe5b2398d4020e841e81cf716/gistfile1.txt) |

> **Note:** A 1080p HEVC HBOMax WEB-DL is typically worse than its H.264 counterpart and will be treated as improper/duplicate.

---

### iTunes (iT)

| Property | Details |
|----------|---------|
| Crop | Often **odd/non-standard** — e.g., `1918x1078`, `1278x718` |
| Overall quality | Frequently DNR'd — generally worse than Amazon, Disney Plus, Netflix, and MoviesAnywhere |

**Audio (most common / highest available):**
- `DD 5.1` @ 384 Kb/s
- `DDP Atmos 5.1` @ 768 Kb/s
- `DDP 7.1` @ 640 Kb/s *(rare)*

**MediaInfo References:**

| Release Type | Link |
|---|---|
| 1080p | [View MediaInfo](https://gist.github.com/720pixel/0724dcdb43d7c5b44a8c45d2a0cdb7f8/raw/fb506221941fa23c0b360ba4e40b71c39fe6915f/gistfile1.txt) |
| 720p | [View MediaInfo](https://gist.github.com/720pixel/b02491d06d0302871df2782320a4fc87/raw/ddbe163a8e5b482a06f673bc41d7a874f276c831/gistfile1.txt) |
| 2160p SDR *(always 10-bit)* | [View MediaInfo](https://gist.github.com/720pixel/1543b2370f377f1d356660bb20f637b9/raw/54e3d71b21423eb64700481a7c2e79a89fe623fd/gistfile1.txt) |
| 2160p HDR *(may include HDR10 and HDR10+)* | [View MediaInfo](https://gist.github.com/720pixel/c98d6485dfd0ac63ccf0e2ddc9ff11db/raw/6d475a1e63337ffb8c719adcfcd2f6a0f593743f/gistfile1.txt) |
| 2160p DV | [View MediaInfo](https://gist.github.com/720pixel/d2bc924876998e4474bd215ac09b353c/raw/37be769f5d6d3522b85f3f430d627d8fa2cfca3e/gistfile1.txt) |
| 2160p DV+HDR Hybrid *(user-made — iTunes does not officially offer DV Profile 8 with HDR10)* | [View MediaInfo](https://gist.github.com/720pixel/a8ef3c83fce9c3d66a505bd1c579eaae/raw/4724bd17dd2a94b51342e1f1e6f87a9df074ea58/gistfile1.txt) |

> **Note:** A 1080p HEVC iTunes WEB-DL is typically worse than its H.264 counterpart and will be treated as improper/duplicate.

---

### Apple TV Plus (ATVP)

| Property | Details |
|----------|---------|
| Crop | May have odd crop, similar to iTunes |
| Tag scope | `ATVP` applies **only** to [Apple TV+ original content](https://en.wikipedia.org/wiki/List_of_Apple_TV%2B_original_programming) |

**Audio (most common / highest available):**
- `DDP Atmos 5.1` @ 768 Kb/s
- `DD 5.1` @ 384 Kb/s

**MediaInfo References:**

| Release Type | Link |
|---|---|
| 1080p | [View MediaInfo](https://gist.github.com/720pixel/44cc2dd82f50151cc8d05c08a0d5dfd3/raw/faea6d8ee597d3b8480418f8997bda6f7d3793b4/gistfile1.txt) |
| 720p | [View MediaInfo](https://gist.github.com/720pixel/717851bdb7452207a9661989d61f9883/raw/705649be83b961656a5b6cfcd748024bec6d4868/gistfile1.txt) |
| 2160p SDR *(always 10-bit)* | [View MediaInfo](https://gist.github.com/720pixel/863390d5f0f9fcf9b50bd6e2a7706f91/raw/6cd484e65be46949798ec6256003aac16f41f6dc/gistfile1.txt) |
| 2160p HDR *(may include HDR10 and HDR10+)* | [View MediaInfo](https://gist.github.com/720pixel/a2a5b3d7f8cb6c2465b8000c45660076/raw/fb9adc592646cdc7c52b895ec7f1e6ac3757e1e2/gistfile1.txt) |
| 2160p DV | [View MediaInfo](https://gist.github.com/720pixel/c086cd1b37cb0745211064de2a4b589a/raw/63bce92d93c9ebd76a8b260dca57d5e5026102e0/gistfile1.txt) |
| 2160p DV+HDR Hybrid *(user-made — Apple TV+ does not officially offer DV Profile 8 with HDR10)* | [View MediaInfo](https://gist.github.com/720pixel/c0cec86538c519bc29942e0bf5ca7c34/raw/557dd512655dbd862291696b5411ef97e1bc4617/gistfile1.txt) |

> **Note:** A 1080p HEVC Apple TV+ WEB-DL is typically worse than its H.264 counterpart and will be treated as improper/duplicate.

---

### HotStar (HS / HSTR)

| Property | Details |
|----------|---------|
| Common mislabel | Often incorrectly tagged as `DSNP` — always use `HS` or `HSTR` |
| Encoding settings | Always present |
| 720p / 1080p quality | Typically very low picture quality |
| 2160p HDR/DV | Inferior to Disney Plus WEB-DL even at higher bitrates — should be avoided |
| 2160p SDR | Always 8-bit |

**Audio (most common / highest available):**
- `DDP 5.1` @ 192 Kb/s
- `DDP Atmos 5.1` @ 768 Kb/s

**MediaInfo References:**

| Release Type | Link |
|---|---|
| 1080p | [View MediaInfo](https://gist.github.com/720pixel/6e52ade437dbf0565b6ccb6c222e7d40/raw/da5c9432c9fff610abf6c131605fd5d5d13dbe77/gistfile1.txt) |
| 720p | [View MediaInfo](https://gist.github.com/720pixel/f15a3d7d28ea0263fe9292e8ba8499d2/raw/47e3b2716078f41a1deb3be36c6df2a29f567b77/gistfile1.txt) |
| 2160p SDR *(always 8-bit)* | [View MediaInfo](https://gist.github.com/720pixel/30d21ce49852a790e3d49977f1ef55bf/raw/980a4861874783ab2112685420dc8fca136e24e5/gistfile1.txt) |
| 2160p HDR *(inferior to DSNP — avoid)* | [View MediaInfo](https://gist.github.com/720pixel/dacc6bd4a370e36b06642a57926a78cd/raw/6f2c94c96cee2e6d5ad9cdbd1112f6d90de6b5db/gistfile1.txt) |
| 2160p DV *(inferior to DSNP — avoid)* | [View MediaInfo](https://gist.github.com/720pixel/6a5486d7dde42388084424f3828556b6/raw/904dee9db786d49e041edbfb444ca7dc16d2ca50/gistfile1.txt) |

> **Note:** A 1080p HEVC HotStar WEB-DL is typically worse than its H.264 counterpart and will be treated as improper/duplicate.

---

### Zee5

| Property | Details |
|----------|---------|
| Encoding settings | Not present on new & proper rips |
| Framerate | Typically **25.000 FPS** |
| Stream type | VBR |
| 1080p max bitrate | 5,500–6,500 Kb/s *(average can drop as low as 1,500 Kb/s)* |
| 2160p SDR | Always 10-bit |
| 4K HDR / DoVi | **Not currently available** |

**Audio (most common / highest available):**
- `DDP 5.1` @ 384 Kb/s
- `AAC 2.0` @ 64 Kb/s
- `DDP Atmos 5.1` @ 448 Kb/s *(offered randomly)*

**MediaInfo References:**

| Release Type | Link |
|---|---|
| 1080p | [View MediaInfo](https://gist.github.com/720pixel/20bfa4a17ebe5be3684ab4a32893a6ad/raw/89ec3d414860075e3a617820b3bd117c738d82c1/gistfile1.txt) |
| 720p | [View MediaInfo](https://gist.github.com/720pixel/6521234beef6d875265b28bd4b7a337c/raw/a155d64b78be78d2d2c0e4d7fc1bad9efd8d566b/gistfile1.txt) |
| 2160p SDR *(always 10-bit)* | [View MediaInfo](https://gist.github.com/720pixel/f9c2c8abece846e991b82c4d2743e5dd/raw/5a26a33a6a737879ef5815f7ade9e30ab8289ec5/gistfile1.txt) |

> **Note:** A 1080p HEVC Zee5 WEB-DL is typically worse than its H.264 counterpart and will be treated as improper/duplicate.

---

## Streaming Service Directory

A list of known sources from which WEB-DLs may originate.

| Tag | Service | URL |
|-----|---------|-----|
| 7Plus | 7Plus | https://7plus.com.au/ |
| ABC | ABC | https://abc.com |
| ABCiview | ABC iView | https://iview.abc.net.au/ |
| ALLBLK | ALLBLK | https://www.allblk.tv |
| AMCPlus | AMC+ | https://www.amcplus.com/ |
| Acorn | Acorn TV | https://acorn.tv/ |
| All4 | Channel 4 | https://channel4.com |
| AMZN | Amazon / Prime Video | https://amazon.com · https://primevideo.com |
| ATVP | Apple TV+ | https://tv.apple.com |
| BBCiPlayer | BBC iPlayer | https://www.bbc.co.uk/iplayer |
| BFIPlayer | BFI Player | https://player.bfi.org.uk/ |
| BookMyShow | BookMyShow | https://in.bookmyshow.com/ |
| Boomerang | Boomerang | https://www.allblk.tv |
| BraviaCORE | Bravia CORE | https://electronics.sony.com/bravia-core |
| BritBox | BritBox UK | https://www.britbox.co.uk/ |
| BritBoxUS | BritBox US | https://www.britbox.com/ |
| BroadwayHD | Broadway HD | https://www.broadwayhd.com/ |
| CBC | CBC Gem | https://gem.cbc.ca |
| CMT | CMT | https://www.cmt.tv |
| CTV | CTV | https://ctv.ca |
| CWTV | The CW | https://www.cwtv.com/ |
| CanalPlus | Canal+ | https://www.canalplus.com/ |
| Chili | Chili | https://chili.com/ |
| ComedyCentral | Comedy Central | https://www.comedycentral.com |
| Crackle | Crackle | https://www.crackle.com/ |
| Crave | Crave | https://crave.ca |
| CR | Crunchyroll | https://crunchyroll.com |
| CuriosityStream | CuriosityStream | https://curiositystream.com/ |
| DAZN | DAZN | https://www.dazn.com/ |
| DiscoveryPlus | Discovery+ | https://www.discoveryplus.com |
| DisneyNOW | DisneyNOW | https://disneynow.com |
| DSNP | Disney Plus | https://disneyplus.com |
| Dropout | Dropout | https://www.dropout.tv/ |
| Filmio | Filmio | https://filmio.hu |
| FlixOle | FlixOle | https://ver.flixole.com |
| FOX | Fox | https://www.fox.tv |
| Freeform | Freeform | https://freeform.com/ |
| GPLAY | Google Play | https://play.google.com |
| HMAX | HBO Max | https://hbomax.com |
| Hayu | Hayu | https://www.hayu.com |
| HoiChoi | HoiChoi | https://www.hoichoi.tv/ |
| HS / HSTR | HotStar | https://hotstar.com |
| HULU | Hulu | https://hulu.com |
| ITVX | ITVX | https://www.itv.com/hub/ |
| iT | iTunes | https://itunes.apple.com |
| Joyn | Joyn | https://joyn.de |
| KKTV | KKTV | https://www.kktv.me/ |
| LionsgatePlus | Lionsgate+ | https://www.lionsgateplus.com/ |
| LocalNow | Local Now | https://localnow.com/ |
| MTV | MTV | https://www.mtv.com |
| MechPlus | Mech Plus | https://watch.mech-plus.com/ |
| Microsoft | Microsoft | https://www.microsoft.com/en-us/ |
| MoviesAnywhere | Movies Anywhere | https://moviesanywhere.com |
| Mubi | MUBI | https://www.mubi.com |
| MX | MX Player | https://www.mxplayer.in/ |
| My5 | Channel 5 | https://www.channel5.com |
| NF | Netflix | https://netflix.com |
| NextUp | NextUp Comedy | https://watch.nextupcomedy.com/ |
| NineNow | 9Now | https://www.9now.com.au/ |
| Noovo | Noovo | https://noovo.ca |
| NowTV | Now TV | https://www.nowtv.com/ |
| OSNPlus | OSN+ | https://osnplus.com/ |
| ParamountPlus | Paramount+ | https://paramountplus.com |
| Peacock | Peacock | https://peacocktv.com |
| Philo | Philo | https://www.philo.com/ |
| Plex | Plex | https://www.plex.com |
| Pluto | Pluto TV | https://www.pluto.tv |
| Popcornflix | Popcornflix | https://popcornflix.com/ |
| QuestTV | Quest TV | https://watch.questtv.com/ |
| RTE | RTÉ Player | https://rte.ie/player |
| RTLMost | RTL Most | https://rtlmost.hu |
| RakutenTV | Rakuten TV | https://rakuten.tv |
| Redbox | Redbox | https://www.redbox.com/ |
| Roku | Roku Channel | https://therokuchannel.roku.com/ |
| SBS | SBS | https://www.sbs.com.au/ |
| STV | STV | https://www.stv.tv/ |
| Screambox | Screambox | https://www.screambox.com/ |
| Showmax | Showmax | https://www.showmax.com/ |
| Showtime | Showtime | https://showtime.com |
| Shudder | Shudder | https://www.shudder.com/ |
| Sky | Sky | https://www.sky.com/ |
| SkyGO | Sky Go NZ | https://www.skygo.co.nz/ |
| SkyShowtime | SkyShowtime | https://www.skyshowtime.com/ |
| Sling | Sling TV | https://watch.sling.com/ |
| SmithsonianChannel | Smithsonian Channel | https://www.smithsonianchannel.com |
| SonyLIV | SonyLIV | https://www.sonyliv.com/ |
| Spectrum | Spectrum | https://watch.spectrum.net |
| Stan | Stan | https://stan.com.au |
| StarPlus | Star Plus | https://starplus.com |
| Starz | Starz | https://www.starz.com/ |
| SNXT | Sun NXT | https://www.sunnxt.com/ |
| TBS | TBS | https://www.tbs.com/ |
| TG4 | TG4 | https://www.tg4.ie/ |
| TNT | TNT Drama | https://www.tntdrama.com/ |
| TVING | TVING | https://www.tving.com |
| TVLand | TV Land | https://www.tvland.com |
| TVNOW | TVNOW | https://tvnow.de |
| TVNZ | TVNZ | https://www.tvnz.co.nz/ |
| ThreeNow | Three Now | https://www.threenow.co.nz/ |
| TruTV | truTV | https://www.trutv.com/ |
| TrueCrimeNetwork | True Crime Network | https://watch.truecrimenetworktv.com/ |
| Tubi | Tubi | https://tubitv.com/ |
| UKTVPlay | UKTV Play | https://uktvplay.uktv.co.uk/ |
| UNEXT | U-NEXT | https://video.unext.jp/ |
| VH1 | VH1 | https://www.vh1.com |
| VRV | VRV | https://vrv.co |
| Viaplay | Viaplay | https://viaplay.com/ |
| Videoland | Videoland | https://videoland.com |
| Viki | Viki | https://www.viki.com/ |
| VirginMedia | Virgin Media | https://www.virginmediatelevision.ie/ |
| Voot | Voot | https://www.voot.com/ |
| Vudu | Vudu | https://vudu.com |
| WowTV | Wow TV | https://www.wowtv.de/ |
| Xumo | Xumo | https://www.xumo.tv/ |
| YouTubeMovies | YouTube Movies | https://youtube.com/ |
| YouTubeTV | YouTube TV | https://tv.youtube.com |
| Zee5 | Zee5 | https://www.zee5.com/ |

---

> More platform examples will be added over time. Once you can confidently identify a WEB-DL, spotting the difference between a WEB-DL and a WEBRip becomes straightforward. When in doubt, feel free to ask.
