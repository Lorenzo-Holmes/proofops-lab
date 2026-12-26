# ProofOps

**A local incident-response simulator with human approval, independent verification and rollback.**

Run two reproducible incidents from a browser. Follow the evidence, inspect a proposed repair and decide whether to approve it. The dashboard shows why one repair succeeds and the other rolls back. All monitoring, repository and deployment actions use built-in fixtures. No production credentials are required.

## 本地体验

使用 Python 3.11 或更新版本。在仓库根目录运行以下命令，无需安装第三方 Python 包。

```bash
python app.py
```

打开 [本地指挥台](http://127.0.0.1:8787/)，选择场景并点击“创建事件”和“自动运行”。系统到达审批节点时会暂停。使用演示代号审批即可，不需要输入真实个人信息。

| 场景 | 体验重点 | 预期终态 |
| --- | --- | --- |
| 优惠券空值发布回归 | 确认修复后，独立复核业务指标 | `resolved` |
| 库存超时级联与错误修复 | 复核未通过，查看回滚原因 | `rolled_back` |

也可以直接打开 [web/index.html](web/index.html) 体验浏览器端演示。静态模式使用浏览器本地存储。需要 REST API 或 MCP 时请启动 Python 服务。

[架构说明](docs/ARCHITECTURE.md) · [演示步骤](docs/DEMO_SCRIPT.md) · [安全边界](docs/SECURITY.md)

## 已实现能力

- 六个不同职能 Agent 的 Identity、能力和安全边界。
- 两条完整演示分支：成功恢复、验证失败后回滚。
- 写操作前的人工审批状态；审批和驳回均进入审计链。
- 八个版本化 Skill 契约及 AgentTeams 分发目录。
- 每个事件使用 SHA-256 前向哈希链记录 Trace、Agent、Skill、证据和指标。
- JSON 文件原子持久化、REST API、响应式指挥台和零依赖 HTTP 服务。
- MCP `tools/list` / `tools/call`、2026-07-28 `server/discover` 以及旧版 `initialize` 兼容。
- AgentTeams v1.2.x `Manager`、`Worker`、`Team`、`Human` CRD 示例。

## 系统结构

```text
Browser Console
      │ REST
      ▼
ProofOps HTTP Server ────── /mcp JSON-RPC ────── AgentTeams / MCP Client
      │
      ├── Domain Engine + State Machine
      ├── Agent / Skill Catalog
      ├── Fixture Tool Gateway
      ├── Independent Verifier
      └── JSON Incident Store + Audit Hash Chain
```

目录说明：

```text
agentteams/              AgentTeams CRD清单与Skill索引
mcp-servers/proofops/    MCP服务元数据
skills/                  8个可分发Skill包
src/proofops/            领域引擎、API、MCP、存储和服务器
web/                     浏览器演示界面
tests/                   领域、API、MCP、HTTP、安全与前端契约测试
docs/                    架构、演示和安全说明
scripts/                 启动、测试及Skill导出脚本
work/data/               本地运行数据；默认不纳入版本库
```

## REST API

| 方法 | 路径 | 作用 |
|---|---|---|
| `GET` | `/api/scenarios` | 列出故障样本 |
| `POST` | `/api/incidents` | 创建事件 |
| `GET` | `/api/incidents` | 读取事件队列 |
| `GET` | `/api/incidents/{id}` | 读取事件详情 |
| `POST` | `/api/incidents/{id}/advance` | 推进一步 |
| `POST` | `/api/incidents/{id}/approve` | 记录人工批准 |
| `POST` | `/api/incidents/{id}/reject` | 驳回计划 |
| `GET` | `/api/incidents/{id}/audit` | 校验并读取审计链 |
| `GET` | `/api/metrics` | 读取聚合指标 |

## MCP调用示例

```powershell
$body = @{
  jsonrpc = "2.0"
  id = 1
  method = "tools/list"
  params = @{}
} | ConvertTo-Json

Invoke-RestMethod `
  -Uri http://127.0.0.1:8787/mcp `
  -Method Post `
  -ContentType "application/json" `
  -Body $body
```

写入型工具带有 `readOnlyHint=false` 和 `destructiveHint=true`；MCP宿主应在调用前显示人工确认。ProofOps自身仍在 `awaiting_approval` 状态阻断未批准执行。

## AgentTeams接入

`agentteams/proofops-team.yaml` 使用 `agentteams.io/v1beta1`，包含1个Manager、6个Worker、1个Team和1个Human资源。

1. 安装并启动 AgentTeams v1.2.x。
2. 将清单中的 `MODEL_NAME`、`HOST`、`PORT` 替换为本地配置；容器访问宿主机时，`HOST`不能填写容器自身的`127.0.0.1`。
3. 将 `skills/` 中的包交付到对应Worker，或发布到团队使用的Skill注册表。
4. 用AgentTeams CLI应用清单：

```powershell
agt apply -f agentteams/proofops-team.yaml
```

5. 在Gateway按Worker配置MCP工具白名单；证据、诊断和修复Agent不应获得审批或执行权限。

## 测试

```powershell
$env:PYTHONPATH = "src"
$env:PYTHONDONTWRITEBYTECODE = "1"
python -m unittest discover -s tests -v
node --check web/app.js
node --check web/demo-api.js
node tests/demo_api_runtime_test.js
```

`scripts/test.ps1`封装了同一组检查。

## 真实与模拟边界

- 已真实实现：状态机、审批、持久化、审计哈希、API、MCP协议适配、前端交互和自动测试。
- 当前模拟：Prometheus、OpenTelemetry、Git、CI及Deployment调用返回可重复的内置证据。
- 下一阶段：以真实MCP适配器替换Fixture Tool Gateway，并增加 OpenTelemetry 导出与故障评估样例。

## 开源

本项目使用 Apache-2.0 许可证，见 `LICENSE`。第三方运行依赖为零；AgentTeams属于可选外部集成，不随本仓库分发。

