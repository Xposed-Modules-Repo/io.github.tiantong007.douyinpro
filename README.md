# 抖音procc

<p align="center">
  <a href="https://github.com/tiantong007/io.github.tiantong007.douyinspark"><img src="https://img.shields.io/badge/源码仓库-douyinspark-181717?logo=github" alt="源码仓库"></a>
  <a href="https://github.com/Xposed-Modules-Repo/io.github.tiantong007.douyinspark"><img src="https://img.shields.io/badge/另一版本-简版抖音续火花cc-2f81f7" alt="另一版本"></a>
  <a href="https://github.com/tiantong007/io.github.tiantong007.douyinspark/stargazers"><img src="https://img.shields.io/github/stars/tiantong007/io.github.tiantong007.douyinspark?style=social" alt="Star"></a>
  <a href="https://github.com/tiantong007/io.github.tiantong007.douyinspark/issues"><img src="https://img.shields.io/github/issues/tiantong007/io.github.tiantong007.douyinspark" alt="Issue"></a>
</p>

## 界面预览

<p align="center">
  <a href="https://tiantong007.github.io/io.github.tiantong007.douyinspark/ui/index-b.html"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/docs/ui/preview-status.png" width="300" alt="状态看板"></a>
  <a href="https://tiantong007.github.io/io.github.tiantong007.douyinspark/ui/index-b.html"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/docs/ui/preview-drawer-b.png" width="300" alt="侧边栏"></a>
</p>

<p align="center"><sub>状态看板 · 侧边栏（点图进入可点原型）</sub></p>

<p align="center">
  <a href="https://tiantong007.github.io/io.github.tiantong007.douyinspark/ui/index-b.html"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/docs/ui/preview-media.png" width="300" alt="媒体明细"></a>
  <a href="https://tiantong007.github.io/io.github.tiantong007.douyinspark/ui/index-b.html"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/docs/ui/preview-relation.png" width="300" alt="关系变化"></a>
</p>

<p align="center"><sub>媒体明细 · 关系变化（点图进入可点原型）</sub></p>

抖音「自动续火花 + Pro 工具层」LSPosed 模块 · **全功能版（full）**：在续火花之外，额外提供 81 个抖音工具与本机 REST / MCP 接口。

> **关于本版**：全功能版 **full**（含工具层），独立包名 `io.github.tiantong007.douyinpro`，可与简版同时安装；同时安装时全功能版优先、简版自动让位。只需要续火花可装简版（另一商店条目）。

**下载**：见本仓库 [Releases](https://github.com/Xposed-Modules-Repo/io.github.tiantong007.douyinpro/releases)。

## 安装

1. 装本 APK，LSPosed 里启用并勾作用域「抖音」。
2. 强制停止抖音再打开；打开模块 App 一次，看「续火花设置 → 运行日志」有内容即接通。
3. 续火花设置 → 打开「自动续火花」→「唤醒权限」四项全部开启 →「测试唤醒」提示已拉起抖音即通。

## 怎么用

- **续火花部分与简版一致**：看板看真实徽章和发送判定，会话点进去写文案或改固定发，模板里建文案，续火花规则决定谁被自动续，定时唤醒负责到点拉起抖音；续火花设置 → 运行日志看每轮结果。
- **侧边栏顺序**：状态看板 → 模板 → 续火花设置 → 媒体明细 → 关系变化 → 工具台 → 调试。
  - **媒体明细**：先在抖音打开目标作品，回来点「采当前作品」直接后台读取（不切前台），可复制文案 / 分享链接 / 视频直链 / 音频链接；需开启 MCP 服务。
  - **关系变化**：打开抖音自动采集，或点「立即采集」直接后台采集（不切前台）；快照带编号和日期时间，可选基准快照对比；页面里可开每日自动采集。
  - **工具台**：按分组列出 81 个工具；**调试**：接口地址、宿主存活、现成 curl 示例。
- **本机接口**：抖音进程内起 `127.0.0.1:19320`，`GET /api` 列工具、`POST /api/{工具名}` 调用、`/mcp` 给 AI 客户端（电脑先 `adb forward tcp:19320 tcp:19320`）。前提：续火花设置 → MCP 服务 → 启用 MCP 服务，且抖音已打开过。AutoJs 走只读 ContentProvider `io.github.tiantong007.douyinpro.config`。

## 致谢与许可

- [yfishyon/doumcp](https://github.com/yfishyon/doumcp)：本版的工具命名与参数、部分抖音 IM 协议和表情交互参考了该项目的公开实现（Apache-2.0）。本项目与 doumcp 无隶属关系。

Apache-2.0，见 [LICENSE](LICENSE)。
