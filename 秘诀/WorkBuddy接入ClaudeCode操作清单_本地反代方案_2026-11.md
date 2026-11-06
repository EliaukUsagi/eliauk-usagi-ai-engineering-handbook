# WorkBuddy 接入 Claude Code 操作清单

> 来源：飞书文档《把 WorkBuddy 接入 Claude Code》
> https://yf2ljykclb.xfchat.iflytek.com/docx/doxrzdBdK29ErP5lBVm7x0JDA4d
> 文档版本：2026-11-06（新增国内版 `workbuddy.cn` 站点）
> 核对时间：2026-11-06，按原始 blocks 逐节核对（含表格、附件、折叠引用）
> 适用环境：macOS；Windows 差异在步骤内标注

---

## 0. 一页结论

**解决的问题**：Claude Code 只认 Anthropic Messages 协议，而 WorkBuddy / CodeBuddy（`workbuddy.cn` / `workbuddy.ai` / `codebuddy.ai` / `copilot.tencent.com`）只暴露 OpenAI Chat Completions / Responses。文档给出一个**本地反向代理**（`127.0.0.1:8788`）做协议转换与模型路由，让你用自己的 WorkBuddy 账号额度驱动 Claude Code。

**四步流程**：下载附件 zip → 启动本地反代 → 登录自己的账号 → 给 Claude Code 配 3 个环境变量。

**关键数字**

| 项 | 值 |
|---|---|
| 附件 | `workbuddy-proxy-20261106.zip`（约 1.6 MB） |
| MD5 | `e4ead2120058f8821750c71ff9bbea1b` |
| Node.js | ≥ 18 |
| 监听地址 | `http://127.0.0.1:8788`（控制台 `/console`） |
| 免费模型 | `hy4free`（实测 0 扣费，不在模型目录里，需显式 `--model hy4free`） |

**边界**：这是第三方本地代理，会持有你的 WorkBuddy 登录态；服务只绑 loopback，凭据只落本机。

---

## 1. 前置检查

- [ ] Node.js ≥ 18：`node -v`
- [ ] 端口 8788 未被占用：`lsof -nP -iTCP:8788 -sTCP:LISTEN`（无输出即空闲）
- [ ] Claude Code CLI 可用：`claude --version`
- [ ] 有 WorkBuddy / CodeBuddy 账号（四站额度互相独立，用哪个登哪个，可同时登多个）

> 国内版 WorkBuddy（`cn-work`，`www.workbuddy.cn`）与国际版（`intl-work`，`workbuddy.ai`）是两套账号、两套积分，不通用。

---

## 2. 下载与校验

- [ ] 从原文档附件下载 `workbuddy-proxy-20261106.zip`（file_token：`boxrz3TdraTw6FbTynYlab8B55g`）
- [ ] 校验 MD5

```bash
# macOS
md5 -q workbuddy-proxy-20261106.zip
# Windows
certutil -hashfile workbuddy-proxy-20261106.zip MD5
```

期望值：`e4ead2120058f8821750c71ff9bbea1b`

- [ ] 解压到**仓库之外**的固定目录，避免误提交

```bash
mkdir -p ~/tools && cd ~/tools
unzip ~/Downloads/workbuddy-proxy-20261106.zip
cd workbuddy-openai-proxy
```

- [ ] 确认无需 `npm install`（零第三方依赖）

> 包内不含任何账号凭据，也不含 `config.json`；这些文件首次启动时自动生成。

---

## 3. 启动本地反代

- [ ] `node server.mjs`
- [ ] 记录启动日志里的 `API Key：sk-wb-xxxx...yyyy`
  - 日志只显示掩码，完整值打开刚生成的 `config.json` 查看；这是本机代理密钥，不是账号密码
- [ ] 浏览器打开 `http://127.0.0.1:8788/console`
- [ ] 保持终端开着（关掉即停止服务；后台常驻见附录 C）

启动日志示例：

```
控制台：http://127.0.0.1:8788/console
监听地址：http://127.0.0.1:8788
API Key：sk-wb-xxxx...yyyy
默认站点/模型：cn-cli / deepseek-v4-pro
```

