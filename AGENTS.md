# AGENTS.md — WeChat Audio Toolkit 仓库指南

> 面向开发者与 AI Agent，提供真实仓库结构、已验证的本地/CI 测试命令与工程红线。修改架构、核心模块或测试脚本后，必须在同一 PR 中同步更新本文件。

---

## 1. 项目概览

**WeChat Audio Toolkit（微信音频全能工具箱）** 是基于微信小程序原生框架与微信云开发（Serverless + FFmpeg 7.0.2）的音频工具箱，包含音频格式转换与压缩、视频提取音频、多轨非线性音乐剪辑、现场高清录音与个人作品库五大核心模块。

---

## 2. 目录与模块地图

| 路径 | 职责说明 |
| --- | --- |
| `miniprogram/app.js`, `app.json`, `app.wxss` | 小程序全局入口、页面路由注册、全局样式与环境配置（`envList.js`） |
| `miniprogram/pages/index/` | 音频格式转换与压缩主页面 |
| `miniprogram/pages/video-extract/` | 视频提取音频工作台（端侧 `MediaContainer` 剥离 + 云端 FFmpeg 降级） |
| `miniprogram/pages/editor/` | 多轨非线性音乐剪辑工坊（8 轨混音、Soft PLL 时钟、波形与 EQ/降噪） |
| `miniprogram/pages/record/` | 现场高清录音工坊（PCM 实时能量与 WAV 合成） |
| `miniprogram/pages/library/` | 我的作品库（24h 生命周期管理、分类筛选与转发） |
| `miniprogram/pages/settings/` | 设置与合规说明入口 |
| `miniprogram/utils/` | 前端纯逻辑与工具模块：`editor-utils.js`、`video-extractor.js`、`record-audio.js`、`library-store.js`、`haptics.js`、`mono-icons.js` |
| `cloudfunctions/ffmpegProbe/` | 核心音频处理云函数（`index.js` 分发入口、`lib/editor-core.js` 滤镜图解算与纯函数核心） |
| `cloudfunctions/audioConvert/` | 音频转换云函数 |
| `cloudfunctions/quickstartFunctions/` | 云开发基础模板函数 |
| `scripts/editor-spike/` | 剪辑核心与前端状态机测试（`test_pure.js`、`frontend-test.js`、`test_actions_mock.js`、`test_integration.js`） |
| `scripts/page-smoke/` | 页面级冒烟与数据层测试（`record-library-test.js`、`video-extract-test.js`） |
| `scripts/ffmpeg-spike/` | FFmpeg 滤镜与参数实验脚本（需本机 `ffmpeg`） |
| `docs/` | 产品需求、开发日志、契约文档与索引（[`docs/README.md`](docs/README.md)） |
| `.github/workflows/ci.yml` | GitHub Actions CI 工作流（Node 22 运行 4 组纯 Node 测试脚本） |

---

## 3. 已验证的本地与 CI 测试命令

以下命令均可在纯 Node.js 环境下运行（不依赖微信开发者工具）：

```bash
node scripts/editor-spike/test_pure.js
node scripts/editor-spike/frontend-test.js
node scripts/page-smoke/record-library-test.js
node scripts/page-smoke/video-extract-test.js
```

> 说明：`scripts/ffmpeg-spike/` 与 `scripts/editor-spike/test_integration.js` 依赖本地 `ffmpeg` 二进制或外部样本，未纳入基础 Node CI。

---

## 4. 工程红线与 Git 交付规范

1. **分支与 PR 纪律**：严禁直接提交或推送 `main`；所有改动必须基于最新 `origin/main` 切出规范前缀分支（`feat/`、`fix/`、`docs/`、`ci/` 等），创建 PR 并确认 `.github/workflows/ci.yml` 全绿后，等待人工确认再合并。
2. **敏感信息隔离**：严禁在代码、日志或 Commit 中硬编码微信 AppID 私钥、云环境密钥、`.env` 或真实用户音视频样本。
3. **纯函数可测性**：尽量将剪辑滤镜图计算、参数校验、PCM/WAV 打包与作品库状态逻辑保持在 `cloudfunctions/ffmpegProbe/lib/editor-core.js` 与 `miniprogram/utils/*.js` 中，确保无需微信开发者工具即可在 Node 下直接单测。
4. **文档同步**：新增页面、云函数或变更测试脚本时，同步更新本文件及 `docs/` 对应文档。
