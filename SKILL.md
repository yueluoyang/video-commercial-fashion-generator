---
name: video-commercial-fashion-generator
description: "Plan and render a gated 15-second 4:5 vertical womenswear sales video from user-selected approved product images. Use when the user wants to choose image clips, create a 15-second ecommerce video script/storyboard and BGM prompt for confirmation, then after the user provides suitable background music and says to generate, render with HyperFrames and mux the BGM into the video by taking only the first matching-duration segment."
---

# Video Commercial Fashion Generator

Use this skill after `commercial-fashion-shoot-generator` or another approved image workflow has produced ecommerce-ready product images. This skill turns user-selected images into a unified 15-second, 4:5 vertical sales video for online store use.

The workflow is gated: first collect the exact images the user wants to use, then write the 15-second sales video script and BGM prompt for approval, then wait for the user to confirm and provide a suitable BGM file before rendering. Do not skip the confirmation gate.

## Required Inputs

- User-selected image clips for the video. The user must identify which generated/product images should be used. A four-image gallery is ideal:
  - front image
  - back image
  - detail close-up image
  - creative feature image
- User-selected color variant or product focus, when relevant.
- Garment notes from the approved image workflow: category, silhouette, fabric/material behavior, core physical selling point, selected indoor set, styling plan, and drift risks.
- Product feature text only: use garment category, color, fabric, fit, construction, comfort, drape, detail, and styling value. Do not ask for or use price, brand, origin, MOQ, shipping, retail/wholesale labels, platform names, or CTA text inside the video.
- Background music file is required only after the user confirms the video script and says the video can be generated. Do not ask for BGM before the script-confirmation step unless the user volunteers it early.

Do not generate a video from unapproved first-batch images or from raw color references. Color references remain color-only authority; the approved gallery remains model, pose, garment construction, and scene authority.

## Output Modes

- Before user confirmation: output a 15-second ecommerce video sales script/storyboard and an original BGM prompt, then ask whether the user wants any changes.
- After the user confirms the script, provides a suitable BGM file, and explicitly says the video can be generated: use the HyperFrames skill and CLI. Create a `1080x1350`, 15-second composition, validate it, render the silent video, mux in the BGM, and provide the final output path.
- If image paths are not visible in the conversation, inspect local paths first. Do not invent file paths.

## Workflow

1. Ask the user to choose and identify the images that should become video clips if they have not already done so. Do not proceed with unlabeled or ambiguous images.
2. Load `references/manifest-schema.md` and build a structured video brief from the selected images, garment notes, product feature text, and chosen product/color focus. Ignore price, brand, retail/wholesale attributes, platform names, CTA, MOQ, origin, and shipping for all in-video text.
3. Load `references/storyboard-template.md` and map the selected images into a 15-second, 4:5 ecommerce sales storyboard.
4. Load `references/music-mapping.md` and generate an original BGM prompt. Avoid artist names, copyrighted melodies, and platform-specific CTA lyrics.
5. Present the 15-second video script/storyboard plus the BGM prompt and ask the user whether any revisions are needed. Stop here. Do not render the video yet.
6. Wait until the user confirms the script is correct, provides a suitable BGM file, and says the video can be generated. If the user confirms but has not provided BGM, ask for the audio file.
7. Preserve the approved visual identity:
   - same model identity from the gallery
   - fixed model proportion lock: 1.68m height, 7.5-head ratio, 0.64 leg-length ratio
   - same indoor set, lighting mood, styling completion, footwear rule, and garment construction
   - only the selected product/colorway or user-selected image set is used
8. For actual video generation, use HyperFrames:
   - Read `references/hyperframes-build-notes.md`.
   - Use the `hyperframes:hyperframes` skill instructions. Before writing multi-scene composition HTML, read the HyperFrames typography and transitions references.
   - Create or update `DESIGN.md` before writing composition HTML.
   - Compose directly in 4:5 `1080x1350`; do not default to 9:16 and crop unless the user supplied 9:16 video assets.
   - Use transitions between all scenes and entrance animations for every scene.
   - Run `npx hyperframes lint`, `npx hyperframes validate`, and `npx hyperframes inspect`.
   - Render the video first as a 15-second MP4. It may be silent at this stage.
9. Directly attach the user-provided BGM to the rendered video:
   - Use only the opening portion of the BGM that matches the video duration. Ignore/truncate the rest.
   - Preserve the video stream when possible (`-c:v copy`) and encode audio to AAC for MP4 compatibility.
   - Use `-t 15` or the actual video duration plus `-shortest` so the final file does not exceed the video length.
   - Verify the final file metadata: duration, `1080x1350` 4:5 video stream, and AAC audio stream.
