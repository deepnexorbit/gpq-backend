# GPQ Backend 架构与技术选型设计文档

- **日期**：2026-12-04
- **状态**：待审阅（Draft）
- **目标仓库**：`/Users/vision/workspace/ai/gpq-backend`
- **对应客户端**：`/Users/vision/workspace/ai/gpq`（Electron 45 + Vue 3 + TypeScript，面向 Windows 10/11）

---

## 1. 背景与目标（Intent & Why）

为桌面端应用 `gpq` 构建一套高安全、可扩展、面向 AI Agent 驱动开发（Harness Engineering）的 FastAPI 后端基础架构。首期（Phase 1）先夯实核心基础域与全链路安全底座：

1. **用户管理与鉴权**：注册、登录、令牌刷新/登出、修改密码、基本资料管理与账号启停。
2. **高安全次数账本与双渠道充值**：
   - 防猜测/防脱库的兑换码批量生成、作废与原子核销；
   - 可扩展多网络加密货币转账充值（自有公开收款地址 + 唯一小数金额匹配 + 独立异步链上监听 Worker），首期落地指定 USDT 网络并保留统一多链扩展接口。
3. **API 应用层加密与防抓包**：业务请求与响应（含敏感请求头与业务载荷）不在网络中以明文 JSON 暴露，叠加时间戳与 Nonce 防重放，显著抬高常规抓包与复放调用门槛；同时所有核心安全防线（鉴权、核销、入账、扣费）完全由服务端强校验兜底。

---

## 2. 目标、非目标与反目标

### 目标（Goals）
- 完整用户账号体系：注册、登录、Access + Refresh Token 轮换会话、修改密码全设备失效、基本资料读写。
- 强一致次数账本：余额查询、不可变幂等流水、原子扣减、以及支持**部分实扣（Partial Commit）**的两阶段扣费（`reserve -> commit / release`），杜绝并发双花和负余额，并为未来服务端核心业务预留直连入口。
- 高安全性兑换码：128-bit 密码学随机熵 + `HMAC-SHA256` 哈希落库（库内无明文）+ 双维度防爆破限流 + 数据库单条原子核销。
- 可扩展多网络加密货币收款：统一 `ChainWatcher` 协议抽象链上监控，首期内置 **USDT-TRC20** 与通用 **EVM 适配器（先启用 USDT-BEP20）**，服务端零私钥托管，带尾数冷却防串单与统一交易级幂等防重入账。
- 无状态应用层混合加密传输（X25519 + HKDF-SHA256 + AES-256-GCM + AAD + Timestamp/Nonce 防重放），连同敏感请求头（`Authorization`、`Idempotency-Key`、`X-Admin-Api-Key`）一起加密，兼容 Electron 主进程使用 Node.js 24 内置 `node:crypto` 零原生依赖接入。
- 与前端 `gpq` 同构的 AI Agent 研发护栏：`AGENTS.md`、`docs/{specs,plans,adr,architecture,guides,contracts}`、垂直切片目录、`ruff (FAST/ASYNC/TID251/C901)`、`pyright (strict)`、`import-linter`、`Schemathesis`、单一验收脚本 `scripts/verify.sh` 与 OpenAPI 契约导出。

### 非目标（Non-Goals，首期不做）
- 不构建 Web 可视化后台管理界面（运维操作按风险分级分别由 Admin HTTP API 与本地 CLI 承担）。
- 不托管用户或商户私钥、不做 HD 钱包多地址自动归集、不支持提现与法币支付（微信/支付宝/Stripe）。
- 首期注册不接第三方邮箱/短信验证码（数据表预留 `email_verified_at` 字段供后续接入）。
- 首期不对外暴露客户端可自报扣费金额的消费 HTTP 接口（见第 7.2 节说明）。
- 不拆微服务、不做多地域多活架构。

### 反目标（Anti-Goals，触碰即视为失败）
- 生产环境业务接口以明文 JSON 或明文 `Authorization` 请求头暴露，或允许抓包直接重放请求。
- 并发请求把用户次数扣成负数、同一兑换码被多次核销、或同一笔链上交易（无论自动还是人工补单）被重复入账。
- 过期/取消的加密货币订单尾数立刻被复用导致延迟到账跨用户错配（串单）。
- 数据库或日志出现明文密码、明文兑换码、私钥或敏感 Token。
- 通过 HTTP API 篡改商户加密货币收款地址或合约地址。
- 业务模块跨层直连（路由直接写 SQL、跨模块直连对方 ORM/Repository）或引入停更/反模式库（`passlib`、`python-jose`、`requests`、`BaseHTTPMiddleware`）。

