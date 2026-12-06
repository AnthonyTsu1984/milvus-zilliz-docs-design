# 13 CLI、Terraform 与 cloud-sdk 参考文档的 Agent 生产（REST 式 fragments）

本篇定义把 **Zilliz CLI 参考文档**（现由飞书拉取）、**Zilliz Cloud Terraform Provider 参考文档**（当前空缺）与 **Zilliz Cloud Python SDK（`zilliz-sdk`）参考文档**（即将引入的第三云侧参考）切换到「in-repo 源真相 fragments + 确定性生成器 + 上游提取器 + pin/watchdog/refresh」的生产方式，即复用 zdoc 已投产的 REST 数据面（`rest-upstream-refresh`）范式。它是 [10 SDK Reference](./10-sdk-reference.md) 的姊妹路线：shared-docs 整册模式适合「上游存在一个可 pin 的外部文档仓」的 SDK；三个云侧实例的上游真相都是代码或 schema（Click 命令树 / provider schema / Python client + OpenAPI 生成代码），不走整册搬运。与 [12 全 SDK 共用的云侧内容提案 Agent](./12-sdk-cloud-content-agent.md) 共享同一套 Agent 不变量（单飞、降级安全、封闭集合决策、零自动采纳）。

**参与方**：zdoc 工具链（`packages/docs-tooling/src/reference/`、`packages/docs-tooling/src/manuals/registry.ts`、`scripts/docs-workflow/`）、GitHub Actions（新增 `{cli,terraform,cloud-sdk}-upstream-{drift-watchdog,refresh}.yml`）、zdoc 维护者（fragments 与生成器评审）、文档工程师（叙述与三语译文评审）。

**状态**：2026-12-04 定稿初稿，同日评审拍板：第 9.1 节 D1–D11 全部按推荐采纳（含仓库形态裁决=不建独立仓、不用 submodule）；新增第三实例 cloud-sdk（依据 2026-12-04 探测，原文见 [research/evidence/cloud-sdk-reference/](../../research/evidence/cloud-sdk-reference/)），其 CD1–CD4 亦于同日拍板（见 9.2，其中 CD3 由用户补充裁决：extras 门控面系其它工具的包装入口，文档外链对应工具官方文档而非自行撰写）。**实施进度（2026-12-06 按 zdoc master `c5c8939516` 复核）**：zilliz-cli 各期代码已合并——P0 fragments 与生成器 #1721（`20e82a315`）、共享沙箱 #1723（`da75c6275`）、P1 提取器 + pin + 只读 watchdog #1758（`94e771a8c`）、P3 refresh lane 与 2.0.5 全量内容 #1763（`2634a873f`）、P2 生产切换 #1765（`42f5a087d`）；dev 上 en / zh-CN / ja-JP 各 156 页；首个 CLI watchdog run（`47587961915`）通过，结论 `no-drift`。未开工：Terraform 与 cloud-sdk 两实例，以及 D4 所说的侧栏改版（现有四类：Cloud Management / Access Control / Configuration / Data Operations）。**开放项（2026-12-06 清零）**：CLI 接入自动派发（D15），watchdog 退出码与 REST 对齐，四 lane 共享 loop 契约见 [14](./14-shared-cloud-reference-upstream-loop.md)，9.4 随之收敛。文中行号引用以调研日（2026-12-01 / 2026-12-04）的 zdoc 与上游为准，实施前须按当时 master 重验；标注「2026-12-06 复核」的行号以 `c5c8939516` 为准。2026-12-04 追加冻结：Agent 刷新沙箱铁律（D12）与「共享骨架 + 三 adapter」实现裁决（D13），见 2.4 与 9.3；2026-12-06 追加：REST ↔ CLI「watchdog → dispatch → refresh → Draft PR」链路的共享边界与范围裁决（D14），见 2.5 与 9.3；同日追加四 lane 共享 upstream loop 契约与 D15（修订 D14 的 report/dispatch 不共享结论），见 [14](./14-shared-cloud-reference-upstream-loop.md) 与 9.3。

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

shared-docs 整册模式的前提是「上游存在可 pin 的外部文档仓，且文档仓本身就是真值」。三条线都不满足：

- **CLI 没有上游文档仓。** 私有仓内 `docs/command-reference.md` 是约 75KB 的单页手写汇总，已落后于新命令；命令真相在 Click 代码里。
- **Terraform 的 `docs/` 是 `tfplugindocs` 的渲染产物。** pin docs = pin 渲染结果而非真值；且页面叙述极薄（schema 表 + HCL），直接搬运得不到有价值的参考页。参数级真值应当直接对 schema 提取。
- **cloud-sdk 的真值是代码 + monorepo 内 OpenAPI spec。** web-content 仓 grep `zilliz-sdk|zilliz_cloud` 零命中（2026-12-04 实测）；上游虽有整册手册草稿（`docs/website-sdk-draft.md`）与 7225 行 `docs/api-reference.md`，但都是 monorepo 内生成/手写产物，不是独立可 pin 的外部文档仓。若未来其 `docs/` 演化为独立对外文档仓并成为真值，才重新评估整册线。
- Rust 绿地接入已于 2026-12-02 全部落 dev（设计 10 试点的落地），验证了整册模式的基建；但上面三条是前提性差异，与基建成熟度无关，因此三个云侧实例仍走 REST 式 fragments。

## 2. 总体设计：与 REST 数据面同构，按需裁剪

### 2.1 要素对照

REST 数据面已投产的四件套，三条线全部复用其形态：

| 要素 | REST（已投产） | zilliz-cli | Terraform | cloud-sdk |
|---|---|---|---|---|
| 源真相 | OpenAPI fragments（`meta/openapi/*.json`） | 命令 fragments（`meta/commands/*.json`） | 资源 fragments（`meta/resources/*.json` + provider 页） | 服务 fragments（`meta/services/*.json` + client 页） |
| 上游提取器 | Go AST（milvus data-plane）/ spec-file | Python Click 反射 | `terraform providers schema -json` | Python 反射 + AST 混合（REST 锚点） |
| pin / ledger / mirror / diff | `meta/upstream/` + `upstreamDiff/*` | 同构复用 | 同构复用 | 同构复用 |
| watchdog / refresh PR | 每日只读 + 自动判定派发 + 单飞 refresh Draft PR | 已落地：每日只读 + 自动判定派发 + 单飞 refresh Draft PR（D15；共享 loop 契约见 [14](./14-shared-cloud-reference-upstream-loop.md)） | 按共享 loop 接入（[14](./14-shared-cloud-reference-upstream-loop.md) §5） | 按共享 loop 接入（[14](./14-shared-cloud-reference-upstream-loop.md) §5） |
| 生成器 | refGen + Nunjucks | 同构简化版 | 同构简化版 | 同构简化版 |
| 中文标题映射 | `titles.json` 反查 | **不需要**（slug 三语一致，固化进 fragment） | **不需要**（slug = 资源名） | **不需要**（slug = 服务/方法名） |
| 迁移契约 | `fragment-migration.json`（legacy） | 不需要（inventory 契约） | 不需要，改 schema-parity 契约 | 不需要，Global 面接 REST 交叉锚 + inventory 契约 |
| 真值锚 | OpenAPI spec | Click 树（release pin） | provider schema | Global 面 = monorepo OpenAPI（与 REST fragments 141/141 同源）；Region/数据面 = 代码 |

需要裁剪的 REST 要素：dual-target（milvus/zilliz 双轨）、plane-config、x-include-target——三个实例都是单产品单轨，全部不需要。

Agent 不变量（与设计 12 一致）：Agent 只在候选 PR 阶段运行，不进 Fetch 运行时；LLM 阶段凭据隔离（`persist-credentials: false`，PAT 仅在末步交付 PR）；降级安全（提取或模型故障时输出报告退出，不阻断确定性链路）；封闭集合决策 + 确定性组装；零自动采纳，全部经人工评审合并。

### 2.2 代码位置