---

## 4. 登录自己的账号

**控制台（推荐）**：控制台 →「账号登录」→ 对应站点卡片点「添加账号」→ 打开授权链接完成登录 → 回控制台点「我已完成授权」。

**命令行**：

```bash
node login.mjs --site cn-work      # 国内版 WorkBuddy（workbuddy.cn）
node login.mjs --site intl-work    # 国际版 WorkBuddy（workbuddy.ai）
node login.mjs --site intl-cli     # 国际版 CLI（codebuddy.ai）
node login.mjs --site cn-cli       # 国内版 CLI（copilot.tencent.com）
node login.mjs --list              # 查看各站点已登录账号
```

- [ ] 登录完成后**不需要重启服务**
- [ ] `node status.mjs` 查看各站点登录态与剩余积分

**国内版 WorkBuddy（`cn-work`）补充**

- [ ] `node ask.mjs cn-work/hy4free "只回复 OK"` 指定站点验证连通
- 模型名加 `cn-work/` 前缀可固定走国内站；不加前缀时，同名模型按「有可用账号 + 最低积分倍率」自动选站
- 国内站实测 16 个模型，其中 `hy4free`、`hy3` 为 `x0.00 credits`，不扣积分

---

## 5. 选默认模型与链路自测

- [ ] 控制台「模型与切换」→ 在想要的模型行点「设为默认」
  - 想做连通性测试可先选 `intl-work` 的 `deepseek-v4.1-flash`，但**会扣积分**
  - 试跑期建议直接用 `hy4free`（0 扣费）
- [ ] 客户端模型名填 `default` 可永远跟随控制台默认模型
- [ ] 也可直接填具体模型 ID，或用 `站点/模型` 强制指定站点（如 `intl-cli/claude-sonnet-4.6`）
- [ ] 端到端验证：

```bash
node ask.mjs            # 用默认模型问一句
node ask.mjs --list     # 列出当前可用模型
```

> `hy4free` 不在 `/v1/models` 目录里、控制台无法点选，但可直接作为 `--model` 调用。`deepseek-v4.1-flash` 会扣积分（实测 2.4 万输入 token 一次扣 `credit=0.09`），不要当免费模型。

---

## 6. 接入 Claude Code

### 6.1 临时会话（推荐先用这个）

```bash
claude --settings '{"env":{"ANTHROPIC_BASE_URL":"http://127.0.0.1:8788","ANTHROPIC_AUTH_TOKEN":"sk-wb-你的完整Key"}}' --model hy4free
```

- [ ] 一次性连通用 `-p` 验证：末尾加 `"只回复 OK"`，看到 `OK` 即全链路通
- [ ] `--settings` 只影响本次会话，方便随时切回官方账号

### 6.2 三要素与坑

| 要素 | 值 | 说明 |
|---|---|---|
| `ANTHROPIC_BASE_URL` | `http://127.0.0.1:8788` | **不带 `/v1`**，Claude Code 自己拼 `/v1/messages` |
| `ANTHROPIC_AUTH_TOKEN` | 你的本地 API Key | 发送 `Authorization: Bearer ...`；也可改用 `ANTHROPIC_API_KEY`（发送 `X-Api-Key`），**二选一，不要同时设置** |
| `--model` | `hy4free` / 具体模型 ID | **命令行传模型名就用它**；`ANTHROPIC_MODEL` 只作兜底，不替代 `--model` |

- [ ] 不要传 `claude-sonnet-*` 这类内置 Claude 模型名，上游不认识
- [ ] 别只靠 `ANTHROPIC_MODEL`：本机 `~/.claude/settings.json` 里的 `model` 或 `ANTHROPIC_DEFAULT_*_MODEL` 可能把它盖掉
- [ ] `cc` 只是部分人配的 shell 别名，文中统一用 `claude`

### 6.3 长期生效（可选，谨慎）

- [ ] 把同样的 `env` 块写进 `~/.claude/settings.json`
- ⚠️ 这会影响本机所有项目；试用阶段不建议

---

## 7. 验证

