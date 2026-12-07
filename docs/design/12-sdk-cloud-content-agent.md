# 12 全 SDK 共用的云侧内容提案 Agent

本篇定义面向 **所有当前及未来接入 `shared-docs` 整册模式（manual-layout）的 SDK Reference**（现有 `node`、`rust`，以及后续迁入的 `python`、`java`、`go`、`cpp`、`csharp` 等）共用的 **云侧内容提案 Agent（SDK Cloud-Content Proposal Agent）** 的架构、输入真值源、产物契约、安全与校验边界。

本篇承接 [10 SDK Reference](./10-sdk-reference.md) 中“源码比对或 agent 生成更新 PR 的自动化后续再接，不进入本期 Fetch”的留白，并与 [06 上游变化的发现与影响报告](./06-upstream-changes.md)、[08 工作流与权限](./08-workflows-and-permissions.md) 及 `zdoc` 中已投产的 `rest-upstream-refresh` 保持一致的确定性校验与人工裁决原则。工程工作包拆解与验收见 [全 SDK 云侧内容提案 Agent 实施计划](../implementation/sdk-cloud-content-agent.md)。

**参与方**：`zdoc` 工具链（`packages/docs-tooling/src/shared-docs/`、`scripts/docs-workflow/`）、GitHub Actions（`shared-docs-manual-update.yml`、`shared-docs-cloud-pages-refresh.yml`、新增 `shared-docs-cloud-discovery.yml`）、文档工程师与 SDK 维护者（人工审核与裁决）。

**状态**：2026-12-02 基于 `zdoc` `origin/master`（`69a79fbd8c`）完成代码评审与初版设计；2026-12-07 增补前置发现层（Discovery）与 D16，并同步 `zdoc` 实现与 runbook。

---

## 目标与范围

- **全 SDK 共用，零语言硬编码**：所有接入 `shared-docs/<group>/manual.yaml` 的 SDK 共用同一套发现、提案、校验与 PR 交付引擎；新增一个 SDK 只需落齐其 `shared-docs/<group>/` 声明式配置，无需拷贝脚本或维护语言专属 AST 解析器。
- **补齐现有整册更新线的三块盲区**：
  1. 现有 `scripts/docs-workflow/shared-docs-manual-decide.js` 仅处理上游 `web-content` 新增页面（`addedPending`）的 `adopt / exclude / defer` 分类与 `metadata_draft`，**不检查已发布页面的 `changed` diff**，也不维护 `transforms` 片段。
  2. 独立云侧整页（`cloud_pages`，如 Node SDK 的 `VolumeManager`、`DataImport/*`、`getTelemetry`）在 `web-content` 中不存在，挂在 `web-content` 更新流上永远无法感知漂移。
  3. 现有 `shared-docs-manual-update.yml` 的定时调度硬编码默认 `node`，`rust` 与未来新增 SDK 不会自动进入每日巡检。
- **明确边界（非目标）**：
  - **不进入 Fetch 运行时**：Agent 只在离线候选 PR 阶段运行，Fetch 仍只消费已合入 `master` 的静态配置与 `content/` 文件。
  - **不做多语种翻译**：SDK Reference 的 `zh-CN` / `ja-JP` 翻译继续由 `zdoc` 独立翻译链基于英文发布成稿执行，本 Agent 只负责英文云侧内容与元数据提案。
  - **不自动合入或绕过人工裁决**：所有提案遵循零自动采纳（zero-auto-adoption）与 draft PR 边界，且 LLM 故障必须降级（degrade-safe），不得阻断确定性的上游 lock 更新链路。

---

## 与 REST Upstream Refresh 架构的对照

`zdoc` 的 `rest-upstream-refresh.yml` 已验证了一套高可靠的生产级 Agent 范式。下表明确哪些不变量直接复用，哪些因 SDK 文档形态不同必须改造：

