# Ticket 0002: Per-Source Chunked Streaming Pipeline & Non-Viable Metadata Filtering

## Requirements
1. Ensure insertion into and processing for the new dataset happens **per-source dataset** (`datasets/<source_id>/dataset.jsonl`, `failures.jsonl`, `non_viable_metadata.jsonl`, `texts.jsonl`, `images/`, `chunks/` + merged index/manifest).
2. Ensure, at each processing step, failed examples are linked in `failures.jsonl` (per-source + merged) for review with no images saved.
3. Ensure, after each processing step, all raw source files and caches are deleted for disk savings (`RAW_WORK_DIR`, `RAW_PAIRS_DIR`, and `kagglehub` download caches via `DELETE_KAGGLE_CACHE = True`).
4. Sort out all images which are completely non-viable via metadata (describing artwork, `.svg`, `no-art`, illustrations, drawings, paintings, non-plant/non-growing scenes, products, etc.), logging them to both `failures.jsonl` and `non_viable_metadata.jsonl`.
5. Ensure the dataset is saved in chunks (atomic local chunk shards + checkpoints) and committed (Hugging Face Hub, Git metadata commits, and persistent Drive/Kaggle output sync) so runtime teardowns do not inhibit progress.

---
### Clarification Log
- **Agent:** How should "per-source dataset" insertion and output layout be structured?
- **User:** Per-source workspace folders (`datasets/<source_id>/dataset.jsonl`, `failures.jsonl`, `texts.jsonl`, `images/`) plus a merged index/manifest.
- **Agent:** Where and how should chunks be saved and committed to survive runtime teardowns?
- **User:** Flush atomic local chunk shards (e.g. every 250 items + end of each source) with resumable checkpoints; auto-commit & push each completed chunk/source to Hugging Face dataset repo (via `HF_TOKEN`); auto-commit & push JSONL/metadata/chunks to Git (excluding large binaries or using Git LFS); sync chunks to Google Drive / Kaggle Dataset output directory after each chunk/source.
- **Agent:** How should non-viable metadata filtering and raw disk cleanup behave?
- **User:** Log metadata-filtered non-viable items (artwork, `.svg`, drawings, illustrations, products, non-plant scenes) to `failures.jsonl` with links/reasons and no images; also keep a compact `non_viable_metadata.jsonl`; delete ALL raw caches after every processing step (`RAW_WORK_DIR`, `RAW_PAIRS_DIR`, and Kaggle/`kagglehub` download caches).
- **Agent:** Should I track this work as a formal ticket in `tickets/` with a git branch and commit?
- **User:** Create `0002-per-source-chunked-pipeline.md` in `tickets/` and follow the ticket branch/commit workflow (excluding `.env`).

---

### Completion Summary

Implemented the per-source, disk-saving, metadata-filtered, chunk-committed pipeline in [GreenThumb.ipynb](file:///C:/Users/samue/Projects/greenthumb-dataset/GreenThumb.ipynb) and protected secrets/generated artifacts via [.gitignore](file:///C:/Users/samue/Projects/greenthumb-dataset/.gitignore):

1. **Per-Source Dataset Processing & Storage:**
   - Each source downloads and processes into its own isolated directory `datasets/<source_id>/` (`dataset.jsonl`, `failures.jsonl`, `non_viable_metadata.jsonl`, `texts.jsonl`, `images/`, `chunks/`, `checkpoint.json`), alongside merged views and a per-source index in `corpus/` (`dataset.jsonl`, `failures.jsonl`, `non_viable_metadata.jsonl`, `texts.jsonl`, `manifest.json`).
2. **Every-Step Failure Logging (Link-Only, No Images):**
   - `record_failure(...)` logs failures from metadata filtering, download/rip errors, corrupt/non-image payloads, VLM schema/JSON/usability failures, and species/crop mismatches into both per-source and merged `failures.jsonl` without storing image files.
3. **Aggressive Per-Step & Per-Source Disk Cleanup:**
   - Raw artifacts (`RAW_WORK_DIR`, `RAW_PAIRS_DIR`) are deleted immediately after processing each item/source batch, and Kaggle/`kagglehub` caches are cleared when `DELETE_KAGGLE_CACHE = True`.
4. **Metadata Non-Viability Gate:**
   - `check_metadata_viability(...)` filters out artwork, `.svg` / vector graphics, `no-art`, illustrations/drawings/paintings, products/paraphernalia, and non-plant/non-growing scenes before download/ripping/VLM inference, logging exclusions to both `failures.jsonl` and `non_viable_metadata.jsonl`.
5. **Chunked Atomic Commits & Teardown Resume:**
   - `ChunkCommitter` writes atomic `chunk_XXXX.tar.gz` + `.meta.json` archives and `checkpoint.json` every `CHUNK_SIZE` records and at source completion, supports Hugging Face Hub upload (`COMMIT_TO_HF`), optional Git JSONL/metadata commits (`COMMIT_TO_GIT`), and persistent Drive/Kaggle sync (`SYNC_TO_PERSISTENT_DIR`), and resumes cleanly via `RESUME = True`.

#### Verification
- Offline validation (`validate_ticket0002.py`) against [GreenThumb.ipynb](file:///C:/Users/samue/Projects/greenthumb-dataset/GreenThumb.ipynb) exited with code `0` (`ALL TICKET 0002 PER-SOURCE CHUNKED PIPELINE TESTS PASSED!`), verifying JSON/AST syntax across all 11 cells, 18-source registry load, metadata filtering, per-source chunk commits (`chunk_0001`, `chunk_0002`), teardown resume, immediate raw/pair cleanup, link-only failure logging, and corpus/export/reset cells using lightweight `PIL`/`pydantic` shims and a mock VLM handler. Live GPU VLM inference, remote dataset downloads, and remote HF/Drive/Git commits were not run locally.
