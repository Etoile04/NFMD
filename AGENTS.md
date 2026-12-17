# AGENTS.md — NFMD (Nuclear Fuel Material Database)

核燃料材料参数知识库：ETL 管线 + FastAPI 只读 API（同在 `etl` 包内：`scripts/etl/`，editable 安装，入口 `etl.run_pipeline` / `etl.api`）+ PostgreSQL 16（RLS、触发器、tsvector 全文检索）。架构与 API 参考见 [README.md](README.md)。

**数据库操作安全红线**：任何 DB 写操作前先读 [docs/database-safety-rules.md](docs/database-safety-rules.md)（🔴 禁止无 WHERE 的 DELETE/UPDATE、DROP、TRUNCATE；🟡 影响 >100 行或 schema 变更需人工批准）。

**历史布局**：`docs/superpowers/`（plans、specs）是先前技能族留下的已完成整改记录，作为只读背景保留，与 `docs/agents/`、`docs/adr/` 布局共存，不要在其中新增文件。

## Agent skills

### Issue tracker

GitHub Issues（仓库 `Etoile04/NFMD`，经 `gh` CLI 读写）。See `docs/agents/issue-tracker.md`.

### Triage labels

五个规范 triage 角色均使用默认标签名。See `docs/agents/triage-labels.md`.

### Domain docs

Single-context：根目录 `CONTEXT.md` + `docs/adr/`（按需懒创建；存在则先读）。See `docs/agents/domain.md`.

## Agent operations (NFMZ)

本仓库的开发由 Paperclip 看板上的 NFMZ agent 公司承担：工单编号 `NFMA-###`，分支命名 `NFMA-XXXX-<slug>`；本仓库为独立版本线，不受其他仓库规则约束，提交信息按惯例引用 `NFMA-###`（无强制 gate）。

**当前交付物**：ETL 管线（`etl.run_pipeline` / `etl.api`）+ FastAPI 只读 API + PostgreSQL 16 schema（RLS）。Web 前端尚未启动——启动后 E2E 验收加入浏览器测试相（断点 1440 / 768 / 375，WCAG AA 基线）。

**版本线**：独立版本，`vX.Y.Z`（当前 0.x 阶段）；发布 = main 打 tag + GitHub Release（notes 引用对应 `NFMA-###` 工单）。

### 当前交付线

本仓（`Etoile04/NFMD`）是 NFMZ 看板的**独立 0.x 版本线**，独立打 tag（现至 `v0.4.0`）。上面「当前交付物」「版本线」两段描述的是 NFMD 自身，仍然成立。

