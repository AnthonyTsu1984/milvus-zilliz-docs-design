> **落档说明**：本文为 2026-12-01「zilliz-cli 参考文档转 Agent 生产」调研的原文逐字存档（zdoc 会话中 code-reviewer agent 产出）。调研基准：zdoc 本地工作副本（29a6ce34c 时点）+ `origin/dev` 生产态核查 + 上游 GitHub / PyPI 实查，均为 2026-12-01；文中行号以当日代码为准。
>
> **落档后记（2026-12-04）**：正式设计见 [docs/design/13](../../design/13-cli-terraform-generated-reference.md)。文中时点性陈述（版本号、open PR 等）以调研日为准。

## 执行摘要（结论先行）

**结论：把 `zilliz-cli` 参考文档从 Feishu（Lark drive）迁移到「仿 REST 数据面」的 in-repo 源真相 + 生成器 + 契约测试 + 上游 pin/watchdog/refresh 架构完全可行，且收益高于继续维护 Feishu 链路。**

核心依据（已证实事实）：
1. **现状已严重滞后于上游产品**：生产分支 `origin/dev` 当前发布的 CLI 文档来自 Feishu `cliv14`（1.4.x 时代，含 `Overview.md` 共 134 页，最后一次拉取 `2026-12-01T02:35:21Z`）；而 `zilliz-cli` 上游已完成 v2.0 重构（PyPI 最新 `2.0.5`，`2026-11-26` 发布），且在 `2026-11-30 ~ 2026-12-01` 刚刚移除了旧 JSON Model DSL 并全面收敛为纯 Python Click 命令树，新增了 `acl`、`service-account`、`api-key`、`on-demand`、`snapshot`、`model`、`env`、`spark`、`ray`、`pipeline`、`notebook`、`run`、`milvus` 等大量命令组。
2. **上游存在高可信度、可机器提取的结构化真相**：公开仓 `https://github.com/zilliztech/zilliz-cli` 仅是发布镜像与安装脚本，不含源码；真正权威源码位于私有 monorepo `zilliztech/zilliz-cloud` 的 `vdc/zilliz-cli/src/zilliz_cli/`（依赖同仓 `vdc/zilliz-cloud-sdk/src/`）。该仓库已由 `zdoc` 现有 REST 工作流通过 `REST_UPSTREAM_GITHUB_TOKEN` / `PRODUCT_DOC_LINKS_GITHUB_TOKEN` 读取，CI 权限链路现成；且 `vdc/zilliz-cli/scripts/generate_plugin_skills.py` 已证实可通过反射 Click `main` 命令树确定性提取全部命令/选项/类型/枚举/help/分组。
3. **三语现状澄清（重要纠偏）**：在生产分支 `origin/dev` 上，`en` / `zh-CN` / `ja-JP` 三语 `cli/cli/` 均已对齐为 **134 页且 0 路径差**，`v0.1` / `v1.3` 历史目录在三语磁盘上均已清空。在 `master`/`HEAD` 看到的 `zh-CN` 131 页（含 29 个遗留类目页及 `cliv01` 英文内容）是因为 `content/` 属于 `devOwnedPaths`，`master` 仅留存历史快照；`group-paths.js` 仍列出 `i18n/ja-JP/.../cli/{v0.1,v1.3}` 是因为 `registry.ts` 声明了 `retiredPaths` 用于清理归属，并非仍在发布。
4. **推荐架构**：采用与 REST 数据面同构的 **in-repo 命令片段（CLI command fragments）+ 确定性 Markdown 生成器 + 上游 Click 反射提取器（类似 Milvus Go source-tree extractor）+ pin/watchdog/refresh PR 管线**；建议先以「单源多语（内置 `x-i18n`）直接生成 en/zh-CN/ja-JP 并通过 `sync-master-tooling-to-dev.yml` 的 `candidateDerivedPaths` 同步到 `dev`」为终态目标，亦可按分期先落地 en 生成、再切三语直出并彻底下线 Feishu lane 与翻译链路。

---

## 1. 现状全景：当前 CLI 生产链与三语状态

### 1.1 完整生产链路（Feishu -> 三语落站）

**已证实事实：**

1. **Manual 注册表与源定义**：`packages/docs-tooling/src/manuals/registry.ts:281-314` 定义了 `id: 'cli'`、`kind: 'reference'`：
   - 活跃源 `english-v1.4`：Lark `drive`（`root: 'LF1Kf54jFllUBydVk7hcha30nUh'`，`base: 'Lx1bbCdpMaSmJXs8wz5cjsDengf'`，`generatorManual: 'cliv14'`，`version: '1.4.x'`，`snapshotPath: 'packages/docs-tooling/src/lark/meta/snapshots/cliv14-uat-last-success.json'`）。
   - 回退源 `english-v1.3`：`lifecycle: 'fallback'`（`generatorManual: 'cliv13'`）。
   - 退役源：`chinese-v0.1`、`chinese-v1.3`（`lifecycle: 'retired'`）。
   - 中文发布源：`chineseTranslation: local('content/zh-CN/reference/cli/cli')`。注意 `registry.ts:120-127` 硬编码规则：除 `referenceKind === 'restful'` 外，所有 `zh-CN` Reference manual 必须使用 `sourceType: 'local'` 且不能有 fallback。
   - 展示与导航元数据：`sidebar: 'cli'`、`sidebarKey: 'cliSidebar'`、`standalone: true`、`navHref: '/reference/cli/cli/overview'`、`documentIdPrefix: 'cli/cli'`、`landingPage: 'cli/cli/Overview.md'`、`preservedFiles: ['Overview.md']`、`retiredPaths: ['reference/cli/v0.1', 'reference/cli/v1.3']`。
