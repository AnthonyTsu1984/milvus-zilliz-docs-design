> **落档说明**：本文为 2026-12-04「cloud-sdk（zilliz-sdk，Python）第三云侧参考」探测的原文逐字存档（zdoc 会话中 code-reviewer agent 产出）。探测方式：sparse clone `zilliztech/zilliz-cloud@master`（HEAD `89d7b1b4df…`，2026-12-04 12:41 +0800）、PyPI/GitHub 实查、AST/反射实测。正式设计见 [docs/design/13](../../design/13-cli-terraform-generated-reference.md) 第 5 节。

# cloud-sdk（zilliz-sdk）上游真相与同构方案适配性探测报告

**探测时点：2026-12-04**。探测方式：sparse clone `zilliztech/zilliz-cloud@master`（HEAD `89d7b1b4df715c9071f4408793d0f0f8b674726f`，2026-12-04 12:41 +0800）到 `/tmp/zc-sdk-probe/repo`，PyPI/GitHub 实查，AST/反射实测。zdoc 仓库未做任何修改。

## 总结论（先行）

1. **任务前提已过期**：2026-12-01 调研时「SDK 未上 PyPI、包名 zilliz_cloud」是对的；**12-03 已改名并发布**——现名 `zilliz-sdk`（import `zilliz_sdk`），PyPI 0.1.0 于 2026-12-03T10:23:51Z 上传（实测 HTTP 200）。
2. **同构方案成立且比 CLI/Terraform 更顺**：SDK 控制面客户端本身就是从 monorepo OpenAPI spec 确定性生成的（`tools/generate_control.py`），其 141 个 Global 操作与 zdoc 现有 REST fragments **path+method 级完全同源**（141/141 交集，实测）；SDK 仓还自带一个生产级的 reflection+AST 文档生成器（`tools/generate_docs.py` -> 7225 行 `docs/api-reference.md`），zdoc 提取器几乎可以直接借鉴。
3. **主要差异点**：Region 面（notebooks/pipelines 等 73 操作）在 zdoc REST 参考中**零覆盖**（实测交集 0），是绿地；数据面（volumes/models/spark/ray/milvus.rest）为手写代码非 spec 生成；返回值大量 `Any`（无 pydantic），docstring 是「Summary (METHOD /path)」式的薄单行。
4. **提取路径推荐混合式（反射为主 + AST 补 REST 锚点）**——这正是上游 `generate_docs.py` 已验证的同款组合，我在干净 venv（仅装 `requests`）实测 `import zilliz_sdk` 0.30 秒成功、纯反射枚举 241 个生成面方法，无副作用。
5. 需要新增 zdoc-matrix 源（现无 cloud-sdk 源，实测）；与 pymilvus 边界清晰（见 §6）。

---

## 1. 仓库与发布形态（全部为 2026-12-04 实测）

| 项 | 事实 | 证据 |
|---|---|---|
| 目录 | 私有 monorepo `zilliztech/zilliz-cloud`，`vdc/zilliz-cloud-sdk/`（目录名未改） | sparse clone 实测 |
| 包名/模块 | **`zilliz-sdk` / `zilliz_sdk`**（12-03 由 `zilliz-cloud`/`zilliz_cloud` 重命名，PR #11950） | `vdc/zilliz-cloud-sdk/pyproject.toml:6-7`；rename commit `36f60839d8` |
| 版本 | 0.1.0，Alpha（classifiers `Development Status :: 3 - Alpha`） | pyproject.toml:7,17 |
| Python/依赖 | `>=3.10`；基础依赖仅 `requests>=2.31.0`；extras: milvus/spark/ray/codegen/dev | pyproject.toml:11,25-46 |
| 结构 | `src/zilliz_sdk/{_core, control, data}`，68 个 .py；唯一 .pyi 是 `data/_pb/compute_proxy_pb2.pyi`（protobuf）；**无 py.typed**（find 实测 0 个） | 目录列表实测 |
| 入口 | `ZillizCloudClient`（`CloudClient` 过渡别名），`__version__="0.1.0"` | `src/zilliz_sdk/__init__.py` |
| PyPI | `zilliz-cloud`/`zilliz-cloud-sdk` 均 404；**`zilliz-sdk` 200**，唯一 release 0.1.0，upload `2026-12-03T10:23:51Z` | `https://pypi.org/pypi/zilliz-sdk/json` |
| 发布通道 | `.github/workflows/zilliz-cloud-sdk.ci.yml` 手动 `workflow_dispatch`：`release=true` 且仅 master，fail-closed 校验 PyPI 版本不存在、sdist allowlist、license 合规。无 git tag（repo 47 个 tag 无 sdk 相关，实测） | workflow 文件实测 |
| 节奏 | **极高频**：12-01 以来 `vdc/zilliz-cloud-sdk` 有 41 个 commit（实测 `git log --since`）；单 PyPI 版本 0.1.0 | git log |
| 与 CLI 耦合 | CLI（`vdc/zilliz-cli`，pyproject `zilliz-cli` 2.0.5）声明 `zilliz-sdk>=0.1.0`（`pyproject.toml:33`），`sdk_client.py` 顶层 `from zilliz_sdk import ...`；但 CLI CI/构建全部用 **monorepo 内 editable 共装**（`pip install -e ../zilliz-cloud-sdk -e ".[build]"`，zilliz-cli.ci.yml 实测多处） | 见左 |