- [ ] 在 Claude Code 里问一句话，能正常回复
- [ ] 控制台「实时日志」出现 `POST /v1/messages` 和 `status=200`

---

## 8. 收尾

- [ ] Ctrl+C 退出 Claude Code；关掉终端或 `node stop.mjs` 停止服务
- [ ] 若要把整个目录拷给别人，先删 `config.json`、`auth.*.json`、`usage.json`、`.login-state.json`

---

## 9. 故障速查

| 现象 | 原因 | 处理 |
|---|---|---|
| 401 `invalid_api_key` | 密钥不对，或 `ANTHROPIC_AUTH_TOKEN` 被 CC Switch 注入的 `PROXY_MANAGED` 覆盖 | 核对本地 API Key；两个认证变量只留一个；直连时同时覆盖 Base URL 与 Token |
| 400 `model [...] service info not found` | `--model` 没传或传错；CC Switch 模型映射未全覆盖；把后台展示名当模型 ID | 用 `--model hy4free`；六项映射全填 `hy4free`；不要传 `claude-*` 内置名 |
| 400 `11128 request illegal` / `Illegal API invocation`、工具参数恒为空、用量页「使用端」显示 `-` | 用了上游原版代码或旧包 | 换成本文附件 zip（已内置全部修复），解压覆盖后重启 |
| prompt cache 命中率很低 | CC Switch 选了 Anthropic Messages，或用了每请求随机会话 ID 的旧包 | 改选 OpenAI Responses；换新包。换模型、`/compact`、改工具集本身也会重建缓存 |
| 启动报 `EADDRINUSE` | 8788 已有实例在跑 | `node status.mjs` 确认；`node stop.mjs` 停旧实例；或改 `config.json` 的 `port`（客户端 Base URL 跟着改） |
| `node ask.mjs` 报未登录 | 默认站点还是 `cn-cli`，而你只登了国际版 | 控制台切默认站点到 `intl-work`，或补登 `cn-cli` |
| 控制台打不开 | 服务没启动，或访问来源不是本机 | 先 `node server.mjs`；控制台只允许本机来源 |
| 改了 `config.json` 不生效 | 配置只在启动时读一次 | 重启服务（登录账号、控制台切默认模型不需要重启） |

---

## 10. 安全与隐私

- 附件包不含账号凭据；`config.json`、`auth.*.json`、`usage.json` 都是本机生成的，**不要发给别人、不要提交到仓库**
- 服务只绑定 `127.0.0.1`；**不要**改成 `0.0.0.0`，不要把 8788 映射到公网或局域网
- `apiKey` 只是本机代理密钥，与 WorkBuddy 账号密码无关；可随时替换并重启
- 第三方代理会持有你的登录态，介意可先用小号试

---

## 附录 A：站点与模型速查

| 站点键 | 站点 | 常用模型 |
|---|---|---|
| `intl-work` | workbuddy.ai | `auto`、`deepseek-v4.1-flash`、`glm-5.3`、`glm-5.2`、`glm-5.3-flash`、`hy4free` |
| `intl-cli` | codebuddy.ai | `claude-sonnet-4.6`、`claude-opus-4.6`、`gpt-5.5`、`gpt-5.4`、`gemini-3.1-pro`、`deepseek-v4.1-flash`、`glm-5.3`、`kimi-k3`、`hy3` 等 |
| `cn-cli` | copilot.tencent.com | 国内版 CLI，与 WorkBuddy 站点额度独立 |
| `cn-work` | workbuddy.cn | `hy4free`、`hy3`（均 0 扣费）、`glm-5.3`、`glm-5.3-flash`、`deepseek-v4.1-flash`、`deepseek-v4-pro`、`kimi-k3-1`、`minimax-m3.1-flash` 等 16 个 |

- 准确清单以 `node ask.mjs --list`、控制台「模型与切换」或 `GET /v1/models` 为准
- **UI 展示名 ≠ 协议层模型 ID**：`hy4-free` → `hy4free`，`deepseek-v4.1-flash-sg` → `deepseek-v4.1-flash`；另有收费线路 `hy4`、Web preview `hy4-preview`
- 同名模型跨站时按「有可用账号 + 最低积分倍率」自动选；要固定站点用 `站点/模型` 前缀，或在 `config.json` 的 `modelRoutes` 里钉死

