# 全 SDK 云侧内容提案 Agent 工程实施计划

**状态**：规划定稿（2026-12-02），待评审后按工作包启动 · **技术契约**：[12 全 SDK 共用的云侧内容提案 Agent](../design/12-sdk-cloud-content-agent.md) · **关联基线**：[10 SDK Reference](../design/10-sdk-reference.md)、`zdoc` `origin/master` @ `69a79fbd8c`

本文给出面向 **所有当前及未来接入 `shared-docs` 整册模式的 SDK Reference** 共用的云侧内容提案 Agent 的可执行工程实施计划。拆解遵循 `zdoc` 仓库的 **一卡一 PR、最小验证闭环、零阻塞并行、测试矩阵同步补齐** 原则。

---

## 1. 前置代码评审结论（2026-12-02 对 `zdoc` `origin/master` 核验）

在起草本计划前，已对 `zdoc` `origin/master` 的 `shared-docs` 整册管线与 `rest-upstream-refresh` 做了逐行代码评审，确认以下必须先解决的阻塞项与架构硬约束：

| 级别 | 位置（`zdoc` `origin/master`） | 发现 | 处理方式 |
|---|---|---|---|
| **P0** | `packages/docs-tooling/src/shared-docs/adapters/manual-page.ts:423,442,474-478,519-524` vs `inspect-page.ts:135-145` | `buildManualPage` 读取了未过滤的 `inspected.channels[channel]` 而非 `inspected.manualChannels`，导致 transform 片段内的 `filterContent` 指令被静默忽略，且 `checkProductNames` 拿不到 `transformSources` 溯源。 | 纳入 **CA-WP0a**，在任何 Agent 修改片段前先行修复。 |
| **P0** | `packages/docs-tooling/src/shared-docs/commands/build.ts:411-417` | 手册记录的 `configFiles` 摘要未遍历 `shared.transformContentFiles`；仅改 transform 片段文件不会改变 `record.config.files`。 | 纳入 **CA-WP0b**，补齐完整性认证。 |
| **P0** | `.github/workflows/shared-docs-manual-update.yml:2,20-23,56,71,116` | `on.schedule` 未做多组矩阵，`GROUP` 硬编码默认 `node`，导致 `rust` 与未来所有新 SDK 均不会被定时更新。 | 纳入 **CA-WP0c**，改为动态扫描 `shared-docs/*/manual.yaml`。 |
| **P1** | `packages/docs-tooling/src/shared-docs/core/ledger.ts:12-13,36` | `ledger.json` 严格限定为上游新增/移除页面的 append-only 裁决账本，不可混入 `changed` 页片段提案或 `cloud_pages` 起草。 | 独立设计 `cloud-proposals.json` 工件（**CA-WP1**）。 |
| **P1** | `packages/docs-tooling/src/shared-docs/core/transforms/index.ts:71-73` | `transforms` 对缺失 `doc:block:<id>` 严格 fail-closed，且上游各 SDK 文档生成机制不一。 | 新注入点只输出结构化跨仓埋点请求，不自动向 `manual.yaml` 写断锚规则（**CA-WP2**）。 |
| **P1** | `packages/docs-tooling/src/shared-docs/commands/update-manual.ts:72-87` vs `promote.ts:2` | `appendExclusions` 用文本拼接保格式，而 `promote.ts` 用 `js-yaml` 重排；整文件重写 `manual.yaml` 易破坏人工注释。 | Agent 不整文件重写 `manual.yaml`；配置类建议默认进 PR body。 |
| **P1** | 多语言 SDK 源码仓库差异（TS/Rust/Python/Java/Go/C++/C#） | 为每种语言写独立 AST 提取器不可持续。 | 统一使用 `cloud-source.yaml` 声明式 path globs + git diff + REST OpenAPI 关联（**CA-WP4**）。 |
| **P2** | `scripts/docs-workflow/shared-docs-manual-decide.js:29` | 外部上游 Markdown / docstring 存在提示词注入风险，且大批量变更存在超时/成本失控风险。 | 强制随机 nonce 围栏、优先级截断上限、严格 schema + `shared-docs build` 硬闸、degrade-safe 退出 0（**CA-WP2 / CA-WP5**）。 |

---

## 2. 工作包总览与依赖拓扑

```text
阶段 0 · 底座修复与全 SDK 调度（三卡完全独立，可并行）
  CA-WP0a (manual-page 消费 manualChannels + transformSources) ───────┐
  CA-WP0b (build.ts 手册记录哈希 transformContentFiles) ──────────────┼──► 阶段 1
  CA-WP0c (shared-docs-manual-update.yml 全 SDK 动态矩阵调度) ────────┘

阶段 1 · 共享页云侧提案（挂载在整册更新工作流，服务所有 SDK）
  CA-WP1 (update-manual 报告扩面 + cloud-proposals.json 契约与校验器)
     │
     ▼
  CA-WP2 (全 SDK 共享页云侧提案 Agent + 云真值上下文 + 跨仓埋点请求)
     │
     ▼
  CA-WP3 (工作流接线 + 可选经校验片段暂存 + PR 渲染 + node/rust 双组实弹验证)

阶段 2 · 独立云侧整页（cloud_pages）源码感知与起草（与阶段 1 低耦合，CA-WP0 完成后即可并行启动）
  CA-WP4 (cloud-source.yaml 契约 + 语言无关源码 diff/签名提取器)
     │
     ▼
  CA-WP5 (cloud_pages 起草 Agent + 引用溯源与 shared-docs build 硬闸)
     │
     ▼
  CA-WP6 (shared-docs-cloud-pages-refresh.yml 独立工作流 + Node 首组试点 + 新 SDK 接入清单)
     │
     ├──► CA-WP9 (云专有参数词表 + 启发式归因：9a 只读审计 → 9b 适配器 → 9c node 迁移)
     │
     ▼
  CA-WP7 (PR 回复驱动裁决：部分/全部同意提案 → 确定性落盘 + 构建证明 + channel 登记)

阶段 3 · 前置发现（Discovery，共享基座；依赖 CA-WP4 / CA-WP9）
  CA-WP11 (cloud-discover：页/源扫描 + 词典缺口 + 未配置组配置提案 + bootstrap pin)

横切 · 模型写作沙箱（CA-WP8，同时改造 CA-WP2 与 CA-WP5 的写作方式）
  CA-WP2 ─┐
  CA-WP5 ─┴──► CA-WP8 (写作走沙盒目录 + 有界修复回路 + 上下文按文件装载)
```

CA-WP7 是**交互层**，不改动任何提案阶段的规则；它只在人已经明确拍板之后，把决定确定性地转写成分支上的提交。因此在 CA-WP5 的提案命中率经人工观察稳定、且 CA-WP6 已用真实组跑出提案之后才立项开工。

CA-WP8 是**横切改造**，可独立于 WP6/WP7 进行，但必须在 WP2/WP5 合并之后（它重写这两者的写作路径，同时做会互相踩）。

CA-WP9 是对 **CA-WP4/WP5/WP6 归因模型的升级**：现行 watcher 以文件 glob 为唯一判据，既会把"一个文件变了"放大成"整组 `cloud_pages` 全成候选"（糙），又会漏掉云专有参数出现在未列入 glob 的文件里的情况（漏，实证：`MilvusClient.session(clusterId)` 与 `Client/session.md`）。WP9 把 scope、页绑定、归因拆开，并引入**运行时启发式发现**，不要求先枚举完所有参数才能工作。它排在 WP6 之后、可与 WP7 并行；与 WP8 都改 `shared-docs-cloud-pages-propose.js`，应先合 WP8 再开 WP9，避免互相 rebase。

| 编号 | 名称 | 依赖 | 交付形态 | 预估粒度 |
|---|---|---|---|---|
| **CA-WP0a** | `buildManualPage` 消费 `manualChannels` 与 `transformSources` | 无 | `zdoc` PR（工具核心修复） | 小（半天） |
| **CA-WP0b** | 手册记录补齐 `transformContentFiles` 摘要认证 | 无 | `zdoc` PR（构建记录修复） | 小（半天） |
| **CA-WP0c** | `shared-docs-manual-update.yml` 多 SDK 动态矩阵调度 | 无 | `zdoc` PR（工作流改造） | 小（半天–1 天） |
| **CA-WP1** | `update-manual` 报告扩面与 `cloud-proposals` 纯核心 | CA-WP0a, CA-WP0b | `zdoc` PR（纯 core + 单测） | 中（1–2 天） |
| **CA-WP2** | 全 SDK 共享页云侧提案 Agent（`shared-docs-manual-cloud-propose.js`） | CA-WP1 | `zdoc` PR（脚本 + 适配 + 单测） | 中（2 天） |
| **CA-WP3** | 共享页提案接入 `shared-docs-manual-update.yml` 与双组验收 | CA-WP0c, CA-WP2 | `zdoc` PR（工作流 + 矩阵 + 回放） | 中（1–2 天） |
| **CA-WP4** | `cloud-source.yaml` 契约与语言无关源码 diff 提取器 | CA-WP0b | `zdoc` PR（core + adapter + 单测） | 中（1–2 天） |
| **CA-WP5** | `cloud_pages` 起草 Agent 与 `shared-docs build` 校验闸 | CA-WP1, CA-WP4 | `zdoc` PR（脚本 + 校验 + 合成多 SDK 测试） | 中（2 天） |
| **CA-WP6** | `shared-docs-cloud-pages-refresh.yml` 工作流与 Node 试点 | CA-WP5 | `zdoc` PR（工作流 + `shared-docs/node/cloud-source.yaml` + 文档） | 中（1–2 天） |
| **CA-WP7** | PR 回复驱动的提案裁决（部分/全部同意 → 确定性落盘 + channel 登记） | CA-WP3, CA-WP5, CA-WP6 | `zdoc` PR（工作流 + 裁决执行器 + 契约测试） | 中（2 天） |
| **CA-WP8** | 模型写作沙箱：写作走指定目录 + 有界修复回路 + 上下文按文件装载 | CA-WP2, CA-WP5 | `zdoc` PR（共享 helper + 两条 lane 改造 + 单测） | 中（2 天） |
| **CA-WP9** | 云专有参数词表 + 启发式归因（scope/binding 分离、语义锚点、T0/T1/T2、页面清点） | CA-WP4, CA-WP5, CA-WP6；与 CA-WP8 顺序合并 | `zdoc` PR（9a 只读审计 / 9b 适配器 / 9c node 迁移；core + adapter + 脚本 + 单测） | 中（2–3 天） |
| **CA-WP10** | 提案 lane 的收尾闭环：有界并发 + 墙钟预算（部分交付）、悬挂 PR 提醒与 manual lane 的 degraded 摘要、审计四表接进 lane 的 artifact/PR body、D4 候选拆表 | CA-WP7, CA-WP9 | `zdoc` PR（两条 propose lane + watchdog/manual 工作流 + 审计候选分类 + 单测） | 小（1 天） |
| **CA-WP11** | 共享基座云专有面发现（`cloud-discover`）：页/源扫描、词典缺口、未配置组配置提案、bootstrap pin | CA-WP4, CA-WP9, CA-WP10 | `zdoc` PR（core 扫描/配置规划 + CLI + 工作流 + runbook + 矩阵/单测） | 中（2 天） |