**版本耦合判定（推断 + 实测混合）**：SDK **独立发版**（自己的 workflow，不等 CLI/monorepo release 节奏）。同一 monorepo commit 可以同时钉住 CLI 与 SDK 两个源目录（源真值层面成立）；但**发布物层面不共锚**——CLI 2.0.5 与 SDK 0.1.0 是不同 commit 构建的，且 CLI 二进制内嵌的是构建时 monorepo HEAD 的 SDK（可能领先于任何已发布 PyPI SDK 版本）。推断：zilliz-sdk 0.1.0 对应构建 commit 即 rename commit `36f60839d8`（10:22:15Z 提交，10:23:51Z 上传，间隔 96 秒，高置信但未从 workflow run 日志直接证实）。

## 2. API 真值面评估（实测）

**组织形态**：单一大 client + 服务分组子 client。`ZillizCloudClient`（`src/zilliz_sdk/client.py:41`）以约 25 个 `cached_property` 暴露子 client（`client.py:121-244`）：Global 面 22 组（Generated*Client，如 `clusters`、`backups`、`service_accounts`）+ Region 面 5 组（`notebooks`、`pipelines`、`environments`、`spark.applications`、`ray.jobs`）+ 数据面（`volumes`、`models`、`milvus`、`spark`、`ray`）。

**数量级**（AST 静态统计，`/tmp/zc-sdk-probe/analyze.py`）：
- 全包 **74 类 / 524 个公有方法**；生成面（control/_generated）**241 个**（Global 141 + Region 73 + iter_* 分页变体等），与官方 banner 一致（`docs/api-reference.md:8` "22 Global groups (141 operations) and 5 Region groups (73 operations)"）。
- 大户：`GeneratedNotebooksClient` 48、`GeneratedClustersClient` 23、`data/models.py::ModelsClient` 23、`data/spark.py`（SparkDataClient 9 + SparkJobsClient 14）、`data/milvus_rest.py` 12 个子 client 类共 63 方法。

**强类型程度**：
- 参数**是**强类型——生成方法全部 keyword-only + `str | None` 式联合注解 + 默认值；横切参数统一（`extra_query`/`extra_headers`/`return_raw`/`timeout`）。
- **返回值弱**：336/524 返回 `Any` 或无注解（统计实测）；生成 client 返回原始 dict，无 pydantic（0 处）/TypedDict（0 处），仅 30 处 dataclass（数据面少量：`PresignedReadObject`、`UploadPolicy` 等）+ 2 处 NamedTuple。
- 无包级 .pyi 桩、无 py.typed（未 PEP 561 合规）——`mypy stubgen` 产出会缺 docstring 与 REST 锚点，价值有限（推断）。

**docstring**：覆盖率 91%（49/524 无 docstring，且集中在 gRPC interceptor/内部类）。但生成方法是薄单行：`"""List Clusters (GET /v2/clusters)."""` ——**恰好机器可解析出 HTTP method+path**，是天然 REST 锚点。数据面手写方法 docstring 较丰富（多段说明 + doctest 风格示例，见 `volumes.py`/`spark.py`）。