```
packages/docs-tooling/src/reference/
  common/                                   # 跨实例共享；master 上目前只有 agentSandbox/
    agentSandbox/                            # manifest 白名单 / prepare / preflight / 输出收集 / 批预算 / advisory flags（见 2.4）

  cli/                                      # zilliz-cli 实例（P0–P3 的代码已合并）
    README.md  package.json                  # package.json 只声明 {"type":"commonjs"}
    contracts/                               # 6 份 schema：command-fragment / fragment-inventory / categories / upstream-lock / upstream-skeleton / upstream-ledger
    meta/commands/                           # 28 个 fragment 组文件，155 条已文档化命令
    meta/categories.json  meta/fragment-inventory.json
    meta/upstream/{cli-upstream-lock.json, cli-upstream-skeleton.json, ledger.json}
    templates/page.md
    upstream/{cliUpstream,cliUpstreamDiff,cliUpstreamGap,cliUpstreamRefresh,cliUpstreamRelease}.js
                                            # lock 校验与稀疏检出 / 差距引擎 / 缺口清单 / refresh / release 与 GitHub 访问
    upstream/python/{extract_cli_skeleton.py, requirements.txt}
                                            # Click 反射提取器；依赖精确 pin
    agent/cliProsePatch.js                   # 节点级 prose patch，使用 common/agentSandbox 的 manifest 校验
    cliFragments.js  cliGen.js  cliDerivationManifest.js
                                            # derivation manifest 仍在 CLI 本地，未上提
    scripts/{bootstrap-from-dev,shadow-audit}.js

scripts/cli-upstream/{drift-watchdog.js, refresh.js}      # 两个 workflow 的入口
.github/workflows/cli-upstream-{drift-watchdog,refresh}.yml
```

以上为现状（2026-12-06 复核，省略 `*.test.js`）。D13 所说的「三个 adapter」是职责划分，CLI 目前并未按 `cli/adapters/` 目录成形：pin 解析与检出在 `upstream/cliUpstream.js` 与 Python 提取器，页面契约在 `contracts/` + `templates/` + `cliGen.js`，差分在 `upstream/cliUpstreamDiff.js`。初稿里的 `cli/extractor/`、`common/upstreamLoop/`、`common/derivationManifest/` 均未落地，CLI 的刷新循环与 derivation manifest 至今是 CLI 本地模块。

**规划中、尚未开工的部分**（Terraform / cloud-sdk 接入时按 D13 落地；`common/upstream/` 的范围见 2.5）：

```
  common/
    upstream/                                # D14：GitHub 访问 / 分页 / 测试夹具
    upstreamLoop/                            # lock / ledger / diff / mirror / assembler / applier（按实例注入 schema 与 validator）
    derivationManifest/                      # 泛化版 manifest（CLI 的 cliDerivationManifest 届时上提）

  terraform/                                 # 同构：只实现自己的三个 adapter
    meta/{resources/, provider.json, upstream/terraform-upstream-lock.json}
    schemaExtract/                           # pinned release 二进制 + terraform providers schema -json
    adapters/{extract.js, pageContract.js, pin.js}

  cloud-sdk/                                 # 同构：只实现自己的三个 adapter
    meta/{services/, client.json, upstream/cloud-sdk-upstream-lock.json}
    extractor/extract_sdk_skeleton.py
    adapters/{extract.js, pageContract.js, pin.js}

.github/workflows/{terraform,cloud-sdk}-upstream-{drift-watchdog,refresh}.yml
```

布局纪律（D13，裁决不变）：**共享骨架只有一份，产品差异只允许存在于三个 adapter**（提取器 / 页面契约与模板 / pin 解析）。落地现状：P0 以 `origin/dev` 三语页为种子 bootstrap，133 页零差异，补齐 2.0.5 后为 155 页；`common/agentSandbox/` 已上提，生产调用方是 shared-docs 两条 lane 的 `scripts/lib/agent-writing-unit.js`；`upstreamLoop` 与 `derivationManifest` **尚未上提**——按 D13，它们在 Terraform / cloud-sdk 接入时才提取，届时只新增 adapter，不复制刷新循环。任何「为让第二处跑通而改同一段逻辑」的重复，一律上提 `common/`。REST 的 `rest/upstreamDiff` 不在 D13 范围内：第二个消费者（CLI）出现后经 2026-12-05 评审，REST ↔ CLI 之间值得共享的只有「连 GitHub」的底层管件（D14，见 2.5），差分、报告、派发与交付的 schema 和语义互不兼容，不提取。

发布产物（dev，进 `candidateDerivedPaths`，由 sync 在候选提交上确定性重生成，两端禁手改）：`content/{en,zh-CN}/reference/{cli/cli,terraform,cloud-sdk}/`、`generated/{en,zh-CN}/sidebars/{cli,terraform,cloud-sdk}.sidebar.js`、`generated/*/manifests/{cli,terraform,cloud-sdk}-derivation.json`、（CLI 已按 D1 三语直出）`i18n/ja-JP/docusaurus-plugin-content-docs-reference/current/cli/cli/`。其中 CLI 的三语内容、`cli.sidebar.js` 与 `cli-derivation.json` 已在 dev 上（三语各 156 页）；Terraform 与 cloud-sdk 两列仍为规划。

### 2.3 仓库形态裁决：不建独立仓、不用 submodule（2026-12-04）

用户提出「新建专门仓放 cli/terraform/cloud-sdk 云侧文档源，再以 submodule 引入 zdoc」。裁决：**不采纳，fragments 留在 zdoc master（in-repo）**。依据（均为 2026-12-04 zdoc 实测）：

1. **体量归因不成立**。zdoc git pack 2.12 GiB，大头是 dev 分支每日 fetch/translation 提交历史与 generated 产物 churn；REST fragments 全套实测仅 13 MB（其中 openapi meta 5.4 MB）。搬走 fragments 不减小仓库一分。
2. **生成/契约机器深度在库**。生成器、derivation manifest（`write-provenance` 构建期强校验）、`candidateDerivedPaths` + sync 重生成、`test-matrix.json`、workflow 双件套、manual registry 全在 zdoc。拆仓后每次 fragment 改动 = 跨仓 PR + zdoc submodule 指针 bump 双提交，PR 开销翻倍；且在 master/dev 双分支模型下，submodule 指针成为新的漂移状态轴——`master-tooling-sync`、replay（retained checkpoint 重建精确状态）、CI checkout（私有 token）、本地 clone（`--recurse-submodules`）全要为此改造，收益为零。zdoc 无 `.gitmodules` 前例。
3. **「真值在专门仓、生产在 zdoc」的形态已经存在**。cli/cloud-sdk 的上游真相本就在专门仓（私有 `zilliztech/zilliz-cloud` monorepo），terraform 真值在第三个仓（provider repo）——提取器 + pin 正是该形态的实现，不需要 submodule 牵线。fragments 是 docs 团队撰写评审的**叙述层**（含 zh/ja 三语文案），天然属于 zdoc；REST 的 38 个 fragments（带中文翻译）已在公共 zdoc in-repo 运转，即先例。
4. **备选「fragments 放 zilliz-cloud 真值旁边」不成立**：terraform 真值在另一个仓，无法单一安放；三语叙述的评审权在 docs 团队不在 SDK 团队。
5. **评审路由有轻量解**：CODEOWNERS 按路径路由（`reference/cli/**` / `reference/terraform/**` / `reference/cloud-sdk/**` 各自指定 reviewer），无需建仓。

### 2.4 Agent 刷新沙箱：输入白名单、只写沙箱、成品出关（2026-12-04 用户裁决，D12）

铁律：**模型只能在 sandbox 里写；只有必要的素材可以进 sandbox；只有写好的内容才能出 sandbox**。sandbox 是一个指定目录；实现参照翻译工作流（下列事实均为 2026-12-04 zdoc 实测）：