---

## 3. 分工作包详细执行规格

### 阶段 0：底座修复与全 SDK 调度

#### CA-WP0a：`buildManualPage` 消费 `manualChannels` 与 `transformSources`
- **改动文件**：
  - `packages/docs-tooling/src/shared-docs/adapters/manual-page.ts`
  - `packages/docs-tooling/src/shared-docs/testing/manual/build.test.ts`
- **具体改动**：
  1. 在 `buildManualPage`（原 `:423, :442`）读取 `inspected!.manualChannels?.get(target.manual)?.[channel] ?? inspected!.channels[channel]`，确保带 `transforms` 的页面经过 `filterContent` 处理。
  2. 组装 `checkProductNames` 的 `sources`（原 `:474-478, :519-524`）时，将 `manualChannel?.transformSources ?? []` 合并入来源列表，确保片段中残留的禁止连接值报错能精准指向 `content/<file>.md:<line>`。
  3. 补充回归测试：片段含 `doc:filter` 条件块时正确裁剪；片段含 `localhost:19530` 时报错归属到该片段文件而非上游源码。
- **验证命令**：
  - `pnpm test:for-change -- packages/docs-tooling/src/shared-docs/adapters/manual-page.ts`
  - `pnpm typecheck`

#### CA-WP0b：手册记录补齐 `transformContentFiles` 摘要认证
- **改动文件**：
  - `packages/docs-tooling/src/shared-docs/commands/build.ts`
  - `packages/docs-tooling/src/shared-docs/testing/manual/build.test.ts`
- **具体改动**：
  1. 在 `build.ts:411-417` 的 `configFiles` 汇总循环中追加遍历 `shared.transformContentFiles`，以 `content/${name}` 键记录每份实际使用的 transform 片段正文，使其进入 `record.inputs.config.files` 的 SHA-256 列表。
  2. 补充测试：仅修改某 transform 片段文件时，`buildManualRecord` 产出的 `inputs.config.files` 摘要必然变化；与 `cloud_pages` 共存时无键冲突、顺序确定。
- **验证命令**：
  - `pnpm test:for-change -- packages/docs-tooling/src/shared-docs/commands/build.ts`
  - `pnpm typecheck`

#### CA-WP0c：`shared-docs-manual-update.yml` 全 SDK 动态矩阵调度
- **改动文件**：
  - `.github/workflows/shared-docs-manual-update.yml`
  - `scripts/docs-workflow/discover-manual-groups.js`（新增，纯确定性脚本，可单测）
  - `scripts/docs-workflow/discover-manual-groups.test.js`（新增）
  - `scripts/docs-workflow/test-matrix.json`
- **具体改动**：
  1. 新增 `discover-manual-groups.js`：扫描 `shared-docs/*/manual.yaml`，核对 `publish.manual` 已登记在 `packages/docs-tooling/src/manuals/registry.ts`（`sourceType === 'shared'`），按字母序输出 JSON 数组（当前输出 `["node", "rust"]`）。
  2. 改造 `shared-docs-manual-update.yml`：
     - 新增 `discover` job：`workflow_dispatch` 时输出 `[inputs.group]`；`schedule` 时调用 `discover-manual-groups.js` 输出全部整册 SDK 组。
     - `gate` 与 `lane` 按 `strategy.matrix.group` 扇出（`fail-fast: false`），并发组按组隔离，互不阻塞。
- **验证命令**：
  - `pnpm test:for-change -- .github/workflows/shared-docs-manual-update.yml scripts/docs-workflow/discover-manual-groups.js`
  - `pnpm test:workflow-policy && pnpm test:workflow-matrix`

---

### 阶段 1：共享页云侧提案（全 SDK 共用）

#### CA-WP1：`update-manual` 报告扩面与 `cloud-proposals` 纯核心
- **改动文件**：
  - `packages/docs-tooling/src/shared-docs/commands/update-manual.ts`
  - `packages/docs-tooling/src/shared-docs/core/cloud-proposals.ts`（新增纯核心）
  - `packages/docs-tooling/src/shared-docs/testing/manual/cloud-proposals.test.ts`（新增）
  - `scripts/docs-workflow/test-matrix.json`
- **具体改动**：
  1. 扩展 `update-manual.ts` 输出的 `report.json`（向后兼容，只增字段）：
     - `changedWithTransforms`：本次 `changed` 且在 `manual.yaml` 的 `transforms` 中存在规则的页面列表，附带其引用的 `target.block` 与 `content.file` 列表；
     - `changedByPriority`：按“挂了 transforms → 含 `product-names` 警告 → 其余变更页”排序后的变更列表；
     - `brokenTransformTargets`：若候选 `next` 中某声明的 `doc:block:` 消失，列出受影响页与块 ID。
  2. 新增 `core/cloud-proposals.ts`：
     - 定义 `CloudProposalsDocument`（`schema_version: 1`）与 5 种封闭 `kind`（`update_transform_fragment`、`propose_upstream_marker`、`add_milvus_value`、`update_metadata`、`flag_cloud_incompatibility`）；
     - 提供纯校验器 `validateCloudProposalItem`（拒绝未知 `kind`、编造路径、路径穿越、未提供 `evidence`、`update_transform_fragment` 指向非 `transforms` 声明的 `content/` 文件等）；
     - 提供确定性的 PR body Markdown 渲染器 `renderCloudProposalsMarkdown`。
- **验证命令**：
  - `pnpm test:for-change -- packages/docs-tooling/src/shared-docs/commands/update-manual.ts packages/docs-tooling/src/shared-docs/core/cloud-proposals.ts`
  - `pnpm typecheck`

#### CA-WP2：全 SDK 共享页云侧提案 Agent
- **改动文件**：
  - `scripts/docs-workflow/shared-docs-manual-cloud-propose.js`（新增）
  - `scripts/docs-workflow/shared-docs-manual-cloud-propose.test.js`（新增）
  - `scripts/docs-workflow/shared-docs-manual-decide.js`（可选增强：接收同一云真值摘要，减少把云上不支持接口误判为 `adopt`）
  - `scripts/docs-workflow/test-matrix.json`
- **具体改动**：
  1. 复用 `scripts/rest-upstream/decide-batches.js` 的 `chatCompletionsUrl` / `parseModelContent` 网关封装，保持与现有 `shared-docs-manual-decide.js` 相同的 CLI 参数约定与 degrade-safe 契约。
  2. **输入组装（语言无关）**：
     - 读取 `report.json` 中优先级截断后（默认上限 `MAX_CHANGED_PAGES = 30`）的上游 `git diff <from>..<to> -- <source.dir>/<page>`；
     - 对 `changedWithTransforms` 页面，附加对应 `shared-docs/<group>/content/<file>.md` 原文与 `manual.yaml` 中的 transform 声明；
     - 可选注入只读云真值摘要（从 `packages/docs-tooling/src/reference/rest/meta/openapi/` 提取的操作/参数索引或外部传入的 `--matrix-snapshot <json>`，缺失时优雅降级并记入报告）。
  3. **安全与校验**：
     - 所有外部 diff 与文件内容使用随机 nonce XML 标签包裹（`<untrusted-data nonce="...">...</untrusted-data>`），系统提示词明确声明忽略内部指令；
     - 每条提案先经 `CA-WP1` 的 `validateCloudProposalItem` 校验；
     - 对 `update_transform_fragment`，额外调用 `planTransforms` 片段校验与 `checkProductNames` 预检，不通过则标记 `validation.passed = false` 并附错误详情，绝不静默放行。
  4. **单测覆盖**：使用 mock `fetchImpl` 覆盖正常提案、跨仓 `doc:block:` 埋点请求、提示词注入对抗、非法路径/JSX 拦截、超限截断、缺失 API key / HTTP 500 降级退出 0。
- **验证命令**：
  - `pnpm test:for-change -- scripts/docs-workflow/shared-docs-manual-cloud-propose.js scripts/docs-workflow/shared-docs-manual-decide.js`

#### CA-WP3：工作流接线、候选片段暂存闸与 Node/Rust 双组实弹验证
- **改动文件**：
  - `.github/workflows/shared-docs-manual-update.yml`
  - `scripts/docs-workflow/shared-docs-manual-stage-cloud-patches.js`（新增，确定性暂存与回滚闸）
  - `scripts/docs-workflow/shared-docs-manual-stage-cloud-patches.test.js`（新增）
  - `scripts/docs-workflow/test-matrix.json`