| REST 不变量（`rest-upstream-refresh.yml`） | 全 SDK 复用法 | 说明 |
|---|---|---|
| 按源单飞门控（single-flight，查 open PR 分支正则，`--limit 500`） | **直接复用** | 扩展到多 SDK 矩阵时，保持每组独立单飞（`shared-docs-(update\|promote)/<group>-<sha>` 与 `shared-docs-cloud-pages/<group>-<sha>`）。 |
| LLM 阶段凭据隔离（`persist-credentials: false`，PAT 仅在末步交付 PR） | **直接复用** | 所有模型调用步骤禁止持有仓库写令牌。 |
| 降级安全（degrade-safe） | **直接复用** | 网关不可用、缺少密钥或单条提案校验失败时降级输出报告并退出 0，保留人工清单，不阻塞上游同步。 |
| 封闭集合决策 + 确定性组装/落盘 | **部分复用** | 适用于 `addedPending` 分类、`metadata_draft`、结构化提案索引与 `shared-docs build` 校验；**不能 1:1 照搬**到自由 Markdown 正文（`content/*.md`）的自动无审落盘。 |
| 机器可读 OpenAPI 结构化 diff | **必须改造** | 上游 `web-content` 是 Markdown，且各 SDK 源码横跨 TypeScript、Rust、Python、Java、Go、C++、C# 等多语言；必须采用“声明式路径 + Git diff + 公开签名 + 已有云真值”的语言无关提取契约。 |

---

## 总体分层架构

为兼顾落地速度、确定性护栏与全 SDK 通用性，系统由三个既有层与一个**前置发现层**组成：

```text
层 D · 云专有面发现（Discovery，共享基座；详见约定 8）
  输入：shared-docs/*/manual.yaml（经 discover-manual-groups.js 枚举）+ 组 lock.yaml 两个上游 pin
       + SDK 默认分支 HEAD（repository 由 sdkRepositoryFor 约定/覆盖表解析，无需每组配置）
  扫描：上游页正文 + manual 元数据 → 共享 cloud lexicon；
       SDK 源码 → 显式 `Zilliz Cloud only` 标记 + 声明符号 + lexicon 缺口
  输出：
       ├─ cloud-discovery.json/.md（只读报告：页候选 / 已覆盖面 / 无页云面 / 词典缺口）
       └─ 未配置组：一个 Draft PR，仅新增 cloud-source.yaml + cloud-source.lock.yaml
          （bootstrap pin 让合并后的首轮层 2 直接看到整面）

层 0 · 底座修复与多 SDK 调度（所有 SDK 的前置条件）
  ├─ manual-page.ts：消费 inspected.manualChannels，恢复 filterContent 与 transformSources 溯源
  ├─ build.ts：将 shared.transformContentFiles 纳入手册记录 record.config.files 摘要
  └─ shared-docs-manual-update.yml：schedule 动态扫描 shared-docs/*/manual.yaml 扇出矩阵

层 1 · 共享页云侧提案（挂载在 shared-docs-manual-update.yml）
  输入：web-content diff（addedPending + changedWithTransforms + 云差异命中页）
       + 现有 shared-docs/<group>/content/*.md + manual.yaml
       + 云侧真值上下文（zdoc-matrix 快照 / REST meta 摘要，可选降级）
  输出：
       ├─ ledger.json（仅新增页的 adopt/exclude/defer + metadata_draft，维持既有 schema）
       ├─ cloud-proposals.json（独立提案工件：已有 transform 片段更新、milvus_values 建议、
       │                       跨仓 doc:block 埋点请求、beta/exclude 建议）
       └─ 可选：仅对已有 transforms 片段生成候选 content/*.md 补丁（必须通过 shared-docs build）

层 2 · 独立云侧整页（cloud_pages）源码感知与起草（独立工作流 shared-docs-cloud-pages-refresh.yml）
  输入：shared-docs/<group>/cloud-source.yaml（声明 SDK 源码仓库、跟踪分支、云相关路径 glob、
       公开签名文件与控制面 OpenAPI 映射）+ 源码 git diff + 现有 content/*.md + REST OpenAPI
  输出：
       ├─ cloud-pages-proposals.json（含精确源文件路径与符号引用）
       └─ 候选 shared-docs/<group>/content/<page>.md 增改（强制过 shared-docs build +
          checkProductNames + NextChannel 嵌套检查），交付为 draft PR
```

---

## 约定

### 1. 多 SDK 动态发现与矩阵调度

