# Changelog

## [Unreleased]

### Added

- List Klow Peptide Open Data as a single entry under Related Resources (#7).
- Supplement paper-read curation with PocketXMol (Cell, 2026), ALLSites (2025) and SiteAF3 (2025); the active list contains 115 papers.
- Tag four previously untagged papers.

### Changed

- Link the Klow Peptide pharmacokinetics dataset to its GitHub and Zenodo records, and disclose the operator's affiliate and vendor content.
- Note that the State of Peptides 2026 CSV has no per-value citations.
- Use first-online dates instead of issue dates for six papers where Crossref or PubMed records them.

### Fixed

- Correct 11 publication dates against Crossref and PubMed, three of which were acceptance dates, and complete the PepINVENT date.
- Match the BindCraft, PepINVENT and superhelical-matching titles to the published versions, and remove stray double spaces from titles.
- Complete the AMP-Designer author list and repair author name order in three entries.

## [1.5.1] - 2026-11-17

### Added

- Link to the Awesome Peptide Company sister project from the generated README.

### Fixed

- Pin the CI runner to Ubuntu 24.04 to retain Python 3.9 compatibility.
- Constrain python-liquid to the compatible 2.x API for README generation.

## [1.5.0] - 2026-10-12

### Changed

- Prioritize the owner-maintained paper-read library, including historical peptide publications; limit independent AIDD-focused supplements to at most three accepted papers per run.
- Default discovery to paper-read only, require explicit dated Crossref/PubMed discovery, and remove the arXiv discovery provider while retaining historical metadata lookup.
- Verify and update 17 historical preprint citations to journal, conference/workshop, or institutional technical-report versions; label workshops explicitly and preserve original preprint/source links.
- Archive nine records without verified formal publication in `data/paper-archive.csv`, retaining their metadata and excluding them from active generation and statistics.
- Supplement paper-read curation with LassoESM (2025) and the MHC antigen-presentation review (2011); the active list contains 112 papers, with nine additional archived records.
- Consolidate the cover image and linked reference PDF under `assets/`, remove the unused agent configuration example, and keep both local Skills tracked with the project.
- Set package version and bibliographic request User-Agent to `1.5.0`.

### Fixed

- Accept official stable HTTPS publication links for DOI-less formal papers, preserving identifying query parameters and checking normalized DOI/URL duplicates.
- Stop recent publication windows from excluding older paper-read publications, and prevent archived preprints from blocking verified formal upgrades.
- Reject ordinary preprint publication links in active data; validate archive schemas, reasons, dates and canonical tags separately.
- Encode spaces and non-ASCII paths in paper-read source links, and reject missing required metadata fields after CSV blank normalization.

## [1.4.0] - 2026-10-03

### Added

- Curated 33 papers published from 2026-06-16 through 2026-10-03, including VITAL from updated paper-read notes; the list now contains 119 records including seven migrated papers.
- Added on-demand paper discovery from paper-read, Crossref, PubMed and arXiv, with date windows, deduplication and explicit coverage/error reports.
- Added tracked bibliographic snapshots, offline generation and explicit metadata refresh.
- Added regression tests for APIs, dates, snapshots, classification, flags and rendering; CI runs offline on Python 3.9 and 3.12.
- Merged PR #3 with two peptide property calculators after checking their links and standard-sequence calculations.

### Changed

- Expanded the taxonomy and tag vocabulary to cover experimental synthesis, mechanisms, delivery and biomaterials alongside computational research.
- Migrated seven Chapter 0 papers into the canonical CSV list and corrected their bibliographic metadata; retained dataset/resource links.
- Updated local Skills, agent guidance and contributor documentation for verification-driven, on-demand curation.
- Removed duplicate paper lists, empty subsections and placeholder resources from Chapter 0.

### Fixed

- Fixed subsection ordering and generated heading anchors.
- Preserved partial publication-date precision and excluded future publications from recent papers.
- Fixed false pinned flags, title markup cleanup, abstract escaping and installed CLI argument parsing.
- Fixed AMP substring false positives and reference-DOI duplicate suppression in note scans.
- Avoided suggesting molecular-dynamics tags for generic simulation methods.
- Corrected five historical publication dates; reclassified PepDoRA as representation learning and AMP-Designer as sequence-based design, and removed PepDoRA's unrelated PepFlow code link.
- Used cursor-compatible Crossref sorting, paced requests and bounded transient retries.

## [1.3.1] - 2026-06-16

### Added

- Added a controlled tag vocabulary with method, domain, resource, and person groups.
- Added tag normalization helpers and a local tag audit script for Codex curation.
- Added README wording for Codex-agent-assisted automation.

### Changed

- Normalized existing tags and conservatively added clear tags to selected rows.
- Updated README generation to canonicalize, deduplicate, and link configured tags.
- Updated `awe-check` to warn on unknown or alias tags without failing validation.
- Switched the GitHub stars badge to `badgen.net` because Shields currently returns a GitHub token-pool error for this repo.
- Set package version to `1.3.1`.

## [1.3.0] - 2026-06-16

### Added

- Added a full paper-read scan pass with curated peptide and peptide-computation entries.
- Added arXiv metadata fallback for paper-read rows whose DOI is not indexed by Crossref.

### Changed

- Reworked the section and subsection taxonomy around paper-reading tasks and user workflows.
- Reclassified existing curated rows and paper-read rows into the new taxonomy.
- Updated selected preprint entries to their final journal DOI metadata.
- Set package version to `1.3.0`.

## [1.2.0] - 2026-06-16

### Added

- Added `data/paper-read.csv` as a minimal paper-read source table.
- Added live Crossref enrichment for paper-read rows during README generation.
- Added optional Crossref enrichment to the paper-read candidate scanner.

### Changed

- Updated `awe-check` to validate both curated and paper-read paper sources.
- Set package version to `1.2.0`.

## [1.1.0] - 2026-06-16

### Added

- Added `paper-read` as a local submodule at `vendor/paper-read`.
- Added a paper-read candidate scanning workflow to the peptide curation skill.
- Added automation for ranking peptide-related notes before Codex curates entries into `data/paper.csv`.

### Changed

- Updated project guidance and CI to initialize submodules.
- Set package version to `1.1.0`.

## [1.0.0] - 2026-06-16

### Added

- Added repo-local Codex skills for paper curation and tooling maintenance.
- Added `AGENTS.md` with project-level agent workflow guidance.
- Added minimal GitHub Actions CI for validation and packaging.

### Changed

- Migrated packaging metadata from `setup.py` to `pyproject.toml`.
- Updated contributor documentation for current commands and project layout.
- Set package version to `1.0.0`.

### Fixed

- Aligned package license metadata with the GPLv3 `LICENSE` file.
- Made `awe-check` suitable for CI failure detection.
