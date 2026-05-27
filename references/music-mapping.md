# BGM Mapping

Always generate a BGM direction and copy-paste music prompt together with the Seedance visual prompt. The BGM should be original, copyright-safe, and suitable for a 15-second womenswear ecommerce video.

## Segment Mapping

| Segment | Use For | Genre | BPM | Music Prompt Core |
|---|---|---|---|---|
| `balada` | sexy, shiny, cutout, satin, party/night-out garments | `brega_funk` | 130-138 | energetic Brazilian brega funk, punchy sliding bass, syncopated electronic percussion, metallic snare snaps, clean female vocal chops |
| `modinha_gringa` | trend-driven young fashion, street/club influence | `funk_paulista` | 145-150 | Brazilian funk paulista, dark club energy, distorted 808 bass, aggressive cowbell, rhythmic vocal chops |
| `casual_chic` | elegant daily boutique pieces, linen-look, soft neutrals | `sertanejo_universitario` | 110-118 | warm acoustic guitar strumming, light accordion accents, uplifting Brazilian pop-country polish |
| `classico_trabalho` | tailoring, blazers, trousers, workwear | `sertanejo_universitario` | 108-116 | refined sertanejo pop instrumental, acoustic guitar, subtle percussion, polished boutique mood |
| `comfy_basico` | comfortable basics, homewear, soft knits | `arrocha` | 100-108 | soft arrocha pop instrumental, smooth melodic synth, gentle bass, warm emotional retail mood |
| `neutral_fashion` | unknown or mixed style | `boutique_pop_brazil` | 115-125 | clean Brazilian boutique pop instrumental, warm percussion, light bass, premium ecommerce mix |

## 15-Second Music Structure

Match the six visual shots:

- `0.0-2.0s`: immediate hook, short riser, impact hit, or signature rhythm.
- `2.0-4.8s`: main groove stabilizes for the front silhouette.
- `4.8-7.3s`: lighter texture, small breakdown, or melodic sparkle for fabric detail.
- `7.3-10.0s`: smooth fill or transition phrase for back construction.
- `10.0-13.0s`: strongest rhythmic lift for the second creative feature.
- `13.0-15.0s`: clean cadence, button ending, or loopable tail.

## Prompt Template

```text
Original 15-second Brazilian womenswear ecommerce instrumental, [genre], [bpm] bpm, [mood], [instrumentation], polished modern boutique retail mix, clean punchy low end, crisp percussion, elegant fashion-show energy, short seamless structure synced to six video shots: opening hook at 0s, groove settles at 2s, lighter texture at 4.8s, smooth transition fill at 7.3s, strongest rhythmic lift at 10s, clean final cadence at 13-15s. No artist references, no copyrighted melody, no recognizable song imitation, no spoken platform CTA, no brand names.
```

## Lyrics Policy

Default to instrumental. If the user explicitly requests vocals, allow only short generic Portuguese fashion phrases such as `nova coleção`, `atacado premium`, or `direto do Brás`. Avoid instructions to comment, click, follow, buy through a platform-specific cart, or enter a live stream.
