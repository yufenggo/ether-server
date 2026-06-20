# ether-server（后端）

ether 项目的后端服务（Go）。**本仓库除本 README 外即代码**；详细设计、方案、契约等
文档统一在 `ether-docs`。

## 技术栈

| 类别 | 选型 |
|---|---|
| 语言 | **Go 1.25**（宿主机 go1.25.5；基础框架 gale 以 go 1.22 编写，向上兼容） |
| 基础框架 | **gale**（内部私有框架，基于 gin 封装；门面包 `github.com/yufenggo/gale`，业务侧用 `gale.*`） |
| HTTP | gin（经 gale 封装；仅 HTTP/1.1+2 + JSON，**不含** gRPC / WebSocket / SSE） |
| 数据库 | PostgreSQL（经 gale 的 gorm 封装，单库；软删除、事务上下文传播） |
| 缓存 | Redis（经 gale 的 go-redis 封装；含分布式锁 redislock） |
| 消息队列 | NATS + JetStream（经 gale 的 watermill-nats 封装） |
| 其它（gale 内置） | 配置 viper、日志 zap、鉴权 JWT、校验 validator、限流、健康检查、i18n、定时任务 |

> gale 的具体用法以其**自带文档**为准（`docs/guides/usage-guide.md`、`framework-introduction.md`、
> `business-component-integration.md`）；本仓不复制其内容。

## 私有依赖 gale（重要 · 安全红线）

- gale 是**私有库**：`git@github-p:yufenggo/gale.git`，Go 模块路径 `github.com/yufenggo/gale`。
- **以 Go module 依赖方式消费**（go.mod `require`），**不把 gale 源码提交进本仓**。
- 本地 / CI 构建前提（缺一则 `go mod download` 失败、无法编译）：
  - `GOPRIVATE` 包含 `github.com/yufenggo`（宿主机已配置）。
  - 具备私有库拉取凭据，并让 git 用 SSH 取该模块，例如：
    `git config --global url."git@github-p:yufenggo/".insteadOf "https://github.com/yufenggo/"`
    （`github-p` 为 `~/.ssh/config` 中指向 github.com 的私有账号别名）。
- **CI/CD**：构建机必须具备 gale 拉取权限（deploy key / 机器账号）。**即使拿到 server 源码，
  无 gale 授权也无法编译运行**。
- 🚫 **禁止泄漏 gale 源码**：不提交、不粘贴进文档 / issue / PR / 对外渠道。

## 构建产物

- 编译输出到 `./bin/`，**一应用一二进制**：`go build -o bin/ether-server ./...`（入口按实际 `cmd/` 调整）。
- `bin/` 已加入 `.gitignore`（见全局约束第 7、8 节）。

## 文档索引

- **文档总索引** → [../ether-docs/README.md](../ether-docs/README.md)
- 能力规格见 `ether-docs/specs/`、接口契约见 `ether-docs/contracts/openapi/`、
  架构与决策见 `ether-docs/architecture/`（后端框架选型见 ADR-0002）。
- 新功能 / 改动请先在 `ether-docs/changes/` 出方案（spec-first）。
