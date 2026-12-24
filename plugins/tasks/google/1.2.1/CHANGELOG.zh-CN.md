---
changelogVersion: 1
plugin: "google"
version: "1.2.1"
locale: "zh-CN"
---
# Changelog

## [1.2.1]

### Fixed

- 通过 OpenAI 兼容的 `/v1/videos` 接口发起 Veo 视频生成时，请求的数量现在按 Gemini API 要求的 `sampleCount` 字段发送，不再使用 `numberOfVideos`。
