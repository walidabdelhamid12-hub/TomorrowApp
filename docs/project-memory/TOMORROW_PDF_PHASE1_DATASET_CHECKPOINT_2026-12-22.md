# Tomorrow Finance — PDF Phase 1 Dataset Readiness Checkpoint
**Date:** 2026-12-22

## Status
The input side of the Indra-versus-PDF-Smart-Cocktail comparison is ready. The output/ground-truth side is still pending. This checkpoint records reported work and does not claim that an accuracy benchmark has been run.

## Verified source documents
All three source PDFs were located and SHA-256 verified. The hashes below are intentionally shown as the prefixes supplied in the session; consult the local dataset manifest for complete hashes.

| Document | SHA-256 prefix | Size |
|---|---|---:|
| `Payment_Plans.pdf` | `8417c81f...` | 221,199 bytes |
| `PDF_Geometry_Independent_Test.pdf` | `fe8e508c...` | 27,581 bytes |
| `حساب مشاركة الفرقه 16.pdf` | `296118223...` | 81,030 bytes |

The `Payment_Plans.pdf` digest matches the hash recorded by its existing diagnostic JSON capture, confirming that the same source document is being used. The three inputs are duplicated consistently across the benchmark folders.

## Ground truth gap
No human-verified answer key currently exists for any of the three PDFs. Existing engine diagnostics are not ground truth; the known `Payment_Plans.pdf` capture is explicitly marked `needsReview: true` and `scored: false`.

Therefore:
- The input corpus is ready.
- No accuracy, precision, recall, CER, or engine-ranking claim is justified yet.
- A human reviewer must create and independently verify expected values before scoring.

The answer key should cover dates, amounts, currencies, Arabic and Arabic-Indic digits, Arabic/RTL reading order, table row/cell associations, source text, and normalized numeric values. Preserve original text and provenance alongside normalized values. Keep ambiguous values explicitly marked for review; do not infer missing financial values.

## D-only technical readiness findings
The D-only readiness pass completed without writing to C:, launching Windows Sandbox, or running a build. Three local reports were produced under `D:\Tomorrow\Reports\`:
- `PDF_PHASE1_D_ONLY_TECHNICAL_READINESS_REPORT.md`
- `PDF_PHASE1_VARIANT_DEPENDENCY_MATRIX.md`
- `PDF_PHASE1_COMMON_TEST_DATASET_MANIFEST.md`

Key findings reported from source inspection:
- Removing whole JS module folders would break bundling because `pdfNativeRuntime.ts` statically imports `tomorrow-pdf-extractor/src` and Gradle embeds the JS bundle at build time.
- A proposed variant-isolation technique is to retain JS/source folders and exclude only the relevant module's `android/` native subfolder from Gradle autolinking. This is not yet validated by an actual Android build.
- Indra currently has no JavaScript/app-screen wiring; it is reachable through its native instrumented test only.
- OpenCV is absent from the inspected app source (zero references); do not list it as an active integrated app component or assume it is bundled.
- “VOCR” and “CLOCR” are shorthand labels, not literal code identifiers. Page OCR maps to `recognizeImage` / `recognizePdfPages`; cell/region OCR maps to `recognizePdfRegions*`.

## Approved components and boundaries
- Preserve PDFBox, Page OCR, Cell/Region OCR, Tesseract, current Smart Cocktail code, Indra, ONNX Runtime, required models/assets, fixtures, and existing evidence.
- Smart Cocktail remains the three extraction paths: PDFBox + Page OCR + Cell/Region OCR. Tesseract is an OCR engine supporting OCR paths, not a fourth user-facing path.
- OpenCV is not confirmed as integrated; latest source inspection found it absent.
- Whisper and Sherpa remain excluded from this PDF Phase 1 scope.
- No engine replacement/removal or production promotion is authorized by this checkpoint.
- `postingAllowed=false`; no financial posting or replay.

## Remaining work
1. Create a human-verified answer key for all three PDFs, independent of engine outputs.
2. Record reviewer, source page/region, original text, expected field/value, normalized value, and ambiguity/review status.
3. Run the same fixtures against the same engine paths only after the answer key is verified.
4. Keep Indra and Smart Cocktail outputs separate and preserve raw outputs/provenance.
5. Validate the proposed native-subfolder isolation method only in the approved isolated build environment; no build is claimed here.

## Storage and execution safety
- The technical readiness pass and its reports were D-only; no C: writes, Sandbox launch, Android build, or APK installation occurred.
- Windows Sandbox/build work remains deferred until C: capacity and isolation gates are resolved.
- No Git source-code changes, merge, reset, or clean are part of this checkpoint. This file is documentation only.

## Evidence locations
- Local reports: `D:\Tomorrow\Reports\` (listed above).
- Local dataset manifest: `PDF_PHASE1_COMMON_TEST_DATASET_MANIFEST.md` under the same reports directory; it should be updated locally with the three verified source paths and full SHA-256 digests.
- This GitHub checkpoint records the supplied digest prefixes; the local manifest remains the authoritative location for complete hashes and exact paths.
