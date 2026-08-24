# LookLUT — Stage 1 Task List

Ordered by dependency. High-risk items early. Each task sized to one focused session.

---

## Phase 1 — Foundation

- [ ] **Task 1: MuAPI client**
  - Description: Implement `services/muapi_client.py` — Bearer auth against
    `https://api.muapi.ai/v1`, free upload via `POST /api/v1/upload_file` (`x-api-key`,
    multipart), i2i generate (default model `flux-kontext-pro`, fallback `flux-kontext-dev`),
    async poll until result URL, download result, exponential-backoff retry. Isolate the
    request schema behind a small dataclass so it can change without touching callers.
  - Acceptance:
    - [ ] Upload returns a usable https URL for a PNG
    - [ ] i2i call with a reference image URL + prompt returns an image URL; bytes download
    - [ ] Retries on 429/5xx with backoff; raises typed error on 4xx auth failure
    - [ ] No API key in logs or exceptions
  - Verify: `pytest tests/services/test_muapi_client.py -m "not muapi"` (mocked) passes;
    a gated live test (`-m muapi`, needs `MUAPI_API_KEY`) round-trips one image
  - Files: `looklut/services/muapi_client.py`, `tests/services/test_muapi_client.py`
  - Dependencies: Task 3 (scaffold)
  - Scope: M

- [ ] **Task 2: Ingest — scene-detect frame extraction**
  - Description: Implement `core/ingest.py` — locate bundled ffmpeg (imageio-ffmpeg),
    run scene-change detection, score candidate frames for sharpness (variance of
    Laplacian), pick N diverse frames (default 8–12), decode to float32 RGB arrays, record
    timestamps. Handle letterboxing and odd sizes.
  - Acceptance:
    - [ ] Given a test clip with ≥ 3 scenes, returns frames from distinct scenes
    - [ ] Filters blurry frames (configurable threshold)
    - [ ] Returns frame timestamps; works without system ffmpeg
  - Verify: `pytest tests/core/test_ingest.py` passes on a generated synthetic clip fixture
  - Files: `looklut/core/ingest.py`, `tests/core/test_ingest.py`, `tests/fixtures/` (tiny clip)
  - Dependencies: Task 3
  - Scope: M

- [ ] **Task 3: Project scaffold**
  - Description: Create package layout (`looklut/{core,services,ui,resources}`), `pyproject.toml`
    with deps (PySide6, opencv-python-headless, numpy, scipy, pillow, colour-science,
    imageio-ffmpeg, requests, keyring; dev: pytest, pytest-qt, ruff), `__main__.py` stub,
    ruff config, pytest config + markers, `tests/` tree, `.gitignore`.
  - Acceptance:
    - [ ] `pip install -e .[dev]` succeeds
    - [ ] `python -m looklut` prints/launches stub without error
    - [ ] `pytest` collects (even if only smoke tests) and `ruff check .` is clean
  - Verify: commands above all succeed
  - Files: `pyproject.toml`, `looklut/**`, `tests/**`
  - Dependencies: None
  - Scope: S

### Checkpoint: Foundation
- [ ] `pytest` green; MuAPI sandbox round-trip OK; frames extracted from test clip
- [ ] Review with human before Phase 2

---

## Phase 2 — Twin construction + correspondence

- [ ] **Task 4: Tone normalization + B&W construction**
  - Description: Implement `core/twins.py` (part 1) — optional tone normalization
    (histogram/percentile mapping of the graded frame's luma toward a canonical Rec.709
    target, default ON, configurable), then desaturate to a luma-locked B&W image
    (Rec.709 luma weights) that becomes the AI input.
  - Acceptance:
    - [ ] Output B&W has identical luma to its tone-normalized source
    - [ ] Normalization moves black/white points toward target within tolerance
    - [ ] Toggleable via parameter
  - Verify: `pytest tests/core/test_twins_bw.py` — luma invariance + normalization tests pass
  - Files: `looklut/core/twins.py`, `tests/core/test_twins_bw.py`
  - Dependencies: Task 2
  - Scope: M

- [ ] **Task 5: YCbCr merge + alignment QA**
  - Description: Implement `core/twins.py` (part 2) + `core/correspondence.py` (part 1) —
    merge original (tone-normalized) luma with AI chroma to build the neutral twin;
    compute alignment QA (ECC affine refinement between graded frame and AI output,
    difference-blend metric, edge-correlation) producing a per-frame confidence score.
  - Acceptance:
    - [ ] Merged twin luma == source luma exactly
    - [ ] QA flags a deliberately shifted AI output with low confidence
    - [ ] ECC corrects a ±3px shift so QA passes after refinement
  - Verify: `pytest tests/core/test_merge_align.py` passes (synthetic shifted/noisy cases)
  - Files: `looklut/core/twins.py`, `looklut/core/correspondence.py`, `tests/core/test_merge_align.py`
  - Dependencies: Task 4
  - Scope: M

- [ ] **Task 6: Correspondence sampling**
  - Description: Implement `core/correspondence.py` (part 2) — extract (neutral→graded)
    RGB sample pairs across frames, deduplicate/average identical neutral colors,
    coverage-aware binning so highlights/mids/shadows and all hues are represented,
    weight samples by alignment confidence from Task 5.
  - Acceptance:
    - [ ] Duplicate neutral colors collapse to averaged targets
    - [ ] Coverage report (histogram over hue × luma) is produced
    - [ ] Low-confidence frames contribute less weight
  - Verify: `pytest tests/core/test_sampling.py` passes
  - Files: `looklut/core/correspondence.py`, `tests/core/test_sampling.py`
  - Dependencies: Task 5
  - Scope: M

### Checkpoint: Twins
- [ ] Synthetic graded frame + known neutral → pipeline recovers the mapping
- [ ] Review with human before Phase 3