2. **Fetch 阶段（仅拉取英文）**：
   - 入口工作流：`.github/workflows/fetch-docs.yml:6,134,422` 将 `cli` 纳入 `selected_sdk_groups`，调用 reusable workflow `.github/workflows/_fetch-content-group.yml:184-188` 执行 `pnpm docs-tooling publish-group --site en --group cli --stage fetch|validate|publish`。
   - 调度实现：`packages/docs-tooling/src/cli.ts:1398-1441` 识别 `sourceType === 'drive'`，先以 `--source-only` 拉取 fallback `cliv13`，再调用 `packages/docs-tooling/src/lark/cli.js:151-165`（内部加载 `packages/docs-tooling/src/lark/index.js`）拉取 `cliv14`，生成 `content/en/reference/cli/cli/**`、`generated/en/sidebars/cli.sidebar.js`（应用 `sidebar-overrides/en/cli.json:1-7` 注入图标与折叠属性）、保留 master-owned `content/en/reference/cli/cli/Overview.md`，并更新快照 `packages/docs-tooling/src/lark/meta/snapshots/cliv14-uat-last-success.json` 与 `generated/en/manifests/lark-revisions/cli.json`。
   - 校验与落站：`_fetch-content-group.yml:230-248` 执行 `node scripts/validate-generated-sidebars.js --site en` 与 `pnpm run build:en`，产出 checkpoint artifact 后由 `fetch-docs.yml` 发布到 `dev`。
3. **Translation 阶段（生成 zh-CN 与 ja-JP）**：
   - `packages/docs-tooling/src/manuals/derive/workflowUnits.ts:127-137` 生成两个翻译单元：`translation/ja-JP/cli` 和 `translation/zh-CN-reference/cli`（仅 `rest` 被排除）。
   - `.github/workflows/_translate-content-group.yml:179-200` 对 `zh-CN-reference/cli` 生成 completeness receipt（`scripts/translation/create-sdk-cli-completeness-receipt.js`），按 `config/translation/reconciliation-policy.json:74-87,183-196`（`mode: 'automatic'`，`preservedRoots: ['content/en/reference/cli/cli/Overview.md']`）执行增删改对账与 AI 翻译，产物经 `publish-translation.yml` 发布到 `dev`，同步更新 `generated/zh-CN/manifests/reference-translations.json` 和 `.translation-cache/ja-JP.json`。
   - `Overview.md` 额外属于 `reference-landings` 翻译组（`scripts/docs-workflow/group-paths.test.js:58-78`）。
4. **分支所有权（master vs dev）**：
   - `deploy/contracts/master-tooling-sync.json:7-20`：`content`、`generated`、`i18n`、`packages/docs-tooling/src/lark/meta/snapshots`、`sidebar-overrides/en` 均为 `devOwnedPaths`。
   - `deploy/contracts/master-tooling-sync.json:35`：`content/en/reference/cli/cli/Overview.md` 是唯一纳入 `masterAuthoritativePaths` 的 CLI 内容文件（另加 `config/reference-retirements.json`）。
5. **关联外围脚本**：
   - `config/lark-docs.config.ts:245-274,333-334`（由 `pnpm generate:lark-config` 派生并受 `check:lark-config` 校验）仍包含 `cliv13`/`cliv14`。
   - `scripts/doc-publish-bot/publishRequest.js:10` 含 `'cliv14'`；`scripts/doc-publish-bot/bridgeWorkflows.js:14-18` 的 `SDK_ALLOWLIST['zilliz-cli']` 指向外部 `feishu-markdown-bridge` 仓下的 `repos/zilliz-cloud/vdc/zilliz-cli`。
   - `scripts/translation/{calibrate-review-severity,ab-tool-feedback,compare-translation-models}.js` 在评测样本中硬编码引用了 `content/en/reference/cli/cli/DataOperations/DataOperations-Vector/Vector-hybridsearch.md`。

### 1.2 三语现状差异（`origin/dev` vs `master` 核查）

**已证实事实：**

| 维度 | `origin/dev`（生产态） | `origin/master` / `HEAD`（工具态） | 说明 |
| --- | --- | --- | --- |
| `content/en/reference/cli/cli/**` | **134** 个 `.md`（1 `Overview.md` + 133 命令页） | **134** 个 `.md` | 133 命令页均带 `type: docx`、`token: ...`、`cliv14` 关键词，且有 Lark 遗留拼写错误 `displayed_sidbar: cliSidebar`（如 `Cluster-create.md:26`） |
| `content/zh-CN/reference/cli/cli/**` | **134** 个 `.md`（与 EN **0 路径差**，已完成中文化，`cliv14`） | **131** 个 `.md`（比 EN 少 32 页、多 29 个遗留类目页/`Completion/*`/`zilliz-cli.md`，正文为旧 `cliv01` 英文） | `master` 上是因 `content/` 归 `dev` 所有而长期未同步的陈旧树；`config/reference-retirements.json:4-430` 已记录这批历史基线退役项 |
| `i18n/ja-JP/.../current/cli/**` | **134** 个 `.md`（仅 `cli/` 目录，与 EN **0 路径差**，已完成日文化） | **134** 个 `.md`（仅 `cli/` 目录） | 三语生产树均已无 `v0.1` / `v1.3` 文件 |
| `v0.1` / `v1.3` 历史目录 | **磁盘上已不存在** | **磁盘上已不存在**（`packages/docs-tooling/src/validation/validation.test.ts:1189-1200` 显式断言不存在） | 仅以 `retiredPaths` 保留在 `registry.ts:293-294`；`group-paths.js:31` 按 `ownedPaths`（含 `retiredPaths`）推导出 `translationOutputs` 含 `cli/v0.1`、`cli/v1.3`（`group-paths.test.js:51-55`），用于清理保障而非发布 |
| `cliv14` 快照时间戳 | `2026-12-01T02:35:21.131Z`（147 records） | `2026-07-13T10:50:03.592Z`（179 records） | 说明 Feishu 每日仍在定时拉取 `cliv14` |

**页面结构规律（已证实事实）**：
- 现有 133 个命令页分布在 3 个顶层类目 / 26 个资源子目录下：`CloudManagement`（10 子类 52 页）、`Configuration`（7 子类 25 页）、`DataOperations`（9 子类 56 页）。
- **URL slug 100% 规则**：除 `Overview.md` 为 `/cli/cli/overview` 外，其余 133 页全部严格满足 `slug: /cli/cli/<文件名 stem>`（如 `Cluster-create.md` -> `/cli/cli/Cluster-create`）。
- 正文结构高度统一：`# <subcommand>` -> 一句话摘要 -> `## Description{#description}` -> `## Synopsis{#synopsis}`（bash 代码块）-> `## Options{#options}`（参数名/类型/REQUIRED/可选值/说明）-> `## Example{#example}`。

