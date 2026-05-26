# Manifest Schema

Build a manifest before writing a storyboard or HyperFrames composition. Keep it explicit so another agent can render the same video without reinterpretation.

## Required Shape

```json
{
  "format": "4:5",
  "duration_seconds": 15,
  "resolution": { "width": 1080, "height": 1350 },
  "selected_variant": "verde oliva",
  "market_segment": "casual_chic",
  "garment": {
    "category": "macacao feminino",
    "silhouette": "wide-leg spaghetti-strap jumpsuit",
    "primary_color": "verde oliva",
    "material_visual_texture": "matte woven fabric with subtle texture",
    "core_selling_point": "fluid drape, pockets, back elastic, and front detail",
    "fabric_behavior": "lightweight, opaque, matte, softly draping"
  },
  "gallery_assets": {
    "front": "absolute/path/to/front.png",
    "back": "absolute/path/to/back.png",
    "detail": "absolute/path/to/detail.png",
    "creative": "absolute/path/to/creative.png"
  },
  "visual_identity": {
    "indoor_set": "approved indoor set from the image workflow",
    "lighting": "same approved lighting mood",
    "model_lock": "same model identity, 1.68m height, 7.5-head ratio, 0.64 leg-length ratio",
    "style_keywords": ["premium ecommerce", "reusable product video", "clean boutique"]
  },
  "copy": {
    "headline": "MACACAO FEMININO",
    "color": "COR VERDE OLIVA",
    "fabric": "TECIDO LEVE",
    "feature_1": "CAIMENTO FLUIDO",
    "feature_2": "BOLSOS LATERAIS",
    "feature_3": "COSTAS COM LASTEX"
  },
  "music": {
    "genre": "sertanejo_universitario",
    "bpm": 115,
    "prompt": "Warm Brazilian boutique fashion instrumental..."
  }
}
```

## Rules

- Use absolute local file paths when rendering in Codex.
- `selected_variant` must match the user-selected colorway or product focus.
- In-video copy must only describe product category, color, fabric, fit, construction, comfort, drape, detail, and styling value.
- Never include price, discounts, brand/store names, retail/wholesale labels, origin, MOQ, shipping, platform names, contact details, ordering language, or CTA text in the manifest copy fields.
- Keep `market_segment` to one of:
  - `modinha_gringa`
  - `balada`
  - `casual_chic`
  - `classico_trabalho`
  - `comfy_basico`
  - `neutral_fashion`
- Never take model identity, pose, scene, or construction from color-reference images. The approved gallery is the authority.
