# Changelog

This file follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
The project uses [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- A table in the README with the rights of each part.
- A note that the maintainers archive the GitHub repository.

## [1.0.0] - 2026-12-08

Final release. The project ends on 31 December 2026. No support commitment follows.

### Added

- Citation metadata in `CITATION.cff` with the Concept DOI.
- Zenodo and Software Heritage archiving.
- This changelog and a status note in the README.
- Static semantic search with a marimo WebAssembly notebook on GitHub Pages (2026-11-12).
- Chapter importer, index builder, and pinned multilingual E5 model.
- Accessible search guidance and Stadt.Geschichte.Basel branding.
- SEO metadata for the exported page.
- Seven Data Stories in the search index.
- Search modes **Semantisch**, **Lexikalisch**, and **Kombiniert**. BM25 uses `bm25s`. The combined mode uses Reciprocal Rank Fusion.
- Comparison page `vergleich.html` with 44 saved queries.

### Changed

- Appendix chapters leave the search index.
- The default search mode is **Semantisch**. Issue #20 asked for **Kombiniert**. The project keeps **Semantisch**.

### Fixed

- White space below the footer.