## 2. REST 数据面样板拆解与可复用性评估

**已证实事实（源码级拆解）：**

REST 生产体系实际由「**发布生成链**」和「**上游漂移与刷新链**」两套紧密耦合的子系统构成：

| 组成要素 | REST 数据面实现（权威路径） | 对 `zilliz-cli` 的可复用性 |
| --- | --- | --- |
| **1. In-repo 源真相 Fragments** | `packages/docs-tooling/src/reference/rest/meta/openapi/01-*.json ~ 38-*.json`（现为 38 个分片，非 30 个），每个分片在节点内联 `x-i18n.{zh-CN,ja-JP}` 与生命周期键 `x-added-at`/`x-last-modified`/`x-deprecated-since` | **模式复用，Schema 另定**：CLI 不是 HTTP/OpenAPI，不应硬塞进 OpenAPI JSON；应定义简洁的 `cli-command-fragment.schema.json`（按命令组编号分片，内联 `x-i18n` 与版本键） |
| **2. 侧车元数据（Sidecar Meta）** | `titles.json`（zh-CN 标题->slug 映射，缺失即 fail-closed，`refGen.js:718-723`）、`positions.json`、`descriptions.json`、`admonitions.json`、`fileNameRuleSet.json`、`plane-config.json` | **大幅简化后复用**：CLI 命令名（如 `create`、`describe-policy`）跨语言不翻译且 `slug` 可直接显式声明在 fragment 中，**无需** REST 那样易错的「中文标题反查 `titles.json`」机制；只需少量侧车配置（如 `categories.json` 控制顶层分组顺序、图标、中/日分组名，以及可选 `slug-aliases.json` 保活旧 URL） |
| **3. 确定性生成器与多语直出** | `packages/docs-tooling/src/reference/rest/{index.js,refGen.js}` + Nunjucks 模板 `templates/`，支持 `--lang en-US|zh-CN|ja-JP` 一次输出三语 MDX 与 sidebar；`packages/docs-tooling/src/cli.ts:1442-1487` 编排主语言 + `localizedRestTargets`（ja-JP） | **架构 100% 复用**：新建 `packages/docs-tooling/src/reference/cli/`，同样用 Nunjucks 模板确定性渲染标准 Markdown（保持现有 `Description/Synopsis/Options/Example` 布局）并生成 `cli.sidebar.js` |
| **4. 衍生溯源清单（Derivation Manifest）** | `packages/docs-tooling/src/reference/rest/restDerivationManifest.js` 为 `en`/`zh-CN`/`ja-JP` 各生成 `generated/<locale>/manifests/rest-derivation.json`（记录 `fragmentHashes` + `toolingSha`），构建期由 `scripts/build/write-provenance.mjs:423-451` 强校验防漂移 | **直接复用模式**：引入 `cli-derivation.json`（或泛化为 `derivationManifest.js`），保证 `master` fragments 与 `dev` 生成产物字节级可验证一致 |
| **5. 迁移与生命周期契约** | `meta/fragment-migration.json` + `scripts/verify-rest-fragment-migration.mjs`；`meta/lifecycle-evidence/milvus-2.6.x-bootstrap.json` + `scripts/verify-rest-lifecycle-evidence.mjs`；`pnpm test:rest-publication-contract`（`package.json:33`） | **按需裁剪复用**：`zilliz-cli` 是单产品（仅 Zilliz Cloud，无 Milvus/Zilliz 双目标，也无 2.6.x/3.0.x 双轨过滤），**不需要** `dualTargetStructure`、`milvusTargetHygiene` 或 `x-include-target` 门禁；但**应保留** fragment 清单完整性校验（文件数/命令数/slug 唯一性/无孤儿页）与 `x-i18n` 完整性门禁 |
| **6. 上游提取器 + Pin/Ledger/Mirror Diff** | `meta/upstream/rest-upstream-lock.json`（`milvus-data-plane` 为 `kind: "source-tree"`）+ vendored Go 提取器 `upstreamDiff/milvus/extractor.go` + `upstreamDiff/{lock,ledger,diff,mirror,candidates,assembler,applier}.js` | **高度可复用**：与 Milvus data-plane（无 OpenAPI、靠 Go AST 提取骨架）**同构**！CLI 只需把 Go AST 提取器替换为 **Python Click 反射提取器**，产出结构化 command skeleton JSON，再复用 pin + ledger + mirror diff（结构变更自动镜像、保留本地 prose/example/x-i18n）模式 |
| **7. Watchdog + Auto-Refresh PR** | `.github/workflows/rest-upstream-drift-watchdog.yml`（每日只读扫漂移 + 单飞派发）+ `rest-upstream-refresh.yml`（针对 `master` 开 Draft PR，不抢 `docs-production-dev` 队列） | **直接复用架构**：每日只读比对 `zilliztech/zilliz-cloud` pin commit 下的 `vdc/zilliz-cli` 骨架；有漂移则自动开针对 `master` 的 refresh PR |
| **8. `master` -> `dev` 自动派生同步** | `deploy/contracts/master-tooling-sync.json:37-49` 的 `candidateDerivedPaths` + `scripts/docs-workflow/regenerate-sync-candidate.js:20-51` + `sync-master-tooling-to-dev.yml:129-163` | **直接复用**：CLI 片段合并到 `master` 后，sync PR 自动重跑 `docs-tooling publish-group --group cli` 并更新三语产物、sidebar、`cli-derivation.json` 和 `localization-inputs.inventory.json` |
| **9. 变更测试选择矩阵** | `scripts/docs-workflow/test-matrix.json`（entry 13/14/32/68）配合 `pnpm test:for-change` 与 `pnpm test:workflow-matrix` | **必须同步扩展**：新增 `cli-reference-fragments` 与 `cli-upstream-pipeline` 矩阵条目，并更新 `manual-registry-and-workflow-units` |

