# Changelog

本文件记录 `sutchan/sutchan` 个人主页仓库的变更。格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/)，版本号遵循 [SemVer](https://semver.org/lang/zh-CN/)。

## [Unreleased]

### Added
- 初始化 Profile README：个人简介、技术栈、项目方向与代表作清单。
- 补充基础 `.gitignore`（依赖、构建产物、环境变量、IDE 目录；锁文件保留入库）。
- 建立任务台账 `docs/tasks.md` 与归档 `docs/tasks-done.md`。

### Reviewed（2026-11-29 复核）
- 账号共 110 个仓库：私有 68、公开 42、fork 6。
- 可访问仓库文件缺口已复核：仅 2 个私有内部仓库缺 README（`AdGuardHome_Custom_Rules`、`skills-manager-backup`），按"不虚构功能"原则未自动生成；1 个 fork 缺 `.gitignore`，跟随上游不动。
- 受 GitHub 侧间歇性限制（REST 元数据写入 401/403），10 个非空仓库的 topics、6 个空仓库的描述/topics 待接口恢复后回填，清单见 `docs/tasks.md`。
- 个人资料 Bio/链接因当前 token 无 `user` 授权，无法经 API 修改，需网页端手动设置。

## 版本规划
- 重构性调整记录 MAJOR；新增内容记录 MINOR；修复与文档调整记录 PATCH。
- CI 全绿且功能完整前，不切正式版本、不发 Release。