- sandbox = 一次性的独立目录。翻译先例：`agenticProvider.js run --site-dir <dir> --sandbox-mode <mode>`，CI 中 site-dir 为全新 checkout 的 `GITHUB_WORKSPACE`；该脚本参数的缺省值是 `workspace-write`，但翻译 CI 实际传的是 `--sandbox-mode danger-full-access`（原因见本节末「实现现状与偏差」）。
- **manifest 即白名单**：item 采用 exact-keys 校验（翻译先例 `{sourcePath,targetPath,sourceHash,locale,type,reason}`）＋ 安全相对路径断言 ＋ `targetPath === expectedTargetPath`，模型不能自选落点。
- **出关 = 确定性校验 + hash 核对**：翻译先例以 `validate-translation-file.js` 作为 agent 可调用的 verification tool；跑完后只按 manifest 声明的 target 逐个校验（`targetFileHash`）并收集，声明范围外的写入一律丢弃。
- **上下文控制**：翻译先例 chunk 目标 16000 字符 / 上限 20000，按 group manifest 分批（`--max-files`）＋限并发；既有译文作语义种子，模型只写增量。
- **先 preflight 再付费**：在 throwaway 文件上验证 sandbox 可用性（写沙箱外必须失败），不通过即 fail-closed、零模型调用。

三个云侧实例的落地形态（共用一个 `common/agentSandbox/`，仅 validator 与 assembler 由实例注入）：

```
$RUNNER_TEMP/<product>-agent/<run-id>/
  in/     # 只读白名单：被触碰的 fragment 组文件、对应 diff slice、骨架 slice、证据摘录、既有 zh/ja 译文种子
  out/    # 唯一可写：patch.json（节点级 prose patch；未决项在 patch.notes 内，单一校验通道）
```

- agent 以 `cwd=out/`、`sandboxMode=workspace-write` 启动，写入物理上只能落在 `out/`；preflight 断言「写 `in/` 必须失败」。这与翻译 CI 的 `danger-full-access` **有意不同**：云侧三线的 runner 是临时环境，但我们不需要全盘写权限，用更严模式（用户裁决 2026-12-04）。
- **实现现状与偏差（2026-12-06 复核 `common/agentSandbox/sandbox.js` 及其生产调用方）**：GitHub 托管 runner 不具备 `workspace-write` 所需的 bubblewrap 命名空间，生产环境的 agent 线程实际以 `danger-full-access` 启动（`scripts/lib/agent-thread.js` 的头注释，shared-docs 两个 propose 入口与翻译 workflow 一致）。因此上一条的「写入物理上只能落在 `out/`」在托管 runner 上**尚不成立**，是目标而不是已成立的物理事实。当前保证来自三件事：① **目录权限**——准备阶段把沙箱根与 `in/` 置为只读、`out/` 是唯一可写目录，preflight 在任何付费调用前实测「写根与写 `in/` 被拒、写 `out/` 成功」；② **manifest 白名单**——只有声明的素材进 `in/`，带 SHA-256 绑定；③ **单向采集**——`collectSandboxOutputs` 只接受声明的输出，`lstat` / `O_NOFOLLOW` 拒绝 symlink、目录与硬链接，`in/`、manifest 或根布局被改动即 fail-closed，仓库落盘始终由宿主完成。这是**上下文隔离，不是 OS 级写屏障**：agent 线程的 cwd 只含声明的素材，但行为不端的模型在文件系统层面并非写不了别处，所以安全性由采集器与下游闸保证，并要求提示词里不出现仓库绝对路径 / 凭据 / 内部 URL、素材里不含指回仓库的引用。若要真正的写屏障，须先解决 runner 能力（self-hosted 或其它隔离手段），不能靠改 `--sandbox-mode` 参数获得。`common/agentSandbox/` 目前的生产调用方是 shared-docs 两条 lane 的 `scripts/lib/agent-writing-unit.js`；CLI 的模型调用阶段尚未接入 refresh workflow（`cli/agent/cliProsePatch.js` 目前只有测试与矩阵条目引用），接入时沿用同一套形状。
- 出关四道闸：① schema / 契约校验（三语完整、slug 唯一）；② 命令集合不增不减；③ **结构字段必须等于骨架**（提取器是结构真值，模型只能产 prose 与 `x-i18n`）；④ 结构变更由宿主确定性 assembler 应用（REST 先例），模型永不写路径或值。
- **输出粒度（用户裁决 2026-12-04）**：模型产出的是**节点级 prose patch**（command + 字段路径），**不是整文件覆盖**；**不允许增删 Admonition / 示例 / 表格**等结构内容——结构由提取器与宿主 assembler 决定，新增示例或 Admonition 一律人工补。整文件覆盖会让人写文案被顺手重写，节点级 patch 让“只改该改的”在机制上成立。
- 上下文预算：一次调用 = 一个 fragment 组 + 其 diff slice；`<PRODUCT>_AGENT_BATCH_TARGET_CHARS` / `_MAX_CHARS` 默认 16000 / 20000，并发 2；永不把全量 fragment 集塞进上下文；未变节点的旧译文原样复用。
- 任一条不过 → 整批丢弃并列入 refresh PR 的未决清单，绝不半发布。
- **凭据复用（用户裁决 2026-12-04）**：提取与刷新沿用现有 `REST_UPSTREAM_GITHUB_TOKEN`（私有仓 contents:read）与 `REST_UPSTREAM_REFRESH_PAT`（推分支/开 PR/触发 workflow），不新申请；等权限或爆炸半径有硬要求时再拆独立 token。

### 2.5 自动刷新链路：watchdog → dispatch → refresh → Draft PR 的共享边界（2026-12-06 增补，D14）

2.1 表把这一行笼统写成「同构复用」。zilliz-cli 落地后有了第二个真实消费者，REST 与 CLI 的链路逐段对照如下。本节只界定**哪些值得共享**；各产品自己的 pin、提取器、差分与页面契约不在此列。以下事实均为 2026-12-06 按 zdoc master `c5c8939516` 复核。

**REST 四段链路**（REST 侧设计见 zdoc `.claude/plans/2026-11-09-rest-upstream-auto-refresh-linkage.md`）：

1. **只读扫描**：`rest-upstream-drift-watchdog.yml` 每日 `17 4 * * *`（也可手动触发），`permissions: contents: read`。`scripts/rest-upstream/drift-watchdog.js` 对 lock 里每个 source 比较跟踪 ref 的 HEAD 与 pin，漂移时用确定性差分分类，产出 `watchdog-report.json`（`sources[]` 加 release track 覆盖），永不写 lock。
2. **判定与派发**：同一 workflow 的 `Dispatch refresh for drifting sources` 步骤以 `REST_UPSTREAM_REFRESH_PAT` 运行 `scripts/rest-upstream/dispatch-refresh.js`，判定全部在脚本里。`status === 'drift'` 且 `substantiveCount > 0` 才开闸（纯文案漂移不开 PR）；无同源 open PR（分支形状 `^rest-upstream-refresh/<slug>-<7–40 位 hex>$`）；24 小时内无失败的 refresh run（失败退避）；repository variable `REST_UPSTREAM_AUTO_REFRESH_DISABLED` 是 kill switch，置位时只算计划、不派发；没有 token 时计划保持未验证，绝不派发。`--execute` 在每次派发前重读 master 上的 lock，pin 已等于 HEAD 就记 `already-refreshed-at-head`，作为扫描到执行之间的 TOCTOU 复查。派发本身是 `gh workflow run rest-upstream-refresh.yml -f source=<id> -f base_ref=master -f draft_pr=true`。
3. **refresh**：`rest-upstream-refresh.yml` **只接受 `workflow_dispatch`**，没有 cron。先跑单飞 gate（每个 source 至多一个 open refresh PR），再进提取 / 决策 / 组装 / apply。
4. **交付**：末步 `git push` 到 `rest-upstream-refresh/<source>-<sha7>`，再 `gh pr create --draft --base master --label rest-upstream-refresh`。**「自动」只到 Draft PR，合并始终由人完成。**

