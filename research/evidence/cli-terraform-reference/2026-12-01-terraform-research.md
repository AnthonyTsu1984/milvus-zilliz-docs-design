> **落档说明**：本文为 2026-12-01「Terraform Provider 参考文档绿地接入」调研的原文逐字存档（zdoc 会话中 code-reviewer agent 产出）。上游事实（docs 覆盖度 / release 节奏 / provider.go 注册表）为 2026-12-01 GitHub API + raw 文件实查；zdoc 侧行号以当日代码为准。
>
> **落档后记（2026-12-04）**：正式设计见 [docs/design/13](../../design/13-cli-terraform-generated-reference.md)。文中「rust 绿地试点尚未落地（设计稿待评审）」已过时——rust 已于 2026-12-02 全部落 dev（zdoc master e24d02988c，设计仓 PR #107 有复盘）；这不改变第 2 节的结论（Terraform 的 docs 是 schema 渲染产物、无能力真值模型，仍不满足整册模式的前提）。

# Terraform 参考文档「Agent 自行生产」调研报告（zdoc / terraform 面）

## 结论先行（TL;DR）

**推荐方案：REST 式 in-repo fragments + 生成器（方案 a）为骨架，吸收方案 c 的两点——provider schema 机械派生能力真值 + UAT3 实测验证。不推荐 shared-docs manual lane 作为主通道。**

核心理由（每条后附证据）：

1. **上游真相质量出乎意料地好且完全机器可读**：provider repo 的 docs/ 覆盖度是 22/22 resources + 19/19 data sources 全覆盖，且由 `tfplugindocs` 从 provider schema 生成（能力真值 = schema，文档 = schema 的渲染）。这意味着 agent 生产 fragments 的输入是「pinned release 的 `terraform providers schema -json` 输出 + upstream docs 叙述种子」，两个都拿得到。
2. **本仓库 REST 面的生产、同步、漂移、契约基建可以几乎原样复用**：`rest-upstream-lock.json`（pin）、`rest-upstream-refresh.yml`（单飞 + agent 决策 + 草稿 PR）、`rest-upstream-drift-watchdog.yml`（每日漂移）、`regenerate-sync-candidate.js`（sync 时在 dev 重生成）、`test:rest-publication-contract` 三重校验——terraform 只需要换上游源类型（provider release 而非 OpenAPI 文件）。
3. **matrix 数据集已经有 terraform 面**（`terraform_provider` source、axis `terraform`、参数级 cells），漂移比对的真值引擎现成。
4. **shared-docs lane 的 rust 绿地试点至今是未落地的设计稿**（`tmp/2026-10-25-sdk-shared-docs-pipeline-design.md` 状态「设计稿（待评审确认，未实施）」，master 的 `shared-docs/` 只有 guides 和 node），且该模式 zh 依赖翻译 lane、无能力真值模型，不适合作为 terraform 的首发通道。

---

## 1. 上游真相评估

### 1.1 已证实事实（GitHub API + raw 文件，2026-12-01 实查）

**Repo**: `https://github.com/zilliztech/terraform-provider-zillizcloud`（Apache-2.0，`master` 为默认分支，`pushed_at: 2026-12-01T07:39:49Z`——当天仍在提交，活跃维护）。

**docs/ 目录结构（Terraform Registry 标准结构）**：

| 目录 | 数量 | 说明 |
|---|---|---|
| `docs/resources/*.md` | 22 个（1.1KB–13KB） | 全部 resource 页，`cluster.md` 最大 12905 字节 |
| `docs/data-sources/*.md` | 19 个 | 全部 data source 页 |
| `docs/guides/*.md` | 20 个 + images | get-start、create-*-cluster、scale、import、autoscaling、BYOC 系列（aws-privatelink、cse、custom-bucket、prepare-resources-aws/gcp 等） |
| `docs/index.md` | 1 | provider 首页（schema 表为空 description） |
| `docs/superpowers/{plans,specs}` | 2 dirs | provider repo 内部也在用 agent 工作流 |