---

## 3. 约束条件（Constraints）

- **客户端约束**：前端为 `gpq`（Electron 45 + Vue 3 + TS，Windows 10/11 优先），所有后端 HTTP 请求与加解密统一收口于 Electron 主进程（Node.js 24 原生 `node:crypto`），禁止引入需要 Windows C++ 编译工具链的加密依赖。
- **安全边界认知**：本地桌面端存在被深度逆向的理论可能；应用层加密负责显著抬高抓包与刷接口门槛，而鉴权、核销、入账、扣费等最终防线必须完全在服务端执行。
- **零私钥原则**：后端代码、环境变量与数据库严禁存放任何加密钱包私钥或助记词，仅保存公开收款地址与只读 RPC/API 凭据。
- **工程协作与分支管理**：遵循与前端一致的 Superpowers 文档结构与验证闭环，支持多 `git worktree` 并行开发及独立测试数据库隔离；分支管理严格执行标准 **Git Flow**（`main` 仅作生产发布基线、`develop` 为日常集成主干、业务开发统一从 `develop` 检出 `feature/*` / `bugfix/*`、发布走 `release/*`、紧急修复走 `hotfix/*`，统一 `--no-ff` 且严禁未经确认私自合并或跨级合并，细则已固化于仓库根目录 `AGENTS.md`）。

---

## 4. 候选架构方案对比（Approaches）

| 方案 | 架构形态 | 核心权衡 | 结论 |
|---|---|---|---|
| **方案 A（已选定）** | 模块化单体 + PostgreSQL + Redis + 独立异步 Worker | 相比纯 PG 多一个 Redis 与一个 Worker 进程（Docker Compose 一键编排成本极低）；一次性解决跨 Worker 防重放、限流、尾数冷却锁、链上轮询解耦，单仓高内聚极适合 AI Agent 协作，无中后期重构债。 | **采纳** |
| **方案 B** | 极简单库单体（FastAPI + PostgreSQL，无 Redis / 进程内轮询） | 容器最少；但高频防重放与限流全压在数据库，多 API Worker 下进程内链上轮询与选主易踩坑。 | 放弃 |
| **方案 C** | 独立网关 + 账号/支付/账本多微服务拆分 | 适合大团队高并发，但对当前阶段明显过度设计，大幅放大多仓联调、部署复杂度和 AI Agent 上下文割裂。 | 放弃 |

---

## 5. 技术栈与 AI 护栏配置

| 维度 | 选型 | 关键约定 |
|---|---|---|
| Python & 包管理 | Python 3.12+, `uv` | `pyproject.toml` + `uv.lock`，不使用 `requirements.txt` |
| Web / 校验 / 配置 | FastAPI, Pydantic v2, `pydantic-settings` | App Factory + `lifespan`；`Annotated` 依赖注入；输入 Schema `extra="forbid"`；敏感配置用 `SecretStr` |
| 数据库与迁移 | PostgreSQL 16+, SQLAlchemy 2.0 (async), `asyncpg`, Alembic | `expire_on_commit=False`；关联关系默认 `lazy="raise"`；统一 `MetaData(naming_convention=...)` |
| 缓存与锁 | Redis 7+, `redis.asyncio` | Nonce 防重放、防爆破限流、唯一金额尾数冷却租约、`token_version` 短缓存 |
| 异步后台 Worker | 独立异步进程 (`src/app/worker/main.py`) | 纯 `asyncio` 调度 + 优雅停机，负责链上轮询、超时关单、超时预冻结释放；任务函数与调度解耦，未来按需可平滑迁至 TaskIQ（*设计者决策*） |
| 密码学与鉴权 | `pwdlib[argon2]`, `PyJWT`, `cryptography` | 通过 Ruff `TID251` 禁止 `passlib`、`python-jose`、`requests`、`BaseHTTPMiddleware` |
| 可观测与错误 | `structlog` (JSON), RFC 9457 `ProblemDetails` | 统一返回 `application/problem+json`（含 `error_code` 与 `request_id`）；生产不泄漏堆栈，日志严格脱敏 |
| AI 静态护栏与测试 | `ruff (FAST/ASYNC/TID251/S/C901)`, `pyright (strict)`, `import-linter`, `pytest`, `httpx (ASGITransport)`, `Schemathesis` | 唯一验收入口 `scripts/verify.sh`（`--fast` / 全量两档）；`scripts/export_openapi.py` 维护 `docs/contracts/openapi.json` 供前端生成 TS 类型 |

