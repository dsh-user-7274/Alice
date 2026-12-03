# Alice 国内 QQ 部署方案（OhMyGPT 大陆 CDN）

适用：国内 VPS / 家宽服务器，只跑 QQ 渠道（`ALICE_PLATFORM=qq`），不开 Telegram。
目标仓库：`https://github.com/dsh-user-7274/Alice`（LlmKira/Alice 的 fork）。

> 结论先说：**有 OhMyGPT key 基本就够了**，但 key 是「模型凭据」这一块；另外三件必须有：一台能出网的机器、一个 QQ 小号、一个 OneBot v11 协议端（NapCat）。QQ 模式不需要 Telegram 账号，也不需要 `pnpm login`。

---

## 0. 与官方部署的差异

官方默认网关是 `https://api.ohmygpt.com/v1`，实测直连会超时；本项目把网关地址写死在代码里，没有 `LLM_BASE_URL` 配置，所以**必须改一行常量**指向大陆 CDN：

```
runtime/src/llm/gateway.ts  ->  GATEWAY_URL = "https://c-z0-api-01.hash070.com/v1"
```

已实测该 CDN：`/v1/models` 返回 253 个模型，项目用到的全部模型（gemini-3.5-flash-lite / 3.8-flash / gemini-4 系列 / doubao / deepseek / cohere rerank / typesafe jev）都在；`/v1/chat/completions`、`/v1/rerank`、`/v1/systemone` 路径均存在，错误格式与 OhMyGPT 一致，价目 credits 与项目价格表逐项吻合。

---

## 1. 机器与网络

| 项 | 要求 |
| --- | --- |
| 系统 | Ubuntu 22.04/24.04（或其他 Linux，命令自行替换） |
| 配置 | 2 核 2G、20GB 盘起步；不装贴纸标注服务时内存占用很低 |
| 出网 | 必须能访问 `https://c-z0-api-01.hash070.com`；QQ 协议端自身要能连腾讯服务器 |
| 入站 | 不需要公网端口。NapCat WebUI（默认 6099）不要暴露公网，用 SSH 隧道 |
| 账号 | 一个 **QQ 小号**（机器人用真实账号有封号风险，别用主号） |

### 需要海外访问能力吗？

**不需要。** 运行期只连两处，全部境内可达：

- `https://c-z0-api-01.hash070.com`：大陆优化 CDN（模型调用）；
- QQ / NapCat：腾讯服务器（QQ 登录与收发消息）。

只有安装阶段和可选功能可能碰到海外资源：

| 场景 | 说明 |
| --- | --- |
| npm / pnpm 下载慢 | 可先 `npm config set registry https://registry.npmmirror.com`（pnpm 用 `pnpm config set registry ...`），装完可切回 |
| `git clone` GitHub 失败 | 在能访问的机器上 clone 后打包上传，或使用镜像加速；这是安装期一次性动作 |
| Exa 联网搜索 | 需要访问 `api.exa.ai`（海外）；不配 `EXA_API_KEY` 时「查一下」能力自动隐藏，不影响其他功能 |
| ElevenLabs 语音 | 需要海外访问；国内可改用 MiniMax（`TTS_PROVIDER=minimax`，国内站点可达） |
| 贴纸标注模型 | 从 HuggingFace 下载（海外）；不装也能跑，只是少角色/尺度描述 |

结论：一台**纯国内网络、不能翻墙**的机器可以完整跑「QQ + 大陆 CDN」模式；装的时候给 npm 配个国内镜像更省事。

---

## 2. 安装 Node 与项目

以拥有 `/opt` 写权限的普通用户执行（示例用户 `alice`）：

```bash
sudo apt update && sudo apt install -y git curl
curl -fsSL https://deb.nodesource.com/setup_22.x | sudo -E bash -
sudo apt install -y nodejs
sudo npm install -g pnpm@9            # 不要用 pnpm 11，见下；装完 pnpm -v 应为 9.x

git clone https://github.com/dsh-user-7274/Alice.git /opt/Alice
cd /opt/Alice
pnpm install --frozen-lockfile
```

注意：pnpm 11 不再读取 `package.json` 里的 `pnpm.onlyBuiltDependencies`，`better-sqlite3` 不会编译，启动/测试会报 bindings 缺失。固定 pnpm 9（或在 `pnpm-workspace.yaml` 里加 `onlyBuiltDependencies: [better-sqlite3, esbuild]` 后重装）。