**附：与本仓另一种非 Feishu 样板 `shared-docs`（`node` SDK，Design 10）的对比**（已证实事实：`registry.ts:440-455`、`shared-docs/node/source.yaml`）：
- `shared-docs` 适合「上游已有外部 Markdown 文档仓（如 `milvus-io/web-content`）」的 SDK，仅生产英文，中/日仍走通用 AI Translation。
- `zilliz-cli` 没有外部多语拆页文档仓（`vdc/zilliz-cli/docs/command-reference.md` 是约 75KB 的单页手写汇总，且已落后于新命令），其真相是代码里的 Click 定义。因此 **REST 数据面范式（in-repo 结构化 fragments + 确定性生成器 + 源码提取器）显著优于 `shared-docs` 范式**。

## 3. CLI 上游真相评估

### 3.1 权威真相定位

**已证实事实：**
- **公开仓 `zilliztech/zilliz-cli`**（`master`，最后推送 `2026-11-26`）：根目录仅有 `.claude/`、`.github/`、`README.md`、`docs/`（`best-practices.md`、`roadmap.md`）、`install.sh`、`install.ps1`、`LICENSE`。**不含任何 Python 源码，不能作为命令定义真相源**。
- **PyPI 包 `zilliz-cli`**（当前 `2.0.5`，依赖 `click>=8.1.0`, `httpx>=0.25.0`, ...）：反映公开发布版本，但滞后于 `master` 开发态且不携带内部文档/overlay；此外 `zilliz-cloud` 依赖包尚未发布到 PyPI（HTTP 404）。
- **私有 monorepo `zilliztech/zilliz-cloud` 下的 `vdc/zilliz-cli/`**：**唯一权威源码真相**。
  - 包含 `pyproject.toml`（`version = "2.0.5"`，命令入口 `zilliz` 与别名 `zz`）、`CHANGELOG.md`（严格 Keep a Changelog 格式，CI 强制校验）、`src/zilliz_cli/cli.py`、37 个命令模块 `src/zilliz_cli/commands/*.py`、`src/zilliz_cli/builtin_models/acl-actions.json`。
  - 关键近期重构（已证实 commit）：`4ac6061ba7`（`2026-12-01`，`refactor(sdk,cli): remove JSON model DSL and CommandFactory interpreter (#11730)`）与 `b4d6fc0931`（`2026-11-30`）已将全部命令统一收敛为原生 **Click 装饰器** + `vdc/zilliz-cloud-sdk` 传输层。
  - `zdoc-matrix` 中的 `cli_dataplane`（`last_verified: 2026-10-28`，`commit: null`）仅是数据面命令支持度矩阵快照，不涵盖控制面与配置命令，只能做交叉核验而非文档源真相。

### 3.2 机器提取可行性与关键技术细节

**已证实事实：**
1. `vdc/zilliz-cli/src/zilliz_cli/cli.py` 使用 `_SectionGroup(click.Group)`：
   - `_LAZY_BUILTIN_COMMANDS` 显式列出全部顶层命令/组及其 `hidden` 标记（`cli.py:24-265`）。
   - `main.add_section(...)` 显式声明了 6 个官方分组（`cli.py:372-432`）：`Getting Started`、`Cloud Management`、`Data Operations`、`Local Development`、`AI & Compute`、`Configuration`。
   - 全局选项定义在 `main` 上：`--output/-o`、`--api-key`（envvar `ZILLIZ_CLOUD_API_KEY`/`ZILLIZ_API_KEY`）、`--no-header`、`--query/-q`、`--version/-V`（`cli.py:345-360`）。
2. `vdc/zilliz-cli/scripts/generate_plugin_skills.py:137-196` 已在生产中验证了 **Python 运行时反射 Click 树** 的可行性：将 `vdc/zilliz-cli/src` 和 `vdc/zilliz-cloud-sdk/src` 加入 `sys.path`，导入 `zilliz_cli.cli.main`，遍历 `list_commands` / `get_command` 与 `cmd.params`，可读出每个命令的 `help`、`hidden`、`params`（含 `opts`、`type`、`click.Choice.choices`、`default`、`required`、`_model_required`、`multiple`、`is_flag`、`envvar`、`help`）及自定义属性（`zilliz_has_body`、`zilliz_has_pagination`、`zilliz_dedicated_only`）。
3. **需注意的两个坑（已证实事实）**：
   - `zilliz_cli/core/sdk_client.py:25-33` 在模块 import 顶层导入了 `zilliz_cloud.*`（来自同仓 `vdc/zilliz-cloud-sdk/src`）。因此运行时反射提取器在检出 `zilliztech/zilliz-cloud` 时，必须同时 sparse-checkout `vdc/zilliz-cli` 和 `vdc/zilliz-cloud-sdk` 两个目录，并安装轻量运行时依赖（`click`、`requests`、`rich`、`questionary`、`pyyaml`、`jmespath`），**不能**只检出单目录。
   - `generate_plugin_skills.py` 故意跳过了顶层单命令（如 `login`/`logout`/`whoami`/`quickstart`/`run`）、嵌套三级子命令组（`isinstance(cmd, click.Group)`）以及 `_OVERLAY_DOCUMENTED_OPS`（11 个命令）。`zdoc` 的 vendored Python 提取器必须**递归遍历整个 Click 树**（含 `click.Argument` 和多层子命令，同时保留 `hidden` 标记供过滤/决策）。
   - 部分必填语义写在运行期 helper 里而非 `@click.option(required=True)`（例如 `data_plane.py:24-26,64-66` 的 `_require_unless_body(collection_name, "--name", body, "collectionName")`）。Click 反射能从 `help` 文本（`(unless --body)`）提取一部分，或通过轻微 AST 辅助检查 `_require_unless_body` 调用补齐。

### 3.3 漂移风险与防护手段