---

## 6. 仓库目录与模块边界

```text
gpq-backend/
├── AGENTS.md                   # 精简操作契约（≤100行）：目录红线、验收命令、Superpowers 闭环
├── alembic/                    # 数据库迁移脚本
├── docs/                       # 与前端 gpq 对称的结构化上下文
│   ├── adr/                    # 架构决策记录
│   ├── architecture/           # 分层规范、加密协议规范与测试向量
│   ├── contracts/              # 导出的 openapi.json 契约快照
│   ├── guides/                 # 本地启动、迁移、运维 CLI 与排障指南
│   ├── plans/                  # 实施计划
│   └── specs/                  # 设计规格文档
├── scripts/
│   ├── verify.sh               # Agent 唯一完成门禁（--fast / 全量）
│   ├── export_openapi.py       # 导出并校验 OpenAPI 快照
│   └── dump_routes.py          # 输出路由/权限摘要辅助排障
├── src/app/
│   ├── core/                   # 基础设施：config, database, redis, security, crypto_transport, logging, exceptions, rate_limit, models_registry
│   ├── common/                 # 跨模块纯契约：BaseSchema, pagination, problem_details, types
│   ├── modules/                # 垂直切片（每模块固定文件：router/schemas/models/repository/service/dependencies/exceptions/__init__）
│   │   ├── health/             # 黄金样板与 /healthz /readyz 探针
│   │   ├── auth/               # 注册、登录、Token 刷新/登出、改密、Admin 鉴权
│   │   ├── users/              # 基本资料读取与更新、管理员账号查询/启停
│   │   ├── credits/            # 余额账户、不可变流水、原子扣减、两阶段预冻结/部分确认/释放
│   │   ├── redeem/             # 兑换码批次生成/查询/作废、用户原子核销
│   │   └── crypto_payments/    # 多链配置、充值套餐、唯一金额下单、取消、ChainWatcher 适配器与对账
│   ├── worker/                 # 独立异步 Worker 进程入口与定时任务调度
│   ├── cli/                    # 本地高权限运维 CLI（含加密远程调用辅助工具）
│   └── main.py                 # 显式组装 App Factory、纯 ASGI 中间件、路由与异常处理器
├── tests/
│   ├── unit/                   # 毫秒级纯单测
│   ├── integration/            # 真实 PostgreSQL + Redis + 加密端到端集成测试
│   └── contract/               # OpenAPI 快照校验 + Schemathesis 模糊测试
├── Dockerfile
├── docker-compose.yml
├── .env.example
└── pyproject.toml
```

### 机械化架构边界（由 `import-linter` + `ruff` 强制执行）
1. **单向分层**：`modules.*.router -> modules.*.service -> modules.*.repository -> modules.*.models`，严禁反向导入；严禁 `router` 直接拼装 SQL/ORM 查询；严禁 `schemas` 导入 `models`。
2. **垂直切片隔离**：`auth`、`users`、`redeem`、`crypto_payments` 彼此独立；跨模块协作仅允许导入目标模块的 `__init__.py`（公共 Facade），例如 `redeem` 与 `crypto_payments` 仅能调用 `app.modules.credits` 公共接口在同一事务 `AsyncSession` 内入账。
3. **显式注册，零魔法**：所有路由在 `main.py` 显式挂载；所有 ORM 模型在 `core/models_registry.py` 显式导出供 Alembic 发现；所有链上适配器在 `WatcherRegistry` 显式注册。

---

## 7. 核心模块与安全设计

### 7.1 用户管理与鉴权（`auth` & `users`）

- **数据表**：
  - `users`：`id (UUID PK)`、`email (lowercase UNIQUE)`、`username (UNIQUE)`、`password_hash`、`role ('user'|'admin')`、`status ('active'|'disabled')`、`token_version (INT NOT NULL DEFAULT 1)`、`nickname`、`avatar_url`、`bio`、`locale`、`timezone`、`profile_extra (JSONB DEFAULT '{}')`、`email_verified_at (nullable)`、`created_at`、`updated_at`。
  - `refresh_tokens`：`id (UUID PK)`、`user_id (FK)`、`family_id (UUID)`、`token_hash (CHAR(64) UNIQUE)`、`device_info (JSONB)`、`expires_at`、`revoked_at (nullable)`、`replaced_by_id (nullable)`、`created_at`。
