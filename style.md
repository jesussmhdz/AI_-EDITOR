# My Style

My own editing style, inspired by the reels in `Reference/` but not copied from them.
Claude follows this on every edit, together with `TASTE.md`.

---

## What I studied

| Ref | What it is | Pacing | Audio | What I take from it |
|---|---|---|---|---|
| `ref1.mp4` (35s, 9:16) | Walk-and-talk at a launch event, cut with renders, aerials and maps | **21 cuts in 35s** (a change about every 1.7s) | Voice only, Spanish, ~160 words/min, loud (-9 LUFS) | Energy, B-roll that matches the words, bilingual captions |
| `ref2.mp4` (32s, 16:9) | One static shot of a presenter at a screen, with a contact panel on the side | No cuts | Music only | Always show contact info. *Avoid:* a static shot with no changes |
| `ref3.mp4` (60s, ~2:3) | Seated talking-head, warm low-key light, music track with vocals | No cuts | Song, -14 LUFS | Premium warm look, a short title line, handle and phone always on screen |
| `ref4.mp4` (49s, 1:1) | Animated slides: price, project size, units table, pricing, payment plan | A new card about every 5s, sliding in sideways | Music only | Clean editorial data cards: navy + one warm accent on white |

**First 3 seconds across the references:** speech starts at 0.0s (no intro, no logo), captions are on screen within about 0.5s, and the first visual change comes at about 2.5s (cut to a render of the project).

---

## My style

### Format
- 9:16, 1080x1920, 30 fps, H.264 MP4, AAC 48 kHz.
- Length 30–60s.

### First 3 seconds (the hook)
- Start talking on frame 1. No intro, logo or fade-in.
- The first line states **where I am or what the news is** plus one **hard number** (a price, %, or yield), e.g. "From AED 2.65M, 5% to secure."
- Captions visible by 0.3s.
- First visual change (B-roll, punch-in or data card) by **2.5s**.

### Pacing
- A visual change every **2–3s**. Slightly calmer than ref1, never static like ref2/ref3.
- Mix: about 60% me on camera, about 40% B-roll or data cards.
- B-roll illustrates the exact words being said (project name → render, location → map/aerial, price → data card).
- Cut every silence longer than 0.3s, plus filler and retakes. Keep a natural breath between ideas.
- On long talking-head stretches without B-roll, add a slight 105–110% punch-in on key words.

### Subtitles (bilingual)
- **Line 1: Spanish** (the spoken language). Bold sans-serif (Montserrat ExtraBold or Inter Black), white with a soft dark shadow, 2–5 words per chunk, max 2 lines.
- **Line 2: English** translation, smaller, regular weight, on a semi-transparent navy pill. *(My twist: ref1 uses serif text on a solid white box. I use sans on navy.)*
- The **key word or number** in each chunk is in the gold accent.
- Position: centred at about 65% of the height. Keep the top 15% and bottom 20% clear of the app UI.
- Timing comes from faster-whisper word timestamps. Captions change on word boundaries, never mid-word.

### Colour and look
- Bright, clean, natural. Light warm grade, a little more contrast, skin kept natural, saturation not pushed.
- Palette for graphics:
  - Navy `#14213D` (text and panels)
  - Gold `#C9A227` (accent, key numbers)
  - Off-white `#F7F5F0` (card backgrounds)
- Data cards (made with Remotion or HyperFrames): small-caps label in gold → big serif headline in navy → 2–4 supporting lines. A new card slides in from the right every 4–5s.

### Branding
- Handle and phone number in a small dark pill, lower-right, on screen the whole time (taken from ref2/ref3).
- End card for the last 2–3s: name, phone, "Escríbeme / DM me", on navy.

### Music and sound
- **Talking videos:** a soft modern instrumental bed (deep house or chill) about 18–20 dB under the voice, ducked further while I speak. No songs with lyrics under speech.
- **Slide or no-voice videos:** an upbeat instrumental with cards changing on the beat.
- Light whoosh on card transitions, quiet enough not to distract.
- Final mix: **-12 LUFS integrated, -1 dBTP true peak.** The references range from -9 to -14 LUFS, so this sits between them.

### Don't copy
- Never reuse footage, music, layouts or exact caption designs from `Reference/`. Use them for rhythm and feel only.

---

## Workflow
1. Put raw clips in `Raw/` (never modified).
2. Transcribe with faster-whisper (`small` model or larger, word timestamps).
3. Cut silences and mistakes, then build the edit to this guide.
4. Burn captions with FFmpeg/libass, and make graphics with Remotion or HyperFrames.
5. Export to `Done/` as `<name>_v1.mp4` (then v2, v3…).
