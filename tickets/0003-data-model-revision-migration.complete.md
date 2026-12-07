# Ticket 0003: Data Model Revision Field & Checkpoint Catch-Up Migration

## Requirements
1. Add a field `"revision"` to each img/data pair, which is a real positive integer denoting the current revision of the data model.
2. Add a step to checkpoint catch-up where `"revision"` is checked.
3. If `"revision"` is missing or behind, re-evaluate that row as if it were a row from an incoming dataset then update row and increment revision.
4. Create revision 1 for the data model, and yes, run the migration.
5. Ensure, when re-checking for revision increments, to re-check both the validity of the image/data's usability AND accuracy.

---
### Clarification Log
- *Requirements are complete and clear; no clarifying questions needed.*

---
### Completion Summary
- **Ticket:** 0003-data-model-revision-migration
- **Branch:** 0003-data-model-revision-migration
- **Summary of Changes:**
  - Added `DATA_MODEL_REVISION = 1` (validated positive integer `>= 1`), `RUN_REVISION_MIGRATION = True`, `REJECT_UNUSABLE_IMAGES = True`, `STRICT_ACCURACY_CHECK = True`, and `parse_revision()` in [GreenThumb.ipynb](file:///C:/Users/samue/Projects/greenthumb-dataset/GreenThumb.ipynb) (Cells 3 & 4).
  - Added the integer `"revision"` field to `pair_payload` (`rip_to_512_pair()`), `out_record` (`_build_out_record()`), `prov_rec` (`_build_provenance_record()`), `captions.jsonl` (Cell 7), `checkpoint.json`, and `manifest.json` (`MANIFEST_STATE`).
  - Extracted shared `validate_usability_and_accuracy()` and `_evaluate_512_pair()` helpers used by both `process_downloaded_item()` and `migrate_dataset_revisions()`, enforcing image readability/dimensions, `is_plant_photo`, `image_usable` (`REJECT_UNUSABLE_IMAGES`), `SmolFarmerV01` schema validity, license checks, SigLIP `>= 80%` certainty, species/crop match, non-low `species_confidence`, and label semantic consistency (`root_status` vs `view_type`, `sex_indicator` vs `view_type`, `healthy` vs `anomalies`/`pests_visible`).
  - Added checkpoint catch-up revision check and `migrate_dataset_revisions()` inside `init_runtime_state()` (plus lazy model loading in `_ensure_gates_loaded()` / Cell 6): any pulled/local row missing `"revision"` or with `revision < DATA_MODEL_REVISION` has its image resolved (local, persistent dir, chunk tarball, HF Hub, or `item_url`), is re-evaluated through metadata viability, SigLIP, VLM, usability, and accuracy gates, and either updates in-place with `revision` incremented to `DATA_MODEL_REVISION` or is removed from kept datasets/images and logged to `failures.jsonl` / `non_viable_metadata.jsonl`.
- **Files Modified / Added:**
  - [GreenThumb.ipynb](file:///C:/Users/samue/Projects/greenthumb-dataset/GreenThumb.ipynb)
  - [0003-data-model-revision-migration.complete.md](file:///C:/Users/samue/Projects/greenthumb-dataset/tickets/0003-data-model-revision-migration.complete.md)
- **Verification Results:**
  - Ran `test_source_schema.py` after the final edit (`ALL SOURCE SCHEMA & NORMALIZATION TESTS PASSED!`), verifying AST syntax across all code cells, legacy/HF row migration to `revision=1`, rejection of unusable (`image_usable=False`) and inaccurate (`species_confidence="low"`, `inconsistent_label_accuracy`) rows into `failures.jsonl`, preservation of already-current rows without redundant VLM calls, and multi-source `revision` bump (`1 -> 2`) migration (`mig2 == 4, rej2 == 0`).
  - Live migration against remote `MrOvkill/green-thumb-crops` with live `SigLIP` and `Qwen2.5-VL-3B-Instruct` was not executed locally (no GPU or `HF_TOKEN` in this environment); it runs automatically on startup via `init_runtime_state()` when `RESUME = True` and `RUN_REVISION_MIGRATION = True`.
