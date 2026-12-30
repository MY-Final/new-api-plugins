---
changelogVersion: 1
plugin: "doubao"
version: "1.6.0"
locale: "en"
translations:
  zh-CN: "CHANGELOG.zh-CN.md"
---
# Changelog

## [1.6.0]

### Added

- Added Seedance 2.5 Flash (`doubao-seedance-2-5-flash-261115`, `480p` and `720p`), Seedance 2.6 (`doubao-seedance-2-6-261215`, `720p`, `1080p` and `4k`), and Seedance 2.6 Flash (`doubao-seedance-2-6-flash-261215`, `480p`, `720p` and `1080p`) with 4–30 second duration support and reference video pricing.
- Seedream 5.5 (`doubao-seedream-5-5-261028`) now supports larger outputs up to 8,294,400 pixels and reports outputs over 4.63 megapixels in `images_above_2k` for optional surcharge pricing.

### Changed

- Seedance video requests now validate model duration bounds, map `size` directly to Ark output resolutions, and apply the declared model and resolved resolution consistently to usage estimates and reference video ratios.

### Fixed

- OpenAI Images API responses now preserve layer metadata returned on each image item.
