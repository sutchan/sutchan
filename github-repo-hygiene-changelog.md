# GitHub 仓库优化变更记录（sutchan）

> 执行时间：2026-11-29
> 账号：https://github.com/sutchan
> 范围：全部 109 个仓库（私有 67 / 公开 42，fork 6）

## 一、本次已完成

### A. 仓库元数据
- **Topics 标签**：为 89 个仓库补充/合并了领域与技术栈标签（保留原有标签，去重，单仓库 ≤20 个）。
- **仓库描述**：为 30 个原本缺描述的仓库补写了一句话简介（基于仓库命名、语言与已有上下文，未虚构功能/数据）；当前 103/109 已有描述。

### B. .gitignore
- 对有提交且缺 `.gitignore` 的仓库按语言模板补充，覆盖：依赖目录、构建产物、环境变量、日志缓存、IDE/编辑器目录（`.codebuddy/`、`.workbuddy/`、`.trae/`、`.idea/`、`.vscode/`、`*.code-workspace`）。
- **锁文件一律保留入库**（`package-lock.json`、`bun.lock`、`Cargo.lock` 等未加入忽略）。
- 已提交示例：`TRAE_Project_Rules`、`Windows_Proxy_Setting`、`booksync`、`Site-loftwilliam.com`、`Xiaomi-Phone-and-AndroidBox-MIUI-App-Liter`；`WinLink` 补充了 IDE 目录忽略规则。

### C. README / LICENSE
- **README**：经本地 git 通道复核，18 个 REST 受限的非空仓库均已具备 README；REST 可访问仓库中仅 2 个私有/内部仓库缺 README，按"不虚构功能"原则未自动生成骨架。
- **LICENSE**：遵循"许可证以项目自身为准"，**未擅自给任何仓库默认添加 MIT**；fork 仓库跟随上游，私有/内部仓库保持无 LICENSE。

### 安全与边界（全程遵守）
- 未改动任何仓库可见性：私有仍私有，无私有转公开。
- 未删库、未改协作权限、未改默认分支。
- 未提交任何密钥/凭据到仓库。

## 二、受限未完成项（需后续补做）

### 1. REST 元数据接口受限的非空仓库（topics 待回填）
以下仓库 git 读写正常，但 GitHub REST 接口对当前 token 间歇性返回 403（匿名限流），topics/描述 未能通过接口写入；文件类（.gitignore/README）经本地复核已齐备：

| 仓库 | 类型 | 待补 |
|---|---|---|
| VeloForm | 公开 / TypeScript | topics |
| AeroInfo | 私有 / TypeScript | topics |
| Jingyu | 私有 / TypeScript | topics |
| PuzzleBox | 私有 / TypeScript | topics |
| StockPro | 私有 / TypeScript | topics |
| RaceSnap | 私有 / TypeScript | topics |
| PrimeReside | 私有 / JavaScript | topics |
| Douyin_tool | 公开 / JavaScript | topics |
| SysCleaner | 私有 / HTML | topics、描述 |
| WinLink | 公开 / TypeScript | topics |

### 2. 空仓库（0 提交，API 无法写入文件/元数据）
以下仓库无任何分支与提交，需先初始化内容后再补描述/topics：

- LexiQuest（公开）
- China（私有）
- ewuse（私有 / Dart）
- LaughterBox（公开 / TypeScript）
- Tanox（私有 / PHP）
- Wujingfu-MiniApp（私有 / JavaScript）
- flight-parse（私有 / TypeScript）
- OBS_Realtime_Clock（公开 / Lua）
- GitHub_Chinese（公开 / JavaScript）
- LLM-API-Sentinel（公开 / TypeScript）
- Router-Spec（公开）

### 3. Fork 仓库（跟随上游，未改动）
- MyNews、daizhigev20、anthropics-skills、everything-claude-code、bililive-go、v2-ui
- 说明：fork 的 topics 保留上游设置，未在本账号下覆写。

## 三、待人工确认事项

1. **WinLink 归属提示**：推送时 GitHub 返回仓库已迁移到 `https://github.com/Tanox/WinLink.git`，建议核对该仓库归属与远程地址。
2. **LICENSE 决策**：公开原创仓库（如工具类、规则类）若计划开源，需人工确认采用的许可证（MIT / Apache-2.0 / GPL 等）后再添加。
3. **空仓库处置**：上述空仓库若已废弃，可考虑归档或删除；若仍需保留，建议补充 README 说明用途。

## 四、复核口径
- 认证 token 范围：`gist, repo, workflow`；身份 `sutchan`。
- REST 受限原因：接口返回 `403 rate limit exceeded`（匿名配额），但认证额度充足、git 通道正常；判断为 GitHub 侧对该 token 的间歇性仓库级限制，非本机权限问题。
- 后续待接口恢复后，可重跑 topics/描述回填脚本补齐第二节第 1 类仓库。
