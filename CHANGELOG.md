# Changelog

本文件记录 `sutchan/sutchan` 个人主页仓库的变更。格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/)，版本号遵循 [SemVer](https://semver.org/lang/zh-CN/)。

## [Unreleased]

### Added

- 初始化 Profile README：个人简介、技术栈、项目方向与代表作清单。
- 补充基础 `.gitignore`（依赖、构建产物、环境变量、IDE 目录；锁文件保留入库；内部台账目录忽略）。
- 建立任务台账 `docs/tasks.md` 与归档 `docs/tasks-done.md`（仅本地，不随公开仓库分发）。
- README 规范化模块：关于我要点、生态工具分类、代表作表格、更多项目入口、页脚署名。
- 新增动态统计卡片：仓库统计、语言占比、连续提交三卡，数据实时读取账号公开仓库。
- 代表作纳入三个高星公开仓库：Windows-Cleaner-Tools、Syncthing_Ignore_Patterns、MiAppClean。
- 代表作补充 `asus-fanctl`（NAS 风扇温控）与 `SutWxApp`（WordPress + 微信小程序），补齐 What I Build 中 WordPress / NAS 方向的对外样例。

### Changed

- 定位措辞由"全栈 / 前端开发"调整为更中性的"开发者，专注 Web 应用、WordPress 生态与实用工具集"。
- 统计区排版（2026-11-29）：卡片整体居中，统计卡与语言卡并排、连续提交卡独立一行。
- Repository Hygiene（2026-11-29 批量回填）：为可写公开原创仓库补齐 GitHub topics，按用途归类为广告过滤 / DNS / hosts、Windows 系统工具、Web 应用、WordPress 生态、NAS / 路由器、安卓 / 小米设备精简、AI Agent 技能等；Profile 仓库补充 `profile`、`readme`、`developer`、`portfolio` 标签。
- Profile（2026-11-29 网页端）：Bio 由 `a designer.` 更新为 `Developer focused on web apps, WordPress tooling and practical utilities.`；确认 `sutchan/sutchan` 为 Public，README 与动态统计卡片正常渲染。
- 账号仓库口径复核（2026-11-29）：共 111（公开 43、私有 68、fork 6）；可写公开仓库描述与 topics 缺口清零，受限 / 空仓 / 私有 / fork 列入待人工处理清单。
- 统计区语言占比卡加入 `hide=html,css`，屏蔽标记语言噪声，突出实际编程语言。

### Removed

- 移除顶部静态数值徽章（仓库 / Star / 年份），改用动态统计卡片，避免数字随时间过时。
- 移除不可用的 Contribution Activity 第三方折线图（公开实例超时不可达，浏览器内 fetch 失败），贡献活跃度以 GitHub 原生热力图为准。
- 撤销 Top Projects pin 特写卡（试装后取消，未保留该模块）。

### Fixed（2026-11-30）

- 清理 README 面向读者的编辑备注（"如不需要可整段删除"）及源码内维护说明注释。
- 统计卡尺寸对齐：统计卡 `card_width=437`、语言卡 `card_width=426`、统一 `height=170`，缩放后两卡均为 381×170，并排等高同宽。
- 连续提交卡链接由不存在的 `github.com/sutchan?tab=streak` 修正为个人主页。
- 重构本文件：合并重复条目，撤销内容统一归入 Removed，按 Added / Changed / Removed / Fixed 归类。

## 版本规划

- 重构性调整记录 MAJOR；新增内容记录 MINOR；修复与文档调整记录 PATCH。
- CI 全绿且功能完整前，不切正式版本、不发 Release。
