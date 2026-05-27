---
name: video-commercial-fashion-generator
description: "Generate complete Seedance 1.0 Fast multi-frame prompts plus matching 15-second original BGM prompts for 4:5 vertical womenswear ecommerce videos from an approved commercial-fashion-shoot-generator gallery or color variant. Use when the user wants to choose one generated colorway and produce a shot-by-shot Seedance-ready visual script, soundtrack direction, and music-generation prompt, not a rendered HyperFrames video or platform-specific CTA plan."
---

# Video Commercial Fashion Generator

Use this skill after `commercial-fashion-shoot-generator` has produced and the user has approved a four-image ecommerce gallery, including any color variants. This skill outputs a complete **Seedance 1.0 Fast** multi-frame prompt package for a 15-second, 4:5 vertical womenswear sales video.

This skill does **not** render video, use HyperFrames, produce an audio file by itself, or branch into Shopee/Instagram/TikTok-specific CTA. It **does** always generate a matching BGM direction and copy-paste music prompt that can be used in a music-generation tool.

## Required Inputs

- Approved four-image gallery for one product/colorway:
  - 正面图 / front image
  - 背面图 / back image
  - 细节特写图 / detail close-up image
  - 创意特性图 / creative feature image
- User-selected color variant. If the chosen variant is ambiguous, ask which colorway to use.
- Garment notes from the approved image workflow: category, silhouette, fabric/material behavior, core physical selling point, selected indoor set, styling plan, and drift risks.
- Optional Seedance upload frame labels or image handles. If the user has not supplied platform-side labels, create clear placeholders such as `[FRAME_A_CREATIVE]`, `[FRAME_B_FRONT]`, `[FRAME_C_DETAIL]`, `[FRAME_D_BACK]`.
- Optional market segment or music mood. If missing, infer the best BGM style from the garment mood and Brazilian fashion segment.

Do not generate a Seedance prompt from unapproved first-batch images or raw color references. Color references remain color-only authority; the approved gallery remains model, pose, garment construction, and scene authority.

## Output Contract

Always output a **Seedance + BGM Prompt Package** with these sections:

1. `Input Frame Map`: map each approved image to the frame label used in the prompt.
2. `Generation Settings`: model, duration, aspect ratio, style, and multi-frame mode.
3. `15s Shot-by-Shot Script`: every time segment must name the reference frame, camera movement, model/garment action, selling point, and transition.
4. `Seedance Copy-Paste Prompt`: a complete prompt the user can paste into Seedance 1.0 Fast.
5. `BGM Direction`: genre, BPM, mood, instrumentation, mix notes, and 15-second musical structure synced to the visual shots.
6. `BGM Copy-Paste Prompt`: a complete original music prompt for Suno/Udio/Stable Audio or another music generator.
7. `Negative Prompt / Avoid`: model, garment, anatomy, scene, text, and audio/copyright artifacts to block.

Use English for the copy-paste prompt unless the user explicitly asks for Chinese. Use Chinese around the prompt if it helps explain the frame map or assumptions.

## Workflow

1. Confirm the selected color variant and collect or name the four approved image frames.
2. Load `references/manifest-schema.md` and build a compact internal brief.
3. Load `references/storyboard-template.md` and assign every 15-second segment a targeted visual purpose.
4. Load `references/music-mapping.md` and choose a BGM style, BPM, and 15-second music structure that matches the garment and storyboard.
5. Load `references/seedance-prompt-template.md` and generate the final Seedance-ready prompt package plus BGM prompt package.
6. Preserve the approved visual identity:
   - same model identity from the gallery
   - fixed model proportion lock: 1.68m height, 7.5-head ratio, 0.64 leg-length ratio
   - same indoor set, lighting mood, styling completion, footwear rule, and garment construction
   - only the selected colorway is used

## Seedance Prompt Rules

- Model/version must be `Seedance 1.0 Fast`.
- Duration must be `15 seconds` unless the user asks otherwise.
- Aspect ratio must be `4:5 vertical`, preferably described as `1080x1350 composition`.
- Mode must be `multi-frame image-to-video`.
- Treat the four approved images as reference/key frames, not as a collage.
- Every shot must be purposeful: front silhouette, back construction, fabric detail, and creative selling feature must all appear.
- Do not request readable on-screen text inside Seedance. Text overlays are unreliable in video models; keep the prompt visual-first.
- Keep background music instructions in the BGM section, not inside the Seedance visual prompt.
- Keep camera motion realistic and commercial: slow dolly-in, lateral slide, gentle orbit, macro sweep, rack focus, controlled turn, fabric movement.
- Avoid extreme motion blur, garment morphing, identity drift, extra limbs, extra props, and body-proportion changes.

## Default 15s Structure

Use this rhythm unless the garment requires a better product-specific order:

| Time | Reference Frame | Purpose |
|---|---|---|
| 0.0-2.0s | 创意特性图 | Hook with the strongest wearing mindset and core selling feature |
| 2.0-4.8s | 正面图 | Show full front silhouette, true selected color, neckline, waist, hem, and fit |
| 4.8-7.3s | 细节特写图 | Show fabric, stitching, edge, drape, sheen, or the best tactile detail |
| 7.3-10.0s | 背面图 | Show back construction, closure, waist shaping, back length, seams, and hem |
| 10.0-13.0s | 创意特性图 + product-specific motion | Amplify the garment's strongest physical selling point |
| 13.0-15.0s | 正面图 or best final hero frame | Clean final beauty pose, product readable, same set and model |

## Quality Gates

- The prompt must be directly usable in Seedance 1.0 Fast.
- The BGM prompt must be directly usable in a music-generation tool and must describe original music only.
- The output must be one coherent 15-second video, not six unrelated clips.
- Each time segment must include camera, subject action, garment feature, and transition.
- The BGM structure must align with the six visual time segments.
- The selected color variant must remain the only garment color.
- The approved garment construction must not change.
- The model identity and fixed body proportions must stay stable.
- The indoor set must remain consistent.
- No logos, watermark, readable text, fake UI, platform CTA, or prompt artifacts.
- No named artists, copyrighted songs, copied melodies, platform CTA lyrics, or brand/trademark lyrics in BGM.

## References

- `references/manifest-schema.md`: internal brief and prompt-package fields.
- `references/storyboard-template.md`: targeted 15-second multi-frame shot planning.
- `references/music-mapping.md`: garment mood to BGM genre, BPM, and music prompt mapping.
- `references/seedance-prompt-template.md`: final Seedance copy-paste prompt structure.
