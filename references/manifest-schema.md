# Seedance Prompt Manifest Schema

Build this manifest internally before writing the final prompt package. Use it to keep the Seedance prompt specific and repeatable.

```json
{
  "target_model": "Seedance 1.0 Fast",
  "mode": "multi-frame image-to-video",
  "duration_seconds": 15,
  "aspect_ratio": "4:5 vertical",
  "resolution_hint": "1080x1350",
  "selected_variant": "verde oliva",
  "market_segment": "casual_chic",
  "garment": {
    "category": "dress",
    "silhouette": "fluid midi",
    "primary_color": "verde oliva",
    "material_visual_texture": "linen-look woven fabric",
    "core_selling_point": "soft waist shaping and clean drape",
    "fabric_behavior": "matte, structured but breathable",
    "construction_invariants": [
      "preserve exact neckline",
      "preserve sleeve/strap design",
      "preserve hem length",
      "preserve seams, ruffles, pleats, closures, trims"
    ]
  },
  "input_frame_map": {
    "FRAME_A_CREATIVE": "absolute/path/or/upload-label for 创意特性图",
    "FRAME_B_FRONT": "absolute/path/or/upload-label for 正面图",
    "FRAME_C_DETAIL": "absolute/path/or/upload-label for 细节特写图",
    "FRAME_D_BACK": "absolute/path/or/upload-label for 背面图"
  },
  "visual_identity": {
    "indoor_set": "approved indoor set from the image workflow",
    "lighting": "same approved lighting mood",
    "model_lock": "same model identity, 1.68m height, 7.5-head ratio, 0.64 leg-length ratio",
    "styling": "approved styling completion and footwear"
  },
  "bgm": {
    "genre": "sertanejo_universitario",
    "bpm": 115,
    "mood": "warm premium boutique, elegant and optimistic",
    "structure": [
      "0.0-2.0s hook hit and short riser",
      "2.0-4.8s groove settles for front silhouette",
      "4.8-7.3s lighter texture for detail close-up",
      "7.3-10.0s smooth transition fill for back view",
      "10.0-13.0s strongest rhythmic lift for creative feature",
      "13.0-15.0s clean final cadence"
    ],
    "prompt": "Original 15-second Brazilian fashion retail instrumental..."
  }
}
```

## Rules

- Use the user's actual upload labels or file names when available.
- If Seedance accepts images in upload order rather than named handles, explicitly say: `Use the uploaded images in this order: creative, front, detail, back`.
- If a price, CTA, or platform text exists in prior context, do not put it into the Seedance visual prompt. Keep Seedance text-free unless the user explicitly requests text.
- The approved gallery is the authority for model identity, garment construction, pose family, set, and lighting. Color references are not authority.
- BGM must be original and tool-ready. Do not reference named artists, famous songs, copyrighted melodies, or platform CTA lyrics.
