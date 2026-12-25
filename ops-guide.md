# 星河开发团队 - 运维手册（会话语柄锁问题）

> **更新日期**: 2026-09-14
> **适用范围**: Hermes 桌面端 + 多 Profile（机器人）协作场景

---

## 一、问题现象

某个机器人（如后端开发）在桌面端发消息后**一直不回复**，但：

- 模型 API 直连测试是通的
- 命令行 `hermes -p <bot> -z "..."` 能正常回复
- 只是桌面端里那个会话没反应

---

## 二、根因分析

### 2.1 本质：会话语柄（lease）被其他进程锁住

```
后端会话 20260910_182822_c2a1d0
        ↓
被 PID 94941（PM 的 serve 进程）的 lease 持有
        ↓
后端进程尝试接管 → Refused: already held by pid=94941
        ↓
消息进不去 → 机器人"不回复"
```

日志关键证据：

```
INFO hermes_cli.active_sessions: Refused active session <会话ID>: already held by pid=<PID> surface=desktop
```

### 2.2 为什么会发生

| 因素 | 说明 |
|------|------|
| 桌面端长驻进程 | 一个 serve 进程从开机跑到深夜（如 PM 进程跑了 21 小时） |
| 多会话共用进程 | 桌面端把多个机器人的会话都路由到同一进程 |
| lease 不释放 | 只要持有进程活着，lease 永不过期，Hermes 内置清理（Pruned stale lease）只对**已死进程**生效 |

### 2.3 伴随风险

- 巨型会话上下文（200K+ tokens）会叠加 30~60 秒延迟，更容易触发备用模型与超时
- 群聊场景下多个机器人会话挤在同一进程，锁风险更高

---

## 三、预防措施

### 3.1 每日操作习惯（最重要）

1. **用完即关**：切换/用完某个机器人后，关闭它的会话窗口，释放 lease
2. **不要长期悬挂**：不用的机器人会话及时关闭，别挂在后台
3. **每日重启**：当天结束时完全退出桌面端，让所有 lease 清空；第二天重新打开
4. **群聊节制**：群聊机器人会话上下文膨胀快，避免长期开启多机器人群聊

### 3.2 配置层面

- 每个机器人的 profile 独立配置 `providers`，默认/备用模型固定写在配置里
- 已关闭 `discover_models`，避免运行时动态覆盖模型列表
- 供应商名称避免使用会触发 Hermes 别名的名称（如 `claude` 会被当成 Anthropic，导致模型名 `glm-5.2` 被转成 `glm-5-2` 而 404）

### 3.3 hermes update 后必须重启（重要）

`hermes update` 只会更新代码文件，**不会自动重启正在运行的进程**。运行中的旧进程加载旧模块，轻则继续跑旧逻辑，重则报导入错误（如 `_is_provider_env_blocklisted`、`_codex_pool_route_base_url`）。

**每次执行 `hermes update` 后，必须执行：**

```bash
# 1. 重启全部 7 个机器人服务
for bot in orchestrator pm architect designer frontend backend qa; do
  launchctl bootout "gui/$(id -u)/ai.hermes.serve-$bot" > /dev/null 2>&1 || true
  launchctl load ~/Library/LaunchAgents/ai.hermes.serve-$bot.plist 2>&1 | grep -v "^$" || true
done

# 2. 重启 gateway
launchctl kickstart -k "gui/$(id -u)/ai.hermes.gateway-orchestrator" > /dev/null 2>&1 || true

# 3. 验证（以 /api/health 为准，不要只看日志残留端口）
for bot in orchestrator pm architect designer frontend backend qa; do
  port=$(grep "HERMES_BACKEND_READY" ~/.hermes/profiles/$bot/logs/serve.log | tail -1 | grep -oE "[0-9]+$")
  code=$(curl -s -o /dev/null -w "%{http_code}" --max-time 5 "http://127.0.0.1:$port/api/health")
  echo "$bot: 端口 $port health $code"
done
```

> **注意**：`launchctl kickstart -k` 在进程异常时可能挂起。更稳妥的做法是先 `bootout` 卸载、再 `load` 重新加载（KeepAlive 会自动拉起）。
>
> **端口判断**：日志里的 `serve.error.log listening ...` 可能是上一轮残留，`serve.log` 的 `HERMES_BACKEND_READY` 才是本轮；最终以 `/api/health` 返回 `{"ok":true}` 为准。

### 3.4 代码目录禁止放在慢速卷上（2026-12-25 事故）

**症状**：桌面端所有会话报 `WebSocket stalled: liveness probe failed (request timed out after 5s: gateway.ping)`，机器人全部无响应；服务进程存在但长时间不监听端口。

**根因**：hermes 代码目录（`~/.hermes/hermes-agent` 软链）指向 `/Volumes/hermes-state`，而它是位于 **exFAT 外置盘上的 sparsebundle 磁盘映像**。exFAT + sparsebundle 的**目录遍历性能极差**，hermes 启动时递归扫描目录直接卡死（实测 `ls hermes_cli` 都要 0.84s，全树遍历 180s 跑不完）。

**修复**：把代码目录整体搬到内置盘。

```bash
# 1. 停服务
~/projects/star-river-dev-team/start-team.sh stop

# 2. 复制到内置盘（顺序读很快，只有目录遍历慢）
ditto /Volumes/hermes-state/hermes-agent/ ~/hermes-agent-internal/

# 3. 切换软链
rm -f ~/.hermes/hermes-agent
ln -s ~/hermes-agent-internal ~/.hermes/hermes-agent

# 4. 把 7 个 plist 的 ProgramArguments / PYTHONPATH / VIRTUAL_ENV / WorkingDirectory
#    改成内置盘路径（见 3.5）
```

