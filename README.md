# pixelxray-videos

Renders from the pixel X-ray explainer pipeline.

## How a car engine makes power (2026-11-28)

- `pixelxray_engine_720x1280.mp4` — 720x1280, 30 fps, 22.5 s, H.264 yuv444p + AAC (12.6 MB)
- `engine_web.mp4` — same cut, yuv420p / main profile for maximum compatibility (5.3 MB)

Built with three.js r187 in headless Chromium (WebGL 2 via SwiftShader), rendered at
360x640 with a 2x supersampled colour+depth+normal pass, resolved with a depth/normal
edge pass, quantized to a 16-colour palette, HUD drawn at 1x, upscaled 2x nearest.
Music and SFX synthesized in numpy from `timeline.json`.