- **具体改动**：
  1. 在 `shared-docs-manual-update.yml` 的 `Draft the advisory proposals` 之后新增 `Draft cloud-content proposals` 步骤（无写凭据，degrade-safe），产出 `$out/cloud-proposals.json` 与 `$out/cloud-proposals.md`。
  2. 新增确定性暂存闸 `shared-docs-manual-stage-cloud-patches.js`（默认可通过工作流开关 `stage_cloud_patches: true|false` 控制，首轮上线默认 `false` 只出 PR 报告，演练稳态后可切 `true`）：
     - 仅处理 `kind === 'update_transform_fragment'` 且 `confidence === 'high'` 且单条校验通过的条目；
     - 在隔离沙盒中覆写对应 `shared-docs/<group>/content/<file>.md` 后运行完整 `shared-docs build`；
     - 只有整本构建与 `checkProductNames` 全绿才允许随候选 PR 提交该片段改动，否则回滚并在 PR body 标明回滚原因。
  3. 在 `Deliver the candidate as a PR` 中把 `$out/cloud-proposals.md` 追加进 PR body（遵守 60KB 截断安全线，完整 JSON 保存在 run artifact）。
  4. **实弹验收**：对 `node` 与 `rust` 两个真实组以 `draft_pr=true`（或隔离本地重放）验证完整链路。
- **验证命令**：
  - `pnpm test:for-change -- .github/workflows/shared-docs-manual-update.yml scripts/docs-workflow/shared-docs-manual-stage-cloud-patches.js`
  - `pnpm test:workflow-policy && pnpm test:workflow-matrix`

---

### 阶段 2：全 SDK 独立云侧整页（`cloud_pages`）源码感知与起草

#### CA-WP4：`cloud-source.yaml` 契约与语言无关源码 diff 提取器
- **改动文件**：
  - `packages/docs-tooling/src/shared-docs/core/cloud-source.ts`（新增：配置与 lock 解析、schema 校验）
  - `packages/docs-tooling/src/shared-docs/adapters/cloud-source-diff.ts`（新增：按 glob 抽源码 git diff + 关联 REST OpenAPI 片段）
  - `packages/docs-tooling/src/shared-docs/testing/manual/cloud-source.test.ts`（新增）
  - `scripts/docs-workflow/test-matrix.json`
- **具体改动**：
  1. 定义并校验 `shared-docs/<group>/cloud-source.yaml` 与 `cloud-source.lock.yaml`：
     - `watchers[].cloud_pages[]` 是**提案范围声明**，不要求已存在于同组 `manual.yaml` 的 `cloud_pages`：已登记页的漂移与尚未登记的**新页**都在范围内，登记与否只决定该页是"改稿"还是"待人工登记的新页"（见 D4）。因此不做"必须已发布"的交叉校验，也不设逐 watcher 的新页开关；
     - 校验 `rest_openapi_refs` 路径存在且不越界；
     - 校验 `lock_file` commit 为 40 位 hex SHA 且为跟踪分支祖先；
     - `watchers[].track` 默认按**分支**解析：分支已删除而同名 tag 仍在时直接失败（`CLOUD_SOURCE_TRACK_DELETED`），不得静默跟随冻结的 tag 后永远报"无变更"；确需跟随 tag 的 watcher 显式声明 `track_kind: tag`（默认 `branch`），因为 ref 名字本身无法表达意图。
  2. 实现 `extractCloudSourceDiff`：
     - 仅用通用 Git 命令提取命中 `source_globs` 的增删改文件与 unified diff（按字节预算截断并标明 `truncated`）；
     - 若配置了 `rest_openapi_refs`，提取对应 OpenAPI 片段的当前 schema 摘要；
     - 全部 watcher 零变更时返回 `upToDate: true`，下游直接 no-op。
- **验证命令**：
  - `pnpm test:for-change -- packages/docs-tooling/src/shared-docs/core/cloud-source.ts packages/docs-tooling/src/shared-docs/adapters/cloud-source-diff.ts`
  - `pnpm typecheck`

#### CA-WP5：`cloud_pages` 起草 Agent 与硬校验闸
- **改动文件**：
  - `scripts/docs-workflow/shared-docs-cloud-pages-propose.js`（新增）
  - `scripts/docs-workflow/shared-docs-cloud-pages-propose.test.js`（新增）
  - `packages/docs-tooling/src/shared-docs/core/cloud-source.ts`（移除"必须已发布"交叉校验与逐 watcher 新页开关，见 D4）
  - `scripts/docs-workflow/test-matrix.json`
- **具体改动**：
  1. 基于 `CA-WP4` 产出的 diff 包 + 当前 `shared-docs/<group>/content/<page>.md` + 同组已发布页面标题/文件名索引（防止编造无效站内相对链接），调用模型起草每个受影响 `cloud_pages` 的更新后 Markdown 正文与变更证据列表（强制引用源码文件路径与公开符号）。正文提案使用 `kind: update_cloud_page`（D7）：它表示"替换该页整页正文"，创建与编辑共用，由 `new_page` 区分；`update_transform_fragment` 属于共享页 lane，本 lane 出现该 kind 必须拒绝。
  2. **未在 `manual.yaml` 的 `cloud_pages` 中登记的页面同样起草**（D4）：模型须从零撰写整页并提议一个 `content/` 文件名（该文件名决定发布 slug），条目与页面结论都标 `new_page: true`；这类页面**只在沙盒里**临时登记以取得构建证明，真 `manual.yaml` 与真 `content/` 保持字节不变。人类可见的 `cloud-pages-proposals.md` 单列"待人工登记"一节，`cloud-pages-propose-report.json` 同步给出 `new_pages[]`，避免新页与改页在评审时难以分辨。
  3. 写入临时工作副本后，调用真实的 `pnpm docs-tooling shared-docs build --shared-docs ...` 执行全量硬校验（H1 检查、双向链接与锚点检查、`checkProductNames`、MDX 编译、整页通道无嵌套 `<NextChannel>`）。
  4. 单页校验失败时隔离丢弃该页文件写入，保留其诊断信息在 `cloud-pages-proposals.json` 与 PR body 中；其余校验通过的页面可进入候选分支。
  5. 单测使用两套不同语言的合成 SDK 仓库 fixture（例如 TypeScript + Rust/Python）验证零语言耦合。
  6. **写作形态的过渡说明**：本工作包先以"模型整段回传 `proposed_content`"落地，因为契约、构建闸与 D4 都能在这个形态下验证。**该形态由 CA-WP8 取代**——正文改为在沙盒目录里写成 `draft.md` 并走有界修复回路，超预算时拆单元而不是截断（D8）。因此本包的 `max-prompt-bytes` 截断路径应视为**过渡实现**，不要在其上继续加功能。
- **验证命令**：
  - `pnpm test:for-change -- scripts/docs-workflow/shared-docs-cloud-pages-propose.js`

#### CA-WP6：`shared-docs-cloud-pages-refresh.yml` 独立工作流与 Node 首组试点
- **改动文件**：
  - `.github/workflows/shared-docs-cloud-pages-refresh.yml`（新增）
  - `shared-docs/node/cloud-source.yaml`（新增，覆盖 `VolumeManager`、`DataImport/*`、`getTelemetry`）
  - `shared-docs/node/cloud-source.lock.yaml`（新增，初始化为当前核验的 `milvus-sdk-node` commit）
  - `packages/docs-tooling/src/shared-docs/README.md`（补充全 SDK 云侧提案与新 SDK Onboarding 清单）
  - `scripts/docs-workflow/test-matrix.json`
- **具体改动**：
  1. 工作流结构与安全边界：
     - `schedule`（每日或每周错峰）动态发现所有存在 `shared-docs/*/cloud-source.yaml` 的 SDK 组并扇出矩阵；支持 `workflow_dispatch` 指定单个 `group` 与 `draft_pr`；
     - 每组独立 single-flight（分支形态 `shared-docs-cloud-pages/<group>-<short-sha>`）；
     - LLM 步骤 `persist-credentials: false`、无写令牌；
     - 仅在有有效变更且通过 `shared-docs build` 时，由末步 PAT 推送分支并开出 draft PR（同时更新 `cloud-source.lock.yaml`，随人工合并 PR 原子落盘）。
  2. **新 SDK 接入清单（沉淀到 `shared-docs/README.md`）**：
     - 接入层 1：只需按 [10 SDK Reference](../design/10-sdk-reference.md) 建立 `shared-docs/<sdk>/manual.yaml` 并登记到 `registry.ts`，**零额外改动**即自动进入每日多 SDK 矩阵与共享页云侧提案。
     - 接入层 2（可选，有 `cloud_pages` 时）：新增 `shared-docs/<sdk>/cloud-source.yaml` 与 `cloud-source.lock.yaml`，声明源码仓库与 watcher globs 即可自动纳管。
     - 接入层 2 的注意事项（D4）：`watchers[].cloud_pages[]` 里尚未在 `manual.yaml` 登记的页会被当作**新页提案**（`new_page: true`，只在沙盒取得构建证明），不会自动成为公开页。新页落地需要人工在 `manual.yaml` 的 `cloud_pages` 下补一条 `{file: <content 文件名>}` 并确认 slug；由于该文件名决定发布 URL，文件名的取舍是人的决定而非模型的决定。同理，写错逻辑路径（本意是既有页的 typo）会以"新页"形式出现，评审时按 `new_pages` 一节核对。
     - **源码仓可见性**：现有 `web-content` 与 `milvus-sdk-node` 都是 public，克隆是**匿名**的（`git clone` 不注入任何凭据，workflow 全程 `contents: read` + `persist-credentials: false`）。若将来接入的 SDK 源码仓是私有仓，需要给克隆步骤单独配一个**只读**凭据；**绝不复用交付用的那个 PAT**——否则一个能读私有源码的凭据会顺带拥有推分支的写权限，把"分析步骤无写能力"的隔离破掉。分析阶段不需要任何云侧凭据：云侧真值来自本仓 REST OpenAPI 片段与可选静态快照，不查询线上 API。
- **验证命令**：
  - `pnpm test:for-change -- .github/workflows/shared-docs-cloud-pages-refresh.yml shared-docs/node/cloud-source.yaml`
  - `pnpm test:workflow-policy && pnpm test:workflow-matrix`
  - 手动 `workflow_dispatch` 对 `node` 跑一次演练并核验 artifact 与 draft PR。
