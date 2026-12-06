---
name: "scam-files-video"
description: "SCAM FILES TikTok channel: on «نيو فيديو» / new video / فيديو جديد pick a trending or banked scam topic, write the script, generate the Algenib voice itself via tools/tts.py (Gemini TTS), then build the 30–40s Joe & The Hood video and deliver video + TikTok text + thumbnail prompt."
---

# SCAM FILES — new video

The channel's full rules live in this repo. **Source of truth:**
- `SCAM_FILES_PROJECT.md` — rules, layout zones, audio levels, delivery format, episode log, topic bank.
- `SCAM_FILES_KIT.md` — approved code (characters Joe & The Hood, episode template, music + mix scripts).

Read both files (repo root) at the start. Run `git pull` first. Follow them literally. Reply to the user in Arabic; scripts in English.

## Step A — user says «نيو فيديو» / «new video» (no audio attached)
1. Read the episode log → next number = HIGHEST number in the log + 1, whatever its status (reserved / building / ready / published). The user runs several chats in parallel, so never reuse a number another chat reserved; never reuse a topic already in the log.
2. Trend check: max 2–3 `WebSearch` calls (standard) for a scam/fraud story trending now for US audiences (FTC/FBI/BBB alerts, seasonal scams, news). If one fits the niche, use it; otherwise take the strongest unused topic from the bank.
3. Verify every fact/number with two sources.
4. Reserve the number BEFORE sending: re-read `SCAM_FILES_PROJECT.md` right before writing (if a higher number appeared from another chat, take the next one), add a log row with status «محجوز — سكريبت أُرسل», remove the topic from the bank if it came from there, then save the file and `git commit` + `git push` immediately (so parallel sessions see the reservation).
5. Write the script (75–85 words, final video ≈35 s, absolute max 40 s, hook 10/10, "you" story, "And here's the worst part", one actionable tip, loop line that leads into the first line) to `audio/SF00X_script.txt` and the style to `audio/SF00X_style.txt` (project file §4). Spoken words only; pauses/bursts as `<short pause>` `<long pause>` `<sigh>` `<whispering>`; no [mood] tags in the script (mood → style); CAPS for emphasis.
6. Generate the voice yourself — ONE call:
   `python tools/tts.py --voice Algenib --style audio/SF00X_style.txt --script audio/SF00X_script.txt --out audio/SF00X.wav`
   - exit 2 `NO_KEY` → load the account skill `gemini-voice` (it holds the key and writes `~/.gemini_key`), rerun. Ask the user for the key only if that skill is missing. NEVER write the key inside the repo.
   - exit 3 `QUOTA` / exit 4 → fall back: send episode number + topic + STYLE INSTRUCTIONS + SCRIPT for manual AI Studio recording, then wait for the audio (Step B).
7. Send one short line (episode number + topic + why it's strong), then go straight to Step B with `audio/SF00X.wav` — do not wait for the user.

## Step B — voice ready (generated in Step A, or recorded by the user)
1. Run `video-tools-setup` skill. Restore the KIT files into `~/video-env` (write each `## FILE:` block to its path; install fonts, soundfont, tinysoundfont --no-deps).
2. If audio > 37 s: first trim pauses (project file rule), then `atempo` ≤ 1.05; if still > 40 s, cut a line and regenerate once. Transcribe with Whisper (word timestamps).
3. Design NEW scenes for this topic (unique places/props, realistic detailed drawings, colorful backgrounds — never plain black). Reuse only: characters, palette, badge, captions, Wrap/Cam/PhoneUI/Bokeh helpers, Hook(t) loop pattern.
4. Layout law: content y 185–1265, captions band y 1290–1450 only, nothing important x > 940 or y > 1460, characters big (main s≈0.95–1.1) and reacting to every line, zero overlaps (captions/motion/characters/text never cover each other; text never overflows its box).
5. Engagement stickers: one mid-story comparison (❤️ Like = … / 🔖 Save = …, or YES/NO poll) and one near the end (SEND THIS to… / Comment …), inside the content zone without overlaps.
6. Audio: calm suspense score from KIT music script adapted to the story; music ≈13 dB under voice with ducking; SFX very light; −14/−15 LUFS, peak ≤ −1.5 dBTP.
7. QA with 1–2 contact sheets (10 frames at scale 0.4), fix, then one full render (`--concurrency=2 --muted`), mux audio.
8. Honest rating table; anything < 9 gets fixed before delivery.

## Delivery (short)
MP4 saved to `out/SF00X.mp4` (tell the user the path and send the file with SendUserFile) · TikTok caption (one line + 4–6 hashtags) · pinned comment (Like-vs-Save comparison or question) · thumbnail prompt using the template in the project file · `Whisper ✅ · Remotion 4.0.250 ✅` · update this episode's own row in the log to «جاهز» (re-read the file right before writing so rows added by other chats are kept; keep the number reserved in this chat) (and the KIT only if reusable code improved), then `git commit` + `git push`.

## Usage economy (mandatory)
Patch files with small python replacements instead of rewriting; no reading big files without need; max 2 contact sheets; no frame-by-frame review of the final; short replies. Time is free, tokens are not.

## Claude Code notes
- Voice is normally generated by `tools/tts.py` into `audio/SF00X.wav`. If the user drops his own recording in `audio/` (says «الصوت جاهز»), use his.
- Work dirs (`~/video-env`, `~/sf00X`) live outside the repo; only the final MP4 goes to `out/` (git-ignored).
