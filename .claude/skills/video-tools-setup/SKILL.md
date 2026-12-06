---
name: "video-tools-setup"
description: "Mandatory first step before making ANY video (فيديو جديد / فيديو اليوم / new video, any channel skill): install and verify Whisper, Remotion and the motion-graphics toolkit."
---

# Video tools setup (always run first)

Every session starts with an empty workspace, so tools installed in another chat are NOT here. Before building any video (Money Map, Glow Money, Squawk 7700, RAID, Phone Reel, Clean Karaoke, frames, ikhtiar-dhaki 2D/3D/Vox, Maven Map, or any other), run this setup silently, then continue with the channel skill. Never ask the user whether to install these tools: always install and use them.

The standard toolkit (always available in every video job): Remotion, HyperFrames, FFmpeg, whisper.cpp (+ faster-whisper), yt-dlp, Playwright Chromium.

## 1. Install
```bash
pip install --break-system-packages -q faster-whisper openai-whisper
mkdir -p ~/video-env && cd ~/video-env && [ -f package.json ] || npm init -y
npm i remotion@4.0.250 @remotion/cli@4.0.250 @remotion/renderer@4.0.250 \
  @remotion/transitions@4.0.250 @remotion/motion-blur@4.0.250 @remotion/noise@4.0.250 \
  @remotion/paths@4.0.250 @remotion/shapes@4.0.250 @remotion/three@4.0.250 \
  three @react-three/fiber@8 react@18 react-dom@18 d3-geo topojson-client
npx remotion browser ensure

# yt-dlp + Python audio libs + offline Arabic TTS fallback (Edge TTS needs WebSockets, which the cloud proxy blocks)
pip install --break-system-packages -q yt-dlp soundfile piper-tts

# whisper.cpp (word timings; build once per session, ~1 min)
[ -x ~/whisper.cpp/build/bin/whisper-cli ] || (git clone -q --depth 1 https://github.com/ggml-org/whisper.cpp ~/whisper.cpp && cd ~/whisper.cpp && cmake -B build -DCMAKE_BUILD_TYPE=Release >/dev/null && cmake --build build -j --target whisper-cli >/dev/null && sh models/download-ggml-model.sh base >/dev/null)

# HyperFrames (HTML -> video)
npx -y hyperframes telemetry disable >/dev/null 2>&1 || true

# Playwright browsers (code-video engines like ikhtiar-dhaki / Maven Map render through headless Chromium)
npx -y playwright install --with-deps chromium chromium-headless-shell >/dev/null 2>&1
```
If a project pins its own Playwright version and render fails with "Executable doesn't exist", run `npx playwright install chromium-headless-shell` inside that project folder.

No voice recording yet and a test is needed: Piper Arabic voice `ar_JO-kareem-medium` from huggingface.co/rhasspy/piper-voices (`python3 -m piper -m ar.onnx -f out.wav`). Always prefer the user's own recording or AI-Studio voice for real videos.
If the channel skill pins other packages or versions, install those too (the channel skill wins on versions).

## 2. Verify (must pass)
```bash
which ffmpeg && python3 -c "import faster_whisper, whisper; print('whisper OK')" && node -e "console.log('remotion', require('remotion/package.json').version)"
~/whisper.cpp/build/bin/whisper-cli --help >/dev/null 2>&1 && echo 'whisper.cpp OK'
yt-dlp --version && npx -y hyperframes --version
```

## 3. Rules
- Captions/timing: always transcribe the user's voice with Whisper (word timestamps) — never guess timings.
- Video: always build in Remotion (motion graphics, transitions, motion blur, 3D where it fits) and render with Remotion; use FFmpeg only for audio prep, encoding and final checks.
- Never fall back to a plain slideshow or simple FFmpeg-only video. If an install fails, retry once, then tell the user exactly what failed before continuing.
- Downloading a reference video or clip the user links: use yt-dlp.
- HTML-based compositions (HyperFrames) are allowed alongside Remotion when a skill or the user asks for them.
- At delivery, state in one line: Whisper ✅ Remotion ✅ HyperFrames ✅ yt-dlp ✅ FFmpeg ✅ (with versions).