**分析与推断：**
- **为什么不需要、也不应该让 Agent 纯手工维护 fragments**：CLI 在 `2026-11-30 ~ 12-01` 两天内就有 8+ 次架构与命令提交，高频迭代下手工维护必然迅速漂移。
- **REST 的「Pin + 提取器 + Watchdog + Mirror-Model Refresh PR」模式完美适配 CLI**：
  1. **结构真相全自动提取并镜像**：命令名、子命令路径、flags、短选项、类型、enum choices、default、envvar、`hidden` 状态、`--body`/`--all` 支持均由 vendored Python 提取器从 pinned `zilliztech/zilliz-cloud` commit 确定性产出 `cli-upstream-skeleton.json`。
  2. **文案与示例归 in-repo fragments 所有（Mirror 合并保护）**：Click docstring 往往过短、缺少完整 `Description`（如 CU 规格说明、BYOC 提示 Admonition）和 `Example` 代码块。采用 REST `2026-10-30` mirror model（`.claude/specs/2026-10-30-rest-upstream-mirror-model.md`）：结构变化确定性覆盖到 fragment，已有节点的英文精修文案、示例、Admonition 与 `x-i18n`（zh-CN/ja-JP）自动保留；仅对新增命令/新增选项触发受控 AI 补写描述与翻译，并在 PR 中人工评审。
  3. **发布锚点选择（关键差异点）**：REST 控制面跟踪 `zilliztech/zilliz-cloud` `master`；但 CLI 面向终端用户通过 PyPI / `install.sh` 分发，若追踪 `master` 可能提前暴露尚未发版的新命令（如 `master` 上已切到 `zilliz-cloud-sdk` 的未发布改动）。**推荐按「release tag / 发布 commit」pin（例如以 `zilliztech/zilliz-cli` 的最新 release tag `zilliz-v2.x.y` 对应的 `zilliz-cloud` commit，或 `vdc/zilliz-cli/pyproject.toml` 版本变更 commit 为准）**，在 Watchdog 中区分「未发版 master 改动」与「已发版 release 漂移」（详见第 5 节开放决策点）。

## 4. 推荐方案设计

### 4.1 整体架构与目录布局

参照 `packages/docs-tooling/src/reference/rest/`，建立对等的 `packages/docs-tooling/src/reference/cli/`（均归 `master` 所有）：

```text
packages/docs-tooling/src/reference/cli/
  contracts/
    cli-command-fragment.schema.json       # 命令分片 JSON Schema
    cli-fragment-inventory.schema.json     # 分片清单 Schema（对标 fragment-migration.json）
    cli-upstream-lock.schema.json          # 上游 pin lock Schema
    cli-upstream-skeleton.schema.json      # Click 提取器骨架 Schema
    cli-upstream-ledger.schema.json        # 采纳/忽略/推迟决策账本（如 hidden 命令）
  meta/
    commands/                              # 按资源组编号分片，例如：
      01-auth-and-config.json              # login/logout/whoami/switch/configure/context/quickstart/...
      02-cluster.json                      # cluster *
      03-backup.json                       # backup *
      ...
      20-collection.json                   # collection *
      21-vector.json                       # vector *
      ...
    categories.json                        # 顶层类目顺序、icon、collapsed、zh-CN/ja-JP 标签
    fragment-inventory.json                # 精确声明全部 fragment 文件与命令数（防漏/防漂移）
    upstream/
      cli-upstream-lock.json               # pin zilliztech/zilliz-cloud commit + releaseVersion
      ledger.json                          # 对 hidden/internal/实验命令的显式 defer/ignore 记录
  templates/
    command.md.njk                         # 单命令页 Nunjucks 模板（兼容现有 Docusaurus MDX 语法）
  extractor/
    extract_cli_skeleton.py                # vendored Python Click 反射提取器（仅依赖 click 等）
  upstreamDiff/
    lock.js / ledger.js / diff.js / mirror.js / assembler.js / applier.js
  index.js                                 # CLI 生成入口（对标 rest/index.js）
  refGen.js                                # 渲染 en/zh-CN/ja-JP Markdown + cli.sidebar.js
  cliDerivationManifest.js                 # 产出 generated/<locale>/manifests/cli-derivation.json
  *.test.js                                # 契约测试与单测
```

### 4.2 Fragment Schema 与中文标题/Slug 映射设计

**建议的单个命令节点结构（精简示意，推断设计）：**

```json
{
  "id": "cluster.create",
  "command": ["zilliz", "cluster", "create"],
  "category": "CloudManagement",
  "group": "Cluster",
  "filePath": "CloudManagement/CloudManagement-Cluster/Cluster-create.md",
  "slug": "/cli/cli/Cluster-create",
  "sidebarLabel": "create",
  "sidebarPosition": 1,
  "lifecycle": { "addedSince": "v0.1.x", "lastModified": "v2.0.5", "deprecatedSince": null, "beta": false },
  "summary": "This operation creates a new cluster.",
  "description": "...",
  "admonitions": [{ "placement": "afterDescription", "type": "info", "title": "Notes", "body": "..." }],
  "options": [
    {
      "flags": ["--name"],
      "type": "string",
      "required": true,
      "requiredUnless": null,
      "choices": null,
      "default": null,
      "envvar": null,
      "description": "Indicates the cluster display name.",
      "x-i18n": {
        "zh-CN": { "description": "指定集群显示名称。" },
        "ja-JP": { "description": "クラスターの表示名を指定します。" }
      }
    }
  ],
  "examples": [
    { "caption": null, "code": "zilliz cluster create --name my-cluster --type serverless --region aws-us-west-2" }
  ],
  "x-i18n": {
    "zh-CN": { "summary": "此操作将创建一个新集群。", "description": "..." },
    "ja-JP": { "summary": "この操作は新しいクラスターを作成します。", "description": "..." }
  }
}
```