---

## Phase 3 — LUT engine

- [ ] **Task 7: Lattice fit + `.cube` export**
  - Description: Implement `core/lut.py` — fit a regular 3D lattice (default 33³; 17/65
    options) to scattered samples via scattered interpolation (RBF/griddata), apply
    Laplacian smoothing, extrapolate smoothly to unobserved regions, export `.cube`
    (with correct header, size, domain) plus trilinear apply for validation.
  - Acceptance:
    - [ ] Round-trip: applying exported LUT to training neutrals ≈ graded (low self ΔE)
    - [ ] Inverts a known synthetic grade within tolerance (ΔE2000 mean ≤ 1.0)
    - [ ] `.cube` file opens in DaVinci Resolve
  - Verify: `pytest tests/core/test_lut.py` passes
  - Files: `looklut/core/lut.py`, `tests/core/test_lut.py`
  - Dependencies: Task 6
  - Scope: L (borderline — keep to fit + export only)

- [ ] **Task 8: Optional 1D tone LUT**
  - Description: Add to `core/lut.py` — average luma histogram across graded frames, build
    a monotone 1D LUT (1024 pt) mapping neutral luma → creator's tonal distribution,
    export as `.cube` 1D. Optional output alongside the 3D LUT.
  - Acceptance:
    - [ ] Monotone, no banding amplification; applies in Resolve as a 1D LUT
    - [ ] Only emitted when enabled
  - Verify: `pytest tests/core/test_tone_lut.py` passes
  - Files: `looklut/core/lut.py`, `tests/core/test_tone_lut.py`
  - Dependencies: Task 7
  - Scope: S

### Checkpoint: LUT engine
- [ ] Known-transform inversion within ΔE tolerance; `.cube` loads in Resolve
- [ ] Review with human before Phase 4

---

## Phase 4 — Validation + report

- [ ] **Task 9: Self-test + holdout validation**
  - Description: Implement `core/validate.py` — apply LUT to neutral twins; self-test
    (all frames in fit) and holdout (leave-one-frame-out) with ΔE2000 stats
    (mean/P95/max) and a per-frame error map image.
  - Acceptance:
    - [ ] Reports mean/P95/max ΔE for self and holdout
    - [ ] Emits error-map image highlighting high-ΔE regions
    - [ ] Holdout mean ΔE ≤ 2.0 on a clean synthetic fixture
  - Verify: `pytest tests/core/test_validate.py` passes
  - Files: `looklut/core/validate.py`, `tests/core/test_validate.py`
  - Dependencies: Task 7
  - Scope: M

- [ ] **Task 10: Spatial-artifact flags + halation/grain notes + report**
  - Description: Implement `core/artifacts.py` + report assembly — detect spatial error
    concentration (vignette/glow signature: error correlates with radial distance or
    local luma), estimate grain (high-freq luma residual) and halation (warm bleed near
    clipped highlights), render a human-readable report (HTML + JSON) with stats, error
    maps, twin gallery, coverage map, and artifact notes.
  - Acceptance:
    - [ ] Vignetted fixture triggers a spatial warning
    - [ ] Report contains stats, error map, coverage, artifact notes; opens in browser
    - [ ] Notes format decided (free-text vs structured) and documented
  - Verify: `pytest tests/core/test_artifacts.py` passes; report generated on fixture
  - Files: `looklut/core/artifacts.py`, `looklut/core/report.py`, `tests/core/test_artifacts.py`
  - Dependencies: Task 9
  - Scope: M

### Checkpoint: Validation
- [ ] Holdout ΔE report produced on fixtures; spatial flag fires on vignetted fixture
- [ ] Review with human before Phase 5

---

## Phase 5 — App shell + packaging

- [ ] **Task 11: PySide6 UI + settings + orchestration**
  - Description: Implement `ui/` — wizard flow (1 video → 2 frame review → 3 twin gallery →
    4 build → 5 validate → 6 export), settings dialog for MuAPI key (Credential Manager via
    `keyring`, AES-file fallback), model + LUT size + tone-normalize toggles, background
    QThread workers calling `core/`, progress + cancel, error surfacing. Persist project
    (frames, twins, LUT, report) to a user-chosen folder.
  - Acceptance:
    - [ ] Full flow runs end-to-end with mocked MuAPI in `pytest-qt` smoke test
    - [ ] Key stored/retrieved from Credential Manager; never shown in logs
    - [ ] Long steps run off the UI thread with progress + cancel
  - Verify: `pytest tests/ui/ -m "not muapi"` passes; manual run of the wizard
  - Files: `looklut/ui/**`, `looklut/services/keyring_store.py`, `tests/ui/test_app_smoke.py`
  - Dependencies: Tasks 1–10
  - Scope: L (split into sub-panels if it grows past ~5 files)

- [ ] **Task 12: PyInstaller packaging + clean-machine smoke test**
  - Description: Implement `scripts/build_installer.py` — PyInstaller one-folder spec,
    bundle ffmpeg + resources, set icon/metadata, produce `dist/LookLUT/`. Then smoke-test
    on a machine/VM without Python or ffmpeg.
  - Acceptance:
    - [ ] `dist/LookLUT/LookLUT.exe` launches on a clean Windows machine
    - [ ] Frame extraction works (bundled ffmpeg) with no system installs
    - [ ] No console window; sane app icon + version metadata
  - Verify: build script completes; manual clean-machine run of the full pipeline
  - Files: `scripts/build_installer.py`, `looklut.spec` (or generated), `resources/`
  - Dependencies: Task 11
  - Scope: M

### Checkpoint: Complete
- [ ] All Stage 1 success criteria in `SPEC.md` met
- [ ] Packaged build runs clean; ready for Stage 2 (web) planning