- **核心流程**：
  - **注册**（*设计者决策*：`email + username + password`，不强依赖发信验证码）：规范化小写 `email`，校验唯一性，`pwdlib[argon2]` 哈希密码，同事务创建 `credit_accounts (balance=0, frozen_balance=0)`。
  - **登录**：支持 `email` 或 `username` + 密码，接入 Redis IP + 账号双维度防爆破限流；签发短期 **Access JWT**（15 分钟，含 `sub`, `jti`, `role`, `ver`）与长期 **Refresh Token**（30 天，高熵随机串，库内仅存 SHA-256 哈希）。
  - **令牌刷新（Rotation + Reuse Detection）**：刷新时旧 Refresh 标记 `revoked_at` 并绑定 `replaced_by_id`；若已被吊销的 Refresh 再次提交，判定疑似泄漏并立即吊销整个 `family_id`。
  - **修改密码 / 禁用账号**：改密需校验旧密码，更新 `password_hash` 后同步 `token_version += 1`、吊销该用户所有未过期 Refresh Token 并清除 Redis 中的 `token_version` 缓存，立即踢掉旧会话。
  - **用户资料**：提供 `GET/PATCH /api/v1/users/me` 读写 `nickname`、`avatar_url`、`bio`、`locale`、`timezone` 等资料字段（显式白名单，禁止通过资料接口修改 `role`/`status`/`password_hash`）。

### 7.2 次数账本与安全扣费（`credits`）

- **Phase 1 对外接口边界**（*设计者决策*）：
  - 为守住“防客户端绕过或自报扣费”的安全红线，**Phase 1 对普通用户仅暴露只读 HTTP 接口**：`GET /api/v1/credits/balance`（当前余额与冻结余额）与 `GET /api/v1/credits/ledger`（分页流水）。
  - `topup`、`consume`、`reserve`、`commit`（含部分实扣）、`release` 作为 **`app.modules.credits` 内部 Python Facade** 实现并配备完整并发集成测试，供 `redeem`、`crypto_payments` 以及后续落到服务端的具体消费业务模块直接在同一事务内调用。
- **数据表**：
  - `credit_accounts`：`user_id (PK, FK -> users.id)`、`balance (BIGINT NOT NULL DEFAULT 0 CHECK (balance >= 0))`、`frozen_balance (BIGINT NOT NULL DEFAULT 0 CHECK (frozen_balance >= 0))`、`updated_at`。
  - `credit_ledger`（Append-Only 不可变流水）：`id (UUID PK)`、`user_id (FK)`、`delta (BIGINT NOT NULL)`、`balance_after (BIGINT NOT NULL)`、`entry_type`（`redeem_topup` / `crypto_topup` / `consume` / `reserve` / `reserve_commit` / `reserve_release` / `admin_adjust`）、`ref_type`、`ref_id`、`idempotency_key (VARCHAR(128) UNIQUE NOT NULL)`、`metadata (JSONB DEFAULT '{}')`、`created_at`。
  - `credit_reservations`：`id (UUID PK)`、`user_id (FK)`、`amount (BIGINT NOT NULL CHECK (amount > 0))`、`committed_amount (BIGINT NULL CHECK (committed_amount IS NULL OR (committed_amount >= 0 AND committed_amount <= amount)))`、`status ('pending'|'committed'|'released'|'expired')`、`idempotency_key (VARCHAR(128) UNIQUE NOT NULL)`、`expires_at`、`created_at`、`resolved_at (nullable)`。
- **原子性与两阶段语义**（*设计者决策：支持部分实扣*）：
  - **入账 `topup`**：先按 `idempotency_key` 幂等判重，再原子 `balance += amount` 并写流水。
  - **直接原子扣减 `consume`**：事务内单条原子条件更新 `UPDATE credit_accounts SET balance = balance - :cost WHERE user_id = :uid AND balance >= :cost RETURNING balance`，防并发扣负；余额不足抛出领域异常（映射为 `402 Payment Required` / `insufficient_credits`）。
  - **两阶段扣费 `reserve -> commit / release`**：
    - `reserve`：原子扣除 `balance`、增加 `frozen_balance`，写入 `pending` 预冻结单（默认 10 分钟过期）；
    - `commit(reservation_id, actual_amount=None)`：默认按全额 `amount` 结算，也支持传入 `0 <= actual_amount <= amount` 做**部分实扣**——原子扣减 `frozen_balance -= amount`，将差额 `amount - actual_amount` 退回 `balance`，更新 `committed_amount` 并将状态置为 `committed`；
    - `release` / 独立 Worker 过期扫描：对 `pending` 且超时或取消的预冻结单，原子归还 `frozen_balance` 至 `balance`，写回退流水。

