# 小猫吃泡面 · Cat Eats Instant Noodles · 69 s

A vertical 9:16 cat short. In the intro a voice says the pay has arrived: 3,728 yuan. Then 3,621 yuan is repaid automatically and 163 yuan is left. A yard full of cats then makes instant noodles the hard way — pounding, tumbling, sausage into a wok — and at the end three cats sit at a low table and eat big bowls of noodles.

This cut has an **English voice** and **English subtitles** (both replaced from the Chinese original), and the 喵百万 label in the top-right corner is **removed on every frame**. It stops at 1:09.

**▶ Watch online: <https://quant202602.github.io/cat-noodles-69s/>**

## How it works

| Piece | Role |
| --- | --- |
| `index.html` | Player page (pure HTML/CSS, no frameworks) served by GitHub Pages |
| `poster.jpg` | Poster frame from the master (62.0 s) |
| [Release asset `cat_noodles_EN.mp4`](https://github.com/quant202602/cat-noodles-69s/releases/latest/download/cat_noodles_EN.mp4) | 720×1282 H.264/AAC master (69.0 s, 35.7 MB), streamed with HTTP Range requests from GitHub's release CDN |

The video lives as a GitHub **Release asset** instead of inside the repository, so the repo stays tiny while GitHub's CDN serves the stream. The page uses `preload="metadata"` and the MP4 has its `moov` atom at the front, so playback starts quickly and seeking works.

## Spec

| Picture | 720×1282 (9:16), H.264 High yuv420p bt709, 30 fps, 2070 frames, 69.009 s, ~3.96 Mbit/s, `moov` at front, 35,667,589 bytes |
| --- | --- |
| Sound | AAC LC 44.1 kHz stereo, ~163 kbit/s; only the intro has speech |
| This repo | master `cat_noodles_EN.mp4` (local file `小猫吃泡面_EN.mp4`, SHA-256 `c72fc703edaf08020f51b21c458aaf0d619fc57faee1682538739f61da5545cb`) |
| Source | RedNote video 「小猫吃泡面」 by 喵百万y (RedNote ID 7410904098) — 720×1282, 30 fps, 2643 frames, 88.10 s, H.264 + HE-AAC |

## What changed from the source

| Change | Window | Detail |
| --- | --- | --- |
| Cut | 1:09 → end | Kept frames 0–2069 (0.000–69.000 s); dropped everything after 1:09 |
| English voice | 0.45–3.99 s, 4.93–9.77 s | Edge TTS `en-US-AvaMultilingualNeural`, peak −1.0 dBFS; original Chinese voice (0.40–9.78 s) zeroed with 12 ms ramps; all other audio untouched |
| English subtitles | frames 14–120, 144–295 | Chinese subtitles inpainted out; new lines in Noto Sans Bold 34 px, white with a 1 px dark edge and a soft shadow, centred at (360, 1075) |
| Watermark removal | frames 382–2069 (12.73–69.0 s) | 喵百万 label (top right, x 505–677, y 62–114) removed with LaMa inpainting on every frame, 2 px feather |

## Voice and subtitles

| Time (s) | Spoken line | Subtitles |
| --- | --- | --- |
| 0.45–3.99 | Your pay has arrived: 3,728 yuan | frames 14–120 (0.47–4.03 s) |
| 4.93–9.77 | 3,621 yuan auto-repaid. 163 yuan left. | frames 144–295 (4.80–9.87 s) |

There is no other speech in the 69 s cut.

## Checks

* ASR on the master (whisper large-v3, English): "Your pay has arrived. 3,728 yuan." / "3,621 yuan auto-repaid." / "163 yuan left."; no Chinese speech in 0–10 s.
* Watermark score (mean brightness of the label core minus a ring around it) over all 2070 frames: max 18.9 (source: 26–101). The top-scoring frames and the 12.73 s join were looked at by eye: clean walls, no label, no flicker.
* Untouched frames differ from the source only by the re-encode (about 2.2/255). In the mix before the AAC encode, audio after 10.2 s is identical to the source (sample diff 0); the shipped file is that mix encoded to AAC 160 kbit/s.
* Full decode with ffmpeg: no errors.

## Note

The source video is a RedNote post by 喵百万y (ID 7410904098). This repository holds the 69 s English cut of it, made on request. The voice is synthetic (Edge TTS), not a clone.