**CLI 现状**：`cli-upstream-drift-watchdog.yml` 每日 `43 4 * * *`，只读。漂移信号是公开镜像 `zilliztech/zilliz-cli` 上出现比 pin 更新的 `zilliz-v*` 发布版，master 上的未发版提交只记 info。watchdog 发现漂移曾以 **exit 1（故意红）** 作为行动信号；D15 起改为 **drift 仍 exit 0**（只有真实错误非零），信号由自动打开的 Draft PR、step summary 与计划 artifact 承接。watchdog **自动派发** `cli-upstream-refresh.yml`；后者仍可手动 `workflow_dispatch`，同样单飞加 Draft PR，分支 `cli-upstream-refresh/zilliz-cli-<pin7>`。首个 run `47587961915`（2026-12-06T00:28Z，手动触发，跑在 master `c5c8939516`）通过：`no-drift`（pin 2.0.5 即最新发布版），骨架重提取校验与已提交基线一致。

**REST 与 CLI 的行为差异**（天真合并会改行为，差异以选项或各产品的 adapter 承载）：

| 维度 | REST | CLI | Terraform / cloud-sdk 接入时 |
|---|---|---|---|
| 分页 | `?page=N`，`per_page=100`，至多 10 页，超出即 fail-closed（`dispatch-refresh.js` 的 open pulls 列表） | 跟 `Link: rel="next"`，至多 5 页（`cliUpstreamRelease.js` 的 `githubList`） | 两种都要支持，由调用方选择 |
| api-version 头 | `dispatch-refresh.js`、`dispatch-pr-validation.js` 发 `X-GitHub-Api-Version: 2022-11-28`；`rest-upstream/drift-watchdog.js` 不发 | 不发 | 由选项决定，保持各调用方现状 |
| 错误前缀 | `GITHUB_API_FAILED: <url> -> <status>`，产品上下文由外层错误码给 | `CLI_UPSTREAM_GITHUB_API_FAILED: …` | 每个产品自己的前缀 |
| 版本语义 | 按 minor 轨比较：`compareReleaseTracks`（`major.minor.x`） | 严格三元组：`parseVersion` / `compareVersions`，不识别预发布 | Terraform 只追 stable（D10），须能识别 `v0.6.47-rc1` 一类预发布并排除，是第三种需求 |
| 漂移信号 | 跟踪 ref 的 HEAD 与 pin 不同，再按差分算 `substantiveCount` | 镜像出现更新的发布版 | 各自定义，不共享 |
| 派发 | 自动（`substantiveCount > 0`）加手动 | 仅手动 | 未定 |
| 退避与 kill switch | 有（24 小时失败退避、`REST_UPSTREAM_AUTO_REFRESH_DISABLED`） | 无 | 未定 |
| 交付 | PAT 进 push URL（`rest-upstream-refresh.yml:575`） | PAT 经 `GIT_CONFIG_*` 环境变量注入 `http.extraHeader`（`cli-upstream-refresh.yml:161-168`） | 各写一份（deliver 不抽，见下） |

**共享范围（D14）**：只抽三样，落在 `packages/docs-tooling/src/reference/common/upstream/`，纯重构，现有测试锁定行为。

- `github.js`：GitHub JSON 访问与分页。差异用选项承载（api-version 头、错误前缀、分页方式），**不改变任何现有行为**。
- `testing.js`：共享的 hermetic fetch 夹具，替换各测试里重复的 `fetchStub` / `jsonResponse` / `json` / `fakeFetch`。
- 一小段 semver 助手：把 CLI 的三元组解析与比较上提共享。REST 的 minor 轨比较语义不同，留在 REST 侧。预发布识别是 Terraform 接入时的新增需求，届时在同一模块里补，不在这次重构里预先实现。

规模约 250–350 行，一到两个 PR。**不抽**的部分及理由：

- `driftReport`：两边报告 schema 不兼容，REST 是 `sources[]` 加 release track 覆盖，CLI 是单 source 加 `latestRelease`。
- `dispatch`：当前唯一需要它的消费者是 REST。CLI 现状是仅手动派发，是否接自动派发是开放项（9.4），拍板接入后再评估。**（D15 修订：CLI 已接入自动派发，dispatch 的共享支撑上提为 `common/upstream/dispatch.js`，判定谓词仍留各 lane adapter；见 [14](./14-shared-cloud-reference-upstream-loop.md)）**
- `deliver`：交付逻辑在 workflow YAML 里。REST 把 PAT 放进 push URL 是独立的安全债，另行修复，不与重构混在一个 PR。
- pin 解析、提取器、差分单元与 substantive 判定、页面契约与生成器、lock / ledger schema、fragments、页面、workflow YAML：每个产品一份，不共享。

**与 D13 的关系**：D13 管 cli / terraform / cloud-sdk 三实例之间的刷新循环与沙箱骨架；D14 管 REST ↔ CLI（以及将来的 Terraform / cloud-sdk）之间「连 GitHub」的底层管件。两者都不提取对方范围内的东西。

**现状重复（2026-12-06 复核，带行号）**：同名的 `githubJson` 有四处——`scripts/rest-upstream/drift-watchdog.js:36`（不发 api-version 头）、`scripts/rest-upstream/dispatch-refresh.js:93` 与 `scripts/docs-workflow/dispatch-pr-validation.js:71`（都发 `X-GitHub-Api-Version`）、`packages/docs-tooling/src/reference/cli/upstream/cliUpstreamRelease.js:24`（错误前缀 `CLI_UPSTREAM_GITHUB_API_FAILED`）；另有一处内联的 `pinExists`（`scripts/cli-upstream/drift-watchdog.js:35`）。测试夹具同样重复：`fetchStub` / `jsonResponse` 见 `scripts/rest-upstream/dispatch-refresh.test.js`、`scripts/rest-upstream/drift-watchdog.test.js`、`scripts/docs-workflow/dispatch-pr-validation.test.js`，`json` / `fakeFetch` 见 `cliUpstreamRefresh.test.js` 与 `scripts/cli-upstream/drift-watchdog.test.js`。

**矩阵陷阱（已实证）**：`scripts/docs-workflow/test-matrix.json` 的 `agent-sandbox` 条目 paths 含 `packages/docs-tooling/src/reference/common/**`，而选择器对所有命中条目取并集（`select-tests-for-changes.js:94`）。新建 `common/upstream/**` 不会报 gap，而是被**静默归到 agent-sandbox 套件**。因此共享层必须与矩阵拆分在同一个 PR 里落地：`agent-sandbox` 收窄为 `common/agentSandbox/**`，`common/upstream/**` 新增独立条目（focusedTests 加 gates），并同步人读矩阵。

**四 lane 共享 loop（D15）**：2026-12-06 起，本节所述 REST ↔ CLI 的报告/计划/判定/交付约定已上提为四 lane 共享契约，见 [14 云侧参考共享 upstream loop](./14-shared-cloud-reference-upstream-loop.md)。本节保留两 lane 的事实对照与差异表；D14 中「report / dispatch 不共享」的结论由 D15 修订。

## 3. zilliz-cli 实例设计

### 3.1 源真相与提取器

- pin 对象：`zilliztech/zilliz-cloud` monorepo 的 `vdc/zilliz-cli`。pin 锚点取「已发布 release 对应的 commit」而非 monorepo master，避免把未发版命令提前发布到公开文档（D2，已拍板）。**实现现状（2026-12-06 复核）**：lock 只 pin `vdc/zilliz-cli` 一个目录，lock schema 的 `sources` 上限为 1 项。初稿写的「与 `vdc/zilliz-cloud-sdk` 两个目录同时检出」未采用——**zilliz-cli 与 zilliz-sdk 是两个产品**，各有独立目录、lock、tag 家族、页面集与 workflow（SDK 见第 5 节）；v2.0.5 是自包含的，该 release 时 `vdc/zilliz-cloud-sdk` 目录尚不存在。只有将来 pin 到 CLI 运行时 import `zilliz-sdk` 的 release 时，提取器才需要在同一 commit 下同检 SDK 目录。另注意 2026-12-03 起 SDK 已改名 `zilliz-sdk` 并发布 PyPI（0.1.0）；早期调研「私有未发布包」的表述以探测时点为准。
- 提取器：vendored Python 脚本 `cli/upstream/python/extract_cli_skeleton.py`。按 pin 稀疏检出该 commit 的 `vdc/zilliz-cli`，只装精确 pin 的轻量运行时依赖（不装 CLI 本体），导入 `zilliz_cli.cli` 后**递归遍历整棵 Click 树**（含 `click.Argument`、多层子命令组，保留 `hidden` 标记供裁决），输出 `cli-upstream-skeleton.json`。上游 `generate_plugin_skills.py` 已证明该反射路径生产可用；zdoc 版本不复制其跳过逻辑（顶层单命令、三级子命令组）。
- 已知坑：①部分条件必填写在运行期 helper 而非 `click.option(required=True)`（如 `_require_unless_body(...)`），提取器需解析 help 文本中的 `(unless --x)` 模式并辅以 AST 检查；②只装轻量运行时依赖（click / requests / rich / questionary / pyyaml / jmespath），不装 CLI 本体。
- hidden 命令与 2.0 新组的收录边界走 `ledger.json` 显式裁决（D3，已拍板：默认不收 hidden）。