**文档覆盖度 = 100%**：`internal/provider/provider.go` 的 `Resources()` 注册 22 个、`DataSources()` 注册 19 个，与 docs 页一一对应（alias/api_key/backup_policy/byoc_project/byoc_i_project(+agent,+settings)/cluster/cluster_restore/cluster_load_balancer_security_groups/collection/database/global_cluster/index/on_demand_cluster/partitions/private_endpoint(+whitelist)/project/user/user_role/volume + 19 个 data source）。唯一不一致信号：`examples/resources/zillizcloud_byoc_op_azure_project/` 存在但无注册 resource、无 docs 页——Azure BYOC-i 应是 WIP，属上游漂移风险点。

**文档生成机制**：`main.go` 内 `//go:generate go run github.com/hashicorp/terraform-plugin-docs/cmd/tfplugindocs generate -provider-name zillizcloud`，root 有 `templates/`（目前只有 `guides/`）和 `examples/`。即 **docs/*.md 是 schema + examples 的确定性渲染**：schema 表来自 provider 源码里的 `MarkdownDescription` 属性（准确性高），叙述就是这些一行式描述（质量中等、无深度叙述）。provider 基于 terraform-plugin-framework（现代 SDK）。

**Release 节奏**（GitHub Releases）：v0.6.39(05-26) -> v0.6.40(07-03) -> v0.6.42(09-09) -> v0.6.43(09-17) -> v0.6.45(10-20) -> v0.6.46(11-06) -> v0.6.47-rc1(11-24)。约每月 1-2 发，rc 频繁。goreleaser 发布（`terraform-registry-manifest.json` + 多平台二进制），另有 `Jenkinsfile.terralist-publish` 自托管 registry 通道。

**Provider schema 可提取性**：provider 块支持 `api_key` / `region_id` / `host_address` / `qps` / `burst`（provider.go `Schema()`），且 client 走 `ZILLIZCLOUD_HOST_ADDRESS` env 覆盖（`buildClientConfig` -> `getStringFromEnvOrConfig`）——**这对 UAT3 实测是关键**（见 §4.3）。`terraform providers schema -json` 输出（attributes/type/required/optional/computed/sensitive/description 全量）是权威机器真相；发布二进制可从 GitHub release assets 下载。

### 1.2 缺口与 agent 生产输入（结论）

- **缺口不在覆盖度，在叙述深度与本地化**：upstream 页面 = schema 表 + example HCL + import 段，无「何时用/与 cloud console 概念的映射/坑位」叙述，无 zh/ja。guides/ 有 20 篇叙述性教程但形态是教程不是参考。
- **agent 生产 fragments 的输入应为三层**：(1) pinned release tag 的 `terraform providers schema -json`（能力与参数真值，机械比对）；(2) 该 tag 下 `docs/{resources,data-sources,guides}/*.md` + `examples/**`（叙述种子与 HCL 样例，逐字可引）；(3) 本仓库既有 REST/教程页的概念词汇（cluster/database/collection 术语表已在 `content/en/guides/tutorials/tools/terraform-provider.md:47-119` 有中文对应）。
- 两者缺口结论：**schema 与 docs 同源（都是 tfplugindocs 链），无「文档缺失但 schema 存在」的暗面**；真正的差异面只出现在 release 之间（matrix 已跟踪：38 个 op 在 0.6.45 added，见 §4.2）。

## 2. 三种候选模式对比

### 模式 a：REST 式 in-repo fragments + 生成器（推荐）

REST 面现状链路（已证实）：
- 源真相：`packages/docs-tooling/src/reference/rest/meta/openapi/`（38 个 fragment，含 `x-i18n` zh-CN 字段，单个 fragment 215 处）+ `titles.json` + `descriptions.json` + `meta/upstream/{rest-upstream-lock.json,ledger.json,refresh-rules.json}`。
- 生成：`pnpm docs-tooling publish-group --site {en,zh-CN} --group rest --stage {fetch,validate,publish}`（`scripts/docs-workflow/regenerate-sync-candidate.js:40-47`），在 `sync-master-tooling-to-dev.yml:132-160` 的 sync candidate 上重生成 `candidateDerivedPaths`。
- 刷新：`.github/workflows/rest-upstream-refresh.yml`——单飞 gate（每 source 一个 open PR）、pin 解析、支持 `spec-file` 与 `source-tree`（Go 提取器）两种 artifact kind、agent 决策阶段（付费模型）、草稿 PR 到 master。
- 漂移：`rest-upstream-drift-watchdog.yml` 每日 04:17 cron，只读比对 pin，Feishu 通知。
- 契约：`test:rest-publication-contract`（root package.json）= `verify-rest-fragment-migration.mjs` + `verify-rest-lifecycle-evidence.mjs` + `verify-integrated-rest-publication.mjs` + refGen 契约测试。

**适配成本评估（terraform 化的 delta）**：
- 复用不变：lock/ledger 结构、单飞 refresh lane 骨架、watchdog 骨架、sync 重生成挂载点、manual registry 发布语义、sidebar 派生。
- 需新建：`packages/docs-tooling/src/reference/terraform/meta/`（fragments + lock）、tfGen 生成器（比 refGen 简单：无 OpenAPI $ref 图，schema 表直接平铺）、`verify-terraform-*.mjs` 契约（见 §4.1）、schema 提取步骤（release 二进制 + `terraform providers schema -json`，或直接消费 upstream docs md + examples；terraform CLI 仅进 refresh workflow——REST lane 已有同款先例：Go 工具链只进 refresh/watchdog 不进 build 链，rest-upstream-refresh.yml `source-tree` 分支的 setup-go 注释「decision D3」）。
- zh：fragment 内嵌 i18n（REST 已证可行，zh/en 页面同 slug 不同文，见 `content/zh-CN/reference/api/restful/restful/v2/control-plane/backup-and-restore-v2/create-backup-v2.mdx` 与 en 同路径）。terraform slug = 稳定资源名，**不需要 REST 的中文标题->slug titles.json 间接层**（但每页 zh 标题/描述仍需 agent 填）。
- ja：REST 的 ja 是 candidateDerived 的生成输入（`i18n/ja-JP/docusaurus-plugin-content-docs-reference/current/api/restful/restful`）；rust 设计的先例是 **ja 首期暂缓**（tmp 设计 §3.5）。建议 terraform 首期 en+zh，ja 暂缓为开放决策点。

**评价**：与用户指定的「Agent 自行生产 = in-repo 源真相 + 生成器 + 契约测试」完全对齐；能力真值（schema）机械可得，叙述由 agent 维护且被 schema 比对约束；全部改动走 reviewed master PR，符合 `AGENTS.md` 的 master/dev 所有权模型。

### 模式 b：shared-docs manual lane（不推荐作主通道）

现状（已证实）：`shared-docs/` 在 master 只有 `guides/` 和 `node/` 两组（`shared-docs/node/source.yaml` pin `milvus-io/web-content@master`，lock.yaml current/next 双 pin）；lane 机制 = `shared-docs-manual-update.yml`（每日 update/promote 草稿 PR + 零自动采纳的 exclude/ledger 仲裁）+ `shared-docs-pin-drift-watchdog.yml`。

已知问题（已证实+设计稿自述）：
- **rust 绿地接入尚未落地**：`tmp/2026-10-25-sdk-shared-docs-pipeline-design.md` 状态「设计稿（待评审确认，未实施）」，rust 组只存在于 worktree（`.claude/worktrees/rust-shared-docs-w1/shared-docs/rust/source.yaml`），master 未合。其依赖的 fetch 组合 stage、per-page 记录文件、`active.json` 激活语义都是未实现项（WP9–WP15 pending）。〔落档后记：已于 2026-12-02 全部落 dev。〕
- 该模式的本质是「pin 一个上游**文档仓**整册搬运」，能力真值源（哪个 resource 该存在）与文档源不分离——provider repo 的 docs 是 schema 渲染产物，pin docs = pin 渲染结果而非真值；「上游缺页/形态不合」问题在此具体化为：guides/ 20 篇是教程形态，index.md 描述为空，直接搬运会得到和 registry 一样薄的页面。
- zh 依赖翻译 lane（node 先例：en=shared 源，zh=committed local + 翻译链，`registry.ts:447-455`），付费且慢于 fragment 内嵌 i18n。
- 优点（公平起见）：guides/ 的 20 篇 Terraform 教程如果要「原文搬运+翻译」，manual lane 的 pin/仲裁/漂移机制是现成的；可作为**二期可选项**，只针对 guides 类内容，且应等 rust 试点落地验证后再评估。

### 模式 c：混合（被推荐方案吸收）

「schema 派生骨架 + agent 补叙述 + 实测验证」不是独立轨道，而是方案 a 的两个组成约束：
1. **骨架机械派生**：refresh lane 先跑 schema 提取，diff 出新增/删除/变更的 resource/data-source/attribute，生成候选 fragment 骨架；agent 只填叙述与 i18n（REST refresh 的「决策阶段」同款分工：机械 diff + agent 判断 + 人工合并草稿 PR）。
2. **实测验证**：合并前用 data-plane/control-plane-verify 的 L0-L2 阶梯对新增/变更 resource 打 wire 证据（§4.3）。

## 3. 落站形态

### 3.1 分区选择：新建 `terraform` standalone 分区（有一个必须先解决的基建限制）

- 现有 reference 导航由 registry 派生：`scripts/generate-reference-presentation.js:7-13` 从 `manuals/derive/referencePresentation.ts` 再生 5 个文件（`config/reference-navigation.json`、en/zh `packages/site-config/src/sidebars/{en,zh-CN}/reference.ts`、`packages/site-config/src/generated/referencePresentation.ts`、`packages/docs-ui/.../referenceTargets.generated.ts`）。新 manual 注册后 `pnpm generate:reference-presentation` 一键接线，成本低。
- **限制（已证实）**：standalone 槽位是单数——`derive/referencePresentation.ts:63` `ordered.find(...standalone)`，CLI 已占用（`referencePresentation.ts:14` en standalone = CLI）。两个选择：
  - **A（改动小，推荐首期）**：terraform 进 dropdown（`standalone: false`），排在 RESTful 之后；CLI 保持唯一 standalone。理由：terraform reference 与 SDK/REST 同属「API 面」心智分组，CLI 独立是因为它是交互工具。
  - **B（更贴产品定位，改动中等）**：把 derive 从单 standalone 扩为 standalone 列表，navbar 消费端（docs-ui / navbar 组件）同步改。若产品侧坚持 terraform 与 CLI 平级露出再做。
- 侧栏：`generated/{en,zh-CN}/sidebars/terraform.sidebar.js`，复用 `restSidebarDerivation.ts` 的模式（读目标目录 frontmatter 派生，`packages/docs-tooling/src/reference/restSidebarDerivation.ts:41-70`）；`packages/site-config/src/sidebars/en/reference.ts` 的 wiring 由生成器自动追加（现文件 :21-29 全部是生成产物）。`sidebar-overrides/{en,zh-CN}/terraform.json` 按 publication() 惯例留空文件。
- 路径建议：`content/{en,zh-CN}/reference/terraform/`（注意 REST 的实际落点是 `reference/api/restful/restful`——api 子层；terraform 不是 api 子面，直接 `reference/terraform`，与 `reference/cli` 平级）。registry 校验要求 en Reference 出版物必须在 `content/en/reference/` 下（`registry.ts:153-155`），满足。

### 3.2 zh-CN（docs.zilliz.com.cn）与 ja

- zh-CN：与 en 同路径生成（REST 先例已证实：同 slug、zh frontmatter 全中文，`create-backup-v2.mdx` 样本）。**必须扩 registry 的 zh 校验例外**：`packages/docs-tooling/src/manuals/registry.ts:120-127` 规定「非 restful 的 zh Reference 出版物必须用 committed local content 且禁 fallback」——terraform 是第二个 spec-generated zh 面，需把该例外从 `referenceKind !== 'restful'` 改为白名单 `['restful','terraform']`（或抽象为 `specGenerated: true` presentation 字段）。这是**契约级改动，要带 registry.test.ts 更新**。
- `referenceKind` 本身是自由 slug regex（`schema.ts:92` `/^[a-z][a-z0-9-]*$/`），无枚举要扩，摩擦小。
- ja：首期暂缓（rust 先例 tmp 设计 §3.5），理由：ja 走翻译 lane 需要为 terraform 新开 ja 翻译输入面；REST 的 ja 生成输入是 candidateDerived，若 terraform ja 后补，模式应跟 REST（生成 i18n/ja-JP 输入 + 进 candidateDerivedPaths）而非 SDK 的翻译 lane——留作 P3 决策。

### 3.3 现有教程页衔接

- 现状：`content/en/guides/tutorials/tools/terraform-provider.md`（token `BX6iwjUzLi7udfksJoxc7jK1nsW`，飞书源）、byoc 姊妹页、zh/ja 对应页，正文全部外链 registry.terraform.io（:63-119）。nginx 已有 `/docs/bootstrap-infrastructure-terraform -> /docs/byoc/terraform-provider` 等 301（`deploy/en/nginx.conf:1497-1498,1557-1558`）。
- 建议：**首期不动教程页**（飞书源所有权在内容团队）；参考分区上线后由内容团队在飞书源加内链 `/reference/terraform`，zdoc 侧无需改版。反向：terraform 分区 landing 可内链回教程页。
- BYOC 面：provider 覆盖 byoc_project/byoc_i_project 等 5+ 个 BYOC resource，参考分区单站发布（generatorTarget `zilliz`）即可，BYOC 资源在分区内成组（byoc 组），不复制到 `zilliz.paas` 站——CLI/REST 均单站先例。

## 4. 验证与契约

### 4.1 Drift 防护（provider release -> schema 比对 watchdog）

复用 REST 双件套，换上游源类型：
- `terraform-upstream-lock.json`（pin provider release tag + release asset sha256），refresh lane（单飞 gate 原样复用）在 pinned tag 上跑 schema 提取，产出「resource/data-source/attribute 级 change-set」，agent 决策阶段给叙述补写建议，开草稿 PR 到 master——与 `rest-upstream-refresh.yml` 的结构逐 job 对应。
- 每日 watchdog：比对最新 release（GitHub API）与 lock pin，仅报告（Feishu 通道照旧）；`terraform-provider` repo 公开无 token 问题（REST 面的 `REST_UPSTREAM_GITHUB_TOKEN` 私仓特判不需要）。
- **fragment 覆盖契约（terraform 特有，替代 REST 的 fragment-migration）**：`verify-terraform-schema-parity.mjs` —— fragment 集合（resources+data-sources+attributes）必须与 pinned schema 提取结果完全一致（多/少/类型变都 fail）。这同时是 drift 检测和「能力真值」守护。REST 的 `fragment-migration.json` 是 legacy 迁移契约，terraform 绿地不需要。

### 4.2 测试矩阵（`pnpm test:for-change` 新增映射）

`scripts/docs-workflow/test-matrix.json` 是 `entries[]`（id/paths/focusedTests/harnesses/gates，86 条）。需新增（否则新路径即 matrix gap，违反 AGENTS.md 规则）：
- `terraform-reference-fragments`：paths `packages/docs-tooling/src/reference/terraform/**` -> focused tfGen/契约单测 + `pnpm test:terraform-publication-contract`；
- `evidence-terraform-derivation`：paths `content/{en,zh-CN}/reference/terraform/**` + `generated/{en,zh-CN}/sidebars/terraform.sidebar.js` -> gates `pnpm build:en`、`pnpm build:zh-CN`（镜像 `evidence-rest-derivation` 条目）；
- registry/manuals 路径已被 `manual-registry-and-workflow-units`（`packages/docs-tooling/src/manuals/**`）覆盖，site-config 被 `docs-site-build` 覆盖——注册新 manual 不需要新条目，但 `regenerate-sync-candidate.js` 的 `REST_DERIVED_PATHS`/`SUPPORTED_CANDIDATE_DERIVED_PATHS` 与 `restore-generated-state.sh` 固定清单要加 terraform 行（rust 设计 §3.2 第 5 点已列同名程序）。

### 4.3 实测验证阶梯（UAT3 可行性：高，但需一次冒烟确认）

- 方法论现成：`.agents/skills/control-plane-verify/SKILL.md`（L0 只读 -> L1 校验型 -> L2 临时资源 + 成本预算 + 归零清理 + 四分类报告）、`.agents/skills/data-plane-verify/SKILL.md`（版本轨对齐：预期以 pin 上游源码/文档为第一权威）。
- **terraform 的 L 阶梯映射**：L0 = `terraform plan`（provider 侧只读 data sources：`zillizcloud_regions/clusters/...` 对 UAT3 控制面只打 GET）；L1 = `terraform plan` 对 resource（校验型：错误消息逐字比对 fragment 声明的 required/enum）；L2 = `terraform apply` 建免费/最小 dedicated 集群 + `destroy` 归零（复用 skill 的清理与归零验证纪律）。
- 可行性依据（已证实）：provider 支持 `host_address` 属性与 `ZILLIZCLOUD_HOST_ADDRESS` env 覆盖（provider.go `buildClientConfig`），control-plane-verify 的 UAT3 控制面 base URL 为 `https://api.cloud-uat3.zilliz.com`（`references/environment.md:9`），凭据三件套 `ZILLIZ_UAT3_*` 仓库 `.env` 已有。
- **推断（需冒烟验证）**：UAT3 网关的 API 版本/TLS 与 provider 内置 client 完全兼容——provider 通常打 prod 网关；首跑用 L0 data source 探针确认。BYOC 类 resource（byoc_project 等）在 UAT3 的可测性存疑（需要云账号资源），首期标「不可验证」类，靠 schema 比对 + upstream examples 取证。
- **matrix 联动（已证实）**：zdoc-matrix 已有 `terraform_provider` source（confidence observed，2026-10-29）与 `terraform` 轴（38 op 在 0.6.45 added），且参数级 cells 存在（`matrix_params collections.create sdk=terraform` 返回 `zillizcloud_collection` 标注的 ✓/· 格）。契约上可加一条软校验：fragment 集合 ⊇ matrix terraform 轴在该版本的存在行（matrix 是独立观测，能兜住「上游 schema 有但 fragment 漏写」）。

## 5. 分支所有权（`deploy/contracts/master-tooling-sync.json` 语义）

| 路径 | 归属 | 依据 |
|---|---|---|
| `packages/docs-tooling/src/reference/terraform/meta/**`（fragments、titles、lock、契约 schema） | **master**（tooling） | `packages/docs-tooling` 不在 devOwnedPaths（dev 只拥有 `packages/docs-tooling/src/lark/meta/{assembly,reports,snapshots}` 三个子路径）；REST 的同位目录即 master 侧源真相 |
| `content/{en,zh-CN}/reference/terraform/**`、`generated/{en,zh-CN}/sidebars/terraform.sidebar.js`、`generated/*/manifests/terraform-derivation.json` | **dev**（生成产物），且须加进 `candidateDerivedPaths` | `devOwnedPaths` 的 `content`/`generated` 根覆盖；REST 先例 = `candidateDerivedPaths` 的 `content/en(reference)/api/restful/restful` 等 11 条 |
| landing 页 | **生成，不设 masterAuthoritativePaths 条目** | rust 设计决策 3：「landing 日落，绿地从第一天无任何例外」；避免重演 SDK landing 的 master/zh 割裂问题 |
| `sidebar-overrides/{en,zh-CN}/terraform.json` | dev（`sidebar-overrides/en` 在 devOwnedPaths；zh 侧根覆盖） | 留空文件即可，`reference.ts:13-15` 的 tryResolve 容忍缺失 |
| `i18n/ja-JP/...terraform...` | 首期不创建 | ja 暂缓 |

一句话：**照抄 REST 的所有权切分即可，唯一新增合同项是 candidateDerivedPaths 扩条目**；所有源侧变更经 master PR + sync 重生成，完全符合「Tooling 走 master 评审 PR，生产状态走 dev」的总模型。

## 6. 分期计划与开放决策点

**P0（源真相 + 骨架，1 个 master PR 族）**
1. `packages/docs-tooling/src/reference/terraform/meta/`：lock（pin v0.6.46）、42 个 fragment 骨架（22 R + 19 DS + provider 页），schema 段由提取脚本机械填充，叙述段 agent 依据 upstream docs/guides/examples + 本仓库术语撰写，i18n zh 同 fragment。
2. tfGen 生成器 + registry 新 manual（`id: 'terraform'`, `referenceKind: 'terraform'`, 建议首期 `standalone: false`）+ `registry.ts:120` 例外扩展 + `generate:reference-presentation` 再生 + `regenerate-sync-candidate.js`/`restore-generated-state.sh` 扩清单 + `candidateDerivedPaths` 扩条目 + test-matrix 两条新 entry + `verify-terraform-schema-parity.mjs` + `pnpm test:terraform-publication-contract`。

**P1（自动化刷新与漂移）**：`terraform-upstream-refresh.yml`（复用单飞 gate / agent 决策 / 草稿 PR）+ `terraform-upstream-drift-watchdog.yml`（每日 release 对比 pin）+ watchdog-known-issues 登记首跑。

**P2（验证深化）**：UAT3 冒烟（L0 data sources -> provider@UAT3 兼容性结论落档）-> 新增/变更 resource 的 L1/L2 阶梯进 refresh PR 评审清单；matrix terraform 轴交叉校验接线。

**P3（可选）**：ja 面（跟 REST 生成模式）；guides 20 篇教程是否经 shared-docs lane 搬运本地化（等 rust 试点落地后重评）；BYOC 资源实测面。

**开放决策点（需产品/维护者拍板）**：
1. **导航位**：dropdown 第 7 项（改动最小） vs 扩多 standalone 槽与 CLI 平级（navbar 消费端要改）。
2. **zh 例外机制**：`referenceKind` 白名单 vs presentation 加 `specGenerated` 布尔（建议后者，语义更清晰）。
3. **ja 时点**与是否走 REST 式生成输入而非翻译 lane。
4. **schema 提取执行环境**：refresh workflow 内装 terraform CLI + 下载 release 二进制跑 `providers schema -json`（最权威），vs 解析 pinned tag 的 tfplugindocs docs（免 CLI 但多一层渲染失真）——建议前者，工具链只进 refresh/watchdog 的先例已确立。
5. **版本策略**：文档 pin 最新 stable（当前 v0.6.46）还是跟随 `-rc`（建议 stable，rc 只在 watchdog 报告）。

## 已证实事实 vs 推断 声明

- **已证实**：本报告所有 file:line 引用（registry.ts:120-127/519-552、regenerate-sync-candidate.js:17-47、derive/referencePresentation.ts:63、schema.ts:92、master-tooling-sync.json、test-matrix.json 条目、rest-upstream-{refresh,drift-watchdog}.yml、shared-docs-manual-update.yml、skills、nginx.conf、飞书 token 教程页）；上游 repo 的 docs 覆盖度/生成机制/release 节奏/provider.go 注册表/host_address 能力（GitHub API 与 raw 文件实查）；matrix terraform 轴与参数级 cells；rust shared-docs 试点未落地（master 无 rust 组、设计稿自述未实施）。〔落档后记：末句已过时，见文首。〕
- **推断（均已标注验证路径）**：UAT3 与 provider client 的完整兼容性（P2 冒烟裁决）；tfGen 复杂度低于 refGen（无 $ref 图）；`zillizcloud_byoc_op_azure_project` 为 WIP（基于 examples 有而注册表无）；ja 暂缓为最优（基于 rust 先例与成本判断）。