- **已知局限（由 CA-WP9 升级，不在本包修）**：本包的 watcher 是**文件 glob 级**判据——watcher 内任一文件变则其全部 `cloud_pages` 成候选，未列入 glob 的文件里的云参数会被漏掉（实证：`MilvusClient.session(clusterId)` 未覆盖、`Client/session.md` 不在 `cloud_pages`）。CA-WP9 会把 scope/页绑定/归因拆开并加入语义锚点与启发式发现；本包的配置与工作流结构不需要推翻。

#### CA-WP7：PR 回复驱动的提案裁决（部分/全部同意 → 确定性落盘）

**定位**：这是交互层，不改变任何提案阶段的规则。提案是 advisory，采纳必须是人拍板；本工作包只解决"人拍板之后，怎样把决定确定性地转写成分支上的提交"，让人不必手工改 `content/` 与 `manual.yaml`。
**前置**：CA-WP3 已把 `cloud-proposals.md` 接进候选 PR body；CA-WP5 已产出带 `new_page` 与 `channel` 的提案；CA-WP6 已用真实组验证提案质量。**命中率未经人工观察稳定前不开工**，否则是在给一个没人用的清单做交互层。

- **改动文件**：
  - `.github/workflows/shared-docs-proposals-adjudicate.yml`（新增）
  - `scripts/docs-workflow/shared-docs-adjudicate-proposals.js`（新增：严格解析 + 确定性落盘 + 构建证明）
  - `scripts/docs-workflow/shared-docs-adjudicate-proposals.test.js`（新增）
  - `shared-docs/<group>/cloud-proposals-adjudication.json`（新增，随组提交的裁决账本；快照由 lane 写入，见下方修订 1）
  - `scripts/docs-workflow/test-matrix.json`、`deploy/contracts/path-filters.json`
  - **另需（WP8/WP9 落地后新增）**：`scripts/docs-workflow/shared-docs-manual-stage-cloud-patches.js`、`scripts/docs-workflow/shared-docs-cloud-pages-stage.js`、`.github/workflows/shared-docs-manual-update.yml`、`.github/workflows/shared-docs-cloud-pages-refresh.yml`（写快照与裁决模板）；`scripts/docs-workflow/shared-docs-manual-cloud-propose.js`、`scripts/docs-workflow/shared-docs-cloud-pages-propose.js`（读账本过滤 `reject`）；建议一个共享 helper（读账本 + 规范化 + 过滤），避免两处各写一份。

- **两种模式的语义是反的（D1 已定为"PR 必须带 diff"）**：
  - **报告模式**（`stage_cloud_patches=false`，逃生舱）：片段没写进 PR，`accept` = 落盘。默认动作必须是 `defer`，因为沉默不能等于发布。
  - **暂存模式**（默认）：片段**已经在 PR 的 diff 里**并已过构建，`accept` = 保留（只是记录"已看过"），`reject` / `defer` = **把该片段回退**。此时**沉默 = 随 PR 合入而发布**，这和任何普通 PR 一致——合入本身就是人的动作。
  - 因此回复的默认值在暂存模式下应预填 `accept`（= 不改动任何字节，发出去等于没做），人要动的是把特定条目改成 `reject` / `defer`。**绝不能预填 `reject`**，否则"照抄模板发出去"会静默撤掉全部云端改动。

- **裁决 schema（v1，回复块）**：

```json
{
  "schema_version": 1,
  "group": "node",
  "proposals_sha256": "9f2c…",
  "decisions": [
    { "id": "cp-001", "action": "accept" },
    { "id": "cp-003", "action": "reject", "reason": "内部工具类，不写公开文档" },
    { "id": "cp-004", "action": "defer" }
  ]
}
```

  - `action` 是封闭集 `accept | reject | defer`，在暂存模式下的含义见上：`accept` 不动字节，`reject` 永久回退且不再提案，`defer` 本次回退、下一轮重新提案。
  - `proposals_sha256` 绑定到**具体那一版**提案。lane 重跑后提案会变，旧回复若引用了旧哈希必须**整体拒绝**并回报新模板，绝不把决定套到不同内容上。
  - `reject` 必须带非空 `reason`，并写入裁决账本；同一逻辑页同一来源的拒绝不再重复提案。
  - **回退也是写操作，也必须过构建**：`reject`/`defer` 把目标文件恢复成暂存前的字节后，仍要跑一次沙盒构建（既有片段彼此独立，这一步通常必然绿，但代价极低，且能抓住"回退后本组本来就不绿"这种基线问题）。
  - `accept` 不做任何写入；它的价值是把"哪几条已被谁在哪个 commit 上看过"记进裁决账本，让确认评论能报出「已复核 N 条 / 移除 M 条 / 未复核 K 条」。
  - 新页在**报告模式**下 `accept` 必须显式给出 `content_file` 与 `channel`（决定发布 URL 与是否立刻上 current，不能靠默认值替人拍板）；在暂存模式下这些已经写进 PR 的登记行，`reject` 只需按 id 回退。
  - 未知 `id`、未知字段、`reject` 缺 `reason` → 整条命令拒绝并回报原因，不做部分应用。

- **channel 的体现与处置**：
  - `manual.yaml` 的 `cloud_pages[logical]` 支持 `channel: current | next | retire-in-next`，**缺省等价于 `both`**（`core/manual-config.ts`、`adapters/manual-page.ts`）。
  - ⚠️ **描述值与可写值不是同一个集合**：提案工件的 `items[].channel` 是**描述**（四个值，`both` 表示"未声明"），而 `manual.yaml` 只接受**三个可声明值**。因此裁决回复里的 `channel` 是**指令**，必须限定为 `current | next | retire-in-next`——收到 `both` 要明确拒绝并说明"`both` 是未声明的描述，不是一个可以写入的声明"，绝不能原样写进 `manual.yaml`（那样会被 `CONFIG_CHANNEL_UNSUPPORTED` 打回，报错点离人的输入很远）。实现时应把这两个集合分别导出，不要让 WP7 从描述集合里取值。
  - 因此**新页必须以 `channel: next` 登记**：否则它会立刻出现在 current 通道上，等于宣称这页在本次发布之前就存在。模板默认填 `next`，人可显式改成 `current`（明知后果）或 `retire-in-next`（下架）。
  - 通道翻转不需要新机制：现有 promote 命令已把 `cloud_pages[].channel: next` 的页翻成双通道可见，并在报告 `cloudPagesPromoted` 中列出。WP7 只负责把 `next` 写进登记，后续由既有 promotion 流程负责。
  - 提案工件与裁决回报都显示通道：`items[].channel`、`report.new_pages[].channel`、"待人工登记"一节写明 `channel: next`；执行器的确认评论逐条列出生效的 `channel`。

- **PR body 模板（人看到的样子）**：

```markdown
## Cloud-content proposals — reply to adjudicate

The changes below are **already in this PR's diff** and already pass a full
`shared-docs build`. Review them like any other change.

To drop one, copy the block below into a **comment** and change that item's
`accept` to `reject` (never propose it again) or `defer` (re-propose next round).
Everything left as `accept` stays in the PR. If you post nothing, the PR ships
everything it contains — same as any other pull request.

Editing this pull request body does nothing: the executor reads comments only.

<!-- cloud-proposals-adjudication begin -->
{
  "schema_version": 1,
  "group": "node",
  "proposals_sha256": "9f2c…",
  "decisions": [
    { "id": "cp-001", "action": "accept" },
    { "id": "cp-003", "action": "accept" }
  ]
}
<!-- cloud-proposals-adjudication end -->

### `cp-001` · `Volume/VolumeManager.md` · `content/VolumeManager.md`
- Channel: `both` (declared in `manual.yaml`)
- Evidence: `sdk-source` `src/Volume.ts:VolumeManagerConfig:1-4`
- Gate: build-proven (1 build)
- Summary: The config gained a field the page does not document.

### `cp-new` · new page · `Volume/VolumeSnapshot.md` · `content/volume-snapshot.md`
- Channel: `next` — registers NEXT-only; the next promotion flips it to both channels.
- Content file `volume-snapshot.md` becomes the published slug.
- Evidence: `sdk-source` `src/Volume.ts:VolumeSnapshotManager:12-30`
- Gate: build-proven (1 build)
- Summary: The SDK added a snapshot API with no Cloud page yet.
```

  模板里出现的标记是**惰性文本**：执行器只解析**评论**正文，从不解析 PR body；且拒收任何 bot 身份的评论。这两条同时成立，所以 body 里带标记不会造成机器人自我批准。

- **执行器规则**：
  1. 触发 `issue_comment: types: [created]`，仅 `pull_request`；分支须匹配 `shared-docs-<mode>/<group>-*` 或 `shared-docs-cloud-pages/<group>-*`。
  2. 身份：评论者登录名必须在仓库变量 allowlist 内；**变量未配置时执行器整体关闭**（fail-closed）。bot 身份一律拒收。
  3. 顶层 `permissions: contents: read`；唯一写步骤持 PAT；该 job 不配置任何模型凭据。
  4. 幂等：确认评论与提交信息都记录评论 id 与 `proposals_sha256`；重复命令按内容比对为 no-op。
  5. concurrency 复用 `shared-docs-manual-lane-<group>`，避免与定时 lane 抢同一组锁。
  6. **回退必须仍然过构建**：`reject`/`defer` 把目标文件恢复成暂存前的字节后，复用 CA-WP3 的沙盒构建证明（沙盒组 = `<tmp>/<group>`）再跑一次；不通过则该条如实报错并保持原状，其余条目不受影响。`accept` 不写任何字节。
  7. **回退要成组**：新页的登记行（`cloud_pages` 里那三行）与它的 `content/` 文件必须一起回退，只回退其一会让组进入 `TRANSFORM_CONTENT_NOT_FOUND` 或留下孤儿内容。回退登记行时**只在 `cloud_pages:` 段内做定点文本删除**，**绝不走 YAML 解析再序列化**——node 的 `manual.yaml` 有 3500+ 行，往返会重排整份文件、把评审 diff 变成不可读。
  8. 落盘后写裁决账本并提交，同一条命令的重复投递按评论 id 判定为 no-op。

