---
name: odia-story-video-builder
description: Builds a 9:16 animated Odia story video (MP4) from the user's ElevenLabs voice MP3/M4A and its SRT, styled strictly after NamanRenders & 2d king (2D layered paper-cutout characters, white die-cut sticker borders, drop shadows, craft paper texture, torn-paper transitions & Odia captions, yellow/red PART badges, fast 4-6s cuts, and smooth camera motion). It does not write stories.
---

# Odia story video builder (NamanRenders & 2d king Style)
Turns an ElevenLabs voice MP3/M4A + its SRT into a finished vertical video (`1080×1920`, `30 fps`) for YouTube Shorts / Instagram Reels. All old flat-vector kit styles are replaced with the **NamanRenders & 2d king 2D paper-cutout storytelling style**: expressive layered cutout characters with white die-cut edges, craft paper grain, torn-paper wipes, fast pacing, bold Odia torn-paper captions with red key words, and a top `PART` badge. There is no built-in ending card; the video ends with the story's last scene.

This skill only builds videos. It never writes stories or scripts. If the user sends only a topic or idea, reply **in Odia** that this skill needs the ElevenLabs voice MP3/M4A and the SRT file, and ask for them.
The user may be non-technical: reply **in Odia**, short and plain. Deliver the finished file with SendUserFile (or the platform's file tool).

All code is bundled in this skill folder under `template/` (a ready Remotion project). `$SKILL` below means the directory that contains this `SKILL.md` (find it with `find / -name SKILL.md -path "*odia-story-video-builder*" 2>/dev/null | head -1`, then take its directory).

## Inputs
1. Voice **MP3 or M4A** (from ElevenLabs).
2. **SRT** (the exact words of the voice in Odia). The SRT is the source of truth for caption wording; never show speech-to-text output. If the SRT is missing, ask for it in Odia.
3. Optional from the user: their channel/page name (a small watermark pill at the top), `PART` number (e.g., `PART 1`, `PART 2`, `PART 3`), preferred characters or scene ideas. If a page name is given, set `PAGE_NAME` in `src/brand.ts`; otherwise leave it empty (no watermark).

## Procedure
1. **Check the environment:** `node -v` (≥18), `ffmpeg -version`, `python3 -c "import numpy"` (else `pip install numpy --break-system-packages`), and a Chromium for Remotion (`ls /opt/pw-browsers/chromium_headless_shell-*/chrome-headless-shell-linux64/chrome-headless-shell` or `which chromium chromium-browser google-chrome`; else `npx remotion browser ensure`). If no browser can run, tell the user plainly **in Odia** that this environment cannot render video and stop. `nproc` is the maximum `--concurrency`.
2. **Create the project:** `mkdir -p ~/odiavideo && cd ~/odiavideo && cp -r "$SKILL"/template/. .` then `npm install`.
3. **Fonts and sounds:**
   - Install Odia font: `npm i @fontsource/noto-sans-oriya`
   - `mkdir -p public/fonts` and copy `noto-sans-oriya-oriya-600-normal.woff2` and `noto-sans-oriya-oriya-700-normal.woff2` from `node_modules/@fontsource/noto-sans-oriya/files/` into `public/fonts/`.
   - Run `node gen-sfx.mjs` (writes `public/sfx/*.wav`, including `paper_tear`, `whoosh`, `tick`, `pop`, `stamp`, `pad`; **note:** the ambient pad is `66 s`: for a video longer than `66 s` raise `const dur=66` first).
   - Copy the voice to `public/voice.mp3` (if M4A, convert first: `ffmpeg -y -i input.m4a public/voice.mp3`).
   - Run `python3 tools/make_rms.py public/voice.mp3 src/rms.json`.
4. **Timing:** `ffmpeg -i public/voice.mp3 -af silencedetect=noise=-35dB:d=0.12 -f null - 2>&1 | grep silence_`. SRT blocks split sentences in the middle, so take real boundaries from the pauses: a silence ≥ `0.4 s` is a sentence/comma boundary; a caption ends at `silence_start` and the next one starts at `silence_end`. `TOTAL = voice duration + 1.5 s` (round up); the last scene must end at `TOTAL`.
5. **Plan and write the two story files:**
   - `src/data.ts`: `TOTAL`, `CAPS` (Odia torn-paper captions), `SPEAK` (who speaks when), `SCENE_TAGS`, `PART_BADGE`, `SFX`. Replace example contents completely.
   - `src/scenes.tsx`: one component per scene and the `SCENES` list. Build every scene strictly in the **NamanRenders & 2d king** paper-cutout style to match the Odia SRT. End on the story's final twist/outcome scene and hold it ~`1.5 s` after the voice ends.
6. **Verify before rendering:** `npx tsc --noEmit`; then `npx remotion still src/index.ts StoryVideo out/f_<n>.png --frame <n> --browser-executable=<browser>` for one frame in every scene and caption; tile the stills into one contact sheet (PIL) and LOOK at it. Fix overlaps (top PART badge vs content, content vs bottom torn-paper caption zone, text overflow, white die-cut borders, Odia conjuncts). Never render blind.
7. **Render:** `nohup npx remotion render src/index.ts StoryVideo out/reel.mp4 --codec h264 --crf 20 --overwrite --concurrency <nproc, max 2> --browser-executable=<browser> > out/render.log 2>&1 &` then poll `tail -c 200 out/render.log` until `"Encoded N/N"` (~5 min per 60 s on 2 cores). Do not end your turn while it runs.
8. **Deliver:** `ffmpeg -y -i out/reel.mp4 -c:v libx264 -preset veryfast -crf 24 -pix_fmt yuv420p -movflags +faststart tmp.mp4 && ffmpeg -y -i tmp.mp4 -c:v copy -af loudnorm=I=-16:TP=-1.5:LRA=11 -c:a aac -b:a 160k -movflags +faststart final.mp4`. `ffprobe` must show `1080×1920`, `duration = TOTAL`, `30 fps`; look at 3–4 frames of the final file. Send `final.mp4` with one line on what is imperfect and one suggested next step.

## NamanRenders & 2d king 2D Animation System (Copied Style)
- **Design space:** `540×960` (rendered ×2 to `1080×1920`). Keep main action between `y≈115` and `y≈720`.
- **Layered Paper-Cutout Look:**
  - Every character and foreground prop is styled as a physical **paper-cutout sticker** with a **thick white die-cut border** (`stroke="#FFFDF9"`, `strokeWidth={6}`, `strokeLinejoin="round"`) and a **soft layered drop shadow** (`feDropShadow dx="3" dy="6" stdDeviation="4" floodOpacity="0.28"`).
  - Full-frame **handmade craft paper grain texture** overlay for tactile depth.
- **Character & Puppet Motion:**
  - Expressive chibi/cartoon Indian village humans & Panchatantra animals (e.g., monkey `bandar`, crocodile `magarmachh`, fox `lomdi`, tortoise `kachhua`, parrot `shua`).
  - **Paper puppet bounce** (`Math.sin(f/8)*2`) and subtle **tilt sway** (`rotate`) when speaking.
  - **Auto eye blinking** (`blinkAt(f)`) and **voice-synced mouth movement** (`mouthOpen(who, t)` using `SPEAK` + `src/rms.json`).
  - **Expression & prop pops** using spring physics (`sp(lf(sec))`) for shock, smile, anger, or revealing hidden objects (e.g., mystery tokens, letters, jars).
- **Camera, Parallax & Fast Pacing (2d king Style):**
  - Cut every **4–6 seconds** on voice pauses (`10–14` cuts per 60 s). Zero static frames.
  - **Ken Burns Zoom-In / Out** (`scale: 1.0 → 1.08`) and **smooth horizontal pan** on every scene.
  - **2.5D Parallax Depth:** Background paper layers move slower than foreground cutout characters/props.
- **Transitions & Atmosphere:**
  - **Torn-Paper Wipe Transition:** Jagged white paper wipe paired with `paper_tear` SFX between major scene changes.
  - **Atmosphere Layers:** Floating dust particles, fog, dark vignette drops for mystery twists or emotional climaxes.
- **Torn-Paper Captions (Odia):**
  - `CAPS` entries `{s, e, t, who?}`; displayed on a **white torn-paper strip** (`#F6EFE8`) at the bottom (`y≈730-800`) with bold dark ink (`#2B1D14`) and `{word}` highlighted in **red (`#C8451E`)**, max 2 lines, 2–3 words visible at a time.
- **Top Header / PART Badge:**
  - Yellow torn-paper chip (`#F2C94C`) with a red circle **`PART 1 / 2 / 3`** badge (if multi-part) + 1–3 **Odia words** (`SCENE_TAGS`, 27 px bold). Never shrink it.
- **SFX:** `SFX` entries `[file, second, volume]` (`paper_tear`, `whoosh`, `tick`, `pop`, `stamp`, `pad`). Ambient pad and soft cut ticks are added automatically.
- **Fonts & Numerals:** **`Noto Sans Oriya`** 600/700. Check Odia conjuncts (`ପ୍ରସ୍ତୁତ`, `ଶିକ୍ଷା`, `ସମ୍ପର୍କ`, `ସ୍ୱପ୍ନ`) in stills. Use **Odia numerals** (`୦, ୧, ୨, ୩, ୪, ୫, ୬, ୭, ୮, ୯`).

## Look and brand
Craft paper `#EFE7D6`, cream `#E6DDCB`, die-cut white `#FFFDF9`, ink `#2B1D14`, accent red `#C8451E`, badge yellow `#F2C94C`, caption card `#F6EFE8`, night `#1C1917`, navy `#22284A`, maroon `#3B1B22`, teal `#2C483B`, outline `#2A1A12`.

## Content rules
Build only what the SRT says. Do not add politics, hatred, shaming of real people, or medical/financial advice presented as fact; handle sensitive topics gently. Do not copy another creator's exact copyrighted artwork or scripts.

## QA before sending
Caption wording equals the SRT; Odia conjuncts correct; white die-cut borders and drop shadows visible on characters; smooth zoom/pan/puppet motion in every scene; torn-paper captions and PART badge clear with no overlap; nothing outside chrome in top 115 / bottom 160 px zones; last scene ends exactly at `TOTAL`; `1080×1920`, `30 fps`; audio length = video length.
