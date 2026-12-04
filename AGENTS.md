# AGENTS.md

本项目是面向桌面客户端 `gpq`（Electron 45 + Vue 3 + TypeScript）的 **Python 3.12+ / FastAPI** 后端服务，采用 **AI 驱动开发（AI-Driven Development + Harness Engineering）** 工程规范。

---

## 标准 Git Flow 分支管理规范（强制红线）

本仓库严格执行标准 **Git Flow**，**严禁乱建分支、严禁越级合并、严禁未经确认私自合并或推送**。

### 1. 分支体系与唯一合法流向

| 分支 | 检出源 | 合并目标 | 定位与保护规则 |
|---|---|---|---|
| `main` | — | — | **生产发布基线**；只接收来自 `release/*` 与 `hotfix/*` 的合并，并在合并节点打语义化 Tag（`vX.Y.Z`）。**严禁直接提交，严禁从 `develop` 或 `feature/*` 直接合入。** |
| `develop` | `main` | `release/*` | **日常集成主干**；只接收来自 `feature/*`、`bugfix/*`、`release/*`、`hotfix/*` 的合并。**严禁直接在 `develop` 上开发业务功能。** |
| `feature/<topic>` | `develop` | `develop` | 新功能或模块重构（如 `feature/scaffold`、`feature/auth-module`）；完成后合并回 `develop` 并删除源分支。 |
| `bugfix/<topic>` | `develop` | `develop` | 修复 `develop` 上尚未发布的缺陷；完成后合并回 `develop` 并删除源分支。 |
| `release/<vX.Y.Z>` | `develop` | `main` & `develop` | 发版准备分支（仅限版本号、变更日志、发版前 Bug 修复，禁止合入新特性）；发布时合并到 `main` 打 Tag，并反向合并回 `develop`。 |
| `hotfix/<vX.Y.Z>` | `main` | `main` & `develop` | 生产紧急修复；修复后合并到 `main` 打补丁 Tag，并同步合并回 `develop`（若存在活跃 `release/*` 则先合入该 `release/*`）。 |

### 2. 合并与提交硬性禁令（防乱合并）

1. **必须先确认再合并/推送**：AI Agent **严禁**未经用户明确同意擅自执行 `git merge`、`git rebase`（变更共享分支）、删除他人分支或 `git push`。
2. **严禁跨级合并**：禁止 `feature/* -> main`、禁止 `develop -> main`（必须走 `release/*`）、禁止将未通过验证的半成品分支合入 `develop`。
3. **保留拓扑历史**：合入 `develop` 与 `main` 统一使用 **`git merge --no-ff`**，保留清晰分支合入记录；严禁对 `main` / `develop` 执行 `git push --force` 或改写已共享历史。
4. **合并前强制门禁**：任何分支合入 `develop` 或 `main` 之前，必须完整运行 `./scripts/verify.sh` 且退出码为 `0`，并完成代码审查。
5. **隔离开发**：所有功能与修复任务优先使用 `git worktree` 从最新 `develop` 检出独立 `feature/<topic>` / `bugfix/<topic>` 分支开发，互不干扰。
6. **提交信息规范**：使用 Conventional Commits（`feat:`、`fix:`、`docs:`、`refactor:`、`test:`、`chore:`），禁止提交 `.env`、私钥、明文凭据或临时调试文件。

---

## 目录结构与职责边界

```text
├── docs/                       # 结构化上下文（先写规格与计划，再写代码）
│   ├── architecture/           # 系统架构、分层边界、API 加密协议与测试向量
│   ├── contracts/              # 导出的 openapi.json 契约快照（供前端生成 TS 类型）
│   ├── specs/                  # 功能设计规格（Superpowers brainstorming 产出）
│   ├── plans/                  # 实施计划（Superpowers writing-plans 产出）
│   ├── adr/                    # 架构决策记录（Architecture Decision Records）
│   └── guides/                 # 本地开发、迁移、运维 CLI 与部署指南
├── alembic/                    # 数据库迁移脚本（严禁在多 Worker 启动时并发迁移）
├── src/app/
│   ├── core/                   # 全局基础设施（config / database / redis / security / crypto_transport / logging / exceptions / rate_limit / models_registry）
│   ├── common/                 # 跨模块纯契约（BaseSchema / pagination / problem_details / types）
│   ├── modules/                # 垂直切片业务域（每域固定结构：router/schemas/models/repository/service/dependencies/exceptions/__init__）
│   │   ├── health/             # 黄金样板与 /healthz /readyz 探针
│   │   ├── auth/               # 注册、登录、Token 轮换/登出、改密、Admin 鉴权
│   │   ├── users/              # 用户基本资料管理与管理员启停
│   │   ├── credits/            # 次数余额账户、不可变流水、原子扣减与两阶段预冻结
│   │   ├── redeem/             # 高熵兑换码生成、批次管理与原子核销
│   │   └── crypto_payments/    # 多链配置、充值套餐、唯一金额下单、ChainWatcher 适配器与对账
│   ├── worker/                 # 独立异步 Worker（链上轮询、超时关单、超时预冻结释放）
│   ├── cli/                    # 本地高权限运维 CLI（含加密远程调用辅助模式）
│   └── main.py                 # 显式组装 App Factory、纯 ASGI 中间件、路由与异常处理器
├── scripts/                    # 工程自动化脚本（verify.sh / export_openapi.py / dump_routes.py）
└── tests/
    ├── unit/                   # 纯单元测试（毫秒级）
    ├── integration/            # 真实 PostgreSQL + Redis + 加密端到端集成测试
    └── contract/               # OpenAPI 快照一致性 + Schemathesis 模糊测试
```

