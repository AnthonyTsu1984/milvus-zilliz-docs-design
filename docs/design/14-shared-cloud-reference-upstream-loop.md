# 14 云侧参考共享 upstream loop：watchdog → dispatch → refresh → Draft PR

**状态**：2026-12-06 定稿（与 [13](./13-cli-terraform-generated-reference.md) 的 D15 同日拍板）。本篇把 REST 与 zilliz-cli 两条已投产链路的共同机制上提为四 lane（REST / zilliz-cli / Terraform Provider / zilliz-sdk）共享的 loop 契约；各 lane 的源真相、提取器、页面契约与生成器仍见 [13](./13-cli-terraform-generated-reference.md) 的对应章节。

**范围**：本篇只定义「扫描 → 判定与派发 → refresh → Draft PR」四段的共享契约、lane 适配点与 workflow 形状。**不定义**：pin 语义（各 lane 自定，见 13 §3.1 / §4.1 / §5.4）、提取器实现、页面契约与模板、refresh 内部流水线（REST 的决策/组装/apply、CLI 的 lock+skeleton 原子替换等）、Agent 沙箱（D12，见 13 §2.4）。

**参与方**：zdoc 工具链（`packages/docs-tooling/src/reference/common/upstream/`、各 lane 的 `scripts/<lane>-upstream/`）、GitHub Actions（每 lane 两个 workflow）、zdoc 维护者（fragments 与生成器评审）、文档工程师（叙述与三语译文评审）。

---

## 1 四段链路（统一模型）

1. **只读扫描（watchdog）**：每日一次 + 可手动触发，`permissions: contents: read`，永不写 lock。漂移信号由 **lane adapter** 定义（REST：跟踪 ref 的 HEAD ≠ pin，再按确定性差分算 `substantiveCount`；zilliz-cli：公开镜像出现比 pin 更新的发布版；Terraform / zilliz-sdk 接入时各自定义，见 13 §4.1 / §5.4）。产物是统一的 `watchdog-report.json` / `.md`（报告 v2，见 §3.1）。
2. **判定与派发（dispatch）**：同一 workflow 的派发步骤以 `REST_UPSTREAM_REFRESH_PAT`（registry 的 `patSecret`）运行共享引擎 `common/upstream/dispatch.js`。判定输入是报告 v2 加**单一来源的 open PR / 最近失败 run**；判定差异（何为实质漂移、master lock 是否已到目标、派发输入）由 lane adapter 提供。产物是统一的 `dispatch-plan.json` / `.md`（计划 v2，见 §3.2），随后 `gh workflow run <lane>-upstream-refresh.yml`。判定全部在脚本里，无模型参与。
3. **refresh**：`<lane>-upstream-refresh.yml` **只接受 `workflow_dispatch`**，没有 cron。第一个 job 是单飞 gate（同一 lane 至多一个 open refresh PR），通过后才进入各 lane 自己的提取 / 决策 / 组装 / apply 流水线。输入契约统一（见 §3.4）。
4. **交付**：末步用 PAT 推分支 `<branchPrefix>/<slug>-<7–40 位 hex>`，再 `gh pr create --draft --base master --label <branchPrefix>`。**「自动」只到 Draft PR，合并始终由人完成**；PAT 只在交付步骤出现。

**四段不变量**（四 lane 一致，由 `lane-contract.test.js` 与两个 lane 的测试共同钉住）：

- drift **永不**让调度失败；只有真实错误才非零退出（§3.3）。
- Draft PR only；零自动合并；零自动采纳。
- 单飞：同一 lane 有 open refresh PR 时不再派发。
- 失败退避：24 小时内 refresh workflow 有失败 run 时不再派发（全局，单 lane 单 workflow）。
- kill switch：`<LANE>_UPSTREAM_AUTO_REFRESH_DISABLED` 置位时只算计划、不派发。
- 无 token 时计划保持 `verification: partial`，**绝不派发**。
- fail-closed：报告/计划/输入不合契约即报错退出，不产出半成品 PR。

## 2 共享模块与 lane 适配器

### 2.1 目录与模块

共享层落在 `packages/docs-tooling/src/reference/common/upstream/`（CommonJS；父包为 ESM，`common/package.json` 是 `{"type":"commonjs"}` 边界标记）。