### 7.3 防破解兑换码（`redeem`）

- **编码与存储安全**：
  - 使用 `secrets.token_bytes(16)` 生成 128-bit 加密级随机字节，编码为 **Crockford Base32**（去除易混淆字符 `0/O/1/I/L`），格式化为可读分段 `GPQ-XXXX-XXXX-XXXX-XXXX-XXXX-XX`，码内不携带任何可逆业务含义。
  - 核销前先标准化（去空格/连字符、转大写、兼容映射易错字符），再计算 `code_hash = HMAC-SHA256(REDEEM_PEPPER_SECRET, normalized_code)`。
  - 数据库**严禁存明文兑换码**，仅保存 `code_hash`（唯一索引）与脱敏提示 `code_hint`（仅前 4 + 后 4 字符用于管理排查）；明文仅在管理员批量生成时一次性返回/输出，服务端日志严禁打印明文码。
- **数据表**：
  - `redeem_batches`：`id (UUID PK)`、`name`、`credits_per_code (BIGINT CHECK (> 0))`、`total_count (INT)`、`expires_at (nullable)`、`created_by`、`note`、`created_at`。
  - `redeem_codes`：`id (UUID PK)`、`batch_id (FK)`、`code_hash (CHAR(64) UNIQUE NOT NULL)`、`code_hint (VARCHAR(16))`、`credits (BIGINT CHECK (> 0))`、`status ('active'|'redeemed'|'revoked')`、`expires_at (nullable)`、`redeemed_by (FK nullable)`、`redeemed_at (nullable)`、`created_at`。
- **原子核销与防爆破**：
  - Redis 双维度限流（按 IP + 按 `user_id`；连续失败触发递增冷却封禁）。
  - 单条原子更新：`UPDATE redeem_codes SET status='redeemed', redeemed_by=:uid, redeemed_at=now() WHERE code_hash=:hash AND status='active' AND (expires_at IS NULL OR expires_at > now()) RETURNING id, credits`；仅影响 1 行时同事务调用 `credits.topup(idempotency_key=f"redeem:{code.id}")`；失败统一返回通用错误码 `invalid_or_unavailable_redeem_code`（避免泄露码是否存在或具体状态）。

### 7.4 多网络加密货币充值（`crypto_payments`）

- **可扩展多链接口**：
  - 抽象 `ChainWatcher` Protocol：`network_code`、`get_latest_block()`、`fetch_transfers(deposit_address, contract_address, from_cursor) -> list[IncomingTransfer]`，所有金额严格以**最小整数单位 `micros`（1 USDT = `1_000_000`）或链原子整数**运算，严禁使用 `float`。
  - `WatcherRegistry` 首期显式注册两个适配器（*设计者决策*）：
    1. `TronTrc20Watcher`：对接 TronGrid API 拉取 **USDT-TRC20** 合约入账事件；
    2. `EvmErc20Watcher`：通用 EVM JSON-RPC `eth_getLogs` 监听标准 ERC20 `Transfer` 事件，首期配置启用 **USDT-BEP20**；后续扩展 ERC20 / Polygon / Arbitrum / Base 只需新增网络配置，零业务代码改动。
  - 若未来需要补充第三方支付网关（Webhook 模式），可在同模块下新增网关适配器复用 `crypto_orders` 与 `credits.topup`。