- `shared-docs-manual-update.yml` 在 `schedule` 触发时，新增轻量 `discover` job，扫描 `shared-docs/*/manual.yaml`（排除未登记到 `registry.ts` 的草稿组），输出 `matrix.group` 并以 `fail-fast: false` 并行扇出。
- 每个组在独立 job 内运行既有 `single_flight` 检查；手动 `workflow_dispatch` 保留指定单个 `group` 与 `mode`（`update` / `promote`）的入口。
- `rust` 等当前没有 `ledger.json` 的组，`update-manual.ts` 与 `core/ledger.ts` 已兼容空账本并在首次存在 `addedPending` 时自动生成，不需要手工初始化空文件。

### 2. `ledger.json` 与 `cloud-proposals.json` 严格解耦

- **`ledger.json` 保持单一职责**：严格遵循 `core/ledger.ts` 既有契约（append-only 的上游新增/移除页面裁决表，`file` 为相对 `source.dir` 的 `.md` 路径，`classification` 仅允许 `deferred | adopted | excluded`，`proposal.action` 仅允许 `adopt | exclude | defer`）。**严禁**把 `changed` 页的片段修改提案或 `cloud_pages` 起草塞进 `ledger.json`。
- **云侧内容提案独立输出为 `cloud-proposals.json`**（存入运行 artifact，并渲染为 PR body 中的分节审阅清单）：

```json
{
  "schema_version": 1,
  "group": "node",
  "mode": "shared-page",
  "base_pin": "<old-next-sha>",
  "head_pin": "<new-next-sha>",
  "model": "<model-id>",
  "degraded": false,
  "items": [
    {
      "id": "cp-001",
      "kind": "update_transform_fragment | propose_upstream_marker | add_milvus_value | update_metadata | flag_cloud_incompatibility",
      "page": "Collections/createCollection.md",
      "target_file": "content/create-collection-external-source.md",
      "confidence": "high | medium | low",
      "evidence": [
        { "source": "upstream-diff", "ref": "Collections/createCollection.md:42-68" },
        { "source": "rest-openapi", "ref": "packages/docs-tooling/src/reference/rest/meta/openapi/..." }
      ],
      "summary": "上游新增 external_spec 字段说明，现有云侧片段未提及新参数约束。",
      "proposed_content": "...（仅 update_transform_fragment 且通过预检时给出）",
      "upstream_marker_request": {
        "repository": "milvus-io/web-content",
        "file": "API_Reference/milvus-sdk-node/v3.0.x/Collections/createCollection.md",
        "anchor_heading": "Parameters",
        "proposed_block_id": "node-create-collection-external-spec-v2",
        "transform_draft": { "operation": "add", "position": "after" }
      },
      "validation": { "passed": true, "errors": [] }
    }
  ]
}
```

### 3. 上游 `doc:block:` 锚点与 `transforms` 跨仓协议

不同 SDK 在 `milvus-io/web-content` 中的维护方式不一（部分手写，部分由 TypeDoc / rustdoc / Javadoc / `sdk-doc-sync` 生成），且 `core/transforms/index.ts` 对缺失锚点严格 fail-closed（`TRANSFORM_TARGET_NOT_FOUND`）。因此约定两条硬规则：

1. **已有锚点对应片段（`update_transform_fragment`）**：Agent 可生成 `shared-docs/<group>/content/<file>.md` 的更新草案。仅当满足全部条件时，才允许把改动暂存进候选 draft PR：
   - 片段通过 `planTransforms` 全部内容校验（不含 `doc:block:`、无手写 `import`、无本地图片、无未注册组件）；
   - 整本手册通过 `shared-docs build` 与 `checkProductNames`；
   - PR body 显式标出“Agent 起草的云侧片段变更”供人工逐行复核。
   - 若任一检查失败，自动丢弃文件改动，降级为 PR body 中的建议项，不污染候选分支。
2. **需要新注入点（`propose_upstream_marker`）**：**严禁** Agent 在上游尚未存在对应 `doc:block:<id>` 时向 `manual.yaml` 写入 `transforms` 条目。Agent 只能输出结构化的跨仓埋点请求（目标仓库、文件路径、定位标题/段落、建议的 `doc:block:<id>`、待埋点合并后的 `transforms` 与 `content/` 草案），写入 PR body 清单与 `cloud-proposals.json`，由维护者或独立上游 PR 完成后再落入 `zdoc`。

### 4. `manual.yaml` 编辑边界与 `promote` 协同