### 3.2 fragment 契约与生成

- fragment = 单命令节点：`command` 路径、category / group、`filePath`、`slug`（三语一致，直接固化）、lifecycle 键（addedSince / lastModified / deprecatedSince / beta）、summary / description / admonitions、options（flags / type / required / requiredUnless / choices / default / envvar + `x-i18n` 描述）、examples、节点级 `x-i18n`（zh-CN / ja-JP 的 summary / description）。
- 与 REST 的关键简化：**无 `titles.json`**。REST 需要中文标题反查是因为页面名由译文动态 slugify；CLI 命令页的 slug / 标题三语完全一致（dev 上已核实），固化进 fragment 后由 `fragment-inventory.json` 契约校验（文件数 / 命令数 / slug 全局唯一 / 无孤儿页），消除「漏配 titles 炸 `build:zh-CN`」这类故障面。REST 的 titles.json 不回改。
- 生成器按 locale 输出三语 Markdown + `cli.sidebar.js`；区块标题（Description / 说明、Synopsis / 语法、Options / 选项、Example / 示例）由 locale 静态字典映射，不逐页存储。
- 生成产物不再携带飞书遗留 frontmatter（`type: docx`、`token`、`cliv14` 关键词、`displayed_sidbar` 拼写错误字段）。

### 3.3 存量迁移（bootstrap）

1. 以 `origin/dev`（不是 master 上的陈旧 zh 树）的三语 133 个命令页为种子，一次性脚本转出初始 fragments：保留现有精修英文描述、Admonition、示例与已译 zh / ja `x-i18n`，`filePath` 与 `slug` 100% 不变。
2. 首次对 pinned v2.0.x 跑提取器 diff，产出「存量页参数漂移」与「v2.0 新增命令组」两份清单，分批评审合入——把「生产链切换」与「v2.0 信息架构改版」解耦为两个独立变更（D4，已拍板：P0–P2 保持 3 大类）。
3. `Overview.md` 维持 master 手写（D5，已拍板），继续留在 `masterAuthoritativePaths` 与 registry `preservedFiles`；实施时把安装 / 快速开始节更新到 2.0（含 `zz` 别名）。

### 3.4 Feishu lane 下线

参照两个已投产先例：node SDK（registry 直接移除 lark drive 源）与 REST（spec-generated 源豁免通用翻译）。

1. `registry.ts`：`cli` 的 `sources` 替换为 spec-generated 源；移除 `english-v1.4` / `english-v1.3` / `chinese-v0.1` / `chinese-v1.3` 四个 lark 源。zh Reference 出版物必须为 `local` 的守卫需从「仅豁免 restful」扩为「豁免 spec-generated」（D7，已拍板：presentation 加 `specGenerated` 字段）——这也是 Terraform 与 cloud-sdk 要用的同一处契约改动。
2. 工作流单元：三语直出时将 `cli` 移出翻译单元序列、加入生成单元（D1，已拍板：三语直出）；fetch 侧 `publish_cli_zh-CN` 对称 `publish_rest_zh-CN`。fetch 不触发翻译的现行约定不变（本项是生成而非翻译）。
3. 清理：`config/lark-docs.config.ts` 移除 `cliv13` / `cliv14`（重跑 `generate:lark-config`）、doc-publish-bot 的 `cliv14` 残留、`cliv14-uat-last-success.json` 快照（dev-owned，随 dev 清理）。`retiredPaths`（v0.1 / v1.3）作为防回归守卫暂留。
4. `config/reference-retirements.json` 中 61 条 `manual: "cli"` 历史退役记录：初稿写「随翻译豁免一并清理」，**实现没有清理**（2026-12-06 复核，61 条原样保留）。改为在校验时排除：`specGeneratedReferenceManuals()`（`packages/docs-tooling/src/manuals/derive/referenceOwnership.ts`）从 registry 派生 spec-generated manual 的集合，`assertRetirementsMatchManifest` 与 `validateReferenceTranslation` 通过 `excludedManuals` 跳过这些 manual 的记录。不排除的话，`Billing-bindcard` 与 4 条 Completion 的退休会被误判为清单不一致。

### 3.5 分支所有权与测试矩阵

- **master**：`packages/docs-tooling/src/reference/cli/**`、`Overview.md`（既有 masterAuthoritative 不变）、两个新 workflow。
- **candidateDerivedPaths**：三语内容目录、双语 sidebar、三语 derivation manifest、ja 输入目录（三语直出）；同步扩展 `regenerate-sync-candidate.js` 与 `write-provenance`（校验 `cli-derivation.json`，对齐 rest-derivation 的既有强校验）。
- `test-matrix.json` 新增 `cli-reference-fragments`（→ `test:cli-publication-contract`）与 `cli-upstream-pipeline`（→ `test:cli-upstream` + `test:workflow-policy`）两条目，更新 `manual-registry-and-workflow-units`、`master-tooling-sync` 相关条目，并同步人读矩阵文档。

## 4. Terraform 实例设计

### 4.1 源真相与 schema-parity 契约

- pin 对象：provider GitHub release（stable tag + release asset sha256）。refresh workflow 下载 pinned 二进制跑 `terraform providers schema -json` 得到资源 / 属性级真值（D9 / D10，已拍板：terraform CLI 进 refresh、只追 stable）。工具链只进 refresh / watchdog，不进 build 链（REST 的 Go 工具链先例，设计 12 的同款约束）。
- 契约：`verify-terraform-schema-parity.mjs`——fragments 集合（resources + data-sources + provider 页 + 属性清单）必须与 pinned schema 提取结果**完全一致**（多 / 少 / 类型变都 fail）。它同时承担 drift 检测与能力真值守护，替代 REST 的 fragment-migration（绿地无 legacy 迁移面）。
- 交叉软校验：fragment 集合 ⊇ zdoc-matrix terraform 轴在该版本的存在行（matrix 是独立观测，兜住「上游 schema 有但 fragment 漏写」）。

### 4.2 fragment 与叙述生产

- fragment 骨架（资源、属性、类型、required / optional / computed / sensitive）由提取机械填充；叙述段（何时用、与 console 概念的映射、坑位）与 `x-i18n` zh 由 agent 依据 pinned `docs/` + `examples/` + zdoc 既有术语（cluster / database / collection 词汇已有 zh 对照）撰写，经评审合入 master。
- 首期页面集：22 resources + 19 data sources + 1 provider 页 = 42 页。上游 `docs/guides/` 的 20 篇教程**不搬**（教程形态非参考；现有飞书教程页归内容团队，不动）。

### 4.3 落站形态

- 新 manual `id: 'terraform'`（`referenceKind: 'terraform'`），路径 `content/{en,zh-CN}/reference/terraform/`（与 `reference/cli` 平级，不进 `reference/api` 子层）；en Reference 出版物须在 `content/en/reference/` 下的 registry 校验天然满足。
- 导航：standalone 槽位是单数且被 CLI 占用（`derive/referencePresentation.ts` 的 `find(...standalone)`）；首期 terraform 进 dropdown 排 RESTful 之后（D6，已拍板），如需平级露出再扩 standalone 列表 + navbar 消费端。侧栏经 `generate:reference-presentation` 自动接线，`sidebar-overrides/{en,zh-CN}/terraform.json` 留空文件。
- zh 直出共用 3.4 第 1 条的 registry 例外扩展；ja 首期暂缓（D8，已拍板），后补时走 REST 式生成输入而非翻译 lane。
- 现有教程页不动；terraform landing 反向内链教程页；nginx 既有 301（`/docs/bootstrap-infrastructure-terraform → /docs/byoc/terraform-provider` 等）不受影响。
- BYOC 类 resource（`byoc_project` 等 5+ 个）在分区内成组，单站发布（generatorTarget `zilliz`），不复制到 `zilliz.paas` 站。
- landing 不设 `masterAuthoritativePaths` 例外：沿用 rust 决策「绿地从第一天起零例外」，避免 SDK landing 曾出现的 master / zh 割裂。

