# Replication Package

**Paper:** *Architectural Smells and Anti-Patterns in Modular Monolith Applications: A Multivocal Literature Review*
**Venue:** SBCARS 2026 (anonymized for double-anonymous review)

This package contains the protocol, search material, coded source corpus, and the resulting catalog for the multivocal literature review (MLR) reported in the paper. It is provided to support transparency and reproducibility.

## Contents

| File | Description |
|------|-------------|
| `protocol.md` | The MLR protocol: research questions, justification for including grey literature, search strategy, inclusion/exclusion criteria, quality assessment, snowballing, data-extraction form, coding scheme, and classification definitions. |
| `search-strings.md` | The exact search strings for each digital library and the grey-literature queries, with the time window and stopping criteria, for re-execution. |
| `catalog.md` | The resulting catalog of twelve architectural smells: family, definition, microservices counterpart, relation (inherited / transformed / specific), and build-time detection mechanism. |
| `review-corpus.xlsx` | The master corpus spreadsheet. Sheets: `README`, `Sources` (the coded source set with screening decisions, grey-literature tiers, and per-source smell mapping), `Smells` (catalog with supporting source IDs and evidence strength), and `MS_Baseline` (the microservices anti-pattern categories used as the reference frame). |

## How to use

1. Read `protocol.md` for the method and the operational definitions of the smell classification.
2. Use `search-strings.md` to reproduce or extend the search.
3. See `catalog.md` and the `Smells` sheet of `review-corpus.xlsx` for the catalog and its evidence base.
4. The `Sources` sheet lists every screened source with its inclusion decision and the smells it supports.

## Status

This is the review version of the corpus. It covers the grey literature and the open-access white literature. Coverage of subscription databases (Scopus, Web of Science, full IEEE/Elsevier/Springer) and the second-coder agreement (Cohen's kappa) are completed in the final version. Items still to be finalized are marked accordingly in the spreadsheet and protocol.

## Grey-literature quality

Grey sources are tiered following the multivocal-review guidelines used in the protocol (producer authority, outlet control, objectivity). Cited grey sources are limited to recognized practitioners with an editorial track record and to company engineering blogs; low-authority or anonymous personal posts were excluded and are marked as such in the `Sources` sheet for traceability.

## License

Upon de-anonymization, this package will be released under the Creative Commons Attribution 4.0 (CC BY 4.0) license.
