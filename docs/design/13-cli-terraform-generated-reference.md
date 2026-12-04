# 13 CLI 与 Terraform 参考文档的 Agent 生产（REST 式 fragments）

本篇定义把 **Zilliz CLI 参考文档**（现由飞书拉取）与 **Zilliz Cloud Terraform Provider 参考文档**（当前空缺）切换到「in-repo 源真相 fragments + 确定性生成器 + 上游提取器 + pin/watchdog/refresh」的生产方式，即复用 zdoc 已投产的 REST 数据面（`rest-upstream-refresh`）范式。它是 [10 SDK Reference](./10-sdk-reference.md) 的姊妹路线：shared-docs 整册模式适合「上游存在一个可 pin 的外部文档仓」的 SDK；CLI 与 Terraform 的上游真相是代码（Click 命令树 / provider schema），不走整册搬运。与 [12 全 SDK 共用的云侧内容提案 Agent](./12-sdk-cloud-content-agent.md) 共享同一套 Agent 不变量（单飞、降级安全、封闭集合决策、零自动采纳）。

**参与方**：zdoc 工具链（`packages/docs-tooling/src/reference/`、`packages/docs-tooling/src/manuals/registry.ts`、`scripts/docs-workflow/`）、GitHub Actions（新增 `{cli,terraform}-upstream-{drift-watchdog,refresh}.yml`）、zdoc 维护者（fragments 与生成器评审）、文档工程师（叙述与三语译文评审）。

**状态**：2026-12-04 定稿初稿，待评审。依据 2026-12-01 对 zdoc `origin/master`/`origin/dev` 与上游 GitHub 的双线调研（原文见 [research/evidence/cli-terraform-reference/](../../research/evidence/cli-terraform-reference/)）；架构决策已具备，第 8 节 10 个决策点待拍板后实施。**未实施**。文中行号引用以调研日（2026-12-01）的 zdoc 为准，实施前须按当时 master 重验；zdoc 手册名单已于 12 月初收敛至 `registry.ts` 单一来源，方向与本篇一致。

---

## 1. 背景与现状

### 1.1 zilliz-cli：飞书链路已在发布过期文档

- CLI 参考文档由飞书 drive 源 `english-v1.4`（generatorManual `cliv14`）经 lark fetch 内容组生产，en / zh-CN / ja-JP 三语已对齐 134 页（1 个 `Overview.md` + 133 个命令页），0 路径差；`Overview.md` 是 `deploy/contracts/master-tooling-sync.json` 中唯一的 CLI `masterAuthoritativePaths` 内容文件。manual 定义在 zdoc `packages/docs-tooling/src/manuals/registry.ts`（`id: 'cli'`、`kind: 'reference'`），回退源 `english-v1.3`（`cliv13`），退役源 `chinese-v0.1`、`chinese-v1.3`。
- 上游 zilliz-cli 已发布 **v2.0.5**（PyPI，2026-11-26），并在 2026-11-30–12-01 完成架构收敛：移除 JSON Model DSL，全部命令统一为原生 Click 命令树，新增 `acl`、`service-account`、`api-key`、`snapshot`、`model`、`env`、`spark`、`ray`、`pipeline`、`notebook`、`run`、`milvus` 等命令组。**现网文档仍停留在 v1.4.x 命令面。**
- 上游真相不在公开仓：`zilliztech/zilliz-cli` 只是发布镜像与安装脚本；权威源码在私有 monorepo `zilliztech/zilliz-cloud` 的 `vdc/zilliz-cli/`（命令定义）与 `vdc/zilliz-cloud-sdk/`（传输层）。zdoc 的 REST 工作流已有读取该私有仓的 token 与 CI 权限（`REST_UPSTREAM_GITHUB_TOKEN`）。
- 命令结构可机器提取：上游自带的 `vdc/zilliz-cli/scripts/generate_plugin_skills.py` 已实证对 Click `main` 命令树做运行时反射，可确定性读出每个命令的选项、类型、枚举、默认值、envvar、help 与分组。

结论：结构真相机械可得；上游两天内 8+ 次命令层提交的高频迭代说明任何「人工照抄上游」的通道都会立即漂移，必须走提取器 + pin + watchdog。

### 1.2 terraform：参考文档空缺