**横切约定**（实测）：
- 分页：`control/pagination.py` 的 `@with_pagination(PaginationSpec(mode=..., page_param=..., size_param=..., items_field=..., next_cursor_field=..., count_field=...))` 装饰器 + 每个列表方法配 `iter_*` 迭代器变体。
- 重试/轮询：`control/_execution.py`（`validate_poll_args` 等）、`data/_prepare.py`（transient-unavailable 重试）。
- 传输：`_core/rest.py`（434 行）、`_core/endpoints.py`（544 行，Site/区域解析）。

**docs/ 与代码生成基建（关键发现）**：
- `tools/generate_control.py`："Deterministic control-plane client generator from published OpenAPI specs (ZC2)"，输入 `vdc/global/cloud-control-api/openapi.yaml` + `vdc/region-group/activity-provider/openapi.yaml`（`generate_control.py:21-22`），tag->resource 映射表与 zdoc fragment 命名同族（"Cluster Operations (V2)" <-> zdoc `22-cluster-operations-v2.json`）。
- `tools/generate_docs.py`：reflection+AST 的确定性 API 文档生成器，输出 `docs/api-reference.md`（7225 行，带 DO NOT EDIT banner）。
- `tests/unit/test_control_codegen.py`（codegen 幂等/漂移检测）、`tests/unit/test_docs_and_examples.py`（文档反漂移 + mock 执行 Python 示例）——上游已有自检文化。
- `docs/website-sdk-draft.md`（218 行）：面向网站的整册手册草稿（Quick Start + 能力分节）。

**参考页数量级估算（推断）**：按「服务/client 分页」（REST per-tag 先例）：Global 22 + Region 5 + 数据面约 14（volumes、models、milvus.rest 10 个资源主题、spark、ray）+ 横切约 5（client/auth/exceptions/pagination/notebook_params）≈ **45–50 页**；按方法分页会是 500+ 页，不建议（方法做页内锚点）。

## 3. 机器提取可行性（路径 a/b/c 对比）

| 路径 | 实测/证据 | 结论 |
|---|---|---|
| (a) 运行时 import + 反射 | **实测通过**：干净 venv 仅装 `requests`，`import zilliz_sdk` 0.30s，无网络/磁盘凭证副作用；pymilvus/pyspark/ray 全部懒加载（`data/ray.py`、`data/spark.py`、`data/milvus.py` 模块级 import 只有 stdlib + 包内）| **首选**。坑：① 必须钉 Python >=3.10（本地 union 语法）；② `CloudClient` 不可无参实例化后调属性？——不实例化即可，`inspect.getmembers(cls)` 静态枚举足够（generate_docs.py 同款）；③ 版本演进中 `cached_property` 子 client 需读 `client.py` 的属性->类映射 |
| (b) AST 静态解析 | **实测通过**（我的 analyze.py 即纯 AST）；上游 `_extract_http_endpoints()`（`generate_docs.py:143-165`）用 AST 从 `self._call("global", "GET", "/v2/clusters", ...)` 常量参数抽出 REST 锚点 | **必配**。反射拿签名/docstring（含默认值真值），AST 拿 `_call` 的 HTTP method/path 与 `@with_pagination` 的 PaginationSpec 字面量——两者互补，且 AST 是唯一能拿到 `_call` 实参的途径 |
| (c) mypy stubgen / inspect signature | stubgen 无现成 .pyi 可整理；源内联注解完整时 stubgen 可产出签名，但丢 docstring、丢 REST 锚点、丢装饰器元数据 | 不推荐独立使用 |

**推荐：a+b 混合（与上游 generate_docs.py 同构），vendored 提取器 + hermetic fixture 单测**。风险与 CLI 提取器同款：上游重构 `_call` 签名或改用别的调用方式时提取失效——fail-closed 即可（设计 13 已有同款不变量）。

**skeleton JSON 形态建议**（字段全部来自实测可提取物）：

```json
{
  "schema": "zilliz-cloud-sdk-skeleton/1",
  "source": {"repo": "zilliztech/zilliz-cloud", "path": "vdc/zilliz-cloud-sdk",
             "commit": "<release commit>", "package": "zilliz-sdk", "version": "0.1.0"},
  "client": {"class": "ZillizCloudClient", "alias": "CloudClient",
             "constructor": "<formatted signature>"},
  "services": [{
    "key": "clusters",
    "plane": "global" | "region" | "data",
    "client_class": "ClustersClient",
    "module": "zilliz_sdk.control._generated.global_plane.clusters",
    "generated": true,
    "rest_anchor": {"fragment": "22-cluster-operations-v2"},
    "methods": [{
      "name": "list_clusters",
      "signature": "…(反射格式化)…",
      "http": {"method": "GET", "path": "/v2/clusters"},
      "params": [{"name": "page_size", "type": "int | None", "default": "None",
                  "rest_query": "pageSize"}],
      "pagination": {"mode": "page_number", "page_param": "current_page",
                     "size_param": "page_size", "items_field": "clusters"},
      "iter_variant": "iter_clusters",
      "returns": "Any",
      "docstring": "List Clusters (GET /v2/clusters)."
    }]
  }]
}
```

