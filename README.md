# LookLUT — Reverse-Engineered Look LUTs

**LookLUT** is a Windows desktop app that recreates a content creator's color grade as a
3D LUT (`.cube`) when the original ungraded footage is unavailable.

You give it a **video of the creator's graded content**. LookLUT extracts diverse frames,
uses an AI image-editing model (via [MuAPI](https://muapi.ai)) to reconstruct a **neutral
Rec.709 / gamma 2.4 "ungraded" twin** for each frame, learns the color mapping
*neutral → graded* across all pairs, and exports a validated, production-ready LUT.

## The core trick

The AI "ungrade" only has to guess **color**, never luminance or structure:

```
graded frame ──► tone-neutralize ──► desaturate (B&W, Rec.709 luma)
                                          │
                                          ▼
                              AI colorize (MuAPI, structure-preserving)
                                          │
                          keep AI chroma ◄─┘
                          keep original luma  →  YCbCr merge ("Color blend")
                                          │
                                          ▼
                            NEUTRAL TWIN  +  GRADED FRAME  =  training pair
```

Because the neutral twin's luminance comes from the *original pixels*, the pair is
pixel-aligned by construction — the AI can only inject plausible neutral color.
Fitting a smoothed 3D lattice to all (neutral → graded) correspondences yields the LUT.

> **What the LUT captures:** hue shifts, saturation character, split-toning, and
> (when tone normalization is enabled) the creator's contrast curve.
> **What it can't capture:** spatial effects — vignette, power windows, glow, grain.
> The app flags these in the validation report instead of silently baking them in.

## Status

🟡 **Planning** — spec, plan, and task list are written. See:

- [`SPEC.md`](SPEC.md) — what we're building and why
- [`tasks/plan.md`](tasks/plan.md) — architecture and implementation plan
- [`tasks/todo.md`](tasks/todo.md) — task checklist

## Roadmap

| Stage | Deliverable |
|-------|-------------|
| **1** | Windows desktop app (PySide6 + PyInstaller one-folder), stable |
| **2** | Web version — only after Stage 1 is stable |

## Quick facts

- **Platform:** Windows 10/11, Python 3.11, PySide6
- **AI provider:** MuAPI (OpenAI-compatible, one API key, user-supplied)
- **Default edit model:** `flux-kontext-pro` (i2i) with `flux-kontext-dev` fallback
- **Output:** `.cube` 3D LUT (33³ default / 65³ / 17³), optional 1D tone LUT,
  validation report with ΔE stats, optional halation/grain notes