| 模块 | 职责 |
|---|---|
| `lanes.js` | **lane 注册表（纯数据 + 校验）**：每个已接入 lane 的 id、两 workflow 名、lock 路径与 API 路径、branchPrefix/prLabel、killSwitchVar、token 环境名、patSecret、artifact 目录与名、testCommand。TF / zilliz-sdk 落地时加条目，契约测试自动覆盖 |
| `report.js` | 报告 v2 校验、json/md 写盘（canonical 2 空格 JSON + 换行）、`reportStatus()` |
| `watchdog.js` | 共享 runner：lane adapter 的 `scan()` → 标准 sources → 写报告；**统一退出契约**（drift→0，错误→1） |
| `dispatch.js` | 共享判定/计划/派发引擎：参数解析、open-PR 单飞（`branchShapeRegex`）、24 小时失败退避、TOCTOU 复读 master lock、计划 v2 校验/写盘、`gh workflow run` |
| `github.js` | 已有的 GitHub JSON 访问与分页（api-version 头、错误前缀、分页方式为选项） |
| `semver.js` | 已有的严格三元组解析与比较（lane 自取需要的语义；REST 的 minor 轨比较仍在 REST 侧） |
| `testing.js` | 已有的 hermetic fetch 夹具 |
| `lane-contract.test.js` | 读注册表，对每个已注册 lane 断言两个 workflow 的统一步骤形状（§3.4） |

### 2.2 lane adapter 接口

adapter 由 lane 自己的入口脚本组装并传给共享引擎；共享层不 require 任何 lane 目录（依赖方向单向）。

| 函数 | 契约 | REST 实例 | zilliz-cli 实例 |
|---|---|---|---|
| `scan({tokens, now})` | 只读扫描，返回标准 sources（§3.1）与可选 lane details；不做任何写操作 | 逐 source 比较 HEAD 与 pin，跑确定性差分与 release track 覆盖 | 读公开镜像 tag，比较 pin release |
| `isSubstantive(source)` | 该漂移是否值得自动开 PR | `substantiveCount > 0` | 恒真（新发布版即实质） |
| `alreadyAtTarget(masterLockSource, source)` | TOCTOU：master 上的 lock 是否已到该源的目标 | `pin.commit === source.head` | `release.version === source.drift.to` |
| `dispatchInputs(source, report)` | `gh workflow run` 的 `-f` 键值序列（保持顺序） | `source`, `base_ref=master`, `draft_pr=true` | `source=zilliz-cli`, `release=<to>`, `base_ref=master`, `draft_pr=true` |
| `planDetail(source)` | 计划行里的 lane 明细 | `substantiveCount` | `from` / `to` |
| `detailOf(source)` | 报告 markdown 的明细行 | diff 摘要 | pin/最新 release |

### 2.3 lane 注册表字段

| 字段 | rest | zilliz-cli | Terraform / zilliz-sdk |
|---|---|---|---|
| `id` | `rest` | `cli` | 接入时注册 |
| `watchdogWorkflow` | `rest-upstream-drift-watchdog.yml` | `cli-upstream-drift-watchdog.yml` | `<lane>-upstream-drift-watchdog.yml` |
| `refreshWorkflow` | `rest-upstream-refresh.yml` | `cli-upstream-refresh.yml` | `<lane>-upstream-refresh.yml` |
| `lockPath` / `lockApiPath` | `.../rest/meta/upstream/rest-upstream-lock.json` | `.../cli/meta/upstream/cli-upstream-lock.json` | 各 lane 自己的 lock |
| `branchPrefix` / `prLabel` | `rest-upstream-refresh` | `cli-upstream-refresh` | 按同一模式 |
| `killSwitchVar` | `REST_UPSTREAM_AUTO_REFRESH_DISABLED` | `CLI_UPSTREAM_AUTO_REFRESH_DISABLED` | `TERRAFORM_UPSTREAM_AUTO_REFRESH_DISABLED` / `CLOUD_SDK_UPSTREAM_AUTO_REFRESH_DISABLED`（接入时确认） |
| `patSecret` | `REST_UPSTREAM_REFRESH_PAT` | `REST_UPSTREAM_REFRESH_PAT`（过渡：同一把 PAT，能力已生产验证） | 接入时决定是否 provision 自己的 `<LANE>_UPSTREAM_REFRESH_PAT` |
| `artifact drift / refresh` | `rest-upstream-drift-<run_id>` / `rest-upstream-refresh-<run_id>` | `cli-upstream-drift-<run_id>` / `cli-upstream-refresh-<run_id>` | 同模式 |
| `testCommand` | `pnpm test:rest-upstream` | `pnpm test:cli-upstream` | 接入时注册 |

## 3 统一契约

### 3.1 报告 v2（`watchdog-report.json`）

