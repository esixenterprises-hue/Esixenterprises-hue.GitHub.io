# ASL Research Data and Model Protocol (Phases 4–6)

Status labels in this document are deliberate: **implemented** means code or documentation exists; **awaiting evidence** means real signer data, device tests, or community review are still required. No trained ASL model is included.

## Phase 4 — Dataset, consent, and governance

### Dataset intake checklist
For every candidate dataset, record:
- Dataset name, canonical source URL, version/date accessed, maintainers.
- License identifier and a copy/link to the exact license text.
- Whether research, redistribution, derivative models, and commercial use are permitted.
- Consent/ethics statement, signer release scope, age restrictions, and withdrawal process.
- Languages/varieties represented, signer count, recording conditions, camera views, annotation scheme.
- Known exclusions, demographic coverage gaps, and known quality issues.
- Provenance for every imported file and transformation.

**Do not ingest a dataset until the exact license and consent scope have been reviewed.** Public availability is not permission to redistribute, train on, or commercialize. Keep dataset-specific legal review separate from technical suitability review.

### Consent for newly recorded samples
Before collecting a sample, obtain informed, documented permission from the signer. Explain the purpose, what is captured (landmark coordinates and timing, not video in this prototype), storage location, who can access it, retention/deletion process, whether model training is intended, whether publication/commercial use is intended, and how to withdraw. Consent to one purpose does not imply consent to another. Do not collect from minors in this prototype.

### Privacy defaults
- No camera video recording or application-server upload.
- Prototype sample features remain in tab memory until exported by the user.
- Export is a user-initiated JSON download. Treat exported files as sensitive biometric/behavioral data.
- Use a pseudonymous signer code; do not put names, contact details, or precise location in labels.
- Delete the downloaded file and any copies when retention expires or consent is withdrawn.
- Do not treat de-identified landmarks as automatically anonymous.

### Annotation format
Each example should include:
- `schema_version`, `example_id`, `task` (`isolated` or `continuous`), `label` (human-checked label/gloss), `signer_code` (pseudonymous), `consent_record_id`, `dataset_source`, `capture_timestamp`, `fps_estimate`, `feature_version`, `frames`, and `notes`.
- Each frame stores elapsed time and normalized hand/face/pose feature arrays. Avoid names or other direct identifiers.
- For continuous sequences, store an ordered sequence plus optional human-annotated segment boundaries and labels.

### Split policy
Split by signer, not random frames. Keep signers in train, validation, and test partitions mutually exclusive. Also report performance on unseen recording sessions and varied lighting/camera placements. Prevent near-duplicate clips from crossing splits.

## Phase 5 — Isolated sign recognition

### Baseline protocol
1. Define a small, linguistically reviewed vocabulary and label convention.
2. Collect multiple examples per label from multiple consenting signers.
3. Normalize landmark coordinates relative to a stable hand/body reference and retain handedness and relevant non-manual features.
4. Establish a transparent baseline (nearest-neighbor or simple supervised classifier) before larger models.
5. Evaluate signer-independent top-1 accuracy, per-class precision/recall/F1, confusion matrix, calibration, and abstention behavior.
6. Include a reject/unknown outcome; never force a prediction when confidence is inadequate.
7. Compare against a majority-class baseline and document class imbalance.

### Current boundary
The browser prototype can be extended to capture/export labeled feature examples, but no vocabulary has been approved, no training corpus has been imported, and no trained or validated recognizer exists. A nearest-example demonstration is not a production recognizer and must not be presented as translation.

## Phase 6 — Continuous sign sequence recognition

### Sequence protocol
- Capture timestamped feature frames with stable ordering and explicit gaps.
- Segment sequences using explicit user start/stop controls initially; do not pretend automatic boundaries are solved.
- Annotate sign boundaries, transitions, holds, repetitions, and non-manual markers with qualified ASL reviewers.
- Train/evaluate temporal models only after sufficient licensed, consented sequences exist.
- Split by signer and session; report word error rate (WER) only when the annotation target and segmentation policy make it meaningful, plus segment-level precision/recall and latency.
- Preserve uncertainty and allow abstention/correction. Continuous recognition is not equivalent to fluent sentence translation.

### Current boundary
The existing rolling buffer is an observation buffer, not a trained temporal model. No continuous recognizer is trained or validated. Phase 6 can be marked technically scaffolded only after the sequence capture/export and evaluation contract are implemented and tested.

## Research resources assessed (2026-12-27; not approved for ingestion)

| Dataset | Potential research role | Published use restrictions found | Decision |
|---|---|---|---|
| [How2Sign](https://how2sign.github.io/) | Continuous ASL videos with aligned modalities, glosses and English translations; potentially relevant to Phase 6. | Project page states CC BY-NC 4.0 and research-only / non-commercial use. Some underlying How2 data cannot be redistributed by the dataset team. | Possible non-commercial research lead only; not cleared for commercial product training. Review exact modality, source and consent terms before download/use. |
| [WLASL](https://dxli94.github.io/WLASL/) | Word-level isolated sign video; potentially relevant to Phase 5. | Homepage states Computational Use of Data Agreement (C-UDA), academic/computational use only and no commercial usage. The C-UDA document must be read and accepted before use. | Possible academic/computational research lead only; not cleared for commercial product training. |
| [ASL Citizen](https://www.microsoft.com/en-us/research/project/asl-citizen/dataset-license/) | Community-sourced isolated-sign dictionary retrieval; potentially relevant to Phase 5. | Microsoft Research license page limits use to non-commercial, non-revenue-generating research purposes. Microsoft recommends it for isolated dictionary retrieval and cautions against treating it as continuous-sentence training data. | Strong isolated-sign research candidate, but non-commercial only under the published terms; not a Phase 6 sentence corpus. |

These are website-level findings, not legal clearance. The actual license agreement, dataset version, source media rights, signer consent scope, access conditions and intended use must be checked before ingesting data. **None of these three sources currently establishes commercial training rights.** If the product may later be commercial, keep a separate commercial-data track and obtain datasets/recordings with explicit rights for model training, derivative weights, deployment and redistribution as applicable.

## Required human review
Work with Deaf ASL users, fluent signers, and qualified ASL linguists for vocabulary selection, annotation, error analysis, and release decisions. Do not use hearing/non-fluent reviewers as the sole authority on linguistic correctness.