- **数据表**：
  - `crypto_networks`：`code (PK, 如 trc20_usdt / bep20_usdt)`、`watcher_type ('tron_trc20'|'evm_erc20')`、`asset_symbol ('USDT')`、`contract_address`、`deposit_address`、`decimals (INT)`、`required_confirmations (INT)`、`poll_interval_sec (INT)`、`enabled (BOOL)`、`updated_at`。
  - `recharge_packages`（*设计者决策：首期套餐制*）：`id (UUID PK)`、`code (UNIQUE)`、`name`、`credits (BIGINT > 0)`、`price_usdt_micros (BIGINT > 0)`、`enabled (BOOL)`、`sort_order (INT)`。
  - `crypto_orders`：`id (UUID PK)`、`order_no (UNIQUE)`、`user_id (FK)`、`package_id (FK)`、`network_code (FK)`、`deposit_address`、`base_amount_micros (BIGINT)`、`expected_amount_micros (BIGINT)`、`credits (BIGINT)`、`status ('pending'|'confirming'|'paid'|'expired'|'cancelled')`、`tx_hash (nullable)`、`tx_log_index (nullable)`、`confirmations (INT DEFAULT 0)`、`expires_at`、`paid_at (nullable)`、`created_at`。
    - 部分唯一索引 1：`UNIQUE (network_code, deposit_address, expected_amount_micros) WHERE status IN ('pending', 'confirming')`（强保证活跃订单应付金额不碰撞）；
    - 部分唯一索引 2：`UNIQUE (network_code, tx_hash, tx_log_index) WHERE tx_hash IS NOT NULL`（强保证单笔链上交易不重复绑定）；
    - 部分唯一索引 3：`UNIQUE (user_id) WHERE status = 'pending'`（强保证单用户同时最多 1 笔待支付订单，防占坑 DoS）。
  - `chain_sync_cursors`：`network_code (PK)`、`last_synced_block_or_ts (BIGINT)`、`updated_at`。
  - `unmatched_transfers`：`id (UUID PK)`、`network_code`、`tx_hash`、`tx_log_index`、`from_address`、`to_address`、`amount_micros (BIGINT)`、`tx_timestamp`、`reason`、`status ('pending'|'credited'|'ignored')`、`resolved_user_id (FK nullable)`、`resolved_by (nullable)`、`resolved_at (nullable)`、`resolution_note (nullable)`、`created_at`；带唯一索引 `UNIQUE (network_code, tx_hash, tx_log_index)`。
- **防串单尾数分配、取消与对账规则**（*设计者决策*）：
  1. **单用户并发控制**：每用户最多同时持有 **1 笔 `pending` 订单**。若用户对同一套餐 + 同一网络重复下单且原单未过期，幂等返回原 `pending` 订单；若请求其他套餐/网络，返回 `409 Conflict (active_order_exists)` 提示先取消原单。用户可通过 `POST /api/v1/crypto-payments/orders/{id}/cancel` 取消自己的 `pending` 订单（受单用户每日取消次数限流，防刷空槽位）。
  2. **唯一小数尾数 + 冷却期防串单**：为 `(network_code, deposit_address, base_amount_micros)` 从 `+0.0001` ~ `+0.0999 USDT`（999 个槽位，采用随机避让 + LRU 优先选最久未用尾数）分配唯一尾数。订单有效期 **30 分钟**，**尾数冷却期 120 分钟**，Redis 租约 TTL 固定为 **150 分钟**——**订单过期或用户取消后绝不提前释放 Redis 槽位**，彻底避免交易所延迟提币或临取消前转账造成跨用户错配（串单）。
  3. **严格时间窗匹配与统一交易幂等键**：独立 Worker 按 `poll_interval_sec` 轮询并带回溯缓冲窗口防节点延迟/链重组；仅匹配 `order.created_at - 60s <= tx_timestamp <= order.expires_at + 300s`（5 分钟宽限）且金额、合约、地址完全一致的 `pending`/`confirming` 订单。确认数不足时更新为 `confirming`；达标后在单事务内置为 `paid` 并调用 `credits.topup`。无论自动入账还是 `unmatched_transfers` 人工补单，写入 `credit_ledger` 的 `idempotency_key` 统一为 **`crypto_tx:{network_code}:{tx_hash}:{tx_log_index}`**，从数据库唯一约束层面杜绝跨表重复入账。
  4. **未匹配转账兜底**：超时到账或金额转错的链上转入记录进 `unmatched_transfers (status='pending')` 并打告警日志，交由管理员通过本地 CLI 核实补单或忽略。

### 7.5 应用层 API 加密与防重放协议（`core/crypto_transport`）