```json
{
  "schemaVersion": "2.0",
  "lane": "rest",
  "generatedOn": "2026-12-06T04:17:00.000Z",
  "sources": [
    {
      "id": "zilliz-cloud-control-plane",
      "repository": "zilliztech/zilliz-cloud",
      "trackedRef": "master",
      "pin": "<40 位 hex>",
      "head": "<40 位 hex>",
      "status": "drift",
      "drift": {"kind": "upstream-change"},
      "substantiveCount": 12,
      "summary": {"upstream-modified": 12},
      "diffDigest": "sha256:<64 位 hex>",
      "artifactPath": "vdc/global/cloud-control-api/openapi.yaml"
    }
  ],
  "details": {
    "releaseTrackCoverage": {"managedTracks": ["2.6.x", "3.0.x"], "upstreamTracks": [{"track": "3.0.x", "latestTag": "v3.0.5"}], "newTracks": []}
  }
}
```

| 字段 | 类型 / 约束 |
|---|---|
| `schemaVersion` | 固定 `"2.0"` |
| `lane` | 注册表 id |
| `generatedOn` | ISO 8601 时间戳（含毫秒） |
| `sources` | 数组，恒非空；单源 lane 也是单元素 |
| `sources[].id` | lock source id |
| `sources[].repository` / `trackedRef` | `owner/name` / 跟踪标签（语义由 lane 定义） |
| `sources[].pin` / `head` | commit 字符串；release-pin lane 的 `head` 是最新发布版对应 commit（缺省可为 `null`） |
| `sources[].status` | 闭集 `no-drift` / `drift` |
| `sources[].drift` | drift 时必填：`{kind, from?, to?}`；`kind` 由 lane 定义（`upstream-change` / `new-release` / …） |
| `sources[].substantiveCount` | 可选；仅启用实质漂移策略的 lane 写入 |
| `sources[].summary` / `diffDigest` | 可选；差分 lane 的诊断数据（扁平保留，外部日报按此读取） |
| `sources[].artifactPath` | 可选；漂移产物路径 |
| `sources[].details` | 可选；lane 私有字段（如 pin/latest release） |
| `details` | 可选；lane 级数据（REST 的 `releaseTrackCoverage`） |

zilliz-cli 实例：

```json
{
  "schemaVersion": "2.0",
  "lane": "cli",
  "generatedOn": "2026-12-06T04:43:00.000Z",
  "sources": [
    {
      "id": "zilliz-cli",
      "repository": "zilliztech/zilliz-cloud",
      "trackedRef": "vdc/zilliz-cli",
      "pin": "47bf1fe181930de0a160636dc1c98c63e31e5216",
      "head": "<最新发布版对应 commit 或 null>",
      "status": "drift",
      "drift": {"kind": "new-release", "from": "2.0.5", "to": "2.0.6"},
      "details": {
        "pinRelease": {"version": "2.0.5", "tag": "zilliz-v2.0.5"},
        "latestRelease": {"version": "2.0.6", "tag": "zilliz-v2.0.6", "tagRepository": "zilliztech/zilliz-cli"},
        "unreleasedChanges": true,
        "latestTrackedRefCommit": "<40 位 hex>"
      }
    }
  ]
}
```

写盘约定：`<watchdog out>/watchdog-report.json`（canonical 2 空格 JSON + 结尾换行）与 `watchdog-report.md`（标题 `<lane> upstream drift watchdog — <generatedOn>`，含 `reportStatus` 与逐源明细）。

### 3.2 计划 v2（`dispatch-plan.json`）

```json
{
  "schemaVersion": 2,
  "lane": "rest",
  "generatedAt": "2026-12-06T04:17:05.000Z",
  "repository": "zilliztech/zdoc",
  "verification": "full",
  "failureBackoffHours": 24,
  "sources": [
    {"id": "zilliz-cloud-control-plane", "status": "drift", "dispatchable": true, "reason": "drift-with-no-open-refresh-pr", "substantiveCount": 12}
  ]
}
```

`verification`：`full` 仅当 token 存在且 open PR / 失败 run 两个输入都取到；`partial` 时任何源都不可 dispatchable。

**reason 词表（闭集）**：

| reason | 含义 |
|---|---|
| `drift-with-no-open-refresh-pr` | 唯一可派发原因 |
| `no-drift` | 报告无漂移 |
| `prose-only-drift` | 有漂移但非实质（仅启用实质策略的 lane 产生） |
| `unverified-no-token` | 无 token，判定输入未验证 |
| `open-refresh-pr` | 单飞：已有同 lane open refresh PR（附 `openPullBranch`） |
| `recent-refresh-failure` | 24 小时内有失败 refresh run |
| `already-refreshed-at-target` | TOCTOU：master lock 已到目标（REST 旧名 `already-refreshed-at-head` 由 D15 统一改此名） |
| `dispatch-failed` | `gh workflow run` 失败（计划保留为证据后报错退出） |

