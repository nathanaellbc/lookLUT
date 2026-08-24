# Implementation Plan: LookLUT — Stage 1 (Windows App)

## Overview

Build a PySide6 Windows app that turns a creator's graded video into a validated 3D LUT.
The heavy lifting lives in a UI-agnostic `core/` engine so Stage 2 (web) can reuse it.
We build bottom-up: MuAPI client + frame ingest first (highest external risk), then the
twin-construction and LUT math, then validation/reporting, then the UI shell, then packaging.

## Architecture Decisions

- **UI-agnostic core engine.** All color math and CV in `looklut/core/` as pure functions
  with NumPy in/out. Qt only in `looklut/ui/`. Rationale: Stage 2 web reuses core unchanged;
  also makes the engine unit-testable without a display.
- **MuAPI via OpenAI-compatible endpoint.** Base `https://api.muapi.ai/v1`, `Bearer` key.
  Uploads use `POST /api/v1/upload_file` (`x-api-key`) which is free and returns a URL we
  pass as the i2i reference. Default edit model `flux-kontext-pro`, fallback `flux-kontext-dev`.
  Rationale: one key, i2i editing (structure-preserving) rather than pure t2i.
- **Luma-locked twin (mandatory).** We always take luma from the original frame and chroma
  from the AI output (YCbCr merge), so structure is preserved *by construction*. Alignment
  check is then a *quality gate / confidence signal*, not a correctness requirement.
  Rationale: removes the #1 failure mode (AI structural drift).
- **Optional tone normalization before desaturation** (default ON) so the creator's
  contrast is captured by the LUT rather than becoming invisible (luma-locked) data.
- **Smoothed 3D lattice fit with extrapolation**, scattered-data → regular grid via
  RBF/griddata + Laplacian smoothing, so colors absent from frames extrapolate smoothly.
- **Holdout validation is the headline metric**, because it measures generalization, not
  memorization. Self-test is a sanity floor.
- **ffmpeg bundled** (`imageio-ffmpeg` wheel ships the binary) so users need no installs.
- **BYOK.** API key stored in Windows Credential Manager (`keyring`) with AES-file fallback.

## Pipeline (data flow)

```
video ──[ingest]──► frames[] ──[twins]──► (neutral,graded) pairs
                                            │            │
                                     [correspondence]    │
                                            ▼            │
                                   samples + alignQA     │
                                            ▼            ▼
                                          [lut] ◄────────┘
                                            ▼
                                        [validate] ──► [report]
                                            ▼
                                     .cube + 1D LUT + report
```

## Task List

Tasks are tracked in `tasks/todo.md`. Ordered, dependency-first, high-risk early.

### Phase 1 — Foundation
- Task 1: MuAPI client (auth, upload, i2i generate, poll, retry) + live schema probe
- Task 2: Ingest (scene detect + sharp/diverse frame extraction via ffmpeg)
- Task 3: Project scaffold (venv, packaging layout, ruff, pytest, CI-able)

### Checkpoint: Foundation
- `pytest` green; MuAPI sandbox round-trip works; frames extracted from a test clip

### Phase 2 — Twin construction + correspondence
- Task 4: Tone normalization + luma-locked B&W construction
- Task 5: YCbCr merge → neutral twin; alignment QA (ECC + diff metric)
- Task 6: Correspondence sampling (dedup, coverage-aware binning)

### Checkpoint: Twins
- Given a synthetic graded frame + its true neutral, pipeline reconstructs the mapping

### Phase 3 — LUT engine
- Task 7: Lattice fit (scattered→grid, smooth, extrapolate) + `.cube` export
- Task 8: Optional 1D tone LUT (luma histogram matching across frames)

### Checkpoint: LUT engine
- Known-transform inversion test passes within ΔE tolerance; `.cube` loads in Resolve

### Phase 4 — Validation + report
- Task 9: Self-test + holdout validation, ΔE stats, error map
- Task 10: Spatial-artifact flags (vignette/glow) + halation/grain notes; report render

### Checkpoint: Validation
- Holdout ΔE report produced on fixtures; spatial flag triggers on a vignetted fixture

### Phase 5 — App shell + packaging
- Task 11: PySide6 UI (wizard: video → frames → twins → build → validate → export), settings/key storage, Qt worker threading
- Task 12: PyInstaller one-folder build + clean-machine smoke test

### Checkpoint: Complete
- All Stage 1 success criteria in SPEC.md met; packaged build runs clean

## Risks and Mitigations

| Risk | Impact | Mitigation |
|------|--------|------------|
| MuAPI i2i schema unknown / changes | High | Task 1 probes live API with sandbox key first; client isolates schema in one module; abstract provider interface |
| Kontext drifts structure despite i2i | Med | Luma-locked merge makes structure safe regardless; alignment QA down-weights bad frames |
| AI neutral is biased (bad baseline) | High | Prompt engineered for "neutral Rec.709"; tone normalization first; report shows twin gallery so user can eyeball baseline |
| Sparse color coverage from few frames | Med | Scene-diverse extraction (≥6 frames); coverage-aware sampling; extrapolation smoothing; report shows coverage map |
| Creator used vignette/glow (spatial) | Med | LUT can't encode it — validation detects spatial error concentration and warns; notes suggest manual Resolve nodes |
| ffmpeg not present on user machine | High | Bundle via imageio-ffmpeg; PyInstaller includes it |
| API key leakage | High | BYOK, Credential Manager, never logged, redacted in crash reports |

## Open Questions

(See SPEC.md §Open Questions — MuAPI i2i schema, Kontext structure fidelity, default LUT
size, halation-notes format. Resolved in Tasks 1, 5, 7, 10 respectively.)