## 4. 与 CLI 计划（设计 13 / PR #109）的协同

- **pin 复用**：设计 13 已把 pin 对象定为 `vdc/zilliz-cli` **与** `vdc/zilliz-cloud-sdk` 两目录——同一 monorepo commit 天然同时钉住两者源真值（已证实设计如此；但见 §1 发布物不共锚的警告）。SDK 文档线可直接复用同一条 pin 记录，只是锚点语义要改：**SDK 的 release commit = 其手动 dispatch 成功跑 release 的 master commit**（无 git tag，需从 workflow run 反查或要求上游打 tag——开放决策点）。pin 梯度建议「PyPI 版本优先、commit 兜底」：SDK 文档面以已发布 `zilliz-sdk==X.Y.Z` 对应 commit 为锚，与设计 13 D2（避免提前暴露未发版面）一致。
- **harness 共用**：sparse-checkout 零成本扩展——CLI 提取器本来就要检出 `vdc/zilliz-cloud-sdk`（CLI CI 自己就是 editable 共装）。新增简化项（12-03 后新出现）：SDK 已在 PyPI，venv 也可以 `pip install zilliz-sdk==0.1.0` 替代源码检出做反射；但**推荐仍走源码检出**以保持 pin-commit 与 skeleton 严格对应（推断，理由是 PyPI 工件与 commit 映射目前只能靠时间戳推断）。
- **真值一致性**：同一操作两边都写时，**以 zdoc REST fragments（= ZC2 OpenAPI 真值）为准**。硬证据：SDK Global 面操作与 monorepo `vdc/global/cloud-control-api/openapi.yaml` 146 个 path+method 中 141 个完全一致（脚本实测；SDK api-reference.md 自报也是 141），该 spec 与 zdoc 云侧 fragments 151 对中 141 对交集——三方同源。落地手段：SDK 页机械携带 `rest_anchor.fragment` 交叉链接到对应 REST 参考页；参数级用 `rest_query` 映射与 REST fragment 的参数表互校（parity 契约可直接测）。
- **注意一个设计 13 的过期点**：设计 13 写「`sdk_client.py` 顶层 import 私有 SDK 包」——现 `vdc/zilliz-cli/src/zilliz_cli/core/sdk_client.py` 已改为 import `zilliz_sdk`（实测），且 CLI 正式依赖 `zilliz-sdk>=0.1.0`。设计文档合入前需把这个事实刷新。〔落档后记：已在 design/13 v2 刷新。〕

## 5. 方案适配结论与分期

**REST 式 fragments 架构对 cloud-sdk 成立**，且是三个实例中「真值机械化程度最高」的一个：控制面 = OpenAPI 生成的代码（spec 即真值，zdoc 已有 fragments）；数据面/Region 面 = 手写代码（代码即真值，同 CLI 路线）。与 CLI/Terraform 实例的关键差异：

| 维度 | CLI | Terraform | **cloud-sdk** |
|---|---|---|---|
| 提取器 | Click 反射 | `terraform providers schema -json` | **反射 + AST 混合**（上游已有生产级同款 `generate_docs.py` 可借鉴） |
| 真值锚 | REST/控制台对照弱 | provider schema | **Global 面直接锚 REST fragments（141 ops 已交集）；Region 面锚 monorepo region spec（zdoc 无对应 fragments，绿地）** |
| fragment schema 新字段 | 命令/选项 | resource/attribute | `plane`（global/region/data）、`client_class`、`http{method,path}`、`pagination`、`iter_variant`、`returns`、`py_required`/`extras`（milvus/spark/ray 门控） |
| zh/ja 叙述来源 | 上游 help | pinned docs+examples | **pinned `docs/api-reference.md`（英）+ `docs/website-sdk-draft.md` + `examples/notebook_quickstart.ipynb` + REST fragment 既有 x-i18n（Global 面可复用术语）** |
| 页面组织 | 命令组 | resource/datasource | 服务 client 页（~45–50 页） |