- **协议选型**：无状态混合加密（**X25519 + HKDF-SHA256 + AES-256-GCM**），落地为**纯 ASGI 中间件**（禁用 `BaseHTTPMiddleware`）。服务端通过 `CRYPTO_KEYS` 环境变量维护多版本 X25519 私钥集合（含 `active_kid` 与过渡旧 `kid`），Electron 主进程内置对应公钥与 `kid`，支持零停机密钥轮换；Node.js 24 原生 `node:crypto` 与 Python `cryptography` 即可原生互操作。
- **统一内层载荷结构（同时加密敏感 Header 与 Body）**（*设计者决策*）：
  - 密文 `ct` 解密后**始终**为结构化 UTF-8 JSON：
    ```json
    {
      "headers": {
        "authorization": "Bearer <jwt>",
        "idempotency-key": "<uuid>"
      },
      "body": { "...": "..." }
    }
    ```
    （`GET`/`DELETE` 请求中 `"body": null`，但 `"headers"` 仍正常加密传输 `authorization` 等敏感头，避免代理抓包看到明文 JWT 或在途篡改请求头。）
- **外层信封传输方式**：
  - `POST`/`PUT`/`PATCH`：`Content-Type: application/vnd.gpq.enc+json`，请求体为 JSON 信封：
    ```json
    {"v": 1, "kid": "k1", "epk": "<b64url 32B raw X25519 pub>", "ts": 1764849600, "nonce": "<b64url 16B>", "iv": "<b64url 12B>", "ct": "<b64url ciphertext+16B tag>"}
    ```
  - `GET`/`DELETE`：通过请求头 `X-GPQ-Envelope: <b64url(上述 JSON 信封)>` 传输（`ct` 为包含加密 `headers` 与 `"body": null` 的非空密文），服务端用同一次 `epk` 派生响应密钥加密返回响应体。
- **密钥派生与 AAD 绑定**：
  - `shared = X25519(eph_priv, server_pub)`（服务端 `X25519(server_priv, epk)`）
  - `req_key = HKDF-SHA256(ikm=shared, salt=nonce_bytes, info=b"gpq-v1-req|" + kid, length=32)`
  - `resp_key = HKDF-SHA256(ikm=shared, salt=nonce_bytes, info=b"gpq-v1-resp|" + kid, length=32)`
  - 请求 `AAD = utf8(f"v1|req|{METHOD}|{RAW_PATH_AND_QUERY}|{ts}|{nonce}|{kid}")`
  - 响应 `AAD = utf8(f"v1|resp|{STATUS_CODE}|{RAW_PATH}|{ts}|{nonce}|{kid}")`（使用随机 12B `resp_iv` 加密完整响应 JSON，返回 `Content-Type: application/vnd.gpq.enc+json` 信封）。
- **中间件安全校验与白名单**：
  1. 在 `CRYPTO_TRANSPORT_MODE=required` 下，**若外部明文 HTTP 头出现 `Authorization` 或 `X-Admin-Api-Key`，直接拒绝**（防客户端配置失误泄漏凭据）；解密后仅将白名单内层头（`authorization`、`idempotency-key`、`x-admin-api-key`、`x-device-id`、`accept-language`）注入 ASGI `scope["headers"]`，并将 `inner["body"]` 注入 ASGI `receive`，下游 FastAPI 路由与 Pydantic 校验完全无感。
  2. 校验 `|server_now - ts| <= 60s`，再执行 Redis 原子防重放 `SET crypto:nonce:{nonce} 1 NX EX 120`。
  3. 任意解密/验签/时间窗/重放失败均统一返回 `400 Bad Request`（固定错误码 `invalid_encrypted_envelope`），不暴露细分失败原因防 Oracle 探测。
  4. **白名单严格仅限 `/healthz` 与 `/readyz`**；**Admin HTTP 接口在生产同样强制走应用层加密**（防止 Admin 凭据与新生成的明文兑换码暴露在抓包中，*设计者决策*）。
  5. 环境开关：`CRYPTO_TRANSPORT_MODE` 支持 `required` / `optional` / `disabled`；启动校验强制要求 `APP_ENV=production` 时必须为 `required` 且关闭 `/docs`、`/redoc`、`/openapi.json`（Fail-Fast）。
  6. 文档交付：实施阶段在 `docs/architecture/crypto-transport-protocol.md` 附完整协议说明、Node.js 24 参考实现及跨语言标准测试向量（Test Vectors），供 Electron 主进程直接对齐。

### 7.6 管理与运维权限分层矩阵（Admin HTTP vs 本地 CLI）

为防止 Admin HTTP 凭据一旦泄漏导致商户收款钱包被篡改或资金被任意增发，按风险等级拆分操作入口（*设计者决策*）：