- zdoc 目前没有任何 Terraform Provider 参考文档，只有一个飞书拉取的教程页（`content/{en,zh-CN}/guides|byoc/tutorials/tools/terraform-provider.md`，正文主体外链 registry.terraform.io）。
- Provider 上游 `zilliztech/terraform-provider-zillizcloud` 文档覆盖完整：`docs/resources/` **22/22**、`docs/data-sources/` **19/19**，与 `internal/provider/provider.go` 注册表一一对应；docs 由 `tfplugindocs` 从 provider schema 确定性生成——能力真值 = schema，叙述 = schema 属性描述 + `examples/` HCL。
- 发布节奏月级：stable v0.6.46（2026-11-06），rc 频繁（v0.6.47-rc1，2026-11-24）。`terraform providers schema -json` 是权威机器真相；provider 支持 `host_address` 属性与 `ZILLIZCLOUD_HOST_ADDRESS` env 覆盖——这使把 provider 指向 UAT3 控制面做实测成为可能（见 4.4）。
- zdoc 的支持度矩阵（zdoc-matrix）已登记 `terraform_provider` 源与 terraform 轴（含参数级 cells），可做独立观测的交叉校验。

### 1.3 为什么不是 shared-docs 整册模式（设计 10）

shared-docs 整册模式的前提是「上游存在可 pin 的外部文档仓，且文档仓本身就是真值」。两条线都不满足：

- **CLI 没有上游文档仓。** 私有仓内 `docs/command-reference.md` 是约 75KB 的单页手写汇总，已落后于新命令；命令真相在 Click 代码里。
- **Terraform 的 `docs/` 是 `tfplugindocs` 的渲染产物。** pin docs = pin 渲染结果而非真值；且页面叙述极薄（schema 表 + HCL），直接搬运得不到有价值的参考页。参数级真值应当直接对 schema 提取。
- Rust 绿地接入已于 2026-12-02 全部落 dev（设计 10 试点的落地），验证了整册模式的基建；但上面两条是前提性差异，与基建成熟度无关，因此 CLI 与 Terraform 仍走 REST 式 fragments。

## 2. 总体设计：与 REST 数据面同构，按需裁剪

### 2.1 要素对照

REST 数据面已投产的四件套，两条线全部复用其形态：

| 要素 | REST（已投产） | zilliz-cli | Terraform |
|---|---|---|---|
| 源真相 | OpenAPI fragments（`meta/openapi/*.json`） | 命令 fragments（`meta/commands/*.json`） | 资源 fragments（`meta/resources/*.json` + provider 页） |
| 上游提取器 | Go AST（milvus data-plane）/ spec-file | Python Click 反射 | `terraform providers schema -json` |
| pin / ledger / mirror / diff | `meta/upstream/` + `upstreamDiff/*` | 同构复用 | 同构复用 |
| watchdog / refresh PR | 每日只读 + 单飞 refresh Draft PR | 同构复用 | 同构复用 |
| 生成器 | refGen + Nunjucks | 同构简化版 | 同构简化版 |
| 中文标题映射 | `titles.json` 反查 | **不需要**（slug 三语一致，固化进 fragment） | **不需要**（slug = 资源名） |
| 迁移契约 | `fragment-migration.json`（legacy） | 不需要（inventory 契约） | 不需要，改 schema-parity 契约 |

需要裁剪的 REST 要素：dual-target（milvus/zilliz 双轨）、plane-config、x-include-target——CLI 与 Terraform 都是单产品单轨，全部不需要。

Agent 不变量（与设计 12 一致）：Agent 只在候选 PR 阶段运行，不进 Fetch 运行时；LLM 阶段凭据隔离（`persist-credentials: false`，PAT 仅在末步交付 PR）；降级安全（提取或模型故障时输出报告退出，不阻断确定性链路）；封闭集合决策 + 确定性组装；零自动采纳，全部经人工评审合并。

### 2.2 代码位置

```
packages/docs-tooling/src/reference/cli/              # master
  contracts/      fragment / inventory / lock / skeleton / ledger 五份 JSON Schema
  meta/commands/  按资源组分片的命令 fragments（内联 x-i18n 三语文案）
  meta/categories.json · fragment-inventory.json
  meta/upstream/{cli-upstream-lock.json, ledger.json}
  templates/      Nunjucks 模板
  extractor/extract_cli_skeleton.py    # vendored Click 反射提取器
  upstreamDiff/{lock,ledger,diff,mirror,assembler,applier}.js
  index.js / cliGen.js / cliDerivationManifest.js

packages/docs-tooling/src/reference/terraform/        # master，同构布局
  meta/{resources/, provider.json, upstream/terraform-upstream-lock.json}
  schemaExtract/   # pinned release 二进制 + terraform providers schema -json
  ...

.github/workflows/{cli,terraform}-upstream-{drift-watchdog,refresh}.yml
```