**验收**：`ls ~/.hermes/hermes-agent/hermes_cli` 应在 0.05s 内返回；进程启动到 `HERMES_BACKEND_READY` 应在 20s 内。

### 3.5 启动时禁止联网装插件（2026-12-25 事故）

**症状**：进程启动后 CPU 0%、长时间不监听端口（实测耗时 20 分钟）。

**根因**：`hermes_cli.default_plugins` 的启动前置检查会**联网下载/安装默认插件**，网络慢或被墙时无限阻塞在 `_ssl__SSLSocket_read`。

**修复**：所有 profile 配置里关闭惰性安装。

```yaml
security:
  allow_lazy_installs: false
```

**验收**：重启后进程从启动到 `HERMES_BACKEND_READY` 应 ≤ 20s（实测 13s）。

### 3.6 launchd plist 关键字段（排障必备）

`~/.hermes/hermes-agent` 是软链时，plist 必须显式指定真实路径，否则模块找不到：

```xml
<key>ProgramArguments</key>
<array>
  <string>/Users/<你>/hermes-agent-internal/venv/bin/python</string>
  <string>-m</string><string>hermes_cli.stderr_timestamp</string>
  <string>--error-log</string><string>.../logs/serve.error.log</string>
  <string>--</string>
  <string>/Users/<你>/hermes-agent-internal/venv/bin/python</string>
  <string>-m</string><string>hermes_cli.main</string>
  <string>--profile</string><string>pm</string>
  <string>serve</string><string>--host</string><string>127.0.0.1</string>
  <string>--port</string><string>0</string>
  <string>--isolated</string>
</array>
<key>WorkingDirectory</key><string>/Users/<你>/hermes-agent-internal</string>
<key>EnvironmentVariables</key>
<dict>
  <key>PYTHONPATH</key><string>/Users/<你>/hermes-agent-internal</string>
  <key>VIRTUAL_ENV</key><string>/Users/<你>/hermes-agent-internal/venv</string>
  <key>HERMES_HOME</key><string>/Users/<你>/.hermes/profiles/pm</string>
</dict>
<key>StandardInPath</key><string>/dev/null</string>
```

- `--isolated`：绕开机器的 dashboard 复用，避免所有 profile 卡在等待一个不响应的 dashboard
- `PYTHONPATH`：软链场景下必须显式给，否则报 `No module named 'hermes_cli'`
- `StandardInPath=/dev/null`：避免包装器阻塞在读 stdin

---

## 四、故障处理流程

### 情况 A：某机器人不回复（无报错）

```bash
# 1. 查看进程
ps aux | grep "profile <机器人>" | grep -v grep

# 2. 查看是否有 lease 冲突日志
grep -E "Refused active session|Preserving session|live owner" \
  ~/.hermes/profiles/<机器人>/logs/agent.log | tail -10

# 3. 令机器人进程重启（强制释放旧 lease）
pkill -f "profile <机器人> serve"

# 4. 桌面端关闭该机器人的旧会话窗口，新建对话
```

### 情况 B：重启后仍不回复

```bash
# 1. 检查是否还有"幽灵"进程占用
ps aux | grep hermes_cli.main | grep -v grep

# 2. 确认模型可用（直连测试）
source ~/.hermes/profiles/<机器人>/.env
curl -s -X POST "<base_url>/v1/chat/completions" \
  -H "Authorization: Bearer $<KEY_ENV>" \
  -H "Content-Type: application/json" \
  -d '{"model":"<默认模型>","messages":[{"role":"user","content":"回复OK"}],"max_tokens":10}'

# 3. 若进程健康但仍有锁，清理 lease
hermes sessions list   # 找到卡住的会话
# 在桌面端删除该会话，或 hermes -p <机器人> chat 新建会话
```

### 情况 C：响应极慢（30~60 秒以上）

大概率是**巨型会话上下文**（100K+ tokens）：

```bash
# 确认上下文大小
grep "conversation_loop" ~/.hermes/profiles/<机器人>/logs/agent.log | tail -3
# 若 in= 字段为 6-7 位数以上，会话确实过大
```

解决：归档/删除巨型会话，或新建对话。

---

## 五、快速验证命令

| 目的 | 命令 |
|------|------|
| 测试模型是否通 | `hermes -p <机器人> -z "请只回复两个字：收到"` |
| 查看进程 | `ps aux \| grep "profile <机器人>" \| grep -v grep` |
| 查看日志 | `tail -30 ~/.hermes/profiles/<机器人>/logs/agent.log` |
| 查看错误 | `tail -20 ~/.hermes/profiles/<机器人>/logs/errors.log` |
| 查看会话 | `hermes sessions list` |

---

## 六、常见问答

**Q1：为什么模型直连能通，桌面端却不回？**
A：模型层通的，问题是会话 lease 被其他进程锁住，消息进不到模型调用环节。

**Q2：Hermes 不是会自动清理 stale lease 吗？**
A：会，但只清理**持有进程已死**的 lease。只要持有进程活着（哪怕闲置 20 小时），lease 就不会被清理。

**Q3：为什么供应商/模型升级后总会变样？**
A：主要是三个原因：① Hermes 更新触发配置迁移重写；② `discover_models: true` 依赖供应商动态列表；③ 供应商名称触发 Hermes 别名规范化。预防：写死 providers、关闭 discover_models、避免触发别名的命名。