| 运维能力 | Admin HTTP API（强制加密 + Admin JWT / `X-Admin-Api-Key`） | 本地 CLI（`uv run python -m app.cli ...`） |
|---|---|---|
| 兑换码批次创建 / 脱敏查询 / 作废 | 支持 | 支持 |
| 用户查询 / 禁用与启用账号（同步失效旧 Token） | 支持 | 支持 |
| 充值套餐（`recharge_packages`）查询与启停 | 支持 | 支持 |
| `crypto_orders` 与 `unmatched_transfers` 只读查询 | 支持 | 支持 |
| **`crypto_networks` 收款地址与合约配置写入/同步** | **禁止（仅只读）** | **仅限本地 CLI + 受保护配置** |
| **`unmatched_transfers` 人工对账补单 / 忽略** | **禁止** | **仅限本地 CLI**（复用 `crypto_tx:...` 统一幂等键） |
| **管理员人工调账（`credits.admin_adjust`）** | **禁止** | **仅限本地 CLI**（强制记录 `reason` 与审计流水） |
| **创建初始 Admin / 管理员重置用户密码** | **禁止** | **仅限本地 CLI** |

> 同时在 `src/app/cli` 中提供加密远程 HTTP 辅助模式，方便运维脚本在生产加密开启时安全调用 Admin HTTP 接口。

---

## 8. 部署、测试与留给实施者的边界（Left to Builder）

- **部署形态**：多阶段 `Dockerfile`（`uv sync --frozen --no-dev` + 非 root 用户）+ `docker-compose.yml`（`api`、`worker`、`postgres`、`redis`）；数据库迁移通过独立命令/Init Job 执行 `alembic upgrade head`，严禁在多 API Worker 启动时并发迁移。
- **测试闭环**：
  - `tests/unit/`：领域逻辑、密码学协议与测试向量、兑换码编码、唯一金额算法；
  - `tests/integration/`：真实 PostgreSQL + Redis（支持通过 `TEST_DATABASE_URL` / 独立 schema 做多 worktree 隔离），覆盖并发扣费防负余额、兑换码并发核销、加密全链路（含敏感头隐藏与重放拦截）、模拟链上事件对账与防串单冷却；
  - `tests/contract/`：OpenAPI 快照一致性检查 + `Schemathesis` ASGI 模糊测试（在 `CRYPTO_TRANSPORT_MODE=disabled` 下检验所有业务路由契约）。
- **留给实施者（Builder）决定的细节**：
  - 各项限流的具体默认阈值（如登录、兑换码核销、取消订单每日上限，均需配置为环境变量可调）；
  - 本地开发 Docker Compose 端口映射与健康检查间隔；
  - 初始种子套餐示例（通过 CLI 脚本初始化，不硬编码进生产迁移）；
  - 日志脱敏字段清单细节与 `scripts/dump_routes.py` 输出排版。

---

## 9. 本次设计替你暂定的关键决策清单（审阅时请重点核对）

1. **次数扣减接口边界（Phase 1）**：普通用户 HTTP 仅暴露只读余额与流水；`consume`/`reserve`/`commit`（含部分实扣）/`release` 作为内部 Python Facade 落盘并充分测试，不暴露客户端自报扣费接口，等后续核心业务落在服务端时直接接入。
2. **敏感请求头同步进密文**：`Authorization`、`Idempotency-Key`、`X-Admin-Api-Key` 一并放入 `ct.headers` 加密传输，生产模式拒绝外部明文凭据头，防止抓包拿到明文 JWT 或在途换头。
3. **加密货币防串单冷却与单用户限单**：订单 30 分钟有效 + 尾数 **120 分钟冷却**（过期/取消绝不立即复用）+ 严格时间窗匹配；单用户同时最多 1 笔 `pending` 订单，允许取消但走限流且保留冷却；自动入账与人工补单共用 `crypto_tx:{network}:{tx_hash}:{log_index}` 统一幂等键。
4. **首期 USDT 网络与套餐制**：首期内置 `USDT-TRC20` + 通用 `EVM`（先启 `USDT-BEP20`），采用 `recharge_packages` 套餐下单。
5. **高危运维入口隔离**：Admin HTTP 接口在生产同样强制加密；修改商户收款地址/合约（`crypto_networks`）、`unmatched_transfers` 人工补单、人工调账与重置密码仅开放本地 CLI，不暴露 HTTP 写接口。
6. **注册与 Worker 选型**：首期注册用 `email + username + password`（预留 `email_verified_at`）；独立 Worker 先用纯 `asyncio` 进程，任务函数解耦以便未来无痛切 TaskIQ。
