---
changelogVersion: 1
plugin: "google"
version: "1.2.1"
locale: "en"
translations:
  zh-CN: "CHANGELOG.zh-CN.md"
---
# Changelog

## [1.2.1]

### Fixed

- Veo video requests made through the OpenAI-compatible `/v1/videos` endpoint now send the number of requested videos in the `sampleCount` field that the Gemini API expects, instead of `numberOfVideos`.
