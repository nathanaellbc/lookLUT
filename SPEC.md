# Spec: LookLUT — Stage 1 (Windows Desktop App)

## Objective

LookLUT recreates a content creator's color grade as a 3D LUT when the original
ungraded footage is **not** available. The user supplies a video of the creator's
graded content plus a MuAPI key; the app reconstructs neutral Rec.709 twins with AI,
learns *neutral → graded*, and exports a validated `.cube` LUT.

**User:** a video editor / colorist who wants to apply a creator's "look" to their own
footage, which they will first normalize to Rec.709 / gamma 2.4.

**Success looks like:** from a single video, the app produces a LUT whose *holdout*
validation (LUT built on all-but-one frames, applied to the held-out neutral twin)
achieves **mean ΔE2000 ≤ 2.0 and P95 ≤ 4.0** against the true graded frame — i.e. the
LUT generalizes to colors it wasn't trained on — and ships with a report the user can trust.

### Assumptions I'm making (correct me if wrong)
1. Desktop-first, Windows only for Stage 1. Web is a later stage, not designed now beyond
   keeping the core engine UI-agnostic.
2. The user brings their **own** MuAPI key (BYOK). We never ship or proxy a key.
3. Input videos are the creator's *final graded* content (YouTube/download), typically
   already Rec.709-ish with a stylized grade on top — not camera-log.
4. One "look" per project. Multi-look management is a later feature.
5. ffmpeg is **bundled** with the app (no system install required). Not currently on PATH here.
6. The AI step is i2i *colorization of a luma-locked B&W image*, and we trust-but-verify
   structure with alignment checks rather than assuming the model preserves pixels.

## Capability Map

| Module id | Responsibility | Depends on |
|-----------|----------------|------------|
| `ingest` | Open video, scene-change detect, extract sharp/diverse frames | — |
| `twins` | Tone-normalize, build luma-locked B&W, call MuAPI to colorize, YCbCr merge → neutral twin | `ingest` |
| `correspondence` | Pixel-alignment verification + (neutral→graded) color sampling | `twins` |
| `lut` | Fit smoothed 3D lattice across all pairs, extrapolate, export `.cube` (+ optional 1D tone LUT) | `correspondence` |
| `validate` | Self-test, holdout test, ΔE stats + error maps, spatial-artifact flags | `lut` |
| `report` | Human-readable validation report + optional halation/grain notes | `validate` |
| `muapi` | MuAPI client: auth, upload, i2i generate, polling, retry | `twins` |
| `app` | PySide6 UI, project persistence, settings (API key), pipeline orchestration | all above |

Build order: `muapi` + `ingest` → `twins` → `correspondence` → `lut` → `validate` → `report` → `app`.

## Tech Stack

- **Language:** Python 3.11
- **UI:** PySide6 (Qt 6)
- **Packaging:** PyInstaller, one-folder build, ffmpeg bundled via `imageio-ffmpeg`
- **CV/color:** OpenCV (`opencv-python-headless`), NumPy, SciPy, Pillow, `colour-science`
- **Video:** ffmpeg (scene detect + frame extract), `imageio` / `imageio-ffmpeg`
- **HTTP:** `requests` (MuAPI)
- **Test:** `pytest`, `pytest-qt` for UI smoke tests
- **Keyring (optional):** Windows Credential Manager via `keyring` — else AES file

## Commands

```
# dev setup
python -m venv .venv && .venv\Scripts\activate
pip install -e .[dev]

# run app (dev)
python -m looklut

# tests
pytest

# lint / format
ruff check --fix .
ruff format .

# build distributable
python scripts\build_installer.py
```

## Project Structure