---

## 附录 B：通过 CC Switch 接入（可选）

需要多 provider 热切换时，在 CC Switch 新增自定义 provider：

| 字段 | 值 |
|---|---|
| Category | Claude |
| Base URL | `http://127.0.0.1:8788` |
| API Key | 你的本地 API Key |
| Upstream Format | **OpenAI Responses** |

**必填：模型映射全部指向 `hy4free`，且每项勾选 1M**

| CC Switch 字段 | 值 | 1M |
|---|---|---|
| 默认模型 / `ANTHROPIC_MODEL` | `hy4free` | 勾选 |
| Sonnet / `ANTHROPIC_DEFAULT_SONNET_MODEL` | `hy4free` | 勾选 |
| Opus / `ANTHROPIC_DEFAULT_OPUS_MODEL` | `hy4free` | 勾选 |
| Fable / `ANTHROPIC_DEFAULT_FABLE_MODEL` | `hy4free` | 勾选 |
| Haiku / `ANTHROPIC_DEFAULT_HAIKU_MODEL` | `hy4free` | 勾选 |
| Subagent / `CLAUDE_CODE_SUBAGENT_MODEL` | `hy4free` | 勾选 |

- 上游格式选 **OpenAI Responses**，不要选 Anthropic Messages：后者的透传会改写 thinking 历史（`normalize_anthropic_tool_thinking_history`），破坏 prompt cache 前缀，表现为每轮 `cache_read_input_tokens = 0`
- 漏配任一项会报 400 `model [...] service info not found`；勾选 1M 后保存为 `hy4free[1M]`，新包已兼容该后缀
- CC Switch 会注入 `ANTHROPIC_BASE_URL=http://127.0.0.1:15721`、`ANTHROPIC_AUTH_TOKEN=PROXY_MANAGED`
  - 用 CC Switch：**不要**手动覆盖这两个值
  - 直连反代：**必须**同时覆盖这两个值，否则反代收到 `PROXY_MANAGED` 返回 401

---

## 附录 C：后台常驻（可选）

| 平台 | 后台启动 | 停止 |
|---|---|---|
| Windows | 双击 `start-hidden.vbs`（无窗口，日志写 `server.log`）；开机自启把快捷方式放进 `shell:startup` | `stop.cmd` |
| macOS | `nohup node server.mjs > server.log 2>&1 &`，或配置 launchd | `node stop.mjs` |
| Linux | 同 macOS，或配置 systemd --user | `node stop.mjs` |

---

## 附录 D：包内容

- 顶层目录 `workbuddy-openai-proxy/`，零第三方依赖，无需 `npm install`
- 核心：`server.mjs`、`src/*.mjs`；网页控制台 `console/`；登录 `login.mjs`；辅助脚本 `status.mjs` / `stop.mjs` / `ask.mjs`
- 自带 `docs/`（部署、客户端接入、排障）与 `test/`（`npm test`，Node 内置 test runner）
- 文件校验 MD5：`e4ead2120058f8821750c71ff9bbea1b`

---

## 附录 E：版本差异说明

本清单基于 **2026-11-06** 版文档。相对早期 2026-11-05 版的差异：

| 项 | 11-05 版 | 11-06 版（当前） |
|---|---|---|
| 附件 | `workbuddy-proxy-20261105.zip` | `workbuddy-proxy-20261106.zip` |
| MD5 | `864f4408be2652816074bc5966a51b92` | `e4ead2120058f8821750c71ff9bbea1b` |
| 站点 | 3 个 | 新增国内版 WorkBuddy `cn-work`（`workbuddy.cn`） |
| 免费模型 | `hy4free` | `hy4free` + `hy3`（国内站） |

> 文档明确要求：直接使用附件包，不要用上游原版代码或旧包，否则会出现 `400 11128 request illegal`、工具参数恒空、prompt cache 失效等问题。