---

## 3. 切换到大陆 CDN

```bash
cd /opt/Alice
sed -i 's#https://api.ohmygpt.com/v1#https://c-z0-api-01.hash070.com/v1#' runtime/src/llm/gateway.ts
grep -n 'GATEWAY_URL' runtime/src/llm/gateway.ts
# 应输出：const GATEWAY_URL = "https://c-z0-api-01.hash070.com/v1";
```

> 以后 `git pull` 升级后要重新执行这一行。想避免重复改源码，可以把常量改成读环境变量（属于代码改动，需要另做）。

---

## 4. 配置运行时

```bash
cd /opt/Alice
cp runtime/.env.example runtime/.env
chmod 600 runtime/.env
```

编辑 `runtime/.env`：

```dotenv
# 必填
OHMYGPT_API_KEY=sk-你的key
ALICE_OPERATOR_ID=你的QQ号
ALICE_PLATFORM=qq
QQ_ONEBOT_WS_URL=ws://127.0.0.1:3001
QQ_ONEBOT_TOKEN=用 `openssl rand -hex 24` 生成

# 建议
ALICE_DAILY_USD_CAP=3

# Telegram 三项留空即可（QQ 模式不读取）
TELEGRAM_API_ID=
TELEGRAM_API_HASH=
TELEGRAM_PHONE=
```

说明：

- 只挂 QQ 时，`ALICE_OPERATOR_ID` 直接填 QQ 号（代码会把 QQ-only 的操作员当作它）。它必须是纯数字，否则启动直接报错。
- `QQ_ONEBOT_TOKEN` 要与 NapCat 里配的 token 完全一致；运行时会用 `Authorization: Bearer <token>` 连接。
- `QQ_ONEBOT_WS_URL` 是 `127.0.0.1/localhost` 时允许 `ws://`；换成远程地址必须 `wss://` 且必须带 token。
- 状态目录默认 `runtime/live/`（SQLite、花费账、日志、单实例锁）。

---

## 5. 准备 QQ 协议端（NapCat）

运行时只负责连一个 OneBot v11 端点，QQ 登录由 NapCat 负责。

1. 按官方文档安装 NapCat（Shell 版或 Docker 版均可）：<https://napcat.napneko.icu/>。
2. 登录 QQ 小号（扫码或密码，WebUI 默认 `http://127.0.0.1:6099/webui`；远程用 `ssh -L 6099:127.0.0.1:6099` 隧道访问）。
3. 在 NapCat WebUI 的「网络配置」里新建 **WebSocket 服务器（正向 WS）**：
   - host：`127.0.0.1`
   - port：`3001`
   - token：与 `QQ_ONEBOT_TOKEN` 相同
4. 验证端口在听：

```bash
ss -ltnp | grep 3001
```

5. 把 QQ 小号拉进目标群，或用另一个号加它好友（私聊 `/ops` 用）。

> 只要满足「OneBot v11 正向 WebSocket + Authorization Bearer token」，用 Lagrange、LLOneBot 等其它实现也可以；本文以 NapCat 为例。

---

## 6. 校验与首次启动

```bash
cd /opt/Alice/runtime
pnpm start:check     # 离线：校验配置、迁移 SQLite、fold 日志，不连平台
pnpm start           # 前台试跑，观察日志
```

`start:check` 应打印 `Startup check passed`。QQ 模式没有登录步骤。

试跑后：

- 私聊里给操作员 QQ 发 `/ops status`，应返回运行状态。
- 群里 @ 小号或私聊它，看是否回复。注意这是「社交仿真」bot，多数时候会按设计保持沉默，不要用「发一句就必须回」判断故障；可先 @ 它或在私聊里发明确问句。

确认无误后 `Ctrl+C`，改用常驻方式。

---

## 7. 常驻运行（systemd）

仓库自带的 `runtime/deploy/systemd/alice-runtime.service` 和 `ecosystem.config.cjs` 是作者的双平台（Telegram+QQ）配置，直接照抄会要求 Telegram 变量。建议新建一个 QQ 专用 unit：

```ini
# /etc/systemd/system/alice-qq.service
[Unit]
Description=Alice QQ Runtime
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=alice
WorkingDirectory=/opt/Alice/runtime
EnvironmentFile=/opt/Alice/runtime/.env
ExecStart=/usr/bin/node --import tsx src/index.ts
Restart=on-failure
RestartSec=5s
TimeoutStopSec=30s
KillMode=mixed
UMask=0077
NoNewPrivileges=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now alice-qq
journalctl -u alice-qq -f
```

