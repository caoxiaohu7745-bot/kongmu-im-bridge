# UPSTREAM.md — 上游溯源（provenance）

本仓库是 [dsh-im-bridge](https://github.com/shaobeichen/dsh-im-bridge) 的衍生作品（derived work），
遵守其 MIT 许可（保留版权声明，见 LICENSE）。

## 上游信息

| 项 | 值 |
|---|---|
| 上游仓库 | https://github.com/shaobeichen/dsh-im-bridge |
| Fork 基线 | `ef7332e` chore: sync versions to 1.0.5 (release v1.0.5) |
| 上游作者 | shaobeichen（及 dsh-im-bridge contributors）|
| 上游许可 | MIT |

## 本仓库相对上游的改动（按提交）

在 v1.0.5 基线之上，新增以下提交（同时已向上游提交 PR，见 pr-to-dsh-im-bridge.md）：

| 提交 | 内容 |
|---|---|
| `7e09310` | fix: Windows 兼容（3 个用例失败根因 + 跨平台 shell + CI 双平台矩阵）|
| `645b7e4` | feat(im): 流式消息原地更新（edit 契约 + 飞书卡片 patch）+ 出站业务失败即抛 |
| `b78d1bd` | fix: connection 改为可选依赖（裸 Context 运行器里插件不再永远 waiting）+ 激活回归测试 |
| `975172b` | feat(feishu): 群聊仅回复 @ 机器人的消息（groupMentionOnly）+ @ 占位符清洗 + 机器人身份懒加载 |
| `5c7bf3f` | fix(im): 首次接触自动信任后继续派发首条任务（不丢失）+ 集成测试 |
| `38cbd83` | feat(im): /stop 命令——IM 内可中断运行中的任务（agent.cancel user）|

## 品牌/结构差异

- 包名：`dsh-im` → `kongmu-im`；`dsh-im-feishu` → `kongmu-im-feishu`；仓库 → `kongmu-im-bridge`
- 仅保留「核心 + 飞书」两个包（上游另有 telegram / wecom / weixin 适配器，需要时可按
  `docs/adapters-guide.md` 移植）
- 内部服务名（`ctx.im`）、插件行 id（`im`/`im-feishu`）、存储布局（`$DSH_HOME/dsh-im/`）
  与上游保持兼容——从上游迁移无需改数据

## 发布前必改（脱敏/身份替换点）

- 各 package.json 的 `author` / `repository` / `homepage` 中的 `caoxiaohu7745-bot` 占位符
- README 中的仓库地址占位符
