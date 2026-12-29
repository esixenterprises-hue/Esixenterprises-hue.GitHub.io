# ASL Translation — iPhone Prototype 0.5

## Run on iPhone
Open the HTTPS site in Safari: https://esixenterprises-hue.github.io/asl-translation/
Tap **Start camera** and allow camera access. Keep face, shoulders, and hands in frame. Stop tracking when finished. Safari Share → Add to Home Screen is optional.

## Current capability
- Tracks up to two hands (21 landmarks per hand).
- Tracks one face with facial landmark contours and MediaPipe face blendshape coefficients.
- Tracks one upper-body pose.
- Builds a rolling, in-memory sequence buffer (up to 8 seconds / 80 samples) containing synchronized hand, face, pose and blendshape observations.
- Adds consent-gated research capture for human-labeled isolated feature examples and explicitly started/stopped continuous sequences.
- Exports user-selected landmark feature data as JSON; examples remain in tab memory until export, clearing, or page close. No video is recorded and no application backend receives data.
- Includes pseudonymous signer-code field, consent confirmation gate, in-memory sample counts, and explicit clear action.
- Does not save the sequence, record video, upload camera frames to an application backend, recognize signs, infer emotions, or translate ASL.

Face and pose inference are run every third video frame to reduce load on iPhone. Hands are tracked on each processed video frame. Prototype 0.4/0.5 adds live estimated processing rate, inference time, actual camera resolution and slow-frame interval diagnostics. The camera requests an ideal 720×960 stream to reduce device load. These are diagnostic estimates, not certified benchmarks; real-device testing remains necessary.

## Privacy
Camera frames and the short rolling sequence buffer are processed in the browser. Research examples stay in tab memory until exported, cleared, or the page closes. The rolling observation buffer is discarded when tracking stops or the page closes. MediaPipe code and model files are downloaded from public CDNs. No application server is included.

## Phase 3–6 implementation status
- **Phase 3 — Device performance/capture validation:** performance diagnostics are implemented (estimated processing rate, inference time, actual camera resolution, slow-frame intervals). **Not complete—requires real iPhone testing** for lighting, framing, hand visibility, dropped frames, heat and battery behavior.
- **Phase 4 — Dataset and consent framework:** protocol documented in [DATASET_AND_MODEL_PROTOCOL.md](research/DATASET_AND_MODEL_PROTOCOL.md); How2Sign, WLASL and ASL Citizen restrictions assessed; capture UI includes a consent confirmation gate and pseudonymous signer code; user confirmed the research capture panel works well on iPhone (2026-12-28). **Not complete—sample contents/export still need validation, each signer needs an actual documented consent record, and dataset licenses must be reviewed individually.** The app does not collect or verify consent documents.
- **Phase 5 — Isolated sign recognition:** normalized landmark feature capture and JSON export are implemented. **Not complete—no vocabulary has been approved, no licensed annotated corpus is present, and no classifier has been trained or evaluated.** Capture-panel usability is user-confirmed; recognition is not.
- **Phase 6 — Continuous sequence recognition:** explicit start/stop sequence capture and timestamped feature export are implemented. **Not complete—no temporal model or segmentation system has been trained or validated.** Sequence-capture UI usability is user-confirmed; sequence data integrity and recognition are not.

See [the dataset, consent, and model protocol](research/DATASET_AND_MODEL_PROTOCOL.md) and [dataset manifest template](research/DATASET_MANIFEST_TEMPLATE.json) before collecting or importing any examples. The currently reviewed public datasets are restricted to non-commercial or academic/computational use under their published terms; none is cleared for commercial model training.

## Full project roadmap
1. iPhone camera and hand tracking — camera verified by user; initial hand tracker.
2. Multimodal tracking — hand, face, upper-body pose, facial blendshape observations and synchronized short sequence buffer.
3. Device performance and capture validation — instrumented in prototype 0.4/0.5; awaiting user testing of processing rate, inference time, camera resolution, slow-frame intervals, lighting, distance, framing, left/right hands, heat and battery behavior.
4. Dataset and consent framework — protocol and consent-gated capture scaffold implemented; awaiting actual consent records, dataset license review, signer diversity, annotation standards and privacy review.
5. Isolated sign recognition — feature capture/export scaffold implemented; awaiting approved vocabulary, licensed annotated examples, training and signer-independent evaluation.
6. Continuous sign sequence recognition — explicit sequence capture/export scaffold implemented; awaiting temporal model training, annotation and signer-independent evaluation.
7. ASL linguistic representation — develop gloss/feature sequence handling and preserve non-manual grammatical markers; avoid treating gloss as a complete language representation.
8. ASL-to-English translation — build and evaluate context-aware sentence translation, with uncertainty and correction handling.
9. English-to-ASL support — explore validated signing output with Deaf/ASL-fluent collaborators; avoid presenting unvalidated avatar signing as fluent ASL.
10. Conversation interface — turn-taking, readable captions, optional speech output, correction tools and accessibility settings.
11. Community evaluation and safety — test with Deaf and fluent ASL users, measure errors and bias, and clearly communicate limitations.
12. Release and maintenance — privacy/security review, licensing audit, performance optimization, deployment, feedback process and versioned model updates.

## Dataset and licensing
Do not assume a research dataset or model can be used commercially. Review the specific license, consent conditions, redistribution limits, and permitted use before downloading, training, publishing, or commercializing. A dataset being publicly accessible does not mean unrestricted use.

## Important limitation
This is a research prototype, not a certified interpreter or substitute for qualified human interpretation. ASL has its own grammar and uses hand shape, movement, location, orientation, facial expression, body movement, and context.
