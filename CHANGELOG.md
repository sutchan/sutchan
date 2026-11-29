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

### Repository Hygiene（2026-11-29 批量回填）
- 为可写公开原创仓库补齐 GitHub topics，按用途归类：广告过滤 / DNS / hosts、Windows 系统工具、Web 应用与交互工具、WordPress 生态、NAS / 路由器、安卓 / 小米设备精简、AI Agent 技能等。
- Profile 仓库 `sutchan` 补充身份类标签：`profile`、`readme`、`developer`、`portfolio`。
- 复核账号仓库口径：共 111（公开 43、私有 68、fork 6）；可写仓描述与 topics 缺口清零，受限 / 空仓 / 私有 / fork 列入待人工处理清单。

### Profile（2026-11-29 网页端）
- Bio 由旧值 `a designer.` 更新为 `Developer focused on web apps, WordPress tooling and practical utilities.`。
- 确认 `sutchan/sutchan` 为 Public，Profile README 与 4 张动态统计卡片在主页正常渲染。
- Stats 排版优化：卡片整体居中；统计卡与语言卡等高并排（统一宽度 380、高度 180）；连续提交卡独立一行；贡献活动图通栏展示。
- 移除不可用的 Contribution Activity 第三方折线图（公开实例超时不可达，浏览器内 fetch 失败）；贡献活跃度以 GitHub 主页原生贡献热力图为准，避免破图。
- 新增 Top Projects 精选项目区：为三个高星公开仓库（Windows-Cleaner-Tools、DNS_Shield、Syncthing_Ignore_Patterns）生成 pin 特写卡。
- 取消 Top Projects 区；Stats 三卡排版调整为：统计卡与语言卡等高并排，连续提交卡独立一行居中。

### Changed
- 定位措辞由"全栈 / 前端开发"调整为更中性的"开发者，专注 Web 应用、WordPress 生态与实用工具集"。

## 版本规划
- 重构性调整记录 MAJOR；新增内容记录 MINOR；修复与文档调整记录 PATCH。
- CI 全绿且功能完整前，不切正式版本、不发 Release。