### 4.4 实测验证阶梯（复用 zdoc 既有方法论）

- **L0**：`terraform plan` 对 data sources——provider 经 `ZILLIZCLOUD_HOST_ADDRESS` 指向 UAT3 控制面，只打 GET。首次冒烟确认 provider client 与 UAT3 网关兼容。
- **L1**：`terraform plan` 对 resource 的校验型比对（required / enum 错误消息逐字对照 fragment 声明）。
- **L2**：最小集群 `apply` + `destroy` 归零（复用 control-plane-verify 的成本预算与归零验证纪律）。
- BYOC 类 resource 在 UAT3 的可测性存疑，首期标注「不可验证」，以 schema 比对 + upstream examples 取证。
- L1 / L2 进 refresh PR 评审清单（新增 / 变更 resource 时触发），不进 Fetch 运行时。

## 5. cloud-sdk 实例设计（`zilliz-sdk`，Python，第三云侧参考）

依据 2026-12-04 探测（原文见证据节）。**结论：REST 式 fragments 架构成立，且是三实例中真值机械化程度最高的一个**——控制面 client 本身就是从 monorepo OpenAPI spec 确定性生成的代码（`tools/generate_control.py`），其 Global 面 141 个操作与 zdoc 现有 REST fragments **path+method 级完全同源（141/141 交集实测）**；上游还自带生产级 reflection+AST 文档生成器（`tools/generate_docs.py` → 7225 行 `docs/api-reference.md`），zdoc 提取器直接借鉴其同款组合。

### 5.1 包名与发布形态（2026-12-04 实测）

- 私有 monorepo `zilliztech/zilliz-cloud` 的 `vdc/zilliz-cloud-sdk/`（目录名未改）；包名 **`zilliz-sdk`** / import **`zilliz_sdk`**（2026-12-03 由 `zilliz-cloud`/`zilliz_cloud` 改名）；PyPI **0.1.0**（2026-12-03T10:23:51Z 上传，Alpha，依赖仅 `requests>=2.31.0`，重依赖全走 extras 懒加载）。
- **独立发版**：手动 `workflow_dispatch`（`release=true` 且仅 master，fail-closed 校验）。节奏极高频：12-01 以来 41 个 commit。CLI 依赖 `zilliz-sdk>=0.1.0`。**CD1 已闭环（2026-12-04）**：`zilliz-sdk-v0.1.0` tag 已补打（annotated，指向精确构建 commit `36f60839d8`——同时证实探测时的时间戳推断）；发版 workflow 调整 PR zilliz-cloud#12022 合入后，每次发 PyPI 自动为对应 commit 打 annotated tag `zilliz-sdk-v<version>`。
- 边界：`zilliz-sdk`（Zilliz Cloud 控制面 + 数据面 SDK，`ZillizCloudClient`）≠ `pymilvus`（Milvus SDK，`MilvusClient`）；唯一交点是 `zilliz-sdk[milvus]` extra 封装 `pymilvus.MilvusClient`。设计 10 / 12 中的「Python SDK」均指 pymilvus/web-content 生态，与本实例无关。

### 5.2 真值面与真值一致性原则

- 组织形态：单一大 client + 约 25 个子 client（Global 面 22 组 141 操作、Region 面 5 组 73 操作、数据面 volumes / models / milvus.rest / spark / ray）；全包 74 类 / 524 公有方法，生成面 241 个。
- **真值一致性原则（Global 面）**：SDK Global 操作 = monorepo `vdc/global/cloud-control-api/openapi.yaml` 的生成产物，而该 spec 与 zdoc 云侧 REST fragments 同源——同一操作在 SDK 页与 REST 参考页都出现时，**以 REST fragments 为准**。落地：SDK fragment 机械携带 `rest_anchor`（对应 REST fragment + method/path），页面间交叉链接；参数级 `rest_query` 映射与 REST fragment 参数表互校（可进 parity 契约）。Region 面（notebooks / pipelines 等 73 操作）在 zdoc REST 参考中零覆盖，属绿地（CD2 已拍板：**SDK 页即其真值**，fragment 锚 monorepo region spec，REST 参考面不反向扩）；数据面为手写代码，代码即真值。

### 5.3 提取器与 fragment 契约

- 提取路径：**反射 + AST 混合**（上游 `generate_docs.py` 同款，实测可行：干净 venv 仅装 `requests`，`import zilliz_sdk` 0.30 秒无副作用；纯反射枚举 241 个生成面方法）。反射拿签名 / docstring / 默认值真值；AST 拿 `_call("global", "GET", "/v2/clusters", ...)` 常量实参（HTTP method + path）与 `@with_pagination` 的 PaginationSpec 字面量。不推荐 mypy stubgen（丢 docstring / 锚点 / 装饰器元数据，且包无 py.typed）。
- skeleton JSON：`source`（repo/path/commit/package/version）→ `client`（class / constructor）→ `services[]`（key / plane / client_class / module / generated / rest_anchor）→ `methods[]`（name / signature / http / params / pagination / iter_variant / returns / docstring）。
- fragment schema 在 CLI 基础上的新字段：`plane`（global / region / data）、`client_class`、`http{method, path}`、`pagination`、`iter_variant`、`returns`、extras 门控（`[milvus]` / `[spark]` / `[ray]`）。
- **extras 门控面的收录口径（CD3 已拍板 + 用户补充裁决）**：首版按默认安装面（`pip install zilliz-sdk`）收录 Global + Region + 数据面基础方法；extras 门控入口（`client.milvus` / spark / ray）本质是**其它工具的包装入口**——对应页面只写简短接入说明（安装哪个 extra、指向哪个子 client），具体能力**外链被包装工具的官方文档**（pymilvus / Apache Spark / Ray），不自行撰写包装内容、不独立成页（避免对 pymilvus 等上游做二次验证）。注意 `milvus.rest` 子 client 走 REST 数据面端点、不在 extras 门控内，按真值一致性原则锚 REST fragments。
- **页面组织：按服务 client 分页，约 45–50 页**（Global 22 + Region 5 + 数据面约 14 + 横切约 5）；方法做页内锚点，不按方法分页（500+ 页不可维护）。
- 叙述种子：pinned `docs/api-reference.md`（英文，上游确定性生成）+ `docs/website-sdk-draft.md` + `examples/` notebook；Global 面 zh 术语可直接复用 REST fragment 既有 `x-i18n`。与上游 api-reference.md 的关系：zdoc 生成器**独立**，以其为叙述种子 + parity 互校，不做 fork（CD4 已拍板）。

### 5.4 pin、协同与落站

- pin 锚：**release tag 一等锚（CD1 已闭环）**——lock 直接写 `zilliz-sdk-v<X.Y.Z>` tag（与 D2 同逻辑：不提前暴露未发版面）。`zilliz-sdk-v0.1.0` 已补打并指向构建 commit `36f60839d8`；zilliz-cloud#12022 合入后发版自动打 annotated tag `zilliz-sdk-v<version>`，release→commit 映射不确定性归零。「推断锚」降级为后备：仅 #12022 合入前发新版且未及时补打的窗口内用 workflow run API 反查。
- harness 共用：CLI 的 sparse-checkout / pin / venv harness 直接扩一个 `sdk-upstream` 提取器目标；P1 先影子运行（只读 skeleton diff，零页面切换），立即获得漂移数据。
- 落站：新 manual `id: 'cloud-sdk'`（`referenceKind: 'cloud-sdk'`），路径 `content/{en,zh-CN}/reference/cloud-sdk/`；导航进 dropdown（同 D6 逻辑，standalone 槽位仍被 CLI 占用）；zh 直出共用 `specGenerated` 例外；ja 暂缓（同 D8）。
- zdoc-matrix 现无 cloud-sdk 源（实测），需新增（建议 `cloud_sdk_python`），可做 fragment ⊇ matrix 交叉软校验（同 terraform）。

