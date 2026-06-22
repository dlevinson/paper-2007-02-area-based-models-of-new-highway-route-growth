# Area Based Models Of New Highway Route Growth

## Contribution

This paper develops area-based statistical models for predicting where new highway routes will be added. Using Twin Cities land use, population, and network history from 1958 to 1990, it shows that development patterns and population density significantly shape the probability of new divided and secondary highway construction.

## Bibliographic Information

- Row ID: `paper-2007-02`
- Year: 2007
- Authors: Levinson, Chen
- Venue: ASCE JUPD 133(4):250–254 (2007)
- DOI/URL: 10.1061/(ASCE)0733-9488(2007)133:4(250)
- Citation: Levinson, Chen. (2007). Area Based Models Of New Highway Route Growth. ASCE JUPD 133(4):250-254. 10.1061/(ASCE)0733-9488(2007)133:4(250)

## Archive Status

- Workbench state: `ready_to_upload_public`
- Audit upload action: `upload_candidate`
- Rights status: `public_or_institutional_source_data`
- Controlled access status: `none`
- Human subjects status: `no`
- Asset match status: `exact_match`
- Audit timestamp: 2026-05-17 11:55:00

## Package Contents

This package stages the model-ready local data found after paper-first review. The paper states that the models use land-use, population distribution, and highway network data for the Twin Cities Metro Area from 1958 to 1990, merged to a lattice layer for binary logit models of divided and secondary highway route growth.

- `paper/AreaBasedModels.pdf` is the local reference copy used for validation.
- `data/model_ready_workbooks/original_xls/` contains the original Excel workbooks from the local Network Growth CD folder, including `58.xls`, `68.xls`, `78.xls`, `90.xls`, `cell statistics.xls`, and supporting census/land-use result workbooks.
- `data/model_ready_workbooks/modern_xlsx/` contains modern `.xlsx` sidecars for the four main year workbooks and `cell statistics.xls`.
- `data/control_section_history/` contains `evolution.xls` from Wei Chen's student folder and a modern `.xlsx` sidecar.
- `documentation/source_notes/` contains source notes and GIS disclaimer text extracted from the local project folders.
- `metadata/FILE_MANIFEST.csv` records staged files, sizes, and hashes.
- `metadata/WORKBOOK_OVERVIEW.csv` records modern workbook sheets and dimensions.
- `metadata/EXCLUDED_LOCAL_FILES.csv` records source folders intentionally not copied.

## Source Boundary

The package excludes manuscript drafts, letters, review files, presentations, forms, and thesis administrative material. The raw ArcGIS map-production trees are documented but not copied because they are large, cloud-backed, and are not needed to use the model-ready gridded workbooks staged here.

## Public Source Pointers

- DOI: https://doi.org/10.1061/(ASCE)0733-9488(2007)133:4(250)

## Remaining Work

No user action is needed before upload. A future deep reproducibility pass could decide whether to additionally archive the raw GIS production trees, but this package contains the model-ready data needed to inspect and reuse the published analysis.

<!-- package-hardening-status:start -->
## Package Hardening Status

Generated: 2026-05-22 07:56:28 AEST

- Pipeline: `UPLOADED`
- Sidecars added/updated: `PACKAGE_STATUS.md`, `PACKAGE_MANIFEST.csv`, `LICENSE_STATUS.md`.
- Public paper-package repositories include `paper/` PDF reference copies by owner decision; publisher takedown requests can be handled later if they arise.
- Final GitHub upload should use the manifest include statuses and the license-status note.
<!-- package-hardening-status:end -->
