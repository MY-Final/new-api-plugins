---
changelogVersion: 1
plugin: "doubao"
version: "1.6.0"
locale: "zh-CN"
---
# Changelog

## [1.6.0]

### 新增

- 支持 Seedance 2.5 Flash（`doubao-seedance-2-5-flash-261115`，支持 `480p` 和 `720p`）、Seedance 2.6（`doubao-seedance-2-6-261215`，支持 `720p`、`1080p` 和 `4k`）及 Seedance 2.6 Flash（`doubao-seedance-2-6-flash-261215`，支持 `480p`、`720p` 和 `1080p`），支持 4–30 秒视频时长与参考视频输入计价。
- Seedream 5.5（`doubao-seedream-5-5-261028`）现支持最高 8,294,400 像素的更大尺寸输出，并将超过 463 万像素的输出记入 `images_above_2k` 以支持可选加价。

### 变更

- Seedance 视频请求现会校验模型支持的时长范围，将 `size` 映射到方舟分辨率档位，并在用量估算与参考视频倍率计算中统一使用客户端声明的模型和解析后的分辨率。

### 修复

- OpenAI Images API 响应现在会保留每张输出图片附带的图层元数据。
