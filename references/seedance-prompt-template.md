# Seedance 1.0 Fast Prompt Template

Use this structure for the final copy-paste prompt. Keep the prompt visual-first and avoid platform-specific CTA.

## Output Package Format

```markdown
## Seedance + BGM Prompt Package

### 1. Input Frame Map
- FRAME_A_CREATIVE = <创意特性图 path/upload label>
- FRAME_B_FRONT = <正面图 path/upload label>
- FRAME_C_DETAIL = <细节特写图 path/upload label>
- FRAME_D_BACK = <背面图 path/upload label>

### 2. Generation Settings
- Model: Seedance 1.0 Fast
- Mode: multi-frame image-to-video
- Duration: 15 seconds
- Aspect ratio: 4:5 vertical, 1080x1350 composition
- Style: photorealistic premium womenswear ecommerce video

### 3. 15s Shot-by-Shot Script
<timeline table>

### 4. Seedance Copy-Paste Prompt
<complete English prompt>

### 5. BGM Direction
- Genre:
- BPM:
- Mood:
- Instrumentation:
- 15s music structure:

### 6. BGM Copy-Paste Prompt
<complete original music prompt>

### 7. Negative Prompt / Avoid
<visual and audio negative constraints>
```

## Copy-Paste Prompt Skeleton

```text
Seedance 1.0 Fast, multi-frame image-to-video, 15 seconds, 4:5 vertical 1080x1350.

Use the uploaded reference frames as key visual anchors:
- FRAME_A_CREATIVE: approved creative feature image for the selected [COLOR] variant.
- FRAME_B_FRONT: approved front image for the selected [COLOR] variant.
- FRAME_C_DETAIL: approved detail close-up image for the selected [COLOR] variant.
- FRAME_D_BACK: approved back image for the selected [COLOR] variant.

Create one coherent premium womenswear ecommerce video, not separate unrelated clips. Preserve the same model identity, face, skin tone, hair, makeup mood, approved styling and footwear, and the same indoor set and lighting across the whole video. Preserve the fixed model proportion lock: 1.68m height, 7.5-head body ratio, 0.64 leg-length ratio. Preserve the exact garment construction: [CATEGORY], [SILHOUETTE], [COLOR], [FABRIC/TEXTURE], neckline, sleeve/strap design, waist, hem length, seams, ruffles, pleats, closures, trims, and all decorative details. Only animate naturally; do not redesign the garment.

Shot 1, 0.0-2.0s, based on FRAME_A_CREATIVE:
[targeted hook scene, camera movement, subject motion, core selling feature, light/material behavior, transition.]

Shot 2, 2.0-4.8s, based on FRAME_B_FRONT:
[front silhouette scene, camera movement, subject motion, front construction details, transition.]

Shot 3, 4.8-7.3s, based on FRAME_C_DETAIL:
[macro/detail scene, camera movement, tactile fabric detail, material behavior, transition.]

Shot 4, 7.3-10.0s, based on FRAME_D_BACK:
[back construction scene, camera movement, subject motion, back details, transition.]

Shot 5, 10.0-13.0s, based on FRAME_A_CREATIVE:
[product-specific creative feature scene, motion and camera logic, strongest physical selling point, transition.]

Shot 6, 13.0-15.0s, based on FRAME_B_FRONT or the best final hero frame:
[final clean product-readable beauty pose, camera hold, garment centered, graceful ending.]

Camera style: professional boutique fashion video, smooth dolly, subtle parallax, realistic lens, shallow depth of field only when it does not hide garment details, crisp fabric texture, stable temporal consistency, natural body movement, commercial lighting.

No readable on-screen text. No logo. No watermark. No fake UI. No platform-specific CTA.
```

## BGM Direction Template

```text
Genre: [Brazilian fashion genre]
BPM: [target bpm]
Mood: [match the garment mood and indoor set]
Instrumentation: [drums, bass, synths, guitar, accordion, vocal chops, etc.]
Mix: polished ecommerce fashion mix, clean low end, bright but not harsh, mastered for short vertical video.
15-second structure:
- 0.0-2.0s: hook hit / riser matched to creative opening.
- 2.0-4.8s: main groove supports the front silhouette.
- 4.8-7.3s: lighter texture or breakdown leaves room for fabric-detail focus.
- 7.3-10.0s: smooth fill or transition for back construction.
- 10.0-13.0s: strongest rhythmic lift for the second creative feature.
- 13.0-15.0s: clean cadence or loopable ending.
```

## BGM Copy-Paste Prompt Skeleton

```text
Original 15-second Brazilian womenswear ecommerce instrumental, [GENRE], [BPM] bpm, [MOOD], [INSTRUMENTATION], polished modern boutique retail mix, clean punchy low end, crisp percussion, elegant fashion-show energy, short seamless structure synced to six video shots: opening hook at 0s, groove settles at 2s, lighter texture at 4.8s, smooth transition fill at 7.3s, strongest rhythmic lift at 10s, clean final cadence at 13-15s. No artist references, no copyrighted melody, no recognizable song imitation, no spoken platform CTA, no brand names.
```

## Negative Prompt / Avoid

```text
Avoid garment morphing, changing color, changing fabric, changing neckline, changing sleeve or strap design, changing hem length, invented buttons, invented zipper, invented cutouts, invented bows, invented print, extra accessories, hidden front details, hidden back details, distorted body proportions, longer legs than approved lock, different face, different hairstyle, different skin tone, extra fingers, extra arms, extra legs, unnatural joints, warped hands, flickering identity, flickering garment, unstable seams, heavy motion blur, low-resolution fabric, messy background, changed room, changed lighting, logos, watermarks, readable text, subtitles, price tags, shopping cart graphics, social media UI, prompt artifacts.

For BGM, avoid named artists, famous songs, copyrighted melodies, direct song imitation, platform CTA lyrics, brand names, noisy vocals that fight the product video, harsh clipping, muddy bass, abrupt ending, or a track longer/shorter than 15 seconds unless the tool requires a longer render.
```

## Final Checks

- The prompt says `Seedance 1.0 Fast`.
- The prompt says `multi-frame image-to-video`.
- The duration is exactly `15 seconds`.
- Every shot names a frame, time range, camera move, model action, selling point, and transition.
- The prompt is text-free visually unless the user explicitly requested text.
- The package includes genre, BPM, 15-second BGM structure, and a copy-paste music prompt.