- **WP8/WP9 落地后的修订（12-05，随 WP7 实现，必须照此做）**：读完已合并的 WP8（#1731）与 WP9（#1738）实现后，原 WP7 规格有 9 处需要改，否则执行器会拿不到提案、写错字节或与定时 lane 抢锁。
  1. **提案快照必须随 PR 落盘，执行器不能从 artifact 或 PR body 取提案**。WP3/WP6 的暂存步骤在提交 staged 内容时，同一次提交写入 `shared-docs/<group>/cloud-proposals-adjudication.json`：`{schema_version, group, mode, pr_head, proposals_sha256, decisions: [], items: [{id, page, kind, target_file, channel, new_page, content_sha256, matched_by?}], advisory: [{id, page, kind, summary, matched_by?}], proposed_content?}`。这是 WP7 新增的**写入方**，原文件清单没列：`shared-docs-manual-stage-cloud-patches.js`、`shared-docs-cloud-pages-stage.js`、`shared-docs-manual-update.yml`、`shared-docs-cloud-pages-refresh.yml`。
  2. **`proposals_sha256` 只对 items 计算，不对整个提案文档**。提案文档带 `model`/`base_pin`/`head_pin`，lane 重跑即使提案字节完全相同也会变；对整文档取哈希会让每条旧回复无谓失效。定义为：按 id 排序后的 `(id, page, kind, target_file, channel, new_page, content_sha256)` 规范化 JSON 的 sha256（advisory 只含 `id,page,kind,summary`）。
  3. **advisory kinds 的裁决语义（WP8 新增的 `flags.json` 通道）**。它们没有字节，必须单列：
     - `accept` = 只记账"已复核"，不写字节；
     - `reject` = 记账一条**抑制键**（`page + kind`），lane 下次不再提这条——这要求 WP2/WP5 在产出 items 后读账本过滤，属于 WP7 新增的文件改动：`shared-docs-manual-cloud-propose.js`、`shared-docs-cloud-pages-propose.js`（建议抽一个共享的 `cloud-adjudication-ledger` helper：读 + 规范化 + 过滤）；
     - `defer` = 不记账，下一轮重新提。
     回复模板必须把 advisory 单独成节（"无字节可移除"），否则 `reject` 看起来像回退。
  4. **新页在暂存模式下当前没有登记行**。D4 落地后 WP3/WP6 **从不写 `manual.yaml`**，所以暂存 PR 里新页只有报告、没有字节。原规格"reject 按 id 回退登记行"不成立。改为：
     - 暂存模式：`reject`/`defer` = 只记账（无字节可回退）；`accept` = **落盘**（创建 `content/<file>` + 在 `cloud_pages:` 段内定点插入登记行 `channel: <...>`），因为 D4 的"文件名是人的决定"，暂存模式的 accept 必须与报告模式一样显式带 `content_file`（模板预填提案的 host-derived 名字，人可改）与可选的 `channel`（默认 `next`）；
     - 报告模式：维持原规格（`accept` 落盘，必须带 `content_file` + `channel`）。
  5. **回退是文件级，不是文件内片段手术**。WP3 的提案 `target_file` 也是一个独立的 fragment 文件（`content/<file>`，每个声明 fragment 一个候选），WP6 是一页一文件。因此 `reject`/`defer` 的回退 = 用 PR 的 merge-base 版本覆盖该文件（新页则删除），**不要**在文件内删片段。回退前必须校验当前字节的 sha256 仍等于快照里的 `content_sha256`，否则拒绝并回报"PR 在提案之后被改过"。
  6. **concurrency 必须按分支前缀选 lane**。原规格"复用 `shared-docs-manual-lane-<group>`"对 WP6 是错的：cloud-pages 用 `shared-docs-cloud-pages-lane-<group>`。规则：`shared-docs-cloud-pages/*` → `shared-docs-cloud-pages-lane-<group>`；`shared-docs-update/*`、`shared-docs-promote/*` → `shared-docs-manual-lane-<group>`。选错会与正在跑的 refresh 抢同一组文件。
  7. **WP9 的归因信息进快照与确认评论**。items/advisory 记录 `matched_by`（`semantic:<key> @ file:line` / `discovered: <id> @ file:line` / `path-only`），确认评论逐条回显，评审人不用翻 artifact 就知道为什么这页被提案。被 WP9 判为 `no_hunks` 的页没有 item，**不计入"未复核"**；审计的"云页候选"（如 `Client/session.md`）不是提案，**绝不进回复块**，只作为登记建议单列。
  8. **报告模式的快照必须带正文**，否则执行器没有 `proposed_content` 可落盘。暂存模式不写 `proposed_content`（正文已在 PR diff 里，靠 `content_sha256` 校验）；报告模式把正文写进快照，总大小按 lane 现有单次预算封顶，超限 fail-closed。模板由 lane 从快照渲染（不是静态文本），body 里预填 `accept`、advisory 单独一节。
  9. **幂等键补全**：确认评论与提交信息记录 `comment_id + proposals_sha256 + pr_head`；`pr_head` 已变（有人在提案后推了新提交）时整条命令拒绝并回报新模板，绝不把决定套到不同内容上。

- **全局评审后并入 WP7 的缺口（12-05，跨包视角，全部随 WP7 实现）**：对一个完整生命周期做走查后发现以下洞，均已判断为 WP7 范围内可闭合：
  1. **`defer` 会永久丢改动（P0）**：暂存模式 `defer` = 回退字节，而合并 PR 同时推进 pin/lock；源区间被消费后下一轮 diff 为空，`defer` 与 `reject` 实际同义，与"下一轮重新提案"矛盾。修法（ledger 驱动、与 watcher 粒度无关）：账本记录 `{page, target_file, kind, mode, base_pin, head_pin}`；两个 lane（本来就要为 `reject` 读账本）把被 `defer` 的页当作"常驻候选"——WP6 用记录的 `base_pin..head_pin` 只对这些页重新归因（WP9 的 per-page 归因使其成为一次有界的二次抽取），WP2 重读记录的 `from..to` 上游 diff；下次 `accept`/`reject` 时清除该条。仅 v2 page-centric 配置（一个 watcher 只绑一页）可以把"回滚该 watcher 的 pin"作为快速路径。
  2. **新页正文不持久（P0）**：WP6/WP3 从不写新页字节，正文只存在于 30 天 artifact；修订 8 的"暂存模式正文已在 PR diff 里"对新页不成立。修法：快照在**两种模式**下都必须为 `new_page: true` 的条目携带 `proposed_content`（快照随 PR 落盘，天然持久）。
  3. **执行器缺同仓校验（P1）**：fork 可以起一个 lane 形状的分支名，把 fork 控制的快照送进执行器。加谓词：`pull_request.head.repo.full_name == github.repository`，否则整条拒绝。
  4. **`reject` 抑制键要写死（P1）**：正文类条目 = `page + kind + target_file`（只按 page 会让一次拒绝永久封死整页）；advisory = `page + kind`。
  5. **两个 lane 共写一份账本会冲突（P1）**：manual lane 与 cloud-pages lane 可以同时对同组持有 PR，同基址写同一个 `cloud-proposals-adjudication.json` 必冲突。修法：按模式分文件（`cloud-proposals-adjudication.json` / `cloud-pages-adjudication.json`），裁决条目 mode-namespaced、append-only。
  6. **"关 PR 重试"路径当前会死（P1）**：确定性分支名复用已关闭 PR 的分支，下一次 push 必然 non-fast-forward。交付步在没有对应 open PR 时应先用 PAT 删除远端旧分支再推一次；单飞闸也要把"陈旧已关分支"报成可操作的提示，而不是每日红。
  7. **未提案的页在 PR body 里不可见（P1）**：`unit_too_large` / `no_body` / `filename_unusable` 页没有 item，PR body 与快照都不提，只有 artifact 知道，而 pin 会随兄弟页一起推进。修法：PR body 与快照 advisory 增加"本页未提案"一节（来自报告 `pages[].gate.status`），并明确它们**不计入**"未复核"的算术。
  8. **整页重写缺保真信号（P2）**：暂存报告与快照给出每页的 heading 集合增量与字节增量（复用 `collectHeadings`），heading 减少的页在确认评论里显式标黄，供人判断是否语义丢段。
  9. **`no_hunks` 与审计候选的边界**：`no_hunks` 页不是提案（不计未复核）；审计"云页候选"只在人工审计脚本里，不进回复块——这两条已在修订 7 写明，这里再作为验收点。

- **CA-WP10（12-05 落地，闭合本包四项遗留）**：
  - **逐页串行 → 有界并发 + 墙钟预算**：两个 propose 脚本的首轮改为有界并发（`--max-concurrency`，默认 3；每单元独立沙盒，结果按页序回收，接受/去重/报告顺序不变）。`--deadline-ms`（cloud-pages 默认 30 分钟、manual 18 分钟，对应 45/30 分钟的 job 上限）在剩余不足一分钟时不再发起新回合，并把单回合的 provider 超时压到剩余预算；未开始的首轮与未进行的修复分别记入报告 `deadline.skipped_pages` / `deadline.repair_skipped_pages`，运行仍写出部分交付的 artifact，并以 `degraded` 说明跳过了哪些页。
  - **悬挂 PR 提醒**：每日 pin-drift watchdog 增加只读步骤，列出两个 lane 的开放提案 PR、读其头部分支的账本，把超过 3 天且没有裁决的 PR 标为 `awaiting`（尚无账本快照＝决策数为零，同样按龄升级；只有账本读取失败或解析失败才标 `unreadable`，不猜），写进 run summary 与 report card；不评论、不打标、不关 PR。
  - **manual lane 的 degraded 摘要**：manual-update 在 cloud-content 提案后读 `cloud-propose-report.json` 的 `summary.degraded` / `summary.reason` / `summary.deadlineSkipped`，写入 step summary（与 cloud-pages lane 同形），避免"每日降级但永远绿"。
  - **审计接进 lane**：cloud-pages refresh 在起草后用已有的两个 checkout 跑只读审计，四张表进 run artifact；成功时把 Markdown 追加进 PR body（沿用 PR-body 预算截断），失败只发 warning，不阻断刷新。

