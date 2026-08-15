# AGENTS.md — kongmu-im-bridge 仓库规则（AI 代理必读）

本文件是 kongmu-im-bridge 仓库的"宪法"。任何 AI 代理（DSH agent、Claude Code、Codex、
Cursor 等）在本仓库内工作前，**必须**先完整阅读本文件；修改/新增代码前**必须**遵守下列规则。

> 本仓库衍生自 [dsh-im-bridge](https://github.com/shaobeichen/dsh-im-bridge)（MIT），
> 溯源见 UPSTREAM.md。规则继承自上游并适配本仓库结构。

## 这是什么

kongmu-im-bridge 是一个 DSH 插件家族 monorepo：核心 `kongmu-im` + 飞书渠道适配器
`kongmu-im-feishu`。让 DeepSeek Harness 通过飞书可指挥、可通知、可审批。

```
packages/im/          核心插件（ctx.im 服务、会话映射、命令、通知、审批、MockChannel）
packages/im-feishu/   飞书适配器（官方 SDK 长连接、审批卡片、群聊 @ 过滤、流式卡片；含扫码接入）
demo/                 mock-demo.mjs（终端演示）、feishu-real.mjs（飞书运行器，--mode demo|prod）
docs/                 adapters-guide.md（适配器开发指南，写新适配器前必读）
```

## 硬性规则（违反 = 打回）

1. **写新适配器前，先读 `docs/adapters-guide.md`**（上游规则 #1）。
2. **适配器 = 官方 SDK 的薄封装**：平台有官方 SDK 就用官方 SDK；禁止手写平台协议。
3. **SDK 必须可注入**（`internals.sdk` / `internals.fetchImpl` / `internals.botOpenId`），
   测试用 stub 替换，CI 不碰真实凭据。
4. **契约完整**：适配器必须实现 `registerChannel` 契约 —— `platform`、`send()`、`status`
   （含 `connected`/`detail`/**`lastEventAt`** 心跳）、`dispose()`；可选 `sendFile()`、
   `edit()`（流式原地更新）。`registerChannel` 时核心跑 `validateAdapterContract`，不完整直接抛错。
5. **可观测三件套**：连接状态 + 最近事件心跳 + 边界日志（出站失败必须带平台错误码，
   `code != 0` 业务失败必须 throw——核心依赖异常触发降级）。
6. **密钥一律 `env:` 引用**（`appId: 'env:FEISHU_APP_ID'`），绝不落明文配置/代码/日志；
   凭据文件只写 `$DSH_HOME/dsh-im/`（与上游布局兼容）。
7. **入站统一走 `ctx.im.dispatchInbound(ImMessage)`，按钮回调走 `ctx.im.handleCallback({data})`**；
   出站用中性 `buttons: [{id,label,style}]`，由适配器映射到平台原生交互组件。
8. **每个平台写 `parseContent(msgType, content)` 纯函数** + 无网络单测；禁止在核心层解析平台格式。
9. **测试必须有**：stub SDK 接线测试 + 纯函数单测，全部不依赖真实 token/API key。
   改动后必须 `npm test` 全绿（Windows + Ubuntu 双平台，CI 矩阵）。
10. **安全默认**：deny-by-default；安全机制不可用 → 拒绝执行，不降级；
    `--mode demo|prod` 两模式隔离，prod 禁止 demo 专用开关。

## 工作流

1. 改代码前：`npm test` 确认基线绿。
2. 小步提交：每个逻辑改动配对应测试。
3. 改完：`npm test` 全绿。
4. 新适配器验收：对照 `docs/adapters-guide.md` 文末 checklist 逐项打勾。

## 文档即契约

- `docs/adapters-guide.md` —— 适配器开发指南（先读再写）
- `docs/modes.md` —— 演示 vs 真实部署模式隔离
- `docs/feishu-setup.md` —— 平台 setup 文档的样板（四件事：凭证/权限/订阅/发布）

## 与上游的关系

- 内部服务名 `ctx.im`、插件行 id（`im`/`im-feishu`）、客户端注册键
  （`dsh-im-feishu`）、存储布局（`$DSH_HOME/dsh-im/`）与上游保持兼容——**不要顺手改名**。
- 对外包名（kongmu-*）、文档、发布流程已重命名；继续改品牌时同步改 UPSTREAM.md。
- 上游新版本发布后，用 `git remote add upstream ... && git fetch upstream` 对比合并。