```
looklut/                  → application package
  __main__.py             → python -m looklut entry
  core/                   → UI-agnostic engine (reused by web in Stage 2)
    ingest.py             → scene detect + frame extraction (ffmpeg)
    twins.py              → tone-normalize, B&W, YCbCr merge
    correspondence.py     → alignment check + color sampling
    lut.py                → lattice fit, extrapolation, .cube export
    validate.py           → self/holdout validation, ΔE, error maps
    artifacts.py          → halation/grain heuristics
  services/
    muapi_client.py       → MuAPI auth/upload/generate/poll
    keyring_store.py      → API key persistence
  ui/                     → PySide6 widgets, views, workers (Qt threads)
  resources/              → icons, styles
tests/                    → pytest unit + integration tests
  fixtures/               → synthetic graded frames, tiny test clip
scripts/
  build_installer.py      → PyInstaller build
docs/                     → SPEC, plan, decisions
tasks/                    → plan.md, todo.md
```

## Code Style

- `ruff` for lint + format (line length 100), type hints on public functions.
- Core engine is **pure functions + dataclasses**, no Qt imports — Stage 2 web reuses it as-is.
- One module per capability; no cross-module Qt.

```python
from dataclasses import dataclass
import numpy as np

@dataclass(frozen=True)
class FramePair:
    """A neutral/graded training pair, same HxW."""
    neutral_rgb: np.ndarray  # float32 [0,1], shape (H, W, 3)
    graded_rgb: np.ndarray

def fit_lut(pairs: list[FramePair], size: int = 33, smoothing: float = 1.0) -> np.ndarray:
    """Fit a smoothed 3D lattice to neutral→graded correspondences."""
    ...
```

## Testing Strategy

- **Unit (fast, no network):** each core module. LUT fit accuracy on synthetic known
  transforms (apply a known grade → verify recovered LUT inverts it within tolerance).
  YCbCr merge round-trip. Alignment checker on shifted/noisy twins.
- **Integration:** full pipeline on synthetic fixture pairs with MuAPI **mocked**.
- **UI smoke (`pytest-qt`):** main window launches, wizard advances with stubbed engine.
- **Network tests gated:** marked `@pytest.mark.muapi`, skipped unless `MUAPI_API_KEY` is set.
- **Target:** core modules ≥ 85% line coverage; UI is smoke-level only.

## Boundaries

- **Always:** run `pytest` before considering a task done; keep `core/` free of Qt;
  validate and clamp all external inputs (video, API responses); bundle ffmpeg.
- **Ask first:** adding a dependency; changing the `.cube` export layout; persisting
  anything beyond the API key + project cache; touching the MuAPI request schema.
- **Never:** commit or log the API key; send the user's full-resolution frames anywhere
  except the configured MuAPI endpoint; silently drop frames from training without
  recording why in the report.

## Success Criteria (Stage 1 "stable")

1. Open a video → extract ≥ 6 diverse frames (scene-detect) with sharpness filter.
2. Produce a neutral twin per frame via MuAPI i2i, with **alignment verification**
   (ECC + difference-metric) and automatic retry/down-weight of failing frames.
3. Build a LUT from all pairs; export `.cube` (17/33/65) + optional 1D tone LUT.
4. Validation report includes self-test and **holdout** ΔE stats + error map, and a
   spatial-artifact warning when error concentrates spatially (vignette/glow signature).
5. LUT applies in DaVinci Resolve and visually reproduces the held-out graded frame.
6. Packaged as a PyInstaller one-folder Windows build that runs on a clean machine
   (no Python/ffmpeg install).

## Open Questions

1. **Exact MuAPI i2i schema** for `flux-kontext-pro` (image input field, output size,
   strength/guidance params). Docs list the model but not the precise payload — to be
   confirmed against the live API with a sandbox key (Task 1).
2. Whether Kontext preserves structure well enough for alignment to pass without the
   luma-merge, or whether luma-merge is mandatory (default: mandatory).
3. Target LUT size default (33 assumed) — confirm against Resolve performance.
4. Halation/grain "notes" format: free-text heuristics vs. structured Resolve node recipe.