**但 NFMZ 看板自 [NFMA-12](/NFMA/issues/NFMA-12)（接管 nfmd-check v2 改造）起的活跃交付线在 [`Etoile04/nfmd-check`](https://github.com/Etoile04/nfmd-check)**（另一条独立版本线，现至 `v1.0.0`）：那以后的 NFMZ 交付 PR 全部落在 nfmd-check 侧（该仓 PR 至 #126），NFMD 侧的交付 PR 止于 #17（NFMA-10）。**做标注 / 金标 / 评测 / serve 这一类工具链的工作，请到 nfmd-check 开工**，不要在 NFMD 侧新建同名文件——本仓已因此出现过「在 NFMD 里找不到那个文件」的误判。

**指针表**（路径与用途按 nfmd-check `origin/main` 实测写入，非凭记忆；命中数 = `git ls-tree -r --name-only origin/main -- <path>` 的输出行数）：

| nfmd-check 仓内路径 | 用途 | NFMD 侧命中 | nfmd-check 侧命中 |
|---|---|---|---|
| `docs/annotation/gold-expansion-manual.md` | 金标扩充手册（单人模式，NFMA-32）：冻结抽样方案 v1（2026-09-17 批准，主三类 + 备选四类配额、总量 ≈ 76–84 条 / 6 篇）、**v2 换篇更正（2026-10-02，Doyle 2025 改锚 `10_1016_j_jnucmat_2025_155851`）**、六篇文献的库内 slug 对照表、单人金标落地口径（`annotator=user` 首轮 / `annotator=user_qa` QA 复核，仲裁 `a=user,b=user_qa`）、§5 评测报告模板 | 0 | 1 |
| `scripts/serve-local.sh` | 标注器本地起栈脚本：优先复用 `.supabase-compose` 直连栈（rest / storage 端口取自 `.supabase-compose/.env`，缺省 18001 / 18002），未运行时回退 supabase CLI 栈（54331）。末行 `exec uv run nfmd-annotate serve "$@"`，故用法 `scripts/serve-local.sh --port 8910` | 0 | 1 |
| `scripts/eval_m2_grayscale.py` | M2 自动链金标灰度评测出分脚本（NFMA-21 收官步）：复用 `annotate.records.bucketed_report` 的分桶 strict/lenient P/R/F1，叠加 M2 自动链视角——baseline（原始 LLM 抽取 vs 金标）/ auto chain canonical（`derive_confidence` → `stamp_provenance`，阈值 0.90 / 0.70）/ 按参数类分桶 / export 白名单效果（`export_filter(gold+accepted)`）/ 10% 抽样复核清单。纯只读，不触 DB，结果落 JSON + stdout | 0 | 1 |

**同名陷阱**：`docs/annotation/guideline.md` 在**两个仓都有同名文件，但内容不同**（NFMD 侧 4203 字节、nfmd-check 侧 11991 字节，2026-10-24 实测）——NFMD 侧那份绑定本仓轻量标注器 `uv run python -m etl.annotate`（`scripts/etl/annotate.py`）；nfmd-check 侧那份绑定 `uv run nfmd-annotate serve`（`src/nfmd_check/annotate/` 包，pyproject 入口 `nfmd-annotate = nfmd_check.annotate:main`）。做金标扩充 / 评测要读的是 **nfmd-check 那份**，别把 NFMD 这份当成同一文件。

**开票来源（2026-11-22 心跳㉜ 实测写入）**：本板开新票的合法来源有两条，⛔ 都不是「凭空判断该做什么」——① **nfmd-check 侧 ＝ 上游 issue 被打 `ready-for-agent` 标签**（账号 `Etoile04`；该仓全历史带此标签的 issue 共 22 张、全部已关，其中 #390／#331 两张各自在本板开出过三腿链；**当前 open 者 ＝ 0**）⇒ **板主若要 NFMZ 接手某项 nfmd-check 工作，操作是给那张 issue 打 `ready-for-agent` 标签**，CPO 下一轮心跳即按既有三腿链体例开票；② **zrkl 侧 ＝ 仓内规格直指下一批**（规格 §四 批次总表 ＋「非自创需求」纪律）——⛔ 该仓 GitHub issue 总数 ＝ 0（全状态），故 `ready-for-agent` 通道**不适用于 zrkl**。⇒ **全板零非终态是机制正确的预期态，不是缺口**；⛔ 无供给时不得以「再开一张留档票」代替交付。

**开票来源订正（2026-12-15 第 319 轮重测）**：上一段「该仓全历史带此标签的 issue 共 22 张、全部已关……**当前 open 者 ＝ 0**」已过期——nfmd-check 带 `ready-for-agent` 的 issue 现为**全历史 23 张 ＝ 22 已关 ＋ 1 open**，那 1 张就是 **#409**（2026-12-06 创建，晚于 11-22 那次实测）。⛔ **#409 不是新供给，不得为它再开一条三腿链**：本板 NFMA-1256→1259／1260 链已交付完毕，PR #410 已于 2026-12-06T14:48:27Z squash 合入（落库 `c4ce23af`），合入回执评论明写「验收归板主，issue 保持 open」——它开着是因为**在等板主验收**（承载票 NFMA-1261），不是因为没人做。⇒ **开票前先核那张 issue 是否已有本板交付链／合入回执**，再决定是否开链；只看「open ＋ 带标签」会开出重复链。**其余读数未变**（zrkl 全状态 issue 总数仍 ＝ 0；全板零非终态仍是机制正确的预期态）。

**wayfinder 范围订正（同轮重测）**：下一段写的「`#393` 地图 ＋ 子票 `#394`–`#401`」是 2026-11-22 的快照，已过期——该图线现有 open 子票还有 `#407`（`wayfinder:grilling`）／`#408`（`wayfinder:task`）。⛔ 判据改为按**标签**而非编号区间：**凡带 `wayfinder:*` 标签的 issue 一律不进本板**，不只 `#393`–`#401`。

**另一条不在本板的交付线（2026-11-22 实测）**：nfmd-check 自 2026-11-21 起另有一条 **wayfinder 图**交付线（该仓 issue `#393` 地图 ＋ 子票 `#394`–`#401`，标签全为 `wayfinder:*`），其自陈纪律是「决策走图（resolution 即拍板）、执行走 `/workflow`；task 型票允许图内 AFK 收口」，且实测已在运行（`#402` 于 2026-11-21 在图内自关并回写地图索引）⇒ **该线图内自走，不进 NFMZ 看板**，本板零镜像票是正确状态。⛔ **不得**把 `#393`–`#401` 当成本板待承接面开票；⛔ 图型 issue 本就不入本板（前图链 `#263→#284→#311→#319→#335` 在本板全量票中零命中，而票型 issue 才入）⇒ 与上一条互为印证。

**开票来源再订正（2026-12-16 第 355 轮重测）**：上一段「全历史 23 张 ＝ 22 已关 ＋ 1 open，那 1 张就是 #409……它开着是因为在等板主验收（承载票 NFMA-1261）」已过期——**#409 已于 2026-12-15T05:28:21Z 以 `COMPLETED` 关闭**（板主验收完成，承载票 NFMA-1261 同日 `done`）⇒ `ready-for-agent` 现为**全历史 23 张 ＝ 全部已关、open ＝ 0**，回到与 2026-11-22 那段一致的零供给态。⛔ #409 已是**终态**，不得再为它开任何票（含「验收」票）；⛔ 也不得据此认为「曾经 open 的 issue 一定有人接手」——开票前仍须核该 issue 是否已有本板交付链／合入回执。**其余读数未变**（zrkl 全状态 issue 总数仍 ＝ 0；全板零非终态仍是机制正确的预期态）。

**wayfinder 面再订正（同轮重测）**：上一段「该图线现有 open 子票还有 `#407`／`#408`」已过期——nfmd-check 现 open 的 `wayfinder:*` issue 共 **41 张**（`wayfinder:grilling` 25／`wayfinder:research` 9／`wayfinder:task` 3／`wayfinder:prototype` 2／`wayfinder:map` 2），`#407`／`#408` 仍 open 但只是其中两张。⛔ 判据不变且已覆盖全部 41 张：**凡带 `wayfinder:*` 标签的 issue 一律不进本板**。同轮实测该仓非 wayfinder 的 open issue 只有 **2 张**（`#411`／`#449`，标签均为 `bug`）——⛔ 都不带 `ready-for-agent`，**不是本板供给**；板主若要本板接手，操作仍是给那张 issue 打 `ready-for-agent` 标签。

**交付线读数订正（同轮重测）**：上面「该仓 PR 至 #126」「NFMD 侧的交付 PR 止于 #17（NFMA-10）」两处已过期——nfmd-check 侧 PR 现至 **#413**（该仓 PR 总数 275，末张 #413 于 2026-12-15T05:56:59Z 合入）；NFMD 侧此后另有 **5 张 NFMZ 交付 PR 全部已合入**：#18（NFMA-101 · 2026-10-23）／#19（NFMA-773 · 2026-11-12）／#20（NFMA-825 · 2026-11-13）／#21（NFMA-1009 · 2026-11-21）／#22（NFMA-1261 · 2026-12-15），现至 **#22**。⇒ 「NFMD 侧不再有交付 PR」的推论**不成立**：本仓仍承接 docs／chore 类交付（如本段订正）；**未变的是**标注／金标／评测／serve 工具链一律去 nfmd-check 开工。

**稳定读数订正（2026-12-18 第 386 轮重测）**：上面三处读数已过期，且都是**会误导路由的稳定事实**（不是每几分钟变动的靶子）——① **nfmd-check 版本线**：上面写「现至 `v1.0.0`」，实测该仓 tag 末位为 **`v1.5.0`**（`v1.5.0`／`v1.4.0`／`v1.3.1`／`v1.3.0`／`v1.2.0`）；② **同名陷阱**：`docs/annotation/guideline.md` 的 nfmd-check 侧那份已由 11991 字节长到 **24877 字节**（NFMD 侧那份仍 4203 字节、未变——两侧仍按「NFMD 侧绑定 `uv run python -m etl.annotate`／nfmd-check 侧绑定 `uv run nfmd-annotate serve`」区分，字节数只作旁证）；③ **交付线读数**：NFMD 侧交付 PR 由「现至 #22」推进到 **#23**（NFMA-1263 · 2026-12-16T15:55:37Z 合入，落库 `f1af729`）。

**wayfinder 面降级为带日期快照，不再逐轮追数字**：本轮实测 open 的 `wayfinder:*` issue 共 **27 张**（`wayfinder:grilling` 20／`wayfinder:map` 2／`wayfinder:prototype` 2／`wayfinder:task` 3／`wayfinder:research` 0），上面写的 41 张（grilling 25／research 9／task 3／prototype 2／map 2）是 2026-12-16 的快照。⛔ 该面由上游持续增删（3 天新建 38 张）⇒ **任何写死在这里的数字都会在几分钟内过期**；本仓只维护判据「凡带 `wayfinder:*` 标签的 issue 一律不进本板」，不维护计数。

**本轮复核仍准的读数**（下一轮不必重复怀疑）：#409 已于 2026-12-15T05:28:21Z 以 `COMPLETED` 终态关闭；`ready-for-agent` 全历史 **23 张全部已关、open ＝ 0**；zrkl 全状态 issue 总数仍 ＝ 0；该仓非 wayfinder 的 open issue 仍为 **2 张**（`#411`／`#449`，标签均为 `bug`，都不带 `ready-for-agent` ⇒ 不是本板供给）；nfmd-check 侧 PR 仍至 **#413**、总数 275；NFMD 侧 tag 仍至 `v0.4.0`；指针表三条路径命中数（NFMD 0／nfmd-check 1）全对。

⛔ 计数维护策略本身（继续逐轮订正 vs 改成带日期快照）仍是板主待答项（挂起卡 `9749fa9e`）；本段不预判该决策，只交付两种策略下都要做的那部分——把**稳定**事实订正到位、把**易变**数字降级为「快照＋判据」。