## 6. 实施顺序：CLI 先行，cloud-sdk 搭车

| 分期 | zilliz-cli | Terraform | cloud-sdk |
|---|---|---|---|
| **P0 源真相 + 骨架 + 影子验证** | **已合并 #1721（`20e82a315`）**：契约 schema / 生成器 / derivation + dev 三语 bootstrap + 临时目录 diff 审计（133 slug 零变化、无断链） | lock（pin v0.6.46）+ 42 fragment 骨架 + tfGen + registry 接线 + parity 契约 | **已完成**（本篇增补即 P0）；CD1–CD4 已拍板（9.2），P1 可启动 |
| **P1 提取器 + pin + watchdog（只读）** | **已合并 #1723（`da75c6275`，共享沙箱）与 #1758（`94e771a8c`，提取器与 watchdog）**：共享 sandbox harness（`common/agentSandbox/`，CLI 为宿主）+ Click 提取器 + 只读 watchdog + cliv14 vs v2.0.x 差距清单（SDK/TF 随后） | schema 提取步骤 + 只读 release watchdog（三个 adapter 接入共享 harness，CLI harness 稳定后） | **搭 CLI 便车：只写三个 adapter** 接入同一 harness，影子 skeleton diff（零页面切换；P1 末段或独立小 PR，不阻塞 CLI） |
| **P2 生产切换** | **已合并 #1765（`42f5a087d`）**：registry 切源 + candidateDerivedPaths + lane 下线 + 翻译豁免 | refresh workflow + sync 重生成接线（复用 CLI 落地件） | 半独立：fragment 契约 + 生成器 + registry 接线独立做（Global 面接 REST 交叉锚；Region 面绿地无存量迁移） |
| **P3 自动刷新 + 内容补齐** | **已合并 #1763（`2634a873f`）**：refresh lane + v2.0.5 全量内容。refresh lane 单飞加 Draft PR；D15 起由 watchdog **自动派发**（仍可手动），共享 loop 契约见 [14](./14-shared-cloud-reference-upstream-loop.md)。**未开工**：D4 的侧栏改版（配 301） | UAT3 冒烟 + L1 / L2 阶梯进评审清单 + matrix 交叉校验 | refresh PR + Region / 数据面叙述补齐 + matrix 新源投喂 |

CLI 列的「已合并」以 2026-12-06 的 zdoc master 为准，括号内是 squash 提交。CLI 先行的理由：①紧迫性——现网已在发布 v1.4 过期命令面；②有 134 页存量做 bootstrap 端到端验证；③P2 落地的 registry `specGenerated` 例外、candidateDerivedPaths、sync 重生成、workflow 双件套由 Terraform 与 cloud-sdk 直接复用。每期闸门：`pnpm test:for-change -- --base origin/master --head HEAD` 全并集 + 对应 `test:*-publication-contract` + `test:workflow-policy` + `check:localization-input-inventory` + 双站 build；P2 另跑 `test:replay:all` 与受控 `publish=false` replay。

## 7. 出错时

| 情形 | 行为 |
|---|---|
| schema-parity 不一致（tf）；Global 面 REST 锚点失配（cloud-sdk） | fail-closed，refresh PR 不产出；watchdog 报告差异 |
| 提取器依赖缺失（cli：SDK 目录未同检；cloud-sdk：import 失败） | 提取失败即 fail-closed，不产出 skeleton；watchdog 降级为只读报告 + 通知 |
| fragment `x-i18n` 三语不完整 | 生成前校验 fail-closed（refresh PR 合入 master 前即要求），sync 双站构建不受阻 |
| slug 冲突 / 孤儿页 | inventory 契约 fail-closed |
| pin 升级后 skeleton 与 fragments 冲突 | mirror 合并保护：结构变化确定性覆盖，已有人工叙述与 `x-i18n` 自动保留，仅新增节点进 agent 补写清单 |
| 上游重构导致提取器失效（`_call` 签名变更 / Click 用法变化） | hermetic fixture 单测捕获；失效时 fail-closed 不误发 |
| sandbox preflight 失败 / sandbox 不可用 | fail-closed，不调用模型，输出报告退出（翻译先例：throwaway 探针在付费前拦截） |
| 模型试图写声明外路径或申报外文件 | 宿主拒绝并整批丢弃：collector 只收声明的输出，`in/`、manifest 或根布局被改动即 fail-closed。边界由目录权限（根与 `in/` 只读）、`cwd=out/` 与单向采集守住，是上下文隔离而非 OS 级写屏障（实现现状见 2.4） |

## 8. 设计理由

- **为什么参考 REST 而不是设计 10 的整册模式**：判据是「上游真相是否是一个可 pin 的文档仓」。CLI 的真相是代码，Terraform 的真值是 schema，cloud-sdk 是代码 + monorepo 内 spec——都需要「提取器产出结构骨架 + in-repo 承载叙述」的分工，这正是 REST 数据面已验证的形态。
- **为什么不建独立仓 / submodule**：见 2.3（体量归因、契约机器在库、真值专门仓已存在、叙述层归属、CODEOWNERS 路由）。
- **为什么砍掉 titles.json**：REST 的 titles 反查是动态 slugify 的补偿机制；三个实例的 slug 由命令名 / 资源名 / 服务名天然稳定，固化进 fragment + inventory 契约更简单，且消除一类构建故障。
- **为什么 cloud-sdk 生成器独立于上游 `api-reference.md`**：上游文档是 pinned 生成产物（无三语、无叙述深度、形态不合站内参考页），作为叙述种子 + parity 互校对象，而非 fork 源——保持 zdoc 侧对页面形态与三语的完全所有权（CD4 同款结论）。
- **为什么 CLI 先行**：见第 6 节。
- **为什么 Terraform landing 零例外**：沿用 rust 决策（绿地无 master 例外）；CLI 的 `Overview.md` 是既有事实，保持不变，不回改已投产契约。
- **为什么 Agent 只在沙箱里写**：模型只产 prose 候选，结构真值来自提取器、落盘由宿主确定性 assembler 完成；「白名单入 + 单向出关」既控制上下文成本，又让模型产出进入仓库只有一条路——宿主的确定性发布（D12，2.4）。在托管 runner 上这是上下文隔离加单向采集，不是 OS 级写屏障，见 2.4 的「实现现状与偏差」。
- **为什么共享骨架 + 三 adapter**：三个实例的差异只在输入形态（提取器）、页面形态（契约与模板）与 pin 语义；刷新循环与沙箱机制完全同构。复制三份会让 preflight、hash 核对、mirror 保护等每一处修复都要改三遍并漂移（D13，2.2）。

## 9. 决策点

### 9.1 已拍板（2026-12-04，全部按推荐采纳）

| # | 线 | 决策 | 决定 |
|---|---|---|---|
| D1 | cli | 三语直出（`x-i18n`）vs 仅 en 直出 + zh / ja 走翻译链 | **三语直出** |
| D2 | cli | pin 锚点：release 对应 commit vs monorepo master | **release 对应 commit**（master 变动以 info 级提示） |
| D3 | cli | hidden 命令与 2.0 新组收录边界 | **默认不收 hidden**，ledger 显式记账；新组按 GA / Preview 阶梯开放 |
| D4 | cli | 侧栏 IA：现有 3 大类 vs 2.0 的 6 大组 | **P0–P2 保持 3 类零迁移**；P3 改版配 301 |
| D5 | cli | `Overview.md` 手写 vs 生成 | **保留手写**（维持 masterAuthoritativePaths），更新安装节到 2.0 |
| D6 | tf | 导航位：dropdown vs 扩多 standalone 与 CLI 平级 | **dropdown**（首期排 RESTful 之后） |
| D7 | 共用 | registry zh 例外机制 | **presentation 加 `specGenerated` 字段**（一次改动三实例受益） |
| D8 | tf / sdk | ja 时点 | **首期暂缓**；后补走 REST 式生成输入 |
| D9 | tf | schema 提取环境 | **refresh workflow 装 terraform CLI**（工具链不进 build 链） |
| D10 | tf | 版本策略 | **stable**（rc 只在 watchdog 报告） |
| D11 | 全局 | 仓库形态：独立仓 + submodule vs in-repo | **in-repo（zdoc master）**，见 2.3 |

