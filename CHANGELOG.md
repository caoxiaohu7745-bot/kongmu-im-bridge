# Changelog

本项目遵循 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/) 风格，版本号遵循 [语义化版本](https://semver.org/lang/zh-CN/)。

## [1.0.5] - 2026-08-15

### 初始发布（kongmu-im-bridge 家族，衍生自 dsh-im-bridge v1.0.5）

在 [dsh-im-bridge v1.0.5](https://github.com/shaobeichen/dsh-im-bridge)（MIT）基础上：
包名重命名为 `kongmu-im` / `kongmu-im-feishu`，仅保留核心 + 飞书两个包；
上游全部能力（会话映射、命令、通知总线、审批流、扫码接入、MockChannel）随基线保留。
溯源与逐提交对照见 [UPSTREAM.md](UPSTREAM.md)。

### 相对上游的增强

- **Windows 兼容**：修复 3 个平台相关用例、demo 运行器跨平台 shell（pwsh 优先）、CI 双平台矩阵
- **流式消息原地更新**：核心 `notifications.streamEdit`（默认开）+ 飞书卡片 `message.patch` 打字机回显；出站业务失败（code != 0）即抛并带平台错误码
- **群聊 @ 过滤**：飞书 `groupMentionOnly`（默认开）——群聊仅回复手动 @ 机器人的消息；机器人身份懒加载（bot/v3/info）+ 失败关闭；@ 占位符清洗
- **`/stop` 命令**：IM 内可中断运行中的任务（aborted 结果卡片）
- **首次接触自动信任不吞首条任务**：信任后立即派发
- **`connection` 可选依赖**：无 Connection RPC 的裸 Context 运行器里插件不再永远 waiting

### 测试

全套离线测试（无真实凭据/网络）在 Windows + Ubuntu 双平台全绿：
核心 + 飞书 + demo 共 75 例（含真实 agent-loop 全链路集成、流式 edit、@ 过滤、/stop、
首次接触、审批、通知、渲染、风险、会话映射、扫码、Web RPC、契约）。

### 真实环境验证记录（2026-08-15）

- 真实飞书自建应用 + 长连接收发、审批卡片、群聊 @ 过滤联调通过
- 真实 DeepSeek 模型（deepseek-v4-flash）+ 真实 shell 工具全链路通过
- 已作为 web profile 插件部署（`dsh plugin --profile web add kongmu-im kongmu-im-feishu`）