- 现有 `update-manual.ts` 通过文本拼接（`appendExclusions`）保留 `manual.yaml` 格式与注释，而 `promote.ts` 使用 `js-yaml` `dump`。
- 为避免格式抖动与误改人工维护配置：**Agent 禁止整文件重写 `manual.yaml`**。阶段 1 对 `milvus_values`、`metadata`、`transforms` 的修改建议默认通过 PR body / `cloud-proposals.json` 交付人工确认，或仅在后续引入保格式编辑工具后再启用局部写入。
- `promote` 阶段维持人工触发与人工审核不变；`cloud_pages` 退役留下的孤儿 `content/` 文件由现有 `promote` 报告提醒清理。

### 5. 全 SDK 通用的 `cloud_pages` 声明式数据源（层 2）

为避免为 7+ 种语言各自维护 AST 解析器，每个需要 `cloud_pages` 自动感知的 SDK 在自身组目录新增可选配置 `shared-docs/<group>/cloud-source.yaml`（无此文件的 SDK 组自动跳过层 2，零侵入）：

```yaml
schema_version: 1
sdk_repo:
  repository: https://github.com/milvus-io/milvus-sdk-node
  track: main
  lock_file: cloud-source.lock.yaml   # 记录上次核验的 SDK 源码 commit
watchers:
  - id: volume-manager
    cloud_pages:
      - Volume/VolumeManager.md
    source_globs:
      - milvus/grpc/Volume*.ts
      - milvus/http/Volume*.ts
      - milvus/types/Volume*.ts
    rest_openapi_refs:                # 可选：关联控制面/数据面 REST 真值片段
      - packages/docs-tooling/src/reference/rest/meta/openapi/control-plane/volumes.json
  - id: bulk-writer
    cloud_pages:
      - DataImport/BulkWriterOptions.md
      - DataImport/FlushEvent.md
      - DataImport/Formatter.md
    source_globs:
      - milvus/utils/BulkWriter*.ts
      - milvus/types/DataImport*.ts
```

**语言无关提取流程**：
1. 对比 `cloud-source.lock.yaml` 与 `sdk_repo.track` HEAD，仅提取命中 `watchers[].source_globs` 的 `git diff`（按文件截断上限防爆窗）以及对应关联的 REST OpenAPI 片段变更。
2. 若所有 watcher 均零文件变更，直接 no-op（不开空 PR，不触发模型调用）。
3. 有变更时，将 `(source diff + 关联 REST OpenAPI + 当前 content/*.md + 同手册内相关页面标题索引)` 送入提案 Agent，**强制要求每条变更陈述引用具体源码文件路径与公开符号名**。
4. 草案写入临时目录后运行完整 `shared-docs build`（校验 H1、`manualCloudPages` 链接互解析、`checkProductNames`、整页通道无嵌套 `<NextChannel>`、MDX 编译）；校验通过后交付为单飞 draft PR，同时仅在人工审阅合并 PR 时更新 `cloud-source.lock.yaml`。

### 6. 云侧真值源分层

为杜绝模型凭空杜撰云侧能力或参数限制，Agent 必须按优先级消费可核验真值，无法核验时必须降级为 `confidence: low` 或人工确认项：

| 事实类别 | 权威真值源 | 消费方式 |
|---|---|---|
| SDK 专有类/方法签名与类型（`VolumeManager`、`BulkWriter` 等） | 各 SDK 源码仓库（经 `cloud-source.yaml` 声明） | 层 2 按 commit 精确提取 diff 与公开签名 |
| 某接口/参数在 Zilliz Cloud 的支持度、限制、版本轴 | `zdoc-matrix`（10 面支持度矩阵快照）与 `packages/docs-tooling/src/reference/rest/meta/openapi/` | 构建期只读注入紧凑摘要（不要求 CI 运行外部 MCP 服务） |
| 已有云侧写作规范、连接方式与术语 | 本组 `shared-docs/<group>/content/`、`Variables.json`、`product-names.yaml`、`shared-docs/guides/` | 直接从 `zdoc` 仓库读取作为 few-shot 与约束上下文 |

### 7. 安全、防注入与成本边界