### 9.2 已拍板（cloud-sdk 新增点，2026-12-04）

| # | 决策 | 决定 |
|---|---|---|
| CD1 | SDK 发布无 git tag，release→commit 映射怎么取 | **已闭环：`zilliz-sdk-v0.1.0` tag 补打（→ `36f60839d8`）+ 发版自动打 tag（zilliz-cloud#12022）**；lock 以 `zilliz-sdk-v<version>` tag 为一等锚，「推断锚」仅作 #12022 合入前的后备 |
| CD2 | Region 面（73 操作，zdoc REST 零覆盖）真值归属 | **SDK 页即真值**（fragment 锚 monorepo region spec），REST 参考面不反向扩；将来出现 Region REST 文档需求再立项 |
| CD3 | 数据面 extras 门控（`[milvus]` / `[spark]` / `[ray]`）收录边界 | **按默认安装面收录；extras 门控入口系其它工具的包装入口（用户补充裁决），文档外链被包装工具官方文档（pymilvus / Apache Spark / Ray），不自行撰写包装内容、不独立成页** |
| CD4 | 与上游 `docs/api-reference.md` 的关系 | **生成器独立**；以其为叙述种子 + parity 互校对象，不做 fork |

### 9.3 已拍板（实现骨架、Agent 沙箱、刷新链路共享范围与四 lane loop，2026-12-04 / 12-05 / 12-06）

| # | 决策 | 决定 |
|---|---|---|
| D12 | Agent 阶段沙箱形态 | **输入白名单进、只写 sandbox（指定目录）、成品才出、上下文按批控制**；落地细则（用户 2026-12-04 二轮裁决）：`workspace-write + cwd=out`（严于翻译 CI 的 `danger-full-access`）、模型输出为**节点级 prose patch**（不整文件覆盖、不增删 Admonition/示例/表格）、凭据复用 `REST_UPSTREAM_*`；实现参照翻译工作流（site-dir + manifest 白名单 + 确定性 validator + 16k/20k chunk + 付费前 preflight），见 2.4 |
| D13 | 三实例共享骨架 vs 各写一套 | **共享骨架只有一份（`reference/common/`），产品差异只允许在三个 adapter（提取器 / 页面契约与模板 / pin 解析）**；P1 以 CLI 为宿主上提，Terraform / cloud-sdk 只写 adapter；REST `rest/upstreamDiff` 暂不重构，第二个消费者出现后再提取；禁止第三份拷贝 |
| D14 | REST ↔ CLI「watchdog → dispatch → refresh → Draft PR」链路共享多少 | **只抽 `common/upstream/{github,testing}.js` 加一小段 semver 助手**（约 250–350 行，纯重构；api-version 头、错误前缀、分页方式以选项承载，不改变现有行为）。**不抽**：`driftReport`（报告 schema 不兼容）、`dispatch`（唯一消费者是 REST；CLI 是否接入见 9.4）、`deliver`（逻辑在 YAML，REST 把 PAT 放进 push URL 另行修复）。`agent-sandbox` 矩阵条目须在同一 PR 收窄，并为 `common/upstream/**` 新增条目。来源：2026-12-05 code-reviewer 深度评审终裁，2026-12-06 按用户指令进入实施。详见 2.5 |
| D15 | 四 lane（REST / zilliz-cli / Terraform / zilliz-sdk）共享 upstream loop 与 CLI 自动派发 | **一套 loop、判定适配器化**：报告 v2、计划 v2、判定引擎（单飞、24 小时退避、kill switch、TOCTOU）与交付约定上提 `common/upstream/`；判定谓词（何为实质漂移、master 是否已到目标、派发输入）由各 lane adapter 提供；**CLI 接入自动派发**，watchdog 退出码与 REST 对齐（drift→0，只有真实错误非零；原「故意红」由自动 Draft PR + step summary + 计划 artifact 承接）。D13 的三 adapter 边界与 D14 的 `github/testing/semver` 共享不变；D14 中「report / dispatch 不共享」的结论由本条修订，`deliver` 仍各 lane 一份（PAT-in-push-URL 修复另行）。详见 [14](./14-shared-cloud-reference-upstream-loop.md) |

### 9.4 待拍板（开放项）

无。原「CLI 是否接入自动派发」已于 2026-12-06 拍板（D15）：接入；watchdog 漂移不再 exit 1，退出码与 REST 对齐；派发闸用 CLI adapter 的判定（新发布版即实质漂移，`substantiveCount` 在 release-pin lane 没有对应物），单飞 / 24 小时退避 / kill switch 与 REST 同构。详见 [14](./14-shared-cloud-reference-upstream-loop.md)。

## 10. 风险与缓解

| 风险 | 缓解 |
|---|---|
| CLI 2.0 命令面与 v1.4 文档差异大，一次合入不可审 | bootstrap 与 v2.0 改版解耦（3.3）；新命令分批评审 |
| 提取器随上游重构失效（Click 用法 / `_call` 签名变化） | vendored 提取器 + hermetic fixture 单测；失效时 fail-closed 不误发 |
| 三语直出使 `build:en`（含 ja provenance）与 `build:zh-CN` 强耦合 | `x-i18n` 完整性在 master 合入前 fail-closed；sync 候选统一重生成三语并跑双站 build |
| UAT3 与 provider client 兼容性未证 | P3 冒烟（L0 data source 探针）先行裁决；不兼容则 L1 / L2 降级为 schema 取证 |
| 上游高频迭代（cli 两天 8+ commits；sdk 四天 41 commits） | pin 只锚 release；watchdog 区分「未发版 master 变动（info）」与「已发版漂移（action）」 |
| zilliz-cloud#12022 合入前发新版可能暂缺自动 tag | 该窗口内按需人工补打 tag 或 run API 反查兜底；#12022 合入后 release→commit 映射不确定性归零 |
| 行号与现状漂移 | 行号引用以调研日为准，实施前按当时 master 重验 |

## 11. 证据与相关设计

- 调研与探测原文（逐字存档）：
  - [research/evidence/cli-terraform-reference/2026-12-01-zilliz-cli-research.md](../../research/evidence/cli-terraform-reference/2026-12-01-zilliz-cli-research.md)
  - [research/evidence/cli-terraform-reference/2026-12-01-terraform-research.md](../../research/evidence/cli-terraform-reference/2026-12-01-terraform-research.md)
  - [research/evidence/cloud-sdk-reference/2026-12-04-cloud-sdk-probe.md](../../research/evidence/cloud-sdk-reference/2026-12-04-cloud-sdk-probe.md)
- 相关设计：[10 SDK Reference](./10-sdk-reference.md)（shared-docs 整册模式及其适用前提；其「Python」指 pymilvus 生态，与本文 cloud-sdk 无关）、[12 全 SDK 共用的云侧内容提案 Agent](./12-sdk-cloud-content-agent.md)（Agent 不变量：单飞、降级安全、封闭决策、零自动采纳）、[11 中文 Guides 翻译与发布](./11-zh-cn-translation-pipeline.md)（翻译链参照）。
- zdoc 侧投产参照：`rest-upstream-refresh.yml` / `rest-upstream-drift-watchdog.yml` / `packages/docs-tooling/src/reference/rest/`；Agent 沙箱参考实现：`scripts/translation/{agenticProvider,agentRunner,validate-translation-file,chunker,manifest}.js`（site-dir、白名单 manifest、确定性 validator、16000/20000 字符上下文预算、付费前 preflight）。