日志每 5 分钟一行 heartbeat；单实例锁是 `runtime/live/alice.lock`，不能开两个进程。

如果用 pm2：确保 `ALICE_PLATFORM=qq`、去掉 Telegram 变量，并且退出码 0 表示主动停止（照抄仓库 `stop_exit_codes: [0]` 的语义）。

---

## 8. 验收清单

- [ ] `pnpm start:check` 通过，无 `Missing required environment variable`
- [ ] QQ 协议端 3001 在听，token 一致
- [ ] 日志出现平台连接成功（QQ connected），无反复重连
- [ ] 操作员私聊 `/ops status` 有回应
- [ ] 群里 @ 她能开口；连续对话不刷屏（全局 20 条/分钟、单会话 6 条/分钟是代码硬限额）
- [ ] `runtime/live/spend/` 有当天花费记录；到 `ALICE_DAILY_USD_CAP` 自动暂停，`/ops resume` 恢复
- [ ] 重启后状态延续（Journal + 单实例锁正常）

---

## 9. 费用

- 默认每天上限 `$3`，按东八区统计，到额自动暂停。
- 默认发言模型 `google/gemini-3.8-flash`（config 默认），看图/语音固定 `gemini-3.5-flash-lite`，执行代理固定 `deepseek-v4-flash`。
- 想更省可设 `ALICE_SPEECH_MODEL=google/gemini-3.5-flash-lite`；想更好可设 `google/gemini-4-hydrogen`（成本明显更高）。
- 若 CDN 不透传 `x-cost-credits` 响应头，扣费会按项目内置价目表估算，上限仍然生效，只是金额是估算值。

---

## 10. 常见故障

| 现象 | 排查 |
| --- | --- |
| 启动报 `Missing required environment variable` | `.env` 是否在 `runtime/` 下、是否包含 `OHMYGPT_API_KEY`、`ALICE_OPERATOR_ID` |
| 启动报 `QQ_ONEBOT_WS_URL must use wss:// unless it is on this machine` | 地址不是 127.0.0.1/localhost 时必须 wss + token |
| 连不上 3001 | NapCat 的 WS 服务器没启用、端口/绑定地址不对、token 不一致、容器没映射端口 |
| 模型调用 401 | key 错/无余额；先按第 3 步确认 URL 已切 CDN |
| 模型调用超时 | `gateway.ts` 没改成功，仍在连主站 |
| 一直不说话 | 设计上就常沉默；先 @ 或私聊明确问；再看日志有无 `outgoing_burst_limited`、风控 |
| `invalid_api_key` 但 key 刚充值 | OhMyGPT 控制台确认 key 所属分组能访问该模型 |
| better-sqlite3 bindings 缺失 | 用了 pnpm 11；换 pnpm 9 重装 |

---

## 11. 风险与边界

- **封号风险**：这是真实 QQ 账号的 userbot，自动发言违反平台条款，可能被风控/封号。用小号、控制频率、别做营销。
- **凭据**：`.env`、NapCat token、QQ 登录态都是敏感信息，不要提交、不要贴群。
- **CDN 是第三方中转**：消息内容会经过它；它和 OhMyGPT 同账号体系（实测错误信息与价目一致），但不是官方主站域名。
- **单人维护**：上游 30 个提交、一个作者；升级后要重新打 CDN 补丁。
- **能力边界**：QQ 适配不支持语音通话、找群、转发（这些动作在 QQ 上会返回不可用）；贴纸/看图标注服务可选，需要额外 Python 环境与约 470MB 模型。

---

## 12. 最小流程速查

```bash
# 1) 装 Node 22 + pnpm 9
# 2) clone + 安装
git clone https://github.com/dsh-user-7274/Alice.git /opt/Alice
cd /opt/Alice && pnpm install --frozen-lockfile

# 3) 切 CDN
sed -i 's#https://api.ohmygpt.com/v1#https://c-z0-api-01.hash070.com/v1#' runtime/src/llm/gateway.ts

# 4) 写 runtime/.env（key、QQ 号、平台 qq、WS 地址、token）

# 5) NapCat 登录 QQ 小号，开 OneBot v11 正向 WS 127.0.0.1:3001

# 6) 校验 + 启动
cd runtime && pnpm start:check && pnpm start
```