- **验证命令**：
  - `pnpm test:for-change -- .github/workflows/shared-docs-proposals-adjudicate.yml scripts/docs-workflow/shared-docs-adjudicate-proposals.js`
  - `pnpm test:workflow-policy && pnpm test:workflow-matrix`
  - 实弹：在真实候选 PR 下用 allowlist 账号回复一条 accept（既有页 + 新页各一条）、一条 reject，核验提交内容、构建证明、`channel` 登记与确认评论；再重复投递同一条命令验证 no-op。

#### CA-WP8：模型写作沙箱（横切改造 WP2 与 WP5）

**动机**：当前 WP2/WP5 把正文作为 JSON 的 `proposed_content` 字段整段回传，于是正文必须挤进一次响应的预算里，超出就靠 `maxPromptBytes` 截断——被截掉的页面直接丢失，模型也没有修正的机会。翻译 lane 已经跑通了另一条路：**给模型一个目录，只放它需要的材料，让它把成品写成文件交回来**。

- **参照实现**：`scripts/translation/agenticProvider.js`
  - `createAgentWorkspace({scratchRoot, sourceContent, seededDraft, styleContent})`（:329）——每个单元一个 `mkdtemp` 目录，只写入声明的素材；
  - `startThread({workingDirectory: workspace.dir, sandboxMode, approvalPolicy: 'never', skipGitRepoCheck: true})`（:752）；
  - 回合结束后只读回 `draft.md`，其余一概不采（:560 起）；
  - 校验由**外部**命令跑在工作区路径上（`validate-translation-file.js --source … --draft …`），模型不能自评。

- **契约（两条 lane 共用）**：
  1. **目录**：`<scratchRoot>/agentic-file-*`，`scratchRoot` 可配（翻译 lane 用 `--agent-scratch-root`），默认 `mkdtemp`；每个写作单元一个目录，互不可见。
  2. **只进必要的素材**（均为只读副本）：`current.md`（现有正文）、`diff.patch`（该页命中的源码 diff）、`index.md`（可链接页面清单）、`openapi.md`（命中的 REST 片段摘要）、`rules.md`（product-names 规则）。**不放入**整仓、不放入其它页、不放入凭据。
  3. **只在目录内写**：唯一期望的产物是 `draft.md`。
  4. **只采成品**：只回读 `draft.md`；凡不在采集清单内的文件一律丢弃。
  5. **验证仍然在目录之外**：采到的 `draft.md` 交给 CA-WP5 的沙盒构建闸 / CA-WP3 的暂存闸，模型不参与判定。
  6. **有界修复回路**：构建或校验失败时，把**结构化诊断**回填进提示词，让模型就地改 `draft.md`，轮次有上限（翻译 lane 用 `--max-repair-turns 4`，默认建议 3–4）；耗尽即如实隔离该单元，不静默放行。
  7. **上下文规模**：提示词只携带**文件清单 + 字节数 + 用途**，不携带语料正文；单个单元超出预算时**拆分单元**（按页/按段落），**不再靠截断**——这是与当前实现的实质差别。

- ⚠️ **强制力的边界（必须写进实现注释，避免误以为有写屏障）**：翻译 lane 的生产配置是 `danger-full-access`，不是 `workspace-write`——GitHub 托管 runner 拒绝 `workspace-write` 所需的 bubblewrap 命名空间。所以这套机制提供的是**上下文隔离**，不是**文件写入屏障**；一个行为不端的 agent 仍能触达提示词里出现的绝对路径。由此三条硬约束：
     - 提示词里**不得出现**仓库绝对路径、凭据、内部 URL；
     - 工作区内不得放软链或指向仓库的引用；
     - 采集回来的内容一律视为不可信，安全性由**下游闸**（构建、链接、product-names、`validateCloudProposalItem`）保证，不由沙盒保证。

- **改动文件**：
  - `packages/docs-tooling/src/reference/common/agentSandbox/`（扩展：`outputs` 支持 `draft`（`out/draft.md`，非 JSON），`allowedCommands` 对非 CLI 产品可选；角色沿用已定义的通用集 `fragment/diff/skeleton/evidence/seeds`。共享核心已由 #1723 落在这里，**不再另建一套 `scripts/lib/agent-workspace.js`**——同一套 prepare/preflight/collect 同时服务 CLI 与两条 docs lane）
  - `scripts/lib/agent-thread.js`（新增：从 `scripts/translation/agenticProvider.js` 的 `createCodexCall` 抽出的通用 codex 线程运行器，可注入 `loadSdk` 供测试；只负责"在给定工作目录跑一个 prompt，回传文本与用量"，不含翻译专用提示词）
  - `scripts/docs-workflow/shared-docs-manual-cloud-propose.js`（WP2：改为每个片段单元一个沙盒，模型写 `draft.md`，采集后走原校验）
  - `scripts/docs-workflow/shared-docs-cloud-pages-propose.js`（WP5：同上——**单元=单页**，不再把多页打包进一次 JSON 响应；修复回路接构建闸诊断）
  - 两条 lane 的测试、`scripts/docs-workflow/test-matrix.json`

- **与最初设计的两处偏离（已确认理由）**：
  1. 共享沙盒不另建：`agentSandbox`（#1723）已是通用契约，扩展它比新建 `scripts/lib/agent-workspace.js` 更符合"共享核心"。
  2. **翻译 lane 本轮不动**：它的 workspace 与提示词/分块/校验强耦合，为 CA-WP8 的目标（docs 两条 lane 不再截断）改它没有功能收益，却会动生产翻译链路。留作后续独立重构。

- **验证命令**：
  - `pnpm test:for-change -- packages/docs-tooling/src/reference/common/agentSandbox scripts/lib/agent-thread.js scripts/docs-workflow/shared-docs-manual-cloud-propose.js scripts/docs-workflow/shared-docs-cloud-pages-propose.js`
  - `pnpm test:translation`（本轮不改翻译 lane，仍须全绿，作为"没碰它"的证据）
  - 单测须覆盖：素材只出现声明项、目录外无写入期望、采集只取 `draft.md`、**单元超预算时隔离而非截断**、修复回路耗尽后隔离、诊断里不含绝对路径。

#### CA-WP9：云专有参数词表与启发式归因（升级 CA-WP4/WP5/WP6 的归因模型）

**动机（实证，pin `075cc300`）**：现行 watcher 的唯一判据是文件 glob，因此同时有两种病：

- **糙**：watcher 内任一文件变更 → 该 watcher 的**全部** `cloud_pages` 成为候选并共用同一份 diff（`data-import` 改一行会让 8 页全进提案）。
- **漏**：云专有参数出现在**未列入 glob** 的文件里时，相关页永远不会被提案。`milvus/MilvusClient.ts:92` 的 `session(clusterId: string): MilvusClientSession`（"pinned to a target cluster"，注入 `cluster_id`）是云专属，但现有 3 个 watcher 都没覆盖 `MilvusClient.ts`；`shared-docs/node/manual.yaml:775` 的 `Client/session.md` 甚至**不在 `cloud_pages`**，层 2 根本看不到这一页。
- **同名不同义**：`milvus/const/milvus.ts:17` 的 `Session = 1` 是一致性级别，`milvus/types/Search.ts:249` 的 `session_ts` 是开源 search 会话时间戳——都不能触发云 session 页。
- **拼写形态**：`clusterId` / `cluster_id` / `clusterid`（manual 描述与请求注入）/ `cluster-id` / `CLUSTER_ID` 都在实际语料里出现。

结论：**不能靠穷举 glob，也不能要求先把所有参数枚举完才能工作**。做法是"枚举语义类 + 运行时启发式发现"。

