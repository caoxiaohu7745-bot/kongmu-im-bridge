# 安装与配置指南（kongmu-im-bridge）

把 kongmu-im-bridge（核心 `kongmu-im` + 飞书 `kongmu-im-feishu`）装进 DeepSeek Harness（`dsh`），在飞书里指挥你的 agent。
**前提**：电脑上已装好 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)。如果 `dsh` 提示 `command not found`，先装：

```sh
npm install -g @deepseek-ai/dsh    # 全局安装；验证 dsh --version
# 或每次用 npx @deepseek-ai/dsh <命令>
```

> 想**不装进 DSH**、克隆仓库直接跑联调脚本？见文末「附：不装进 DSH 的方式」。

## 1. 一条命令装插件

```sh
# 飞书渠道（核心 + 适配器一起装）
dsh plugin --profile web add kongmu-im kongmu-im-feishu -w

# 或者从 GitHub 一键装齐（发布仓库后可用）
# dsh plugin --profile web add github:caoxiaohu7745-bot/kongmu-im-bridge -w
```

装完插件自带默认配置（`dsh.bundle` 自动应用），**不需要手动改配置文件**。

> 如果报 `ERR_PNPM_ADDING_TO_ROOT`（pnpm 9 在 workspace 根的限制），在命令末尾加 `-w`（`--workspace-root`）即可——上面已默认带上。
>
> `dsh plugin` 内部转发 pnpm；若本机没有 pnpm 会报 `pnpm: command not found`（Windows 常见），先装：
> `npm install -g pnpm`，然后重试。

## 2. 配凭据（环境变量 / 扫码二选一）

| 方式 | 说明 |
|---|---|
| **扫码接入（推荐）** | `npx -y kongmu-im-feishu-qr` 扫码自动建应用并写凭据文件，无需环境变量（环境变量仍优先）；手动方式见 [`feishu-setup.md`](feishu-setup.md) |
| 环境变量 | `FEISHU_APP_ID` / `FEISHU_APP_SECRET`（启动 `dsh web` 前导出） |

所有渠道都需要：`DEEPSEEK_API_KEY`（真实模型 key）。

```sh
export FEISHU_APP_ID=cli_xxx
export FEISHU_APP_SECRET=xxx
export DEEPSEEK_API_KEY=sk-xxx
```

> 兼容说明：凭据文件与运行数据沿用上游存储布局 `$DSH_HOME/dsh-im/`（从 dsh-im-bridge 迁移无需改数据）。

## 3. 重启并开始用

```sh
dsh web
```

然后在飞书里私聊机器人：

```
/new                               # 创建会话
跑一下 tests 目录的 pytest           # 派活
/status                            # 渠道/会话/审批状态
/log                               # 导出完整结果
/stop                              # 中断运行中的任务
```

- **群聊**：默认只有手动 @机器人 的消息才回复（`groupMentionOnly: true`），其他消息不响应。
- 高危操作（删文件、系统命令等）会弹审批卡片/文本提示，批准才执行（默认拒绝）。

## 4. 自定义配置（可选，默认不需要）

**普通用户零配置**：装完直接发消息即可。未授权用户的第一条消息会触发「信任确认」——管理员
（配置里 `security.admins` 的人）收到 🔐 提示，回复 `/trust <platform:userId>` 或点 ✅ 按钮即放行，
永久生效（自动持久化）。**唯一需要改配置的人是管理员本人**，且只需一次性把自己的用户键写进
`admins`（管理员隐式放行，无需重复写 `allowlist`）。

管理员改配置：编辑 `$DSH_HOME/profiles/web/cordis.patch.yml` 覆盖对应行：

```yaml
- id: im
  config:
    security:
      allowlist: []                     # 可派活的用户（默认空 = 全禁；经 /trust 确认后自动写入）
      admins: ["feishu:ou_xxx"]         # 管理员（隐式放行；可审批/信任人）——普通人只需配这一行
      autoCreate: true                  # 新聊天自动建会话
      trustOnFirstContact: false        # 个人自用可开 true（首条消息自动信任，跳过确认）
    approvals:
      timeoutSec: 300                   # 审批超时 → pending（可恢复拒绝）
      autoApproveRisk: none             # none | low | medium
    notifications:
      quietHours: []                    # 如 ["22:00-08:00"] 静默时段
      streamEdit: true                  # 飞书流式卡片原地更新（打字机体验）
    agent:
      workspace: ''                     # 空 = dsh 启动目录；可指向你的项目目录
```

完整配置项见 [`example-cordis.patch.yml`](example-cordis.patch.yml)。

## 5. 命令速查

| 命令 | 功能 | 权限 |
|---|---|---|
| `/start` `/new` | 创建新会话 | allowlist |
| `/stop` | 中断当前运行的任务 | allowlist |
| `/status` | 会话/渠道/审批状态 | allowlist |
| `/log` | 完整输出以文件发回 | allowlist |
| `/help` | 帮助 | 所有人 |
| `/mute` `/unmute` | 本聊天通知开关 | 本人 |
| `/approve <id> yes|no` | 文本审批（无按钮渠道降级） | allowlist |
| `/trust <platform:userId>` | 信任用户（管理员） | admin |
| `/revoke <platform:userId>` | 撤销授权（管理员） | admin |

## 6. 数据与存储（与上游 dsh-im-bridge 布局兼容）

- `$DSH_HOME/dsh-im/mappings.json`：chat↔session 映射、allowlist/admins 运行期追加、原子写
- `$DSH_HOME/dsh-im/approvals.log`：追加式审批审计
- `$DSH_HOME/dsh-im/im-inbox/<chatId>/`：IM 附件落盘
- `$DSH_HOME/dsh-im/feishu-credentials.json`：扫码接入凭据（仅本机可读）
- 可改 `storeDir` 配置指向其他目录

## 7. 常见问题

**bot 不理我？** 检查 `/status` 看渠道连接与 allowlist（管理员 `/trust` 授权）；检查凭据环境变量是否正确导出。群聊里确认 @ 了机器人（默认仅回复 @ 消息）。

**审批超时了怎么办？** 默认 300s 后任务进入 pending（可恢复），回复 `/approve <id> yes` 或点按钮仍可放行；`pendingMaxSec` 后失败关闭（deny-by-default 兜底）。

**任务卡住了？** 直接发 `/stop` 中断，重新派活。

**DSH 升级后插件报错？** 插件按「不兼容即报错」启动即提示升级命令，绝不静默失效；用 `dsh plugin --profile web update kongmu-im kongmu-im-feishu -w` 升级。

---

## 附：不装进 DSH 的方式（开发者/快速联调）

克隆仓库 + Node.js 22+，用联调脚本直接跑（组合真实 agent loop + DeepSeek + 飞书通道，等价于插件行为）：

```sh
npm install
node demo/mock-demo.mjs                   # 终端模拟 IM，不接任何平台
FEISHU_APP_ID=... FEISHU_APP_SECRET=... DEEPSEEK_API_KEY=... \
  node demo/feishu-real.mjs --mode demo   # 真实飞书
```

模式差异（demo/prod）见 [`modes.md`](modes.md)。
