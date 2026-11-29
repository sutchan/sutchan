# 任务台账（SSOT）

> 本文件是 `sutchan/sutchan` 仓库任务的唯一来源（Single Source of Truth）。
> 新任务只写在这里；已完成任务归档至 `docs/tasks-done.md`。

## 进行中

（暂无）

## 待办

- [ ] README 定稿后，按需补充博客 / 作品站 / 联系方式链接；当前无公开站点域名，不预留虚构链接。
- [ ] 评估统计卡片在 GitHub 渲染效果；如第三方服务不可用或不符合极简偏好，可整段删除 `## 📊 Stats` 模块。
- [ ] 个人资料字段（Bio、博客/网站、社交、公司）需在 GitHub 网页端手动设置；当前 token 无 `user` 授权，API 返回 404，无法经接口写入。当前 Bio 仍为旧值 `a designer.`，与 README 定位不一致，建议人工改为中性表述。
- [ ] 顶部徽章为静态数值（仓库 31 / Star 95 / 注册 2013），随时间增长后需手动更新；若希望动态数值，可改为徽章服务或直接交由统计卡片展示。

- [ ] 完善个人资料字段：Bio 定位、博客 / 网站链接、社交账号（按需，需在 GitHub 网页端手动设置；当前 token 无 `user` 授权，API 返回 404）。
- [ ] 评估公开原创仓库的开源许可证（MIT / Apache-2.0 / GPL 等），人工确认后再添加；不默认套 MIT。

## 已暂停 / 阻塞

- [ ] REST 元数据写入对部分旧仓库返回 401/403（GitHub 侧间歇性限制，git 读写通道正常、认证额度充足）。待接口恢复后回填 topics / 描述：
  - **非空仓库（仅缺 topics）**：VeloForm、AeroInfo、Jingyu、PuzzleBox、StockPro、RaceSnap、PrimeReside、Douyin_tool、SysCleaner、WinLink。
  - **空仓库（0 提交，需先初始化内容）**：LexiQuest、China、ewuse、LaughterBox、Tanox、Wujingfu-MiniApp、flight-parse、OBS_Realtime_Clock、GitHub_Chinese、LLM-API-Sentinel、Router-Spec。
  - **Fork 仓库（跟随上游，未覆写）**：MyNews、daizhigev20、anthropics-skills、everything-claude-code、bililive-go、v2-ui。
