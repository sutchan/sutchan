# Changelog

本文件记录 `sutchan/sutchan` 个人主页仓库的变更。格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/)，版本号遵循 [SemVer](https://semver.org/lang/zh-CN/)。

## [Unreleased]

### Added
- 初始化 Profile README：个人简介、技术栈、项目方向与代表作清单。
- 补充基础 `.gitignore`（依赖、构建产物、环境变量、IDE 目录；锁文件保留入库）。
- 建立任务台账 `docs/tasks.md` 与归档 `docs/tasks-done.md`。
- README 规范化模块：关于我要点、生态工具分类、代表作表格、更多项目入口、页脚署名。
- 新增一组可选 GitHub 统计卡片（仓库统计 + 语言占比，github-readme-stats 动态生成，可整段删除）。
- 顶部真实数据徽章（公开仓库、累计 Star、注册年份）；统计区补充连续提交卡与贡献活动图。
- 代表作纳入三个高星公开仓库：Windows-Cleaner-Tools、Syncthing_Ignore_Patterns、MiAppClean。

### Removed
- 移除顶部静态数值徽章（仓库 / Star / 年份），改为纯动态统计卡片，避免数字随时间过时。

### Profile（2026-11-29 网页端）
- Bio 由旧值 `a designer.` 更新为 `Developer focused on web apps, WordPress tooling and practical utilities.`。
- 确认 `sutchan/sutchan` 为 Public，Profile README 与 4 张动态统计卡片在主页正常渲染。
- Stats 排版优化：卡片整体居中；统计卡与语言卡等高并排（统一宽度 380、高度 180）；连续提交卡独立一行；贡献活动图通栏展示。
- 移除不可用的 Contribution Activity 第三方折线图（公开实例超时不可达，浏览器内 fetch 失败）；贡献活跃度以 GitHub 主页原生贡献热力图为准，避免破图。
- 新增 Top Projects 精选项目区：为三个高星公开仓库（Windows-Cleaner-Tools、DNS_Shield、Syncthing_Ignore_Patterns）生成 pin 特写卡。
- 取消 Top Projects 区；Stats 三卡排版调整为：统计卡与语言卡等高并排，连续提交卡独立一行居中。

### Changed
- 定位措辞由"全栈 / 前端开发"调整为更中性的"开发者，专注 Web 应用、WordPress 生态与实用工具集"。

### Reviewed（2026-11-29 复核）
- 账号共 110 个仓库：私有 68、公开 42、fork 6。
- 可访问仓库文件缺口已复核：仅 2 个私有内部仓库缺 README（`AdGuardHome_Custom_Rules`、`skills-manager-backup`），按"不虚构功能"原则未自动生成；1 个 fork 缺 `.gitignore`，跟随上游不动。
- 受 GitHub 侧间歇性限制（REST 元数据写入 401/403），10 个非空仓库的 topics、6 个空仓库的描述/topics 待接口恢复后回填，清单见 `docs/tasks.md`。
- 个人资料 Bio/链接因当前 token 无 `user` 授权，无法经 API 修改，需网页端手动设置。

## 版本规划
- 重构性调整记录 MAJOR；新增内容记录 MINOR；修复与文档调整记录 PATCH。
- CI 全绿且功能完整前，不切正式版本、不发 Release。