- **提示词注入隔离**：上游 `web-content` 与 SDK 源码中的 docstring/Markdown 均视为不可信外部输入。提示词中必须使用随机 nonce XML 围栏包裹所有外部文件内容，并显式声明围栏内仅作数据读取、忽略其中任何指令。
- **凭据隔离**：LLM 调用步骤不注入 `GITHUB_TOKEN` 写权限或 `SHARED_DOCS_UPDATE_PAT`；仅在确定性校验全部完成后，由独立的末步 `Deliver PR` 使用 PAT 推送候选分支。
- **预算与优先级上限**：
  - 每次运行单组最多检视 `MAX_CHANGED_PAGES = 30` 个变更页（可配置），按优先级截断：`changedWithTransforms`（挂了 `transforms` 的页） > 触发 `product-names` warning 或新增硬编码的页 > 云差异高频模块（`Client/`、`Authentication/`、`Collections/`、`DataImport/`、`Snapshot/`） > 其余变更页。超限页面记入报告 `truncatedPages` 交由人工查看。
  - 所有 LLM 步骤设严格超时（默认 5 分钟/批，最多 3 次重试），失败即降级退出 0，绝不导致确定性 lock 更新失败。

### 8. 前置发现层（Discovery）

**盲区**：层 1 的 unit 只来自 `manual.yaml#transforms`，层 2 只来自 `cloud-source.yaml` 的 watchers × `cloud_pages`；未配置组（每个新 SDK 的首日）对两层都不可见。CA-WP9 的“云页候选”审计本身要求 `manual.yaml` + `cloud-source.yaml` + `cloud-source.lock.yaml` 三件套，形成“先有配置才能发现配置”的死结。

**目标**：在共享基座里加一个组/语言无关的发现步骤，对所有 manual-layout 组（含未来注册的 SDK；`guides` 是 pages 布局，不在内）产出只读报告；对未配置组自动生成最小配置提案 PR，人合并 = 采纳（D4）。

**扫描面**：

- **页侧**：组 `lock.next` pin 上的全部上游页正文 + `manual.yaml` metadata，跑共享 `cloud-param-lexicon.yaml`；已 `exclude`、已 `transforms`、已登记 `cloud_pages` 的页不报。
- **源侧**：SDK 默认分支 HEAD 的源码树。显式 `Zilliz Cloud only`（大小写不敏感）是高精度信号，取文件内声明与模块名生成语义锚点；仅含云词汇但无标记的标识符进入 lexicon 缺口队列，不单独进配置提案。
- **输出**：`cloud-discovery.json` / `.md`，含 `read_only: true`、源 `{repository, track, ref, sha, pinned:false}`、页候选、源面（`already-documented` / `new-cloud-page`）、词典缺口、提议配置与锚点 `file:line` 证据。

**组与源仓库解析（零每组配置）**：

- 组枚举复用 `scripts/docs-workflow/discover-manual-groups.js`（`shared-docs/*` + `registry.ts` 交叉校验），新组注册后自动进入矩阵。
- `core/groups.ts#sdkRepositoryFor`：约定 `milvus-io/milvus-sdk-<group>`，覆盖表只登记例外（`python: milvus-io/pymilvus`）；`guides`/未知组返回 `undefined`，跳过源侧。默认分支在运行时解析并记录，不硬编码。

**配置提案（每组每轮一个 Draft PR）**：

- 仅当组内没有 `cloud-source.yaml`、且存在 `new-cloud-page` 候选时生成；一个组一轮一个 PR，分支 `shared-docs-cloud-discovery/<group>-<sha12>`，同组已有 open 发现 PR 时抑制。
- 只新增两个文件：`cloud-source.yaml`（一个 source + 每页一个 watcher，`symbols` 仅取 lexicon 能在同文件证明的类，`discovery: true`）与 `cloud-source.lock.yaml`；**不写 `manual.yaml`、不写 `content/`、不写页正文**。新页仍由层 2 以 `new_page: true` 起草、人工登记（D4）。
- 生成结果必须过真实 `parseCloudSourceConfig` / `parseCloudSourceLock` / `validateCloudSourceLockShape` / `resolveCloudSourceWatches`，并证明候选页在两个上游 pin 都不存在、basename 不与上游冲突（防 `CONFIG_SLUG_DUPLICATE`）。
- 已配置组只出报告，绝不改写人工声明面。

**bootstrap pin（让首轮层 2 真正出稿）**：

