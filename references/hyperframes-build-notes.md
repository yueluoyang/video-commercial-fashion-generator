# HyperFrames Build Notes

Use these notes when the user asks to create or render the video, not merely plan it.

## Project Setup

- Use HyperFrames as the rendering layer.
- Create a 4:5 root composition at `1080x1350`.
- Duration is exactly `15` seconds unless the user asks otherwise.
- Keep all assets beside `index.html` or use stable absolute paths supported by the local project.
- Create `DESIGN.md` before composition HTML. Base it on the approved gallery:
  - garment color
  - indoor set palette
  - premium reusable fashion product mood
  - clear typography for Portuguese product-feature text

## Visual Style

Recommended default:

- Background: extended/blurred version of the current scene image, darkened or softened only enough to frame the main image.
- Main image: large, crisp, garment-safe crop inside the 4:5 canvas.
- Text: small high-contrast product-feature labels only, never covering key garment construction.
- Palette: derive 3-5 colors from the garment and set. Avoid one-note neon/purple/blue palettes unless the garment style requires it.
- Never place price, brand, platform, retail/wholesale label, MOQ, origin, shipping, contact, ordering, or CTA text inside the video.

## Animation

- Build static layout first at each scene's hero frame.
- Use `gsap.from()` entrances for each scene element.
- Use transitions between scenes; no jump cuts.
- Do not use exit animations except on the final scene.
- Use finite repeats only; never `repeat: -1`.
- Animate wrappers, not image dimensions.
- Do not animate `display` or `visibility`.

## Validation

Run:

```bash
npx hyperframes lint
npx hyperframes validate
npx hyperframes inspect
```

Fix overflow, contrast, and obvious overlap issues before delivery. Text must remain readable and must not obscure the garment.

## BGM Muxing

After rendering the silent video, attach the user-provided BGM:

- Use only the opening portion that matches the video duration.
- Preserve video stream when possible.
- Encode audio as AAC for MP4 compatibility.
- Verify the final metadata includes the expected duration, 4:5 resolution, and audio stream.

## Delivery

Report:

- selected color variant or product focus
- selected image set
- final video path with BGM
- BGM source used for muxing
- whether HyperFrames validation passed
- final metadata check: duration, 4:5 resolution, and audio stream