**为什么比 REST 更简洁（关键优化）**：
- **彻底取消 `titles.json` 反查机制**：REST 需要 `titles.json` 是因为其英文/中文页面名由 `summary` 翻译文本动态 slugify（`refGen.js:479,718-723`）；而 CLI 的命令页 `sidebar_label`、`title`（如 `"create | Cloud"`）、`slug`（`/cli/cli/Cluster-create`）和相对路径在三语中**完全一致**（已证实：`origin/dev` 上 `en`/`zh-CN`/`ja-JP` 的 `Cluster-create.md` 均使用 `slug: /cli/cli/Cluster-create` 和 `sidebar_label: "create"`）。因此把 `slug` 和 `filePath` 直接固化在 fragment 中，并由契约测试校验全局唯一性，就能避免 REST 常见的「漏配 `titles.json` 导致 `build:zh-CN` 失败」问题。
- **固定模板区块名内置本地化字典**：`Description` / `说明` / `Description`、`Synopsis` / `语法` / `構文`、`Options` / `选项` / `オプション`、`Example` / `示例` / `例` 由生成器按 locale 静态映射，无需每页重复存储。
- **同步清理历史脏数据**：生成器产出不再包含 `type: docx`、`token: ...`、`cliv14` 关键词和拼写错误字段 `displayed_sidbar: cliSidebar`。

### 4.3 现有 134 页（en/zh/ja）迁移与历史目录清理方案

1. **Bootstrap 种子转换（保真零退化）**：
   - 写一次性转换脚本，以 **`origin/dev`**（注意：不是 `master` 上陈旧的 zh-CN！）的三语 `cli/cli/` 133 个命令页为输入，解析出初始的 `meta/commands/*.json`（携带现有精修英文描述、Admonition、示例以及已翻译好的 zh-CN / ja-JP `x-i18n`），同时保持所有 133 页的 `filePath` 和 `slug` 100% 不变。
   - **不丢失人工润色内容**：随后用 Click 反射提取器对 pinned `zilliz-cli` 跑首次 diff，清晰列出「已有 133 页中参数漂移项」与「v2.0 新增命令组」，分批评审合入（避免一次 PR 改动上百页导致无法审查）。
2. **`Overview.md` 归属**：
   - 继续保留 `content/en/reference/cli/cli/Overview.md` 在 `masterAuthoritativePaths`（`deploy/contracts/master-tooling-sync.json:35`）与 `preservedFiles: ['Overview.md']`（`registry.ts:293`），手写维护快速开始和导览；若选择全三语直出，可将 `zh-CN`/`ja-JP` 的 `Overview.md` 也纳入 `meta/overview.json` 或继续由 `reference-landings` 翻译组管理。
3. **遗留目录与 `config/reference-retirements.json` 清理**：
   - `content/{en,zh-CN}/reference/cli/{v0.1,v1.3}` 与 `i18n/ja-JP/.../cli/{v0.1,v1.3}` 磁盘上已为空；待 Feishu 源彻底下线后，可评估保留或移除 `registry.ts:293-294` 中的 `retiredPaths`（若确认 `dev` 与历史清理已完成，可一并清理 `group-paths.test.js:53-54`；若保留作为防回归守卫则不动）。
   - 若 CLI 切换为与 REST 相同的三语直出（脱离 `zh-CN-reference` 翻译清单），`config/reference-retirements.json:4-430` 中 61 条 `manual: "cli"` 历史退役记录可随 CLI 从 `translationManifest.ts` 豁免而清理（需确认 `assertRetirementsMatchManifest` 与相关单测约束）。

### 4.4 Feishu Lane 下线方式（参考本仓先例）

本仓存在两个直接可参考的先例：
- **先例 A（Node SDK，Design 10 R2-b）**：`packages/docs-tooling/src/manuals/registry.ts:440-455` 直接移除旧 Lark drive 链（`english-v2.4 -> v3.0`），替换为单一非 Lark 源；`content-groups.test.js:35-45` 断言 `sourceSnapshots.length === 0` 且 `hasLarkSources === false`。
- **先例 B（REST，`sourceType: 'rest'`）**：`registry.ts:519-552` 将 `en` 与 `zh-CN` 均绑定到 `rest(...)`，`workflowUnits.ts:130` 将其排除出 `TRANSLATION_UNIT_ORDER`，`translationManifest.ts:516`、`validation/translation.ts:217,273`、`bootstrap-state.js:277,524` 豁免通用翻译。

对应 `cli` 的下线改动点清单（需按顺序协同变更）：
1. **`packages/docs-tooling/src/manuals/schema.ts:24,48-59` & `registry.ts:120,281-314`**：
   - 新增 `sourceType: 'cli'`（或更通用的 `'spec'`，复用与 `'rest'` 相同的无 Lark root/base/snapshot 校验规则）；
   - 将 `cli` 的 `sources` 替换为 `canonical: cli('packages/docs-tooling/src/reference/cli/meta/commands')`（及 `chineseTranslation` 若三语直出）；移除 `chinese-v0.1`、`english-v1.3`、`chinese-v1.3`、`english-v1.4` 四个 Lark drive 源；
   - 放宽 `registry.ts:120` 的守卫，从 `referenceKind !== 'restful'` 扩展为「spec-generated reference（`restful` / `cli`）」允许非 `local` 的 `zh-CN` 源。
2. **`packages/docs-tooling/src/cli.ts:1392-1555` & `workflows/groups.ts:48-58,157-188`**：
   - 在 `defaultFetch` 增加 `source.sourceType === 'cli'` 分支，调用 `packages/docs-tooling/src/reference/cli/index.js` 生成 `en` + `ja-JP`（`site=en`）与 `zh-CN`（`site=zh-CN`）及 `cli-derivation.json`；
   - 在 `groups.ts` 将 `cli` 加入 `chineseGroupOrder()` 与 `ownedPaths()` 的 localized target / derivation manifest 集合。
3. **Workflow 与翻译豁免**：
   - `.github/workflows/fetch-docs.yml`：若走三语直出，增加 `publish_cli_zh-CN`（与 `publish_rest_zh-CN` 对称，见 `fetch-docs.yml:443-456`）并在 `workflowUnits.ts` 同步添加 `source/cli-zh-CN`、从 `TRANSLATION_UNIT_ORDER` 移除 `cli`；
   - `scripts/translation/{bootstrap-state.js,migrate-ja-publication-manifest.js,reconciliation-policy.js}` 与 `packages/docs-tooling/src/{reference/translationManifest.ts,validation/translation.ts}`：将 `rest` 豁免逻辑泛化为 spec-generated manuals（`['rest', 'cli']`）；
   - 重跑 `pnpm generate:lark-config` 从 `config/lark-docs.config.ts` 移除 `cliv13`/`cliv14`；清理 `scripts/doc-publish-bot/publishRequest.js:10` 中的 `'cliv14'`；
   - `packages/docs-tooling/src/lark/meta/snapshots/cliv14-uat-last-success.json`：切完后通过 `dev` 同步或清理 PR 移除（注意它当前属于 `devOwnedPaths`，不能在 `master` 直接改而不处理同步契约）。