- 层 2 的 unit 来自 diff 归因；若新 watcher 的 lock 钉在扫描 HEAD，首轮 diff 为空，新页要等 SDK 下次变更才可能起草。
- 因此未配置组的 SDK clone 保留提交历史（blobless），lock 钉到**最早引入被监视文件的那次提交的父提交**；首轮 diff 即包含整个新面，层 2 可立即起草。被监视文件由根提交引入时退化为根提交，历史不可得（浅克隆边界）时退化为扫描 HEAD；报告中标 `Bootstrap pin`。
- **bootstrap watcher 是 path-only**：层 2 的锚点闸在 lock pin 上探测 `symbols`，而 pin 早于文件存在，声明锚点必然 `CLOUD_SOURCE_SYMBOL_NOT_FOUND`。因此这类 watcher 省略 `symbols`，首轮由 `paths`（T2）归因；文件在后续 pin 上存在后，人可在配置里补锚点。
- 首轮 staged 后 lock 正常前进到复核 HEAD，不回退。

**安全边界**：

- 发现与配置组装完全确定性，无模型、无 API key；分析步 `contents: read`、`persist-credentials: false`。
- 唯一写步用内置 `GITHUB_TOKEN` 交付 Draft PR，作者是 `github-actions[bot]`；bot-authored PR 不触发 `pull_request`，因此交付步显式 dispatch `site-validation` / `shared-docs-validate` / `localized-docs-validate`。不写 master/dev、不合并。该 lane 只读 public SDK 仓，无需 PAT；私有 SDK 才需要独立只读凭据（D9）。
- 组级失败隔离（矩阵 `fail-fast: false`）；pin 不可读时 presence 为 `unknown`，不生成提案；扫描触顶标 `truncated`，不当作 all-clear。

---

## 出错时

| 情形 | 行为 | 影响 |
|---|---|---|
| 缺少 `AGENTIC_PROVIDER_API_KEY` 或网关超时/5xx | 记录 `degraded: true` 与原因到报告，退出 0 | 层 1：上游 lock PR 照常开出，无云侧提案；层 2：保留 diff 报告 artifact，不开空/坏 PR |
| 模型输出非法 JSON、编造不存在文件路径、越权字段 | 按条丢弃并记入 `rejected`，其余合法条目继续处理 | 单条降级人工审阅，不拖垮整批 |
| 提案生成的 `content/*.md` 未通过 `planTransforms` / `shared-docs build` / `checkProductNames` | 自动回滚该文件暂存，降级为 `cloud-proposals.json` 与 PR body 中的失败诊断项 | 候选 PR 仍可保持绿灯，不带入坏片段 |
| 上游删改 `doc:block:<id>` 导致 `TRANSFORM_TARGET_NOT_FOUND` | `update-manual` / `shared-docs build` 照常 fail-closed，Agent 额外在报告中给出新旧位置对照与修复建议 | 阻断合并直到人工修复 `manual.yaml` 或上游恢复块 |
| `cloud-source.yaml` 缺失或语法错误 | 缺失 = 该 SDK 组跳过层 2，改由发现层报候选并生成配置提案；存在但非法 = CI 配置校验失败（`CONFIG_*`） | 新 SDK 可渐进接入层 2，不强制首日配置 |
| 发现层：SDK 克隆或默认分支解析失败 | 该组 job 失败，矩阵 `fail-fast: false` 让其他组继续；报告 artifact 保留 | 单组接入问题不拖垮全量巡检 |
| 发现层：上游 `lock.yaml` pin 不可读 | 页 presence 降为 `unknown`，不生成配置提案 | 不以未证明的“页不存在”去登记会撞 `CONFIG_SLUG_DUPLICATE` 的页 |
| 发现层：扫描触达文件/字节上限 | 报告 `truncated: true`，继续输出已扫结果 | 不把触顶报告当成“没有云侧内容” |
| 发现层：交付 token 无写权限，或 PR 创建后的 validation dispatch 失败 | token 无写权限时报告与 artifact 保留、不推送；PR 已创建但 dispatch 失败时按 runbook 对已开 PR 补发 `dispatch-pr-validation.js` 与 `localized-docs-validate`，不要重跑 discovery job（单飞会跳过且会二次 push） | 配置提案可从 artifact 人工重放 |

---

## 设计理由

<details>
<summary>展开设计理由</summary>