**zdoc-matrix**：实测 `matrix_status` 无 cloud-sdk 源（有 `cli_dataplane`、`terraform_provider`、`sdk.python`=pymilvus 等 19 源）——需新增源（建议名 `sdk_python_cloud` 或 `cloud_sdk_python`），轴设计可用 `sdk.python-cloud` 风格接入现有 10 面结构（推断）。

**分期建议**：可搭 CLI 便车——
- P0（独立小步）：云侧 SDK 参考先不做整线；先在设计 13 增补 cloud-sdk 附录（刷新包名事实 + 本报告的锚点结论）。
- **P1 搭车**：CLI 的 sparse-checkout/pin/venv harness、watchdog 骨架直接扩一个 `sdk-upstream` 提取器目标，产出 skeleton JSON 影子运行（只读 diff，零页面切换）——成本最低、收益是立即获得漂移数据（上游 4 天 41 commits，漂移必然高频）。
- **P2 半独立**：SDK fragments/tfGen 式生成器与 registry 接线不能完全复用 CLI 件（页面 schema 不同、Global 面要接 REST 交叉锚、Region 面是绿地无存量迁移），需独立 fragment 契约 + parity 测试（对标 `test_control_codegen.py` 思路）。
- P3：refresh PR + Region/数据面叙述补齐 + matrix 新源投喂。

**开放决策点**：① SDK release 无 tag，pin 锚怎么取（workflow run API vs 推动上游打 tag）；② Region 面是否同步为 zdoc 新增 REST fragments（把 region spec 也纳入 REST 参考面）还是只做 SDK 页内真值——影响「以 REST 为准」原则在 Region 面的适用性；③ 数据面（spark/ray/milvus.rest）文档深度：`[milvus]`/`[spark]`/`[ray]` extras 门控面是否全量进参考；④ 上游 `docs/api-reference.md` 已是高质量英文真值，zdoc 生成器与它长期是「fork 关系还是引用关系」（建议：zdoc 生成器独立、以它为叙述种子 + parity 互校）。

## 6. 边界确认

- **已证实**：`zilliz-sdk`（Zilliz Cloud 控制面+数据面 SDK，私有 monorepo，`ZillizCloudClient`）≠ `pymilvus`（Milvus SDK，milvus-io，`MilvusClient`）。关系仅一处：`zilliz-sdk[milvus]` extra 依赖并封装 `pymilvus.MilvusClient`（pyproject.toml:30-33，`client.milvus.connect()`）。
- **已证实**：设计 10（`10-sdk-reference.md`，"从 web-content 生成（Rust 试点）"，shared-docs 整册线）与设计 12（12-sdk-cloud-content-agent.md，7+ 语言 milvus SDK 云侧内容）中出现的 "Python" 均指 pymilvus/web-content 生态；两文件 grep 无 `zilliz-sdk`/`zilliz-cloud-sdk` 字样。
- **web-content 手册轨道判定**：今日 `web-content` 仓 grep `zilliz-sdk|zilliz_cloud` 零命中（实测）。判定依据（供未来用）：设计 10 模式的前提是「上游存在一个可 pin 的外部**文档仓**且其即真值」；cloud-sdk 的真值是代码+OpenAPI spec，不满足该前提，**应走设计 13 fragments 轨道**。若未来 `vdc/zilliz-cloud-sdk/docs/website-sdk-draft.md`（已存在的网站手册草稿，实测）演化为独立对外文档仓并成为真值，才重新评估 shared-docs 整册线——当前不存在该仓。

---

**证据与工件位置**：sparse clone `/tmp/zc-sdk-probe/repo`（保留作复查）；OpenAPI 比对脚本内联于 shell（zdoc 侧读取 `packages/docs-tooling/src/reference/rest/meta/openapi/*.json`）；AST 统计脚本 `/tmp/zc-sdk-probe/analyze.py`；PR109 diff `/tmp/zc-sdk-probe/pr109.diff`。zdoc 仓库 git 状态未变（只读任务）。

**推断项汇总**（其余均为实测）：0.1.0<->rename commit 对应关系；Region 面绿地结论的方向性判断；页数估算；stubgen 不适用的判断；matrix 新源轴设计；P1 搭车成本判断；web-content 未来轨道判据。