发布产物（dev，进 `candidateDerivedPaths`，由 sync 在候选提交上确定性重生成，两端禁手改）：`content/{en,zh-CN}/reference/{cli/cli,terraform}/`、`generated/{en,zh-CN}/sidebars/{cli,terraform}.sidebar.js`、`generated/*/manifests/{cli,terraform}-derivation.json`、（CLI 选三语直出时）`i18n/ja-JP/.../cli/cli/`。

## 3. zilliz-cli 实例设计

### 3.1 源真相与提取器

- pin 对象：`zilliztech/zilliz-cloud` monorepo 的 `vdc/zilliz-cli` **与** `vdc/zilliz-cloud-sdk` 两个目录（`sdk_client.py` 顶层 import 私有 SDK 包，必须同时检出）。pin 锚点推荐「已发布 release 对应的 commit」而非 monorepo master，避免把未发版命令提前发布到公开文档（决策点 D2）。
- 提取器：vendored Python 脚本，把两个目录加入 `sys.path` 后导入 `zilliz_cli.cli.main`，**递归遍历整棵 Click 树**（含 `click.Argument`、多层子命令组，保留 `hidden` 标记供裁决），输出 `cli-upstream-skeleton.json`。上游 `generate_plugin_skills.py` 已证明该反射路径生产可用；zdoc 版本不复制其跳过逻辑（顶层单命令、三级子命令组）。
- 已知坑：①部分条件必填写在运行期 helper 而非 `click.option(required=True)`（如 `_require_unless_body(...)`），提取器需解析 help 文本中的 `(unless --x)` 模式并辅以 AST 检查；②只装轻量运行时依赖（click / requests / rich / questionary / pyyaml / jmespath），不装 CLI 本体。
- hidden 命令与 2.0 新组的收录边界走 `ledger.json` 显式裁决（决策点 D3）。

### 3.2 fragment 契约与生成

- fragment = 单命令节点：`command` 路径、category / group、`filePath`、`slug`（三语一致，直接固化）、lifecycle 键（addedSince / lastModified / deprecatedSince / beta）、summary / description / admonitions、options（flags / type / required / requiredUnless / choices / default / envvar + `x-i18n` 描述）、examples、节点级 `x-i18n`（zh-CN / ja-JP 的 summary / description）。
- 与 REST 的关键简化：**无 `titles.json`**。REST 需要中文标题反查是因为页面名由译文动态 slugify；CLI 命令页的 slug / 标题三语完全一致（dev 上已核实），固化进 fragment 后由 `fragment-inventory.json` 契约校验（文件数 / 命令数 / slug 全局唯一 / 无孤儿页），消除「漏配 titles 炸 `build:zh-CN`」这类故障面。REST 的 titles.json 不回改。
- 生成器按 locale 输出三语 Markdown + `cli.sidebar.js`；区块标题（Description / 说明、Synopsis / 语法、Options / 选项、Example / 示例）由 locale 静态字典映射，不逐页存储。
- 生成产物不再携带飞书遗留 frontmatter（`type: docx`、`token`、`cliv14` 关键词、`displayed_sidbar` 拼写错误字段）。

### 3.3 存量迁移（bootstrap）

1. 以 `origin/dev`（不是 master 上的陈旧 zh 树）的三语 133 个命令页为种子，一次性脚本转出初始 fragments：保留现有精修英文描述、Admonition、示例与已译 zh / ja `x-i18n`，`filePath` 与 `slug` 100% 不变。
2. 首次对 pinned v2.0.x 跑提取器 diff，产出「存量页参数漂移」与「v2.0 新增命令组」两份清单，分批评审合入——把「生产链切换」与「v2.0 信息架构改版」解耦为两个独立变更（决策点 D4）。
3. `Overview.md` 维持 master 手写（决策点 D5），继续留在 `masterAuthoritativePaths` 与 registry `preservedFiles`；实施时把安装 / 快速开始节更新到 2.0（含 `zz` 别名）。

### 3.4 Feishu lane 下线

参照两个已投产先例：node SDK（registry 直接移除 lark drive 源）与 REST（spec-generated 源豁免通用翻译）。