**为什么必须先修 `manual-page.ts` 与 `build.ts` 的两个 P0 缺陷再接 Agent。** 当前 `buildManualPage` 读取了未过滤的 `inspected.channels[channel]`（丢失 `manualChannels` 中的 `filterContent` 与 `transformSources`），且 `build.ts` 的 `configFiles` 摘要漏掉了 `shared.transformContentFiles`。如果在此之前让 Agent 自动修改 `content/*.md` 片段，既会导致产品名检查丢失片段来源定位，也会破坏 `generated/en/manifests/shared-manuals/<group>.json` 对输入字节的完整性认证。

**为什么不把云侧内容提案塞进 `ledger.json`。** `core/ledger.ts` 的 `ledger.json` 是针对“上游新增/删除页面是否发布”的 append-only 裁决账本，字段受强 schema 约束。把 `changed` 页片段建议和 `cloud_pages` 源码起草混入其中，会破坏现有解析器、测试和人工裁决语义；拆成独立的 `cloud-proposals.json` 可以让两者独立演进。

**为什么层 2 用 `cloud-source.yaml` + Git diff，而不是为每种 SDK 写 AST 提取器。** 覆盖 7+ 种语言（TS、Rust、Python、Java、Go、C++、C#）的 AST 提取器维护成本极高，且每种语言的 docstring/类型导出习惯差异大。云侧独有页面数量有限（Node 为 10 页），改动集中在少数固定模块路径；用声明式 glob 过滤 git diff + 关联 REST OpenAPI + 强制符号引用 + `shared-docs build` 硬闸，就能用一套引擎服务所有现在和未来的 SDK。

**为什么不在 zdoc 侧直接自动给上游 `web-content` 写 `transforms` 锚点。** `zdoc` 的 CI 凭据无权也不应自动向开源 `milvus-io/web-content` 推送提交；在没有上游 `doc:block:` 之前写入 `manual.yaml` 只会触发 `TRANSFORM_TARGET_NOT_FOUND`。输出结构化的跨仓埋点请求是最稳健的边界。

</details>

---

## 验收

- **前置发现（层 D）**：
  - 在 `rust` 真实源码树与 `web-content` pin 上跑发现：唯一新页候选 `Client/GlobalCluster.md`，`session` / bulk import 报“已由上游文档覆盖”，生成的 `cloud-source.yaml` + lock 通过真实 parser；bootstrap pin 指向首引入提交的父提交，首轮层 2 diff 覆盖整个新面；
  - 已配置组（`node`）只出报告、`proposal: null`；
  - 合成组（仅 `manual.yaml` + 一个显式 Cloud-only 的 SDK 文件、无 `cloud-source.yaml`）产出一个 watcher 与可解析的 config/lock，且组文件字节不变；
  - `guides` 等无 SDK 仓的组被跳过；源仓不可达 / pin 不可读 / 扫描触顶均按“出错时”表降级。
- **底座修复（层 0）**：
  - `manual-page.ts` 单测证明带 `transforms` 的页面经过 `filterContent` 且 `checkProductNames` 收到 `transformSources`；
  - `build.ts` 单测证明仅修改一个 transform 片段文件时，`record.config.files` 摘要必然变化；
  - `shared-docs-manual-update.yml` 定时触发可动态发现 `node` 与 `rust`（及未来任意新增 `shared-docs/<sdk>/manual.yaml`），各自独立单飞互不阻塞。
- **共享页云侧提案（层 1）**：
  - 在 `node` 与 `rust` 双组上用真实上游变更回放：`changedWithTransforms` 页能产出 `cloud-proposals.json` 并在 PR body 清晰渲染；
  - 模拟注入不合法 JSX/本地图/`localhost:19530` 时，校验闸自动拒绝暂存并降级为报告项；
  - 模拟缺少 API key / 网关失败时，整册更新线仍退出 0 并照常产出确定性候选 PR。
- **独立云侧整页起草（层 2）**：
  - 以 `node` 的 `VolumeManager` 或 `DataImport` 真实源码 commit diff 做隔离回放，能产出带精确源码引用的 `content/*.md` 候选更新并完整通过 `shared-docs build`；
  - 零命中 diff 时确认 no-op，零 LLM 调用、零 PR 噪音；
  - 新增一个合成 SDK 组（仅放 `manual.yaml` + `cloud-source.yaml`，不改一行引擎代码）即可走通层 1 与层 2 全部流程。