---

## 架构、安全与编码红线

1. **严格单向分层与模块隔离**（由 `import-linter` 强校验）：
   - 模块内部仅允许单向依赖：`router -> service -> repository -> models`，禁止反向导入；
   - 禁止 `router` 直接操作 SQL/ORM Query；禁止 `schemas` 导入 `models`；
   - 业务域之间禁止直接导入对方内部文件，跨模块调用只能通过目标模块的 `__init__.py`（公共 Facade）。
2. **禁止停更库与反模式**（由 `ruff` 的 `FAST` / `ASYNC` / `TID251` 强校验）：
   - 禁用 `passlib`（改用 `pwdlib[argon2]`）、禁用 `python-jose`（改用 `PyJWT`）、禁用 `requests`（改用 `httpx.AsyncClient`）、禁用 `BaseHTTPMiddleware`（改用纯 ASGI 中间件）；
   - 禁止在 `async def` 中调用同步阻塞 I/O；SQLAlchemy 统一 `expire_on_commit=False` 且关联关系默认 `lazy="raise"`；
   - 所有路由显式声明返回值类型与 `Annotated` 依赖，输入 Schema 统一 `extra="forbid"`。
3. **安全与资金红线**：
   - 生产环境所有业务与 Admin HTTP 接口强制走应用层混合加密（X25519 + HKDF-SHA256 + AES-256-GCM + 防重放），敏感请求头（`Authorization`、`Idempotency-Key`、`X-Admin-Api-Key`）必须加密放入内层 `ct.headers`，白名单严格仅限 `/healthz` 与 `/readyz`；
   - 服务端与数据库严禁存储明文密码、明文兑换码、加密货币私钥或助记词；
   - 金额全程使用精确整数单位（`micros` / `BIGINT`），严禁使用 `float`；余额扣减、兑换码核销与链上入账必须使用数据库原子条件更新 + 唯一幂等键；加密货币订单过期/取消后的尾数必须遵守冷却期，严禁立即释放复用；
   - 修改 `crypto_networks`（收款地址/合约）、`unmatched_transfers` 人工补单、人工调账与重置密码仅开放本地 CLI，严禁暴露 HTTP 写接口。

---

## AI 协作工作流（Superpowers 驱动）

本项目配合 **Superpowers** 进行全流程研发协作，遵循以下标准闭环：

1. **需求探讨与设计（`brainstorming`）**：新功能或架构调整先与用户对话澄清并评审，确认后的设计规格落盘到 `docs/specs/YYYY-MM-DD-<topic>-design.md`。
2. **制定实施计划（`writing-plans`）**：编码前将设计拆解为小步可验证的实施计划，落盘到 `docs/plans/YYYY-MM-DD-<topic>.md`。
3. **隔离开发与 TDD（`using-git-worktrees` + `executing-plans` / `subagent-driven-development` + `test-driven-development`）**：从 `develop` 检出独立 `feature/<topic>` 或 `bugfix/<topic>` 分支（优先使用 worktree），严格先写失败测试再实现。
4. **系统化排障（`systematic-debugging`）**：遇 Bug 或测试失败先复现并定位根因，禁止盲目试错。
5. **重要选型落盘 ADR**：引入核心依赖或调整架构边界时，在 `docs/adr/` 记录决策背景与权衡。
6. **验收、审查与收尾（`verification-before-completion` + `requesting-code-review` + `finishing-a-development-branch`）**：声称完成前必须实际运行 `./scripts/verify.sh` 并以真实输出作为证据；合并前进行代码审查，并严格按上方 **Git Flow** 规则在用户确认后收尾分支。