1. `registry.ts`：`cli` 的 `sources` 替换为 spec-generated 源；移除 `english-v1.4` / `english-v1.3` / `chinese-v0.1` / `chinese-v1.3` 四个 lark 源。zh Reference 出版物必须为 `local` 的守卫需从「仅豁免 restful」扩为「豁免 spec-generated」——这也是 Terraform 要用的同一处契约改动（决策点 D7）。
2. 工作流单元：三语直出时将 `cli` 移出翻译单元序列、加入生成单元；fetch 侧 `publish_cli_zh-CN` 对称 `publish_rest_zh-CN`。fetch 不触发翻译的现行约定不变（本项是生成而非翻译）。
3. 清理：`config/lark-docs.config.ts` 移除 `cliv13` / `cliv14`（重跑 `generate:lark-config`）、doc-publish-bot 的 `cliv14` 残留、`cliv14-uat-last-success.json` 快照（dev-owned，随 dev 清理）。`retiredPaths`（v0.1 / v1.3）作为防回归守卫暂留。
4. `config/reference-retirements.json` 中 61 条 `manual: "cli"` 历史退役记录随翻译豁免一并清理（以 `translationManifest` 契约测试为准）。

### 3.5 分支所有权与测试矩阵

- **master**：`packages/docs-tooling/src/reference/cli/**`、`Overview.md`（既有 masterAuthoritative 不变）、两个新 workflow。
- **candidateDerivedPaths**：三语内容目录、双语 sidebar、三语 derivation manifest、（若三语直出）ja 输入目录；同步扩展 `regenerate-sync-candidate.js` 与 `write-provenance`（校验 `cli-derivation.json`，对齐 rest-derivation 的既有强校验）。
- `test-matrix.json` 新增 `cli-reference-fragments`（→ `test:cli-publication-contract`）与 `cli-upstream-pipeline`（→ `test:cli-upstream` + `test:workflow-policy`）两条目，更新 `manual-registry-and-workflow-units`、`master-tooling-sync` 相关条目，并同步人读矩阵文档。

## 4. Terraform 实例设计

### 4.1 源真相与 schema-parity 契约

- pin 对象：provider GitHub release（stable tag + release asset sha256）。refresh workflow 下载 pinned 二进制跑 `terraform providers schema -json` 得到资源 / 属性级真值（决策点 D9 / D10）。工具链只进 refresh / watchdog，不进 build 链（REST 的 Go 工具链先例，设计 12 的同款约束）。
- 契约：`verify-terraform-schema-parity.mjs`——fragments 集合（resources + data-sources + provider 页 + 属性清单）必须与 pinned schema 提取结果**完全一致**（多 / 少 / 类型变都 fail）。它同时承担 drift 检测与能力真值守护，替代 REST 的 fragment-migration（绿地无 legacy 迁移面）。
- 交叉软校验：fragment 集合 ⊇ zdoc-matrix terraform 轴在该版本的存在行（matrix 是独立观测，兜住「上游 schema 有但 fragment 漏写」）。

### 4.2 fragment 与叙述生产

- fragment 骨架（资源、属性、类型、required / optional / computed / sensitive）由提取机械填充；叙述段（何时用、与 console 概念的映射、坑位）与 `x-i18n` zh 由 agent 依据 pinned `docs/` + `examples/` + zdoc 既有术语（cluster / database / collection 词汇已有 zh 对照）撰写，经评审合入 master。
- 首期页面集：22 resources + 19 data sources + 1 provider 页 = 42 页。上游 `docs/guides/` 的 20 篇教程**不搬**（教程形态非参考；现有飞书教程页归内容团队，不动）。

### 4.3 落站形态

