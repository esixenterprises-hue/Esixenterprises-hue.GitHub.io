# ASL Translation — iPhone Prototype 0.4

## Run on iPhone
Open the HTTPS site in Safari: https://esixenterprises-hue.github.io/asl-translation/
Tap **Start camera** and allow camera access. Keep face, shoulders, and hands in frame. Stop tracking when finished. Safari Share → Add to Home Screen is optional.

## Current capability
- Tracks up to two hands (21 landmarks per hand).
- Tracks one face with facial landmark contours and MediaPipe face blendshape coefficients.
- Tracks one upper-body pose.
- Builds a rolling, in-memory sequence buffer (up to 8 seconds / 80 samples) containing synchronized hand, face, pose and blendshape observations.
- Does not save the sequence, record video, upload camera frames to an application backend, recognize signs, infer emotions, or translate ASL.

Face and pose inference are run every third video frame to reduce load on iPhone. Hands are tracked on each processed video frame. Prototype 0.4 adds live estimated processing rate, inference time, actual camera resolution and slow-frame interval diagnostics. The camera requests an ideal 720×960 stream to reduce device load. These are diagnostic estimates, not certified benchmarks; real-device testing remains necessary.

## Privacy
Camera frames and the short rolling sequence buffer are processed in the browser. The buffer is discarded when tracking stops or the page closes. MediaPipe code and model files are downloaded from public CDNs. No application server is included.

## Full project roadmap
1. iPhone camera and hand tracking — camera verified by user; initial hand tracker.
2. Multimodal tracking — hand, face, upper-body pose, facial blendshape observations and synchronized short sequence buffer.
3. Device performance and capture validation — instrumented in prototype 0.4; awaiting user testing of processing rate, inference time, camera resolution, slow-frame intervals, lighting, distance, framing, left/right hands, heat and battery behavior.
4. Dataset and consent framework — identify appropriately licensed data; establish consent, signer diversity, annotation standards and privacy protections.
5. Isolated sign recognition — train/evaluate a limited vocabulary baseline, with signer-independent test splits.
6. Continuous sign sequence recognition — recognize transitions and temporal patterns rather than isolated still frames.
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
