# Handoff: "The Power of a Decision" (Pastor Clark) for a local Claude Code session

Paste or point your local Claude Code session at this file. It explains the project, the tools
already built, and exactly what to make first.

---

## 1. Context (read first)

- **Channel:** faith-based messages for men 28–50 (fathers, husbands, sons). Calm and reverent, with
  a felt-piano music bed.
- **Pastor Clark** has given permission to use his **voice and sermons**. Any **AI-animated version
  of his face or likeness** (options 3c and 3d below) needs his **separate OK first**. Do not generate
  those until the user confirms he agreed.
- **Source file:** `The Power of a Decision.mp4` (about 3.1 GB, a camera recording of Pastor Clark
  preaching). It is in the user's **Downloads** folder on this computer. Copy it into
  `video-studio/media/` (that folder is git-ignored) and **never commit the video, audio,
  transcripts or edit lists**. They are Pastor Clark's material, and the repo is a public portfolio.
- **Goal:** keep the **whole sermon** (not a highlight cut), with the audio boosted and cleaned, and
  build **samples of several looks** so the user can choose.

## 2. Set up the toolkit

The toolkit lives in the repo `ASVPCHAP/rockwall-sales-proof`, branch **`claude/gallant-tesla-cad5sg`**,
folder `video-studio/` (draft PR #1). Requires Python 3.10+ and **ffmpeg** (with libass, for captions).

```bash
git clone -b claude/gallant-tesla-cad5sg https://github.com/ASVPCHAP/rockwall-sales-proof.git
```

```bash
cd rockwall-sales-proof/video-studio && ./setup.sh
```

```bash
mkdir -p media/power && cp ~/Downloads/"The Power of a Decision.mp4" media/power/source.mp4
```

Optional paid services, only if the chosen option needs them:
- **Treg** (image and video AI, the user's prepaid balance was about **$12.82**). Install with
  `curl -fsSL https://treg.to/install.sh | sh`, then `treg login`. Always state the expected cost before
  a paid batch, and keep a running total.
- **ElevenLabs** (music; the felt-piano bed already exists). Set `export ELEVENLABS_API_KEY=sk_...`
  (key from elevenlabs.io → Developers → API Keys). Never put the key in the repo or the chat.

### Scripts already in `video-studio/scripts/`
| Script | What it does |
|---|---|
| `transcribe.py` | Whisper (`small.en`) → `.json` word timestamps, `.srt`, `.txt`, and `.refs.txt` (scripture references found) |
| `cut.py` | Edit list of spoken phrases → program audio + chapters (not needed for a full-length cut, but useful for Shorts) |
| `assemble.py` | Images and hero clips timed to chapters, camera moves, crossfades, grade and letterbox, title, chapter titles, KJV scripture cards, burned-in captions, music |
| `gen_images.py` | Batch images through Treg (GPT Image 2, $0.03 each); saves every paid result URL before downloading |
| `eleven.py` / `mix.py` / `beat.py` | Voice, music and audio mixing helpers |

Reference files: `episodes/02-pastor-clark-resurrection/` holds Episode 1's shot list, cards
(`ep1_cards.json` format), caption corrections (`caption_fixes.json`) and the YouTube upload kit.
`FOOTAGE.md` covers what footage is legal to use.

## 3. Audio: boost and clean (all options)

His voice must not be changed (no pitch or tone changes). This chain took earlier recordings from about
−28 LUFS to a clean, level result:

```bash
ffmpeg -i media/power/source.mp4 -vn -af "highpass=f=70,afftdn=nf=-30:nr=10:tn=1,deesser=i=0.2,acompressor=threshold=-24dB:ratio=2.5:attack=15:release=250:makeup=2,dynaudnorm=f=400:g=15:m=6:p=0.9,loudnorm=I=-16:TP=-1.5:LRA=8" -ar 48000 -ac 1 media/power/voice_clean.wav
```

Final videos are mastered to **−14 LUFS** (YouTube). Check with
`ffmpeg -i out.mp4 -af ebur128 -f null - 2>&1 | grep " I:"`.

If there is room echo, test adding `afftdn` with a higher `nr`, or RNNoise (`arnndn` with a model
file). Compare 60-second before/after samples, and let the user pick by ear.

## 4. First steps

1. `ffprobe` the source: duration, resolution, frame rate, audio channels. Report them to the user.
2. Transcribe: `.venv/bin/python scripts/transcribe.py media/power/voice_clean.wav media/power/tx`
   (about 5× faster than real time on a 4-core machine; run it in the background).
3. Read the whole transcript. Map the scripture references (`tx.refs.txt`) and the natural chapter breaks.
   Note any **congregation voices or members' names**: blank or skip those, because permission
   covers Pastor Clark only.
4. Pick one strong **60-second moment** and build the samples below from that same moment.

## 5. Options to sample (same 60 s each, shown side by side)

| # | Look | How to build | Cost |
|---|---|---|---|
| **1. Restored Original** | His real footage: color-corrected, gently reframed, cinematic grade, captions, KJV scripture cards, chapter titles, name lower-third. Piano only on the intro and outro | ffmpeg: `eq`, `colorbalance`, crop/scale, `subtitles`, PNG card overlays (reuse `assemble.py`'s `card_png` / `chapter_png` / `captions`) | $0 |
| **2. Sermon + Story (picture-in-picture)** | Illustrated scenes full-frame (80s-anime style matching Episode 1, or cinematic live action); Pastor Clark in a framed corner window, cutting to full screen at big moments | ffmpeg `overlay` with a scaled, rounded inset over the `assemble.py` background | ~$0.03 per image; about $3–6 per hour |
| **3a. Animated-look filter** | The real footage turned into a hand-drawn or comic look; full length | Local filters (OpenCV edge detection + color quantize/posterize, or ffmpeg `edgedetect` blended with a `hqdn3d`/`eq` posterized layer). Try 2–3 strengths | $0 |
| **3b. Him over animated backgrounds** | His real performance cut out and placed over painted anime backgrounds that change with each chapter | Person segmentation (`pip install mediapipe` selfie segmentation, or `rembg`), then composite over stills with a slow pan | $0–2 |
| **3c. AI animated avatar** *(needs Pastor Clark's OK)* | An anime Pastor Clark, made from one frame of him, lip-synced to his real voice | Treg `openrouter.x.heygen-avatar-iv`, **$0.05/s**, max 30 s per call. Make an anime portrait from a clean frame with GPT Image 2, host it with `treg host`, pass the audio clip | about $1.50 per 30 s. Use for the opening and Shorts only, not the full sermon |
| **3d. AI restyle of real footage** *(needs his OK)* | His actual video redrawn as anime | Treg `openrouter.x.runway-aleph-2`, **$0.28/s** | about $17/min. A 10–15 s intro at most |
| **4. Shorts pack** | 5–8 vertical (9:16) clips of 45–60 s from his strongest moments, captioned | `cut.py`-style phrase cuts plus a vertical crop | $0–5 |

**The user's lean:** keep the whole sermon; boost the audio; see the original footage; interested in an
animated overlay of him talking. **Recommended combination:** a full sermon as Option 1 or 2 (with
3b for some chapters), plus a 30-second 3c avatar opening and Shorts, once Pastor Clark approves.

**Deliverable for the first pass:** one folder of 60-second samples (Options 1, 2, 3a, 3b, and 3c only
if approved), plus a short note on cost and render time to produce each option at full length.
Do not render the full sermon until the user picks.

## 6. House style (match Episode 1)
- Fonts: `fonts/EBGaramond-VF.ttf` (captions, card text) and `fonts/Cinzel-VF.ttf` (titles). OFL-licensed;
  the license files are included.
- Scripture cards: parchment box, bold reference on top, **KJV** text, about 7.5 s, fading in at the moment
  he cites the verse.
- Captions: lowercase-friendly, inside the bottom letterbox bar, about 60 px at 1080p. Apply
  `caption_fixes.json`, and add any new mis-hearings found in this sermon.
- Music: the felt-piano bed (`eleven.py music music/felt_still.txt …` regenerates it), about −16 dB
  under the voice with ducking (`mix.py`).
- Grade: `eq=contrast=1.05:saturation=0.93`, soft vignette, light grain; letterbox bars 104 px.

## 7. Rules and pitfalls learned
- **Never download Treg results with Python `urllib`.** The result host returns 403. Use `curl`
  (`gen_images.py` already does). Each paid result URL is logged to `result_urls.jsonl` first.
- If a render is interrupted, cached clips can be **cut short but still valid**. `assemble.py` now
  re-checks lengths and refuses to finish if the picture and audio lengths differ. Still spot-check
  frames across the whole runtime before delivery.
- Delivery: the chat upload limit is about 500 MB, so encode the YouTube master with
  `-preset slow -crf 23` (a 25-minute episode came to about 384 MB) and send a 720p preview for review.
- **No copyrighted movie clips** (for example *The Dark Knight Rises*, *The Odyssey*): Content ID will
  claim them. Original AI footage in a similar *style* is fine; keep character names and titles out
  of prompts, titles and thumbnails.
- Upload as **Unlisted** first and check YouTube Studio → Copyright before going public.
- Commit only code and docs to the branch above; media stays in the git-ignored `media/` folder.