- 新 manual `id: 'terraform'`（`referenceKind: 'terraform'`），路径 `content/{en,zh-CN}/reference/terraform/`（与 `reference/cli` 平级，不进 `reference/api` 子层）；en Reference 出版物须在 `content/en/reference/` 下的 registry 校验天然满足。
- 导航：standalone 槽位是单数且被 CLI 占用（`derive/referencePresentation.ts` 的 `find(...standalone)`）；首期 terraform 进 dropdown 排 RESTful 之后（决策点 D6），如需平级露出再扩 standalone 列表 + navbar 消费端。侧栏经 `generate:reference-presentation` 自动接线，`sidebar-overrides/{en,zh-CN}/terraform.json` 留空文件。
- zh 直出共用 3.4 第 1 条的 registry 例外扩展（决策点 D7）；ja 首期暂缓（决策点 D8），后补时走 REST 式生成输入而非翻译 lane。
- 现有教程页不动；terraform landing 反向内链教程页；nginx 既有 301（`/docs/bootstrap-infrastructure-terraform → /docs/byoc/terraform-provider` 等）不受影响。
- BYOC 类 resource（`byoc_project` 等 5+ 个）在分区内成组，单站发布（generatorTarget `zilliz`），不复制到 `zilliz.paas` 站。
- landing 不设 `masterAuthoritativePaths` 例外：沿用 rust 决策「绿地从第一天起零例外」，避免 SDK landing 曾出现的 master / zh 割裂。

### 4.4 实测验证阶梯（复用 zdoc 既有方法论）

- **L0**：`terraform plan` 对 data sources——provider 经 `ZILLIZCLOUD_HOST_ADDRESS` 指向 UAT3 控制面，只打 GET。首次冒烟确认 provider client 与 UAT3 网关兼容。
- **L1**：`terraform plan` 对 resource 的校验型比对（required / enum 错误消息逐字对照 fragment 声明）。
- **L2**：最小集群 `apply` + `destroy` 归零（复用 control-plane-verify 的成本预算与归零验证纪律）。
- BYOC 类 resource 在 UAT3 的可测性存疑，首期标注「不可验证」，以 schema 比对 + upstream examples 取证。
- L1 / L2 进 refresh PR 评审清单（新增 / 变更 resource 时触发），不进 Fetch 运行时。

## 5. 实施顺序：CLI 先行

| 分期 | zilliz-cli | Terraform |
|---|---|---|
| **P0 源真相 + 骨架 + 影子验证** | 契约 schema / 生成器 / derivation + dev 三语 bootstrap + 临时目录 diff 审计（133 slug 零变化、无断链） | lock（pin v0.6.46）+ 42 fragment 骨架 + tfGen + registry 接线 + parity 契约 |
| **P1 提取器 + pin + watchdog（只读）** | Click 提取器 + 只读 watchdog + cliv14 vs v2.0.x 差距清单 | schema 提取步骤 + 只读 release watchdog |
| **P2 生产切换** | registry 切源 + candidateDerivedPaths + lane 下线 + 翻译豁免 | refresh workflow + sync 重生成接线（复用 CLI 落地件） |
| **P3 自动刷新 + 内容补齐** | refresh PR + v2.0 新命令分批补齐 + IA 改版（配 301） | UAT3 冒烟 + L1 / L2 阶梯进评审清单 + matrix 交叉校验 |

CLI 先行的理由：①紧迫性——现网已在发布 v1.4 过期命令面；②有 134 页存量做 bootstrap 端到端验证；③P2 落地的 registry 例外、candidateDerivedPaths、sync 重生成、workflow 双件套由 Terraform 直接复用。两线共用同一套 `test-matrix` / `master-tooling-sync` 契约扩展模式。每期闸门：`pnpm test:for-change -- --base origin/master --head HEAD` 全并集 + 对应 `test:*-publication-contract` + `test:workflow-policy` + `check:localization-input-inventory` + 双站 build；P2 另跑 `test:replay:all` 与受控 `publish=false` replay。

## 6. 出错时

| 情形 | 行为 |
|---|---|
| schema-parity 不一致（tf） | fail-closed，refresh PR 不产出；watchdog 报告差异 |
| 提取器依赖缺失（cli：`zilliz-cloud-sdk` 未同检 / 依赖装不上） | 提取失败即 fail-closed，不产出 skeleton；watchdog 降级为只读报告 + 通知 |
| fragment `x-i18n` 三语不完整 | 生成前校验 fail-closed（refresh PR 合入 master 前即要求），sync 双站构建不受阻 |
| slug 冲突 / 孤儿页 | inventory 契约 fail-closed |
| pin 升级后 skeleton 与 fragments 冲突 | mirror 合并保护：结构变化确定性覆盖，已有人工叙述与 `x-i18n` 自动保留，仅新增节点进 agent 补写清单 |

## 7. 设计理由