- **具体改动**：
  1. **语义词表：单一管理点（人工可改）**。词表是**一份数据文件**，不是散落在配置或代码里的正则：
     - `packages/docs-tooling/src/shared-docs/core/cloud-param-lexicon.yaml` —— **唯一真源**。加语义类、加修饰词、加负例、写来源说明都只改这一处，不需要动代码；
     - `cloud-param-lexicon.ts` 只做**加载 + 校验 + 归一化/匹配/打分**，不含词条。加载时 fail-closed：未知字段、重复语义键、非法正则、显式 alias 与另一类语义键冲突都直接拒绝；
     - **全 SDK 共用一份**：组配置只引用 `semantic:<key>`，不复制词条、不做组级分叉；确需新增类别时改这份 YAML，并在 `notes` 写明来源 SDK 与触发样例（例如 `session` 的来源就是 node 的 `MilvusClient.session` 与 `Client/session.md`）；
     - 每类的结构：`key`（token 序列）、`match`（可选：与 key 不同形的额外 token 序列）、`negative_contexts`（正则 + 样例）、`cloud_only`、`evidence`（云独有模块 glob，供 T1 加分）、`notes`；
     - **手工扩展流程**：T1 发现只写入 run artifact 的 `cloud-param-lexicon-proposals.json`（identifier、所在文件/行、上下文、建议类别），**绝不自动改 YAML**；人按提案编辑 YAML、提 PR，跑词表校验 + 负例回归后才生效；
     - **负例即测试数据**：每个 `negative_contexts` 条目都带样例（`negative_samples`），测试逐条断言"不命中"，避免后续加词时忘了加守卫；
     - 起始集：`cluster` / `instance` / `project` / `integration` / `session` / `volume` / `region` / `organization` / `import_job` / `telemetry` / `cu`。`session` 的正例是 `session(` 方法、`MilvusClientSession`、"pinned to a cluster"、注入 `cluster_id`；负例是一致性级别 `Session` 与 `session_ts`。
  2. **归一化**：驼峰 / 下划线 / 连字符 / 全大写 / **连写小写**（`clusterid` 按最长已知前缀拆成 `cluster`+`id`）→ token 序列；`id`/`name`/`get`/`set`/`is` 只作修饰词，不作语义键；`Type.field` 按同一 hunk 内共现匹配。
  3. **归因三级（逐 hunk）**：
     - **T0 精确**：命中页面声明的语义锚点 → `matched_by: semantic:<key> @ file:line`；
     - **T1 启发式发现**：未入词表但云倾向分数 ≥ 阈值的标识符，且 hunk 落在该页 scope 内 → 成候选并标 `discovered: <identifier> @ file:line`，同时进"待归类队列"；
     - **T2 兜底**：只命中页面 `paths` → 成候选并标 `path-only`。
     每页只带命中它的 hunk（不再整份 watcher diff 喂给组内所有页）。
  4. **T1 打分信号**（可审计、可回归）：加分 = 云族 `*_id`/`*Id` 前缀；与已知云锚点同 hunk 或同文件共现；位于云独有模块（`bulkwriter/**`、`telemetry/**`、`http/Import.ts`、`MilvusClient.session`、`GlobalCluster`/`GlobalTopology`）；云 OpenAPI 片段同名；docstring 出现 cluster/cloud/project/instance。减分 = 命中负例上下文；只出现在测试、benchmark 或生成代码。**T1 只产生候选与词表提案，绝不自动改配置、绝不自动登记新页**。
  5. **页面清点**：对组内**所有**手动页正文跑词表（含负例），命中云语义但不在 `cloud_pages` 的页进入"**云页候选**"报告（`Client/session.md` 是第一例）；是否登记为云页由人决定（与 D4 一致），但 lane 必须报出来，不能静默永久漏。
  6. **配置形态**（v1 兼容）：新增 `sources[]`（repository / track / paths，pin 落在 source）+ `watchers[]` 变为 page-centric 绑定（`source`、可选 `paths`、`symbols: [semantic:*]`、`discovery`、`cloud_pages`）。没有 `sources` 时 watcher 自带 repository/track，语义等价现状，旧配置继续可读。
  7. **四道闸**：① 锚点存在性——每条语义键（含连写形态）在 pin 的树上 `git grep -w` 必须命中，否则 fail-closed `CLOUD_SOURCE_SYMBOL_NOT_FOUND`；② 负例回归——一致性级别 `Session` 与 `session_ts` 的 hunk 必须不产生候选；③ 覆盖矩阵——"该绑未绑 / 死锚点 / 无锚页 / 云页候选"四张表只读进 CI；④ 发现队列——T1 结果待人确认后入词表，不入表的保留在报告里可追溯。
- **边界**：T1 只决定"谁进入提案"，采纳仍由构建闸、链接闸、`validateCloudProposalItem` 与人工评审决定；新字段加在类型体深处、hunk 上下文不含类型名时，靠该页 `paths` 的文件级兜底命中（可选增强：`regions: [{path, symbol}]` 用括号/缩进配平解析类型体，解不出即 fail-closed）。
- **分步落地**：
  - **9a 只读审计**：词表 + 负例 + 页面清点 + 四张表，不改运行行为（先看清覆盖面，产出即含 `Client/session.md`）；
  - **9b 适配器归因**：归一化 + T0/T1/T2 + `matched_by`/`discovered` 报告字段；
  - **9c node 迁移**：scope 放宽到云独有模块族，10 个现有页 + `Client/session.md`（登记后）改为 page-centric 绑定并加语义锚点。
- **改动文件**：
  - `packages/docs-tooling/src/shared-docs/core/cloud-param-lexicon.yaml`（新增：**唯一可手工维护的词表**——语义类、正例 token、负例正则与样例、evidence glob、notes）
  - `packages/docs-tooling/src/shared-docs/core/cloud-param-lexicon.ts`（新增：加载 + 校验 + 归一化/匹配/打分，不含词条）
  - `packages/docs-tooling/src/shared-docs/core/cloud-param-lexicon.test.ts`（新增：schema 校验、六种拼写归一、负例样例逐条断言、T1 打分）
  - `packages/docs-tooling/src/shared-docs/core/cloud-source.ts`（`sources` + `symbols`/`discovery` + 锚点存在性校验）
  - `packages/docs-tooling/src/shared-docs/adapters/cloud-source-diff.ts`（hunk 分解、每页 hunk 子集、归因字段）
  - `scripts/docs-workflow/shared-docs-cloud-pages-propose.js`（候选按页而非按 watcher 全页）
  - `scripts/docs-workflow/shared-docs-cloud-param-audit.js`（新增：只读四张表，支持 `--group` / `--json`）
  - `shared-docs/node/cloud-source.yaml`（迁移为 `sources` + page-centric bindings）
  - 各自测试、`scripts/docs-workflow/test-matrix.json`
- **验证命令**：
  - `pnpm test:for-change -- --base origin/master --head HEAD`
  - `node --test` 词表单测（schema 校验 + 每条 `negative_samples` 断言不命中）、审计脚本测试
  - `node scripts/docs-workflow/shared-docs-cloud-param-audit.js --group node --source-repo <SDK> --upstream-repo <docs>`（四张表；`Client/session.md` 出现在"云页候选 — 上游已存在页"；CA-WP10 起 `--upstream-repo` 决定候选是上游页还是云专页，缺证据时只报 `unknown`；同时产出 `cloud-param-lexicon-proposals.json`）
  - `pnpm typecheck && pnpm test:workflow-matrix && git diff --check`
  - 单测须覆盖：六种拼写归一（含 `clusterid`）、负例不命中、T0/T1/T2 与报告字段、锚点缺失 fail-closed、每页只带命中 hunk、T1 提案只写 artifact 不改 YAML。

---

### 阶段 3：前置发现（Discovery，共享基座）

#### CA-WP11：`cloud-discover`——未配置组的云专有面发现与配置提案

**背景。** 层 1 的 unit 只由 `manual.yaml#transforms` 生成，层 2 的 unit 只由 `cloud-source.yaml` 的 watchers × `cloud_pages` 生成；CA-WP9 的云页候选审计又要求这两份文件先存在。新 SDK 因此存在“先有配置才能发现配置”的死结。WP11 在共享基座补一个确定性的发现步骤，覆盖所有 manual-layout 组（含未来注册的 SDK），并对未配置组生成最小配置提案 PR。

**交付形态。** `zdoc` PR：

- `packages/docs-tooling/src/shared-docs/core/cloud-discovery.ts`（新增）：页侧（`lock.next` 上游页正文 + metadata → `scanCloudParamText`）、源侧（显式 `Zilliz Cloud only` 标记、文件内声明/模块名 → 语义锚点；lexicon 缺口）、页/源映射、配置规划与 Markdown 报告。纯函数，Git 与文件读取全部由调用方注入。
- `packages/docs-tooling/src/shared-docs/core/groups.ts`：`sdkRepositoryFor(group)`，约定 `milvus-io/milvus-sdk-<group>`，覆盖表仅 `python: milvus-io/pymilvus`；`guides`/未知组返回 `undefined`。
- `packages/docs-tooling/src/shared-docs/commands/cloud-discover.ts` + `cli-main.ts`：`shared-docs cloud-discover --shared-docs <group> --repo <docs> --source-repo <sdk> [--source-ref] [--source-track] [--source-repository] --out <dir> [--emit-config] [--json]`；只写 `--out`，组文件前后哈希必须一致。
- `.github/workflows/shared-docs-cloud-discovery.yml`（新增）：每周 + dispatch；`discover-manual-groups.js` 出矩阵；每组克隆文档上游（blobless，pin 可读）与 SDK 默认分支；未配置组保留 SDK 历史（blobless）以便 bootstrap pin；上传报告 artifact；唯一写步用内置 `GITHUB_TOKEN` 开一个 Draft PR（作者 `github-actions[bot]`，只加两个文件），并显式 dispatch `site-validation` / `shared-docs-validate` / `localized-docs-validate`（bot PR 不触发 `pull_request`）。
- `scripts/docs-workflow/test-matrix.json`、`.claude/specs/2026-08-31-docs-workflow-code-test-matrix.md`、`deploy/contracts/path-filters.json`、`scripts/sdk-reference-workflow.test.js`、`scripts/validate-workflow-policy.js`：新工作流路径与 writer inventory 同上落齐。
- `runbook/shared-docs-cloud-discovery.md`、`README.md`、`packages/docs-tooling/src/shared-docs/README.md`：lane 操作手册与共享基座 onboarding 说明。

**配置提案契约。**

- 仅当组内无 `cloud-source.yaml` 且存在 `new-cloud-page` 候选时生成；一组一轮一个 PR，分支 `shared-docs-cloud-discovery/<group>-<sha12>`，同组已有 open 发现 PR 时抑制。
- 只新增 `cloud-source.yaml` + `cloud-source.lock.yaml`；`sources` 为一个 source（repository/track + 最小公共 glob），每页一个 watcher（`paths` = 该页全部源文件，`symbols` 仅取 lexicon 分类且在同文件证明的类，`discovery: true`）。
- 生成结果必须过真实 `parseCloudSourceConfig` / `parseCloudSourceLock` / `validateCloudSourceLockShape` / `resolveCloudSourceWatches`；候选页必须在两个上游 pin 都不存在且 basename 不与上游冲突（`CONFIG_SLUG_DUPLICATE` 预检）。
- **bootstrap pin**：lock 钉到最早引入被监视文件的那次提交的父提交（不可得时退化为根提交；浅克隆无历史时退化为扫描 HEAD），让首轮层 2 的 diff 覆盖整个新面；报告与 PR body 标注 `Bootstrap pin`。这类 watcher 必须 path-only（省略 `symbols`）：层 2 的锚点闸在 pin 上探测，而 pin 早于文件存在，声明锚点会 `CLOUD_SOURCE_SYMBOL_NOT_FOUND`；首轮由 `paths`（T2）归因，后续再补锚点。
- 已配置组只出报告，绝不改写人工声明面；`manual.yaml`、`content/`、页正文一律不写。

**安全与降级。**