写盘约定：`dispatch-plan.json` + `.md`（与报告同目录，随 drift artifact 上传；`.md` 进入 step summary）。

### 3.3 退出码与卡片状态

| 对象 | 契约 |
|---|---|
| watchdog 扫描 | 无论 `no-drift` 还是 `drift` 都 **exit 0**；任何错误 exit 1（zilliz-cli 原为 2，D15 统一为 1） |
| dispatch 脚本 | 计划/派发循环成功 exit 0（含 zero dispatchable）；错误或派发失败 exit 1 |
| `reportStatus(report)` | `fail` 当任一 `sources[].status !== 'no-drift'`，或 lane attention（REST：`details.releaseTrackCoverage.newTracks` 非空）；否则 `success`。**唯一判定源**：workflow 的卡片状态必须调它，不得再内联复制逻辑 |
| 飞书卡片 | lane 可选（当前仅 REST）；启用时标题/阶段由注册表给，状态必须取 `reportStatus` |

### 3.4 workflow 形状

**watchdog workflow**（每 lane 一份，步骤顺序固定）：

1. checkout / 工具链安装 / lane 测试套件（`testCommand`）。
2. `Scan …`（`id: scan`）：跑 lane 的 watchdog；不得 `continue-on-error`。
3. `Dispatch refresh …`：`if: ${{ steps.scan.conclusion == 'success' }}`；env 恰为 `GH_TOKEN: ${{ secrets.<patSecret> }}` 与 `<killSwitchVar>: ${{ vars.<killSwitchVar> || '' }}`；kill switch 置位或无 PAT 时打印 `::notice::` 并只算计划；否则 `args+=(--execute)`；调用 lane 的 `dispatch-refresh.js`（`--report/--lock/--out/--repo/--token-env GH_TOKEN`）。
4. lane 附加校验（如 CLI 的 skeleton 重提取、REST 的 track 投影）。
5. artifact 上传：`always() && hashFiles('<out>/watchdog-report.json') != ''`，名字 `<lane>-upstream-drift-<run_id>`，保留 14 天。
6. step summary：`always()`；追加 `watchdog-report.md`、lane 附加报告、存在则 `dispatch-plan.md`。
7. 卡片（可选）：状态取 `reportStatus`，`continue-on-error: true`。

顶层 `permissions: {contents: read}`；无 `git push`；数值 `timeout-minutes`；cron 每 lane 一个且互不重叠。

**refresh workflow**（每 lane 一份）：

- 触发：仅 `workflow_dispatch`。输入：`source`（必填，须等于 lock 的 source id）、`base_ref`（默认 `master`，**只允许 `master`**）、`draft_pr`（默认 `true`）+ lane 扩展（REST：`upstream_commit`、`lifecycle_track`；zilliz-cli：`release`）。
- job：`gate`（5 分钟，`gh pr list --repo "$GITHUB_REPOSITORY" --state open --limit 500 --json headRefName` + 分支正则 `<branchPrefix>/<slug>-[0-9a-f]{7,40}`，输出 `proceed`）→ `refresh`（`needs: gate`，`if: needs.gate.outputs.proceed == 'true'`）。
- 交付：分支 `<branchPrefix>/<slug>-<7–40 位 hex>`、label `<branchPrefix>`、`--base master`、默认 `--draft`；PAT 只在最后一步以环境变量出现（`GIT_CONFIG_*` / `http.extraHeader`），不进入 argv 或 remote URL；禁止 force-push。

### 3.5 凭据、开关与产物命名

| 项 | 契约 |
|---|---|
| 私库 contents:read | `<LANE>_UPSTREAM_GITHUB_TOKEN`，按文档顺序回退到既有共享 token（registry 记录实际链） |
| 公开仓读 | `GITHUB_TOKEN`（必要时 lane 自有 public token） |
| 派发/交付 PAT | 注册表 `patSecret`；当前 REST 与 zilliz-cli 共用 `REST_UPSTREAM_REFRESH_PAT` |
| kill switch | `<LANE>_UPSTREAM_AUTO_REFRESH_DISABLED`（repository variable；未设置为启用） |
| 产物 | `<lane>-upstream-drift-<run_id>` / `<lane>-upstream-refresh-<run_id>`，路径 `tmp/<lane>-upstream-watchdog` / `tmp/<lane>-upstream-refresh`，保留 14 天 |