- **为什么参考 REST 而不是设计 10 的整册模式**：判据是「上游真相是否是一个可 pin 的文档仓」。CLI 的真相是代码，Terraform 的真值是 schema，两者都需要「提取器产出结构骨架 + in-repo 承载叙述」的分工——这正是 REST 数据面已验证的形态。
- **为什么砍掉 titles.json**：REST 的 titles 反查是动态 slugify 的补偿机制；CLI / Terraform 的 slug 由命令名 / 资源名天然稳定，固化进 fragment + inventory 契约更简单，且消除一类构建故障。
- **为什么 CLI 先行**：见第 5 节。
- **为什么 Terraform landing 零例外**：沿用 rust 决策（绿地无 master 例外）；CLI 的 `Overview.md` 是既有事实，保持不变，不回改已投产契约。

## 8. 待拍板决策点

| # | 线 | 决策 | 推荐 |
|---|---|---|---|
| D1 | cli | 三语直出（`x-i18n`）vs 仅 en 直出 + zh / ja 走翻译链 | 三语直出（体量小、零翻译排队；slug 三语一致已证实） |
| D2 | cli | pin 锚点：release 对应 commit vs monorepo master | release（避免提前暴露未发版命令；master 变动以 info 级提示） |
| D3 | cli | hidden 命令与 2.0 新组（AI & Compute / Local Development）收录边界 | 默认不收 hidden，ledger 显式记账；新组按 GA / Preview 阶梯开放 |
| D4 | cli | 侧栏 IA：现有 3 大类 vs 2.0 的 6 大组 | P0–P2 保持 3 类零迁移；P3 改版配 301 |
| D5 | cli | `Overview.md` 手写 vs 生成 | 保留手写（维持 masterAuthoritativePaths），更新安装节到 2.0 |
| D6 | tf | 导航位：dropdown vs 扩多 standalone 与 CLI 平级 | dropdown（改动最小） |
| D7 | 两线共用 | registry zh 例外机制：referenceKind 白名单 vs presentation 加 `specGenerated` 字段 | `specGenerated` 字段（语义清晰，一次改动两线受益） |
| D8 | tf | ja 时点 | 首期暂缓；后补走 REST 式生成输入 |
| D9 | tf | schema 提取环境：refresh workflow 装 terraform CLI vs 解析 upstream docs | terraform CLI（真值权威；工具链不进 build 链） |
| D10 | tf | 版本策略：stable vs rc | stable（rc 只在 watchdog 报告） |

## 9. 风险与缓解

| 风险 | 缓解 |
|---|---|
| CLI 2.0 命令面与 v1.4 文档差异大，一次合入不可审 | bootstrap 与 v2.0 改版解耦（3.3）；新命令分批评审 |
| 提取器随上游重构失效（Click 用法变化） | vendored 提取器 + hermetic fixture 单测；失效时 fail-closed 不误发 |
| 三语直出使 `build:en`（含 ja provenance）与 `build:zh-CN` 强耦合 | `x-i18n` 完整性在 master 合入前 fail-closed；sync 候选统一重生成三语并跑双站 build |
| UAT3 与 provider client 兼容性未证 | P3 冒烟（L0 data source 探针）先行裁决；不兼容则 L1 / L2 降级为 schema 取证 |
| 上游高频迭代（cli 两天 8+ commits） | pin 只锚 release；watchdog 区分「未发版 master 变动（info）」与「已发版漂移（action）」 |
| 行号与现状漂移 | 行号引用以 2026-12-01 调研为准，实施前按当时 master 重验 |

## 10. 证据与相关设计

- 调研原文（逐字存档，2026-12-01）：[research/evidence/cli-terraform-reference/2026-12-01-zilliz-cli-research.md](../../research/evidence/cli-terraform-reference/2026-12-01-zilliz-cli-research.md)、[research/evidence/cli-terraform-reference/2026-12-01-terraform-research.md](../../research/evidence/cli-terraform-reference/2026-12-01-terraform-research.md)。
- 相关设计：[10 SDK Reference](./10-sdk-reference.md)（shared-docs 整册模式及其适用前提）、[12 全 SDK 共用的云侧内容提案 Agent](./12-sdk-cloud-content-agent.md)（Agent 不变量：单飞、降级安全、封闭决策、零自动采纳）、[11 中文 Guides 翻译与发布](./11-zh-cn-translation-pipeline.md)（cli 若不选三语直出时的翻译链参照）。
- zdoc 侧投产参照：`rest-upstream-refresh.yml` / `rest-upstream-drift-watchdog.yml` / `packages/docs-tooling/src/reference/rest/`。