### 4.5 `master` / `dev` 分支所有权落地

对照 `deploy/contracts/master-tooling-sync.json` 与 `scripts/docs-workflow/{master-tooling-sync.js,regenerate-sync-candidate.js}`：
- **`master` 所有（PR 评审修改）**：
  - `packages/docs-tooling/src/reference/cli/**`（含 `meta/commands/*.json`、`meta/categories.json`、`meta/fragment-inventory.json`、`meta/upstream/*`、生成器、提取器、契约测试）
  - `content/en/reference/cli/cli/Overview.md`（保留在 `masterAuthoritativePaths`）
  - `.github/workflows/cli-upstream-drift-watchdog.yml`、`cli-upstream-refresh.yml`
- **`candidateDerivedPaths`（由 `sync-master-tooling-to-dev.yml` 在合并候选提交上自动确定性重生成，两端均禁止手改）**：
  - `content/en/reference/cli/cli`
  - `content/zh-CN/reference/cli/cli`
  - `generated/en/sidebars/cli.sidebar.js`
  - `generated/zh-CN/sidebars/cli.sidebar.js`
  - `generated/en/manifests/cli-derivation.json`
  - `generated/zh-CN/manifests/cli-derivation.json`
  - `generated/ja-JP/manifests/cli-derivation.json`
  - `i18n/ja-JP/docusaurus-plugin-content-docs-reference/current/cli/cli`
- 同步更新 `scripts/docs-workflow/master-tooling-sync.js:10-22`（`SUPPORTED_CANDIDATE_DERIVED_PATHS`）与 `scripts/docs-workflow/regenerate-sync-candidate.js:20-51`（Phase 1 增跑 `--group cli` 的 `en`/`zh-CN` `publish-group`）及 `scripts/build/write-provenance.mjs:423-451`（校验 `cli-derivation.json`）。

### 4.6 测试矩阵（`pnpm test:for-change`）新增映射

需同步更新 `scripts/docs-workflow/test-matrix.json` 与 `.claude/specs/2026-08-31-docs-workflow-code-test-matrix.md`：
1. **新增 `cli-reference-fragments` 条目**：覆盖 `packages/docs-tooling/src/reference/cli/{meta/commands/**,meta/categories.json,meta/fragment-inventory.json,templates/**,index.js,refGen.js,cliDerivationManifest.js,*.test.js}` 及 `scripts/verify-cli-*.mjs` -> 映射到 `pnpm test:cli-publication-contract` + `pnpm test:workflow-matrix` + `git diff --check`。
2. **新增 `cli-upstream-pipeline` 条目**：覆盖 `packages/docs-tooling/src/reference/cli/{extractor/**,upstreamDiff/**,meta/upstream/**,contracts/**}`、`scripts/cli-upstream/**`、`.github/workflows/cli-upstream-*.yml` -> 映射到 `pnpm test:cli-upstream` + `pnpm test:cli-publication-contract` + `pnpm test:workflow-policy` + `pnpm test:workflow-matrix`。
3. **更新既有条目**：`manual-registry-and-workflow-units`、`master-tooling-sync`、`evidence-fetch-publication`（当 `cli` 迁入 `candidateDerivedPaths` 并移除 `lark-revisions/cli.json` 后同步调整路径集合）。

## 5. 分期计划、验证闸门与开放决策点

### 5.1 分期实施计划

| 分期 | 目标与交付物 | 必须通过的验证闸门 |
| --- | --- | --- |
| **Phase 0：Schema + Bootstrap + 影子验证（不切生产）** | 1. 落地 `packages/docs-tooling/src/reference/cli/`（Schema、生成器、`cliDerivationManifest.js`、契约脚本 `verify-cli-fragment-inventory.mjs`）；<br>2. 从 `origin/dev` 三语 133 页 bootstrap 生成初始 `meta/commands/*.json`（100% 保持原 slug 与文件树）；<br>3. 在临时目录生成 en/zh-CN/ja-JP 并与 `origin/dev` 做结构与链接 diff 审计。 | `pnpm test:cli-publication-contract`、`pnpm test:workflow-matrix`、`pnpm typecheck`、`git diff --check`；临时目录 diff 确认 133/133 slug 零变化、无断链 |
| **Phase 1：Click 提取器 + 上游 Pin & Watchdog（只读）** | 1. 落地 `extractor/extract_cli_skeleton.py` + `cli-upstream-lock.json` + `ledger.json`；<br>2. 落地只读 `cli-upstream-drift-watchdog.yml`，对 pinned `zilliz-cloud` commit 跑通 Click 反射提取与漂移报告；<br>3. 输出 `cliv14`（133 页）vs `v2.0.5` 的全量差距清单（新增命令、变更 flags、废弃命令）。 | `pnpm test:cli-upstream`（含固定 Click fixture 的 hermetic 单测）、Python 提取器单测、`pnpm test:workflow-policy`；watchdog artifact 输出结构化 drift report |
| **Phase 2：生产发布切换 + Feishu Lane 下线** | 1. `registry.ts` / `schema.ts` / `cli.ts` / `groups.ts` / `workflowUnits.ts` 接入 `sourceType: 'cli'` 并移除 `cliv13`/`cliv14` Lark drive 源；<br>2. 接入 `master-tooling-sync.json` `candidateDerivedPaths`、`regenerate-sync-candidate.js` 与 `write-provenance.mjs`；<br>3. 若选三语直出，同时豁免通用 Translation 管道并更新 `reconciliation-policy.json` / `config/reference-retirements.json`；<br>4. 更新 `test-matrix.json`、`lark-docs.config.ts`、`publishRequest.js`。 | `pnpm test:for-change -- --base origin/master --head HEAD` 全部命令并集 + `pnpm test:cli-publication-contract` + `pnpm test:workflow-policy` + `pnpm test:replay:all` + `pnpm check:localization-input-inventory` + `pnpm check:lark-config` + `pnpm build:en` + `pnpm build:zh-CN`；受控 `publish=false` replay 验证 `sync-master-tooling-to-dev` 与 `fetch-docs` |
| **Phase 3：自动 Refresh PR 管线 + 补齐 v2.0.x 新命令** | 1. 落地 `cli-upstream-refresh.yml`（single-flight gate + mirror-model assembler + 新增字段/命令 AI 描述与三语翻译 + 开 Draft PR 到 `master`）；<br>2. 分批把 `v2.0.5` 新增命令组（`snapshot`、`service-account`、`api-key`、`on-demand`、`model`、`env`、`spark`、`ray`、`pipeline`、`notebook`、`run`、`milvus` 等）通过评审 PR 补齐上线。 | 同 Phase 2 门禁 + 首次真实 refresh PR 人工审阅验收 + 线上 404/外链巡检通过 |