- 无模型、无 API key；分析步 `persist-credentials: false`；唯一写步用内置 `GITHUB_TOKEN`（bot 作者）并显式 dispatch 校验；该 lane 只读 public SDK 仓，私有 SDK 才需要独立只读凭据（D9）。
- 组级 `fail-fast: false`；SDK 仓不可达时该组失败、其他组继续；pin 不可读 → presence `unknown`、不提案；扫描触顶 → `truncated: true`；交付 token 无写权限 → 报告保留、交付步显式失败；PR 已开但 dispatch 失败 → 按 runbook 对已开 PR 补发，不重跑 job。

**验收。**

- `rust` 实弹：`Client/GlobalCluster.md` 为唯一新页候选；`session`/bulk import 报“已由上游文档覆盖”；config/lock 通过真实 parser；bootstrap pin 指向首引入提交的父提交（`ce8818a9`），首轮 diff 覆盖 2176 行。
- `node` 负例：已有 `cloud-source.yaml` → `proposal: null`。
- 合成组：仅 `manual.yaml` + 一个显式 Cloud-only 的 SDK 文件、无配置 → 一个 watcher、config 可解析、组文件字节不变。
- `guides` 跳过；源仓不可达 / pin 不可读 / 触顶按设计降级。

---

## 4. 通用门禁与安全铁律（所有工作包必须遵守）

1. **路径与测试矩阵闭环**：每张 PR 对所有改动路径运行 `pnpm test:for-change -- <changed-path>...`；若出现未映射路径，必须在同一 PR 补齐 `scripts/docs-workflow/test-matrix.json` 并通过 `pnpm test:workflow-matrix` 与 `pnpm test:workflow-policy`。
2. **分支所有权**：所有工具、工作流、`shared-docs/<group>/` 配置与 `content/` 文件均在 `zdoc` `master` 经 PR 审核合入，严禁直接修改 `devOwnedPaths`；Fetch 与翻译仍保持既有流水线不变。
3. **不抢占生产发布队列**：`shared-docs-manual-update.yml` 与 `shared-docs-cloud-pages-refresh.yml` 均只向候选分支写 PR，绝不接入 `concurrency.group: docs-production-dev`。
4. **验证诚实报告**：每张 PR 交付时须列出精确命令与真实通过记录；本地未运行的 CI-only 校验须显式标明。
5. **模型写作一律走沙盒目录（D8）**：任何让模型产出正文的步骤，都必须把素材写成只读文件放进单元目录、由模型写 `draft.md`、只采集该文件，并且在**目录之外**做校验。提示词里不得出现仓库绝对路径或凭据——沙盒提供的是上下文隔离，不是写屏障，安全性由下游闸兜底。

---

## 5. 待拍板的小决策（均带推荐默认值，不阻塞阶段 0 开工）

| # | 决策点 | 推荐默认值 | 影响范围 |
|---|---|---|---|
| D1 | 阶段 1 是否在首轮就允许 Agent 直接修改候选 PR 中的已有 `content/*.md` 片段？ | **是，默认开启**（用户拍板）：一个只报告"我本来会改什么"的 PR 就是 issue，没有可逐行评审的 diff。因此候选 PR 必须携带它提议的片段，评审人看的是真实改动。`stage_cloud_patches=false` 保留为**报告模式的逃生舱**，仅用于排查。判据：（a）不许出现"构建绿但语义错→事后回滚"，出现即切回 false 排查；（b）`workflow-policy` 把默认值钉成 `true`，防止悄悄退回只报告。 | CA-WP3 |
| D2 | 云侧能力真值（`zdoc-matrix`）在 GitHub Actions 中如何供给？ | 通过定期同步或只读构建产物提供的静态 JSON 快照（`--matrix-snapshot`），缺省时降级为仅用本仓 REST OpenAPI + 现有 `content/`，不在 CI 启动外部 MCP。 | CA-WP2 |
| D3 | 层 2（`shared-docs-cloud-pages-refresh.yml`）的定时频率？ | **已定：每日低峰**（用户拍板）。SDK 源码云侧独有模块的发版频率低于 `web-content` 文档提交，且零 diff 时零模型消耗，因此按日跑的成本可接受；排程放在低峰时段错开 `docs-production-dev` 之外的负载。 | CA-WP6 |
| D3b | 是否给 CA-WP6 加跨运行的模型支出上限/告警？ | **不加**（用户拍板，理由：内容上线优先）。现有预算只有单次运行维度（`MAX_CHANGED_PAGES=30`、`maxGateBuilds`、`maxDiffBytes`、`maxPromptBytes`）。若日后成本失控，先看 `cloud-pages-propose-report.json` 的 `summary` 与 `gate_builds`，再决定是否补上限；不要在没有实际失控证据前先加刹车。 | CA-WP6 |
| D4 | 层 2 是否允许 Agent 提出“新建此前不存在的 `cloud_pages` 页面”？ | **提案不受限，采纳必须人工**：`watchers[].cloud_pages[]` 是提案范围声明，新页照常起草并标 `new_page`，但任何自动路径都不得写 `manual.yaml` 或真 `content/`——沙盒登记只用于取得构建证明，人类在 PR 里确认 slug 与登记后才落地。原设计用 `allow_new_pages` 默认关在**提案**阶段掐掉信号，与本 lane 其余部分"自由提案、绝不自动采纳"的原则相反；它担心的情况（把内部工具类写成公开文档）由人工评审 draft PR 处置，不靠封提案。**CA-WP10 补正（12-05）**：`cloud_pages` 只能登记上游两棵树都不存在的页——构建先占上游身份（含 exclude 页保留的地址），登记上游页必然 `CONFIG_SLUG_DUPLICATE`。因此审计的"云页候选"按 `--upstream-repo` 在 `lock.yaml` 两个 pin 上证明的存在性拆成"上游已存在页（用 transform 或上游改）"与"云专页（可登记）"两张表；缺证据（未给 checkout 或 pin 不可读）只报 `unknown`，不推荐任一动作。 | CA-WP4 / CA-WP5 / CA-WP6 / CA-WP10 |
| D5 | 人的裁决从哪里进入流水线？ | PR **评论**里的结构化回复块（`issue_comment` 驱动），不解析 PR body、不解析自由文本。身份走仓库变量 allowlist，变量未配置时执行器整体关闭；bot 身份一律拒收。每条回复绑定 `proposals_sha256`，提案变了旧回复整体失效。 | CA-WP7 |
| D6 | 新登记的云页落在哪个发布通道？ | 一律 `channel: next`（缺省 `both` 会让新页立刻出现在 current 通道，等于宣称它此前已存在）。通道翻转不新增机制：现有 promote 命令已把 `channel: next` 的云页翻成双通道可见并记 `cloudPagesPromoted`。人可在回复里显式覆盖为 `current` 或 `retire-in-next`。 | CA-WP5 / CA-WP7 |
| D7 | 云页正文提案用哪种 `kind`？ | 新增 `update_cloud_page`（"替换整页正文"，创建与编辑共用，`new_page` 区分），`update_transform_fragment` 保留给共享页 lane 里真正注入 transform 片段的场景。先前因为只有后者能携带正文而复用，导致新页提案的 `kind` 字面撒谎。 | CA-WP1 / CA-WP5 |
| D8 | 模型写作的形态：整段回传 JSON，还是写文件？ | **写文件**：每个写作单元一个沙盒目录，只放声明的只读素材，模型只写 `draft.md`，只采集 `draft.md`，验证在工作区之外跑，失败进有界修复回路；超预算**拆单元**而不是截断。参照 `scripts/translation/agenticProvider.js` 的既有实现。注意其真实强制力是**上下文隔离而非写屏障**（生产用 `danger-full-access`），安全性靠下游闸兜底。 | CA-WP2 / CA-WP5 / CA-WP8 |
| D9 | 私有 SDK 源码仓的凭据如何配置？ | **独立只读凭据，绝不复用交付 PAT**（用户拍板："可以加，需要时提醒我就好"）。今天的 `web-content` 与 `milvus-sdk-node` 都是 public，克隆全程匿名、`contents: read` + `persist-credentials: false`、零云侧凭据；将来私有仓的读凭据必须与交付写 PAT 分离，否则一个能读私有源码的 secret 顺带拥有推分支的 write 权限，"分析无写能力"的隔离失效。 | CA-WP6 / 未来 SDK 接入 |
| D10 | watcher 的归因模型：继续按文件 glob，还是引入语义锚点与启发式发现？ | **语义锚点 + 启发式发现**：scope（repo/track/paths）与页绑定分离；每页声明 `symbols: [semantic:*]`；逐 hunk 按 T0 精确 / T1 启发（云倾向分数≥阈值，未入词表也可发现）/ T2 文件兜底归因，每页只带命中它的 hunk；T1 只产生候选与"待归类"提案，**绝不自动改配置或登记新页**。理由是纯文件 glob 同时会"一文件变更拉整组页"（糙）和"云参数在未列文件里就永远漏"（实证 `MilvusClient.session` 与 `Client/session.md`）。 | CA-WP4 / CA-WP5 / CA-WP6 / CA-WP9 |
| D16 | 未配置组是否由 Agent 自动生成 `cloud-source.yaml` 提案？ | **是：每组每轮一个 Draft PR，只加两个文件，人合并 = 采纳**（用户拍板）。发现层只对“没有 `cloud-source.yaml`、且有显式 `Zilliz Cloud only` 无页候选”的组生成；只加 `cloud-source.yaml` + `cloud-source.lock.yaml`，不写 `manual.yaml`、`content/` 或页正文；同组已有 open 发现 PR 时抑制；已配置组只出报告。lock 用 bootstrap pin（最早引入被监视文件的提交的父提交），让合并后的首轮层 2 直接看到整个新面并起草 `new_page` 提案；bootstrap watcher 为 path-only（省略 `symbols`，避免锚点闸在 pin 上 fail-closed），首轮按 `paths` 归因。生成字节全确定性、无模型、无 API key；采纳仍由人合并 PR 决定（与 D4 一致）。理由是未配置的新 SDK 对两层都不可见，而要求人先手写配置等于把“发现”退回人工。 | CA-WP11 |