10. Report the selected images/colorway, final video path with BGM, validation status, and BGM source used. Do not report missing price, MOQ, brand, retail, wholesale, origin, shipping, or CTA data; these are intentionally excluded from the video.

## Default Video Structure

Use a 15-second product-first rhythm. Adapt labels to the selected images when the user did not provide exactly four standard ecommerce shots.

| Time | Visual | Purpose |
|---|---|---|
| 0.0-1.8s | creative or strongest hero image with fast premium intro | Stop the scroll with the strongest wearing mindset |
| 1.8-4.5s | front image with slow push-in | Show full silhouette, true color, and front construction trust |
| 4.5-7.2s | detail close-up image with sweep/highlight motion | Sell fabric, stitching, drape, and online-touch confidence |
| 7.2-10.0s | back image with lateral or parallax motion | Remove uncertainty about back fit, seams, length, and closure |
| 10.0-13.2s | creative or strongest hero image returns on a stronger beat | Reinforce the core physical selling point and styling desire |
| 13.2-15.0s | selected-image mini layout and product feature summary | Close with reusable product value only |

## In-Video Text Rules

Hard rule: video text must only show product features and selling points. The same video should be reusable across retail and wholesale platforms, so never show platform, channel, commercial terms, or price information inside the video.

Allowed in-video text:

- Product category, such as `MACACAO FEMININO`
- Color, such as `COR TELHA`
- Fabric, such as `MARRANT FINO`
- Construction details, such as `BOLSOS LATERAIS`, `COSTAS COM LASTEX`, `ALCAS REGULAVEIS`
- Physical selling points, such as `CAIMENTO FLUIDO`, `PANTALONA ELEGANTE`, `DETALHE DOURADO`, `TEXTURA LEVE`
- Size range only if the user wants size to be treated as product information rather than sales information; otherwise omit sizes from the video and leave them for the post copy.

Forbidden in-video text:

- Prices, discounts, payment terms, promotions, or price placeholders
- Brand names, store names, logos, supplier names, origin claims, or watermarks
- Retail or wholesale labels, including `atacado`, `varejo`, `lojistas`, `revenda`, `sacoleiras`, `pedido minimo`, `MOQ`, or `minimo 6 pecas`
- Platform-specific text, including Douyin/TikTok, Shopee, Instagram, WhatsApp, live shopping, cart, link, comment, follow, DM, or click instructions
- Shipping, availability, factory/source/origin, `Direto do Bras`, delivery claims, or contact CTAs

Keep text short, Portuguese-first when the target market is Brazil, and visually product-centered. Put all pricing, retail/wholesale positioning, platform CTA, WhatsApp, Shopee, Douyin, and promotional copy in the user's post caption or listing text, not in the video.

## BGM Prompt Rules

- The BGM prompt must describe original music only.
- Do not cite artists, songs, copyrighted melodies, or platform-specific trends.
- Prefer a 15-second ecommerce instrumental loop.
- If no market segment is specified, choose a clean Brazilian boutique fashion sound that supports the garment mood.

## BGM Muxing Example

After rendering the silent MP4, attach the user-provided BGM with FFmpeg or the available local encoder. Use the actual input/output paths for the project:

```powershell
ffmpeg -y `
  -i silent_video.mp4 `
  -i user_bgm.mp3 `
  -map 0:v:0 -map 1:a:0 `
  -t 15 `
  -c:v copy `
  -c:a aac -b:a 192k `
  -shortest `
  final_video_with_bgm.mp4
```

If the video duration is not exactly 15 seconds because the user requested another length, replace `-t 15` with that duration. The audio is always clipped to the video length; never extend the video to fit the full audio.

## Quality Gates

- The video must be exactly 15 seconds unless the user asks otherwise.
- The output format must be 4:5 vertical, preferably `1080x1350`.
- The final delivered MP4 must include the user-provided BGM when the generation step is requested after confirmation.
- The BGM must be truncated to the video duration; never extend the video to fit the full audio.
- Do not distort, recolor, crop away, or obscure the garment.
- Do not add platform-specific CTA text, price, brand, retail/wholesale terms, MOQ, shipping, origin, contact, or ordering text.
- Do not introduce logos, watermarks, fake UI, unreadable text, or excessive decorative overlays.
- Keep text readable on mobile; use small, high-contrast copy blocks and avoid covering the garment.
- Run and report `npx hyperframes lint`, `npx hyperframes validate`, and `npx hyperframes inspect`. If FFmpeg or audio muxing is needed, verify final metadata after muxing.

## References

- `references/manifest-schema.md`: structured brief and example JSON manifest.
- `references/storyboard-template.md`: 15-second timeline and shot mapping rules.
- `references/music-mapping.md`: Brazilian fashion segment to BGM prompt mapping.
- `references/hyperframes-build-notes.md`: practical HyperFrames implementation rules for this workflow.
