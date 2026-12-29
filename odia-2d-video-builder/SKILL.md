---
name: odia-story-video-builder
description: Builds a 9:16 animated Odia story video (MP4) from the user's voice MP3/M4A and its SRT, with code-made flat vector characters (no white border, strict hand-prop locking), black caption text with synced word-by-word red highlight, and scene tags. Use when the user sends an MP3/M4A + SRT. It does not write stories.
---

# Odia story video builder
Turns a voice MP3/M4A + its SRT into a finished vertical video (`1080×1920`, `30 fps`) for YouTube Shorts / Reels / Facebook, in a clean flat-vector / paper-cutout Odia story style (`NamanRenders` & `2d king`): animated scenes with simple code-made characters, **no white sticker borders**, **strict hand-prop locking**, **torn-paper Odia caption cards with black text (`#111111`) and synced word-by-word red highlight (`#D62828` / `#C8451E`)**, and a big top scene tag with a `PART` badge. There is no built-in ending card; the video ends with the story's last scene.

This skill only builds videos. It never writes stories or scripts. If the user sends only a topic or idea, reply (in Odia) that this skill needs the voice MP3/M4A and the SRT file, and ask for them.
The user may be non-technical: reply in simple Odia, short and plain. Deliver the finished file with `SendUserFile` (or the platform's file tool).

All code is bundled in this skill folder under `template/` (a ready Remotion project). `$SKILL` below means the directory that contains this `SKILL.md` (find it with `find / -name SKILL.md -path "*odia-story-video-builder*" 2>/dev/null | head -1`, then take its directory).

## Inputs
1. Voice **MP3 or M4A** (from ElevenLabs).
2. **SRT** (the exact words of the voice in Odia). The SRT is the source of truth for caption wording; never show speech-to-text output. If the SRT is missing, ask for it.
3. Optional from the user: their page/channel name (a small watermark pill at the top), `PART` badge number (e.g., `PART 1`, `PART 2`), preferred characters or scene ideas, an ending line. If a page name is given, set `PAGE_NAME` in `src/brand.ts`; otherwise leave it empty (no watermark).

## Procedure
1. **Check the environment:** `node -v` (≥18), `ffmpeg -version`, `python3 -c "import numpy"` (else `pip install numpy --break-system-packages`), and a Chromium for Remotion: `ls /opt/pw-browsers/chromium_headless_shell-*/chrome-headless-shell-linux64/chrome-headless-shell` or `which chromium chromium-browser google-chrome`; else `npx remotion browser ensure`. If no browser can run, tell the user plainly (in Odia) that this environment cannot render video and stop. `nproc` is the maximum `--concurrency`.
2. **Create the project:** `mkdir -p ~/odiavideo && cd ~/odiavideo && cp -r "$SKILL"/template/. . && npm install`.
3. **Fonts and sounds:** `npm i @fontsource/noto-sans-oriya`; `mkdir -p public/fonts` and copy `noto-sans-oriya-oriya-600-normal.woff2` and `noto-sans-oriya-oriya-700-normal.woff2` from `node_modules/@fontsource/noto-sans-oriya/files/` into `public/fonts/`. Run `node gen-sfx.mjs` (writes `public/sfx/*.wav`: `paper_tear`, `whoosh`, `tick`, `pop`, `stamp`, `pad`; the ambient pad is 66 s: for a video longer than 66 s raise `const dur=66` first). Convert M4A to MP3 if needed (`ffmpeg -y -i input.m4a public/voice.mp3`), else copy the voice to `public/voice.mp3`. Run `python3 tools/make_rms.py public/voice.mp3 src/rms.json`.
4. **Timing:** `ffmpeg -i public/voice.mp3 -af silencedetect=noise=-35dB:d=0.12 -f null - 2>&1 | grep silence_`. SRT blocks split sentences in the middle, so take real boundaries from the pauses: a silence ≥ `0.4 s` is a sentence/comma boundary; a caption ends at `silence_start` and the next one starts at `silence_end`. `TOTAL = voice duration + 1.5 s` (round up); the last scene must end at `TOTAL`.
5. **Plan and write the two story files** (everything else is shared and normally unchanged):
   - `src/data.ts`: `TOTAL`, `CAPS` (captions), `SPEAK` (who speaks when), `SCENE_TAGS`, `PART_BADGE`, `SFX`. The file in the template is an EXAMPLE from an earlier video: replace its contents completely.
   - `src/scenes.tsx`: one component per scene and the `SCENES` list. The template contains example scenes; copy and adapt, do not keep unrelated ones.
   - From the SRT, split the narration into scenes (a new scene at each change of place, time, speaker or idea, cutting inside voice pauses every **4–6 seconds**), decide the characters, and make each scene show what the sentence says. End on the story's final lesson/outcome scene and hold it `~1.5 s` after the voice ends. Do not add any receipt/bill card.
6. **Verify before rendering:** `npx tsc --noEmit`; then `npx remotion still src/index.ts StoryVideo out/f_<n>.png --frame <n> --browser-executable=<browser>` for one frame in every scene and caption; tile the stills into one contact sheet (PIL) and LOOK at it. Fix overlaps (tag chip vs content, content vs caption zone, text overflow, wrong red highlight, **any remaining white border**, **any detached hand prop**). Never render blind.
7. **Render:** `nohup npx remotion render src/index.ts StoryVideo out/reel.mp4 --codec h264 --crf 20 --overwrite --concurrency <nproc, max 2> --browser-executable=<browser> > out/render.log 2>&1 &` then poll `tail -c 200 out/render.log` until `"Encoded N/N"` (~5 min per 60 s on 2 cores). Do not end your turn while it runs.
8. **Deliver:** `ffmpeg -y -i out/reel.mp4 -c:v libx264 -preset veryfast -crf 24 -pix_fmt yuv420p -movflags +faststart tmp.mp4 && ffmpeg -y -i tmp.mp4 -c:v copy -af loudnorm=I=-16:TP=-1.5:LRA=11 -c:a aac -b:a 160k -movflags +faststart final.mp4`. `ffprobe` must show `1080×1920`, `duration = TOTAL`, `30 fps`; look at 3–4 frames of the final file. Send `final.mp4` with one line (in Odia) on what is imperfect and one suggested next step.

## Writing scenes (kit cheat-sheet, all in `src/kit.tsx`)
- **Design space:** `540×960` (rendered ×2 to `1080×1920`). `<Stage dur={dur} bg?>` wraps a scene; its children MUST be SVG elements (`Stage` adds the `<svg>`; forgetting this renders blank scenes). The optional page-name pill, top yellow scene tag chip with red `PART` badge, torn-paper captions, vignette and grain come from `Overlay` automatically.
- Keep scene content between `y≈115` and `y≈720` (tag chip is at the top, captions at the bottom ≈ `y 730–800`).
- **A scene** is `({t0, dur}) => ...`; `const {f, t, lf} = useT(t0)` gives local frame `f`, absolute seconds `t`, and `lf(sec)` = local frame of an absolute second (use `sp(lf(sec))` for springs).
- **Clean Cutout Rule (NO White Border):** Do **NOT** draw white die-cut sticker outlines (`stroke="#FFFDF9"`, `strokeWidth={6}`) around characters, animals, trees, or bushes. Use only clean dark outlines (`#2A1A12`) and soft natural drop shadows (`feDropShadow`).
- **People:** `<Person x y s flip pose='sit'|'stand' {...SHAMBHU} blink={blinkAt(f)} mouth={mouthOpen('shambhu', t)} smile sad arm='raise' hand elbow glasses mustache lungi long />`. Invent village presets (`SHAMBHU`, `FARMER`, `OLD_MAN`, `WOMAN`, `SADHU`, `SETH`, `POLICE`, `HUNTER`) with `(skin, ear, shirt, pants, hair)` and keep a character's look identical across videos. `<Mini x y s color flip bob />` faceless crowd figure. `<Bubble x y text delay w tail dark />` speech bubble (`"?"`, `"…"`, `"ହା ହା"`, `"!"`).
- **Strict Hand-Prop Locking:** Any prop held by a character (slingshot/ଗୁଲେଲ, sack/ବସ୍ତା, stick/ଲାଠି, axe/କୁରାଢ଼ୀ, pen, phone, book, bucket, umbrella) **MUST** be nested as a child inside that character's `hand` / `arm` `<g>` group so it moves strictly together with the hand with zero floating, detaching, or duplicating anywhere else in the scene.
- **Auto Time-of-Day Graphics (Text-Triggered):**
  - **Day (`ଦିନ`, `ସକାଳ`, `ଖରା`, `ସୂର୍ଯ୍ୟ`):** Sky `#6CC4EE → #B8E6FE`, glowing sun `#FDB813`, white clouds, lush green trees `#68B82E`, dirt road `#D6A86E`.
  - **Evening/Sunset (`ସନ୍ଧ୍ୟା`, `ବେଳ ବୁଡ଼ିବା`, `ସୂର୍ଯ୍ୟାସ୍ତ`):** Warm gradient `#FF8C00 → #FFD700`, low setting sun, long shadows.
  - **Night (`ରାତି`, `ଅନ୍ଧାର`, `ଚନ୍ଦ୍ର`, `ତାରା`):** Deep navy `#0F1B33 → #1E3254`, glowing moon `#FDE68A`, twinkling stars, dark trees `#162A22`, floating fireflies.
  - **Window View (`ଘର ଭିତରେ`, `ରୁମ୍`):** 4-pane wooden window reflects the active Day/Night state.
- **Auto 2D Animals & Silhouettes (Text-Triggered):** Farm animals (cow, goat, sheep, horse, donkey, dog, cat, hen, duck, pigeon, mouse, rabbit, bee, fish, frog, tortoise) & Jungle animals (lion, tiger, elephant, giraffe, monkey, zebra, bear, panda, deer, wolf, gorilla, hippo, rhino, hyena, boar, leopard, owl, crocodile). Use clean flat-vector style for Panchatantra/moral scenes, or solid black silhouettes (`#000000`) for mystery/night scenes.
- **Auto 15 Backgrounds (Text-Triggered):** (1) Village street & houses, (2) Farmland/fields, (3) Banyan tree platform (`chabutara`), (4) Riverside hut, (5) Deep jungle clearing, (6) Blue sky & clouds, (7) Snowy mountains & sunrise meadow, (8) Moonlit night mountains, (9) Moonlit grassy forest night, (10) Dark misty mystery forest, (11) Red-roof village house, (12) Ancient tower & adventure valley, (13) Volcano/lava, (14) Desert/cactus, (15) Simple teal sky & rolling hills.
- **Pacing:** Cut on voice pauses; `10–14` cuts per `60 s` (every `4–6 s`); every scene has motion (`Math.sin(f/8)*2` bounce, `blinkAt(f)`, spring pops, slow Ken Burns zoom `1.0 → 1.08`, torn-paper wipe with `paper_tear` SFX).
- **Mouths:** List a speaker's time windows in `SPEAK` (`{shambhu:[[s,e]], ...}`); `mouthOpen(who, t)` checks voice loudness from `rms.json` so the mouth moves only when sound is present.
- **Captions (Black Text + Word-by-Word Red Highlight):** `CAPS` entries `{s, e, t, who?}`; `{word}` = red key word (`#C8451E`), `\n` = line break (max 2 lines, ≈26 chars per line). Render all caption text in **black (`#111111`)** on the white torn-paper strip (`#F6EFE8`), sync each spoken Odia word to `rms.json` / SRT timings, and sweep a **red highlight (`#D62828` / `#C8451E`, quick spring `scale: 1.0 → 1.05`)** across the active word over the black text.
- **Scene tags:** `SCENE_TAGS` `{s, e, tag}`: `1–3` Odia words inside a yellow torn-paper chip with a red circle `PART` badge (`Noto Sans Oriya`).
- **SFX:** `SFX` entries `[file, second, volume]` (`paper_tear`, `whoosh`, `tick`, `pop`, `stamp`, `pad`).

## Look and brand
Cream `#E6DDCB`, beige `#DDCFB7`, ink `#2B1D14`, caption text `#111111`, accent/highlight red `#D62828` / `#C8451E`, caption card `#F6EFE8`, night `#0F1B33`, navy `#22284A`, outline `#2A1A12`. Font: `Noto Sans Oriya` (`600`/`700`). Use Odia numerals (`୦-୯`). Check that Odia conjuncts (`ପ୍ରସ୍ତୁତ`, `ଶିକ୍ଷା`, `ସମ୍ପର୍କ`, `ସ୍ୱପ୍ନ`, `ସବ୍‌ସ୍କ୍ରାଇବ୍`, `ଶିକାରୀଟି`, `କଣ୍ଟାବୁଦା`) render correctly in the stills. Sound is procedural only (`pad` + SFX); no copyrighted music.

## Content rules
Build only what the SRT says. Do not add politics, hatred, shaming of real people, or medical/financial advice presented as fact; handle sensitive topics gently. Do not copy another page's characters, scenes or designs. Never promise income or reach.

## QA before sending
Caption wording equals the SRT; conjuncts correct; **black base text with red word-by-word highlight synced with voice**; **zero white borders** on characters/props; **hand props firmly locked** inside the hand `<g>` group; tag chip big and not overlapped; nothing but the chrome in the top 115 / bottom 160 px zones; the last scene ends exactly at the end of the video; `1080×1920`, `30 fps`; audio length = video length.

---

## Added: Detailed Scene & Caption Sync Rules
- Never drop or clip any SRT line (including mid-scene reactions such as `ତାର ହାତ ଥରିଗଲା।`); verify no empty caption gaps occur inside active narration blocks.
- Keep base caption text `#111111` on torn-paper strips (`#F6EFE8`) and sweep active word highlights in `#D62828` / `#C8451E` synced to `rms.json` / SRT. No line should start pre-highlighted red before being spoken.
- Match every `SCENE_TAGS` window to its scene cut, keep `PART` badge numerals centered in `Noto Sans Oriya` bold, and hold the final cliffhanger/moral frame ~1.5 s after voice ends before fading out.

## Added: 2D Cartoon Character Detail Rules
- **Pure 2D Flat-Vector Style:** Clean `#2A1A12` dark outlines, soft flat shading, zero white or yellow sticker borders, zero 3D shading.
- **Consistent Cast Presets:** Lock character palettes `(skin, ear, shirt, pants, hair)` and accessories across episodes.
- **Alive Motion in Every Shot:** Never render static poses; combine locomotion (`x` travel + stride bounce `Math.abs(Math.sin(f/5))*4` + `flip` turns), arm/hand gestures, cloth/gamcha sway, `blinkAt(f)` blinks, emotion shifts (`smile`, `sad`, `shocked` + sweat drop), and `mouthOpen(who, t)` lip-sync from `rms.json`.
- **Strict Hand-Prop Locking:** Nest held props (torch, slingshot, sack, stick, axe, book, umbrella) directly inside the character's `hand` / `arm` `<g>` group so nothing floats or detaches.

## Added: All 2D India Style Project Structure
```text
odia-2d-india-video-builder/
├── SKILL.md
├── .github/workflows/main.yml
├── input/ (voice.mp3|m4a, input.srt, story.txt|json)
├── output/ (final.mp4, voice.mp3, input.srt, story.json)
└── template/
    ├── package.json, tsconfig.json, gen-sfx.mjs
    ├── tools/make_rms.py
    ├── public/
    │   ├── voice.mp3, fonts/, sfx/
    │   ├── characters/ (india-rural/, india-folk/, india-mystery/)
    │   ├── animals/ (desi-farm/, bharat-jungle/)
    │   └── backgrounds/ (odisha-village/, farms-rivers/, festivals-town/, night-mystery/)
    └── src/ (index.ts, Root.tsx, Video.tsx, brand.ts, theme.ts, rms.json, kit.tsx, figures.tsx, chrome.tsx, data.ts, scenes.tsx)