### 5.2 主要风险与缓解措施

1. **提取器运行时依赖 `zilliz-cloud-sdk`**：`zilliz_cli/core/sdk_client.py` 顶层导入了同仓私有包 `zilliz_cloud`。**缓解**：CI sparse-checkout 同步拉取 `vdc/zilliz-cli` 与 `vdc/zilliz-cloud-sdk` 并在隔离 venv 安装依赖；若未来 `zilliz-cloud-sdk` 引入重依赖或平台相关二进制，再补充轻量 stub/AST fallback。
2. **部分必填条件写在命令函数体而非 Click 声明**：如 `_require_unless_body(...)`（`data_plane.py:24-26`）。**缓解**：提取器同时解析 `help` 中的 `(unless --body)` 与函数体 AST 中的 `_require_unless_body` 调用，或将无法静态识别的必填约束放入 fragment 人工校验段并在 PR body 标出。
3. **三语直出导致 `build:en`（含 `ja-JP`）与 `build:zh-CN` 强耦合**：如 `AGENTS.md` 所述，`build:en` 包含 `ja-JP` provenance 校验。**缓解**：像 REST 一样在 `cli-upstream-refresh.yml` 合入 `master` 前即要求 `x-i18n` 三语完整（fail-closed），由 `sync-master-tooling-to-dev.yml` 统一在 candidate 上同时重生成三语并跑双站 build。
4. **`v1.4.x` -> `v2.0.x` 存在命令/分组重组风险**：例如 `zilliz-cli` 2.0 `cli.py` 将顶层分组从 3 个扩展为 6 个（新增 `Getting Started`、`Local Development`、`AI & Compute`），且原 `Auth-*` 命令（`login`/`logout`/`whoami`/`switch`）在 2.0 中为顶层命令（`auth` 组已标 `hidden: true`）。**缓解**：Phase 0 先 100% 保持现有 133 个 URL slug 与 3 类目不动，将「生产链切换」与「v2.0 信息架构改版」解耦，改版时如有 slug 变动配套 Nginx 301 重定向。

### 5.3 需要用户拍板的开放决策点

1. **三语生成策略：完全对标 REST（三语直出 `x-i18n`，彻底脱离 AI Translation 管道）vs 仅英文 spec-generated（zh-CN/ja-JP 继续走现有 Translation 管道）？**
   - 推荐：**完全对标 REST 三语直出**（与 REST 架构统一、零翻译排队延迟、无 `reference-translations.json` 退役对账摩擦，且 CLI 文案体量远小于 Guides）。若希望 Phase 2 改动面最小，可先走「en 直出 + zh/ja 保留 Translation」（类似 `node` 的 `shared-docs`），后续再切三语直出。
2. **上游 Pin 锚点：追踪已发布 Release Tag（如 `zilliztech/zilliz-cli` 最新 tag `zilliz-v2.x.y` 对应 commit）还是追踪 `zilliztech/zilliz-cloud` `master`？**
   - 推荐：**追踪已发布 Release（按 `pyproject.toml` version / release tag 对齐的 `zilliz-cloud` commit）**，避免把尚未发版到 PyPI/install.sh 的命令提前发布到公开文档；同时可在 Watchdog 中以 `info` 级别提示 `master` 未发布变动。
3. **v2.0 新增命令与隐藏命令（`hidden=True`）的收录边界**：
   - `cli.py` 中有 6 个显式 `hidden=True` 命令（`info`、`auth`、`update`、`history`、`completion`、`acl`、`stage`、`sa`），而当前 `cliv14` 文档里包含了 `History-*` 和 `Auth-*`；此外 2.0 新增了 `Local Development`（`milvus`）和 `AI & Compute`（`model`/`env`/`spark`/`ray`/`pipeline`/`notebook`/`run`）。需要拍板：
     - `hidden` 命令是默认不收（通过 `ledger.json` 标记 `ignored`）还是保留历史已发布的 `history`/`auth`？
     - `AI & Compute` / `Local Development` 是全部进 `zilliz-cli` 公开参考文档，还是按 GA / Preview 阶梯开放？
4. **侧边栏信息架构**：保留现有 3 大类（`Cloud Management` / `Configuration` / `Data Operations`）以兼容 `sidebar-overrides/en/cli.json`，还是在 Phase 3 对齐 `zilliz --help` 的 6 大类（新增 `Getting Started`、`Local Development`、`AI & Compute`）？
5. **CLI 命令页的 `Overview.md`**：继续作为 `masterAuthoritativePaths` 手写维护（并手动把安装/快速开始更新到 v2.0，例如补充 `zz` 别名与 `curl` 安装脚本），还是也由生成器自动生成「Command Categories」索引段落避免链接过期（当前 `Overview.md:40-61` 的相对链接 `./Cluster-create` 依赖扁平 slug，而 `zh-CN/Overview.md:48-69` 混用了深层路径）？