## 4 四 lane 的差异只允许在适配点

| lane | 漂移信号（adapter） | pin 模型 | 实质策略 | 派发输入 | refresh 扩展 | 卡片 |
|---|---|---|---|---|---|---|
| REST | 跟踪 ref HEAD ≠ pin，差分后 `substantiveCount` | 每源 commit pin，minor 轨比较 | `substantiveCount > 0` | `source`, `base_ref`, `draft_pr` | `upstream_commit`, `lifecycle_track` | 有 |
| zilliz-cli | 公开镜像出现更新的 `zilliz-v*` 发布版 | release 对应 commit，lock 单源 | 恒实质 | `source`, `release`, `base_ref`, `draft_pr` | `release` | 无（可后续补） |
| Terraform | stable release + schema-parity 不一致（13 §4.1，D10） | release tag + asset sha256 | 接入时定 | 同模式 | 接入时定 | 接入时定 |
| zilliz-sdk | `zilliz-sdk-v*` tag 一等锚 + skeleton diff（13 §5.4，CD1） | release tag（可回退推断锚） | 接入时定 | 同模式 | 接入时定 | 接入时定 |

除上表之外的一切（报告/计划契约、退出码、单飞、退避、kill switch、artifact、分支/label、PAT 位置、Draft-PR-only）四 lane 一致。

## 5 Terraform / zilliz-sdk 接入清单

接入 = **注册 + 两个 workflow + 一个 adapter + 测试**，共享模块不改：

1. `lanes.js` 增加条目（§2.3 字段）并补 `lanes.test.js` 的存在性断言。
2. 按 §3.4 写 `<lane>-upstream-drift-watchdog.yml` 与 `<lane>-upstream-refresh.yml`；`lane-contract.test.js` 自动覆盖形状。
3. 写 `scripts/<lane>-upstream/dispatch-refresh.js`（共享引擎 + adapter）与 `drift-watchdog.js`（共享 runner + `scan()`）。
4. lock schema 与 refresh 流水线按 13 的对应章节实现；lock / fragments / 页面 / workflow 各 lane 独立，不共享。
5. 测试：lane 单测 + 派发/链路契约 + 矩阵条目（`scripts/docs-workflow/test-matrix.json` 与人读矩阵）。
6. **首次接入纪律**：`<LANE>_UPSTREAM_AUTO_REFRESH_DISABLED` 先置位跑通一个只读周期（报告 + 计划都正确），再清除以启用派发；首个自动派发 run 作为验收证据。

## 6 与既有裁决的关系

- **D13（共享骨架 + 三 adapter）不变**：提取器 / 页面契约与模板 / pin 解析仍各 lane 一份。本篇的 loop 是这三者外面的调度层。
- **D14 被 D15 修订**：`github/testing/semver` 的共享已由 #1778 落地；报告、计划、判定引擎与交付约定改为**共享 loop 契约**（本篇 §3），而判定谓词（`isSubstantive` / `alreadyAtTarget` / `dispatchInputs`）留在 adapter。`deliver` 的 YAML 仍各 lane 一份，只统一形状与 PAT 位置；REST 把 PAT 放进 push URL 的修复仍是独立安全债。
- **D12 沙箱**只约束 refresh 内的 Agent 阶段；loop 本身不含模型调用。
- 退出码语义统一（drift→0）是 D15 的一部分；zilliz-cli 原有的「drift 即红」信号由「自动打开的 Draft PR + step summary + 计划 artifact」承接。

## 7 迁移与验收

1. **PR A（共享底座 + REST 迁移）**：`lanes/report/watchdog/dispatch` 落地 + REST 两脚本切换 + 消费方（workflow 卡片、日报 JSON、runbook、测试）同步。以特征测试先行锁定 REST 行为；唯一可见变化：报告 v2 形状、`generatedOn` 精度、`already-refreshed-at-target` 更名、卡片状态含 `releaseTrackCoverage`。
2. **PR B（zilliz-cli 接入 + 自动派发）**：CLI 切共享 runner、新增 dispatch helper、watchdog workflow 加派发步骤、refresh 输入补 `source`/`base_ref`；首个真实自动派发在下个 `zilliz-v*` release 后的每日周期。
3. **验收证据**：两 lane 的契约测试与单测全绿；REST 迁移前后特征测试计数一致；CLI 首个 `drift` 周期产出 `dispatch-plan.json` 且自动开 Draft PR；四 lane 的 `lane-contract.test.js` 在 TF / SDK 接入时自动生效。