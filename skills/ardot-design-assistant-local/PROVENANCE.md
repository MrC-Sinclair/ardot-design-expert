# PROVENANCE · 溯源与同步说明

本专家包 `ardot-design-assistant-local` 以公开的 Ardot 设计规则为基础，并做了**大量本地扩充与失效修正**。
规则随包走是**有意的产品决策**：本包必须能在**任意支持 MCP 的 IDE** 中独立运行，不依赖宿主提供任何技能。

代价是规则源更新不会自动同步。本文件 + `tools/sync-check.sh` 就是为此存在的机制。
下面的表格逐份标注来源，**不做模糊处理**。

---

## 一、上游来源

| 项 | 值 |
|---|---|
| 上游族 | `ardot-design-core` · `ardot-ui-design` · `ardot-slides` · `ardot-poster` · `ardot-design-to-code` · `livestream-poster` · `design-router` · `miora-creative-core` · `miora-brand-design` · `miora-image-generation` · `miora-video-generation` |
| 上游版本 | **5.12.3**（`ardot` 插件 + `workbuddy-creative`；5.8.x 时为 `skill-miora-*`） |
| 读取路径（Windows） | `%USERPROFILE%/.workbuddy/plugins/cache/workbuddy-builtin/ardot/<ver>/skills/`；miora 在 `.../workbuddy-builtin/workbuddy-creative/<ver>/skills/miora-*/`（5.8.x 为 `.../skill-miora-*/<ver>/`） |
| 读取路径（macOS） | `~/.workbuddy/plugins/cache/workbuddy-builtin/ardot/<ver>/skills/`；miora 在 `.../workbuddy-creative/<ver>/skills/miora-*/` |
| 最近一次同步 | **2026-12-09**（复核 5.12.3：verbatim 规则无实质更新，仅修同步脚本的 Miora 路径；上次实同步 2026-10-18 对齐 5.8.3） |
| 官方规则复核 | **2026-10-26**（`fetch_guidelines` 8 个 topic 逐个拉取比对，见 §三 D） |
| 本地版本 | **1.8.21**（2026-12-19） |
| 同步方式 | `bash tools/sync-check.sh`（在仓库根目录执行，自动解析最新版本目录） |

> ⚠️ **上游结构在 5.8.x 变了**：ardot 技能族不再放在
> `resources/plugins/workbuddy-builtin/skills/`，而是打包成独立插件 `ardot`，
> 目录为 `<cache>/ardot/<version>/skills/`；miora 四个技能各自是独立插件
> （`skill-miora-creative-core` / `-brand-design` / `-image-generation` / `-video-generation`）。
> 旧路径下现在只剩办公类技能，**别再对着旧路径做同步**。
>
> ⚠️ **5.11.x 起 Miora 又变了**：四个技能已并入 `workbuddy-creative/<ver>/skills/miora-*/`，
> 不再是独立插件。上面这段只描述 5.8.x 当时的情况；当前路径以 §一 表格为准。

---

> 📌 **2026-12-09 复核 5.12.3（本地 1.8.6）**：从 5.8.3 到 5.12.3 跨四个版本，但
> `bash tools/sync-check.sh` 实测 **10 个 verbatim 文件仅有 1 处 2 行差异**，且该差异是本包
> 主动把 `ardot-design-core SKILL.md` 改写为「本包 SKILL.md」，属本地化而非上游更新。
> 逐章节比对 fork 文件时，**必须用规范化引号后再比**：官方用弯引号 `“”`、本包用直引号 `""`，
> 直接按标题文本比会误报 `Avoid Generic "AI Slop" Design` 与 `Visual Rhythm & Section Alternation`
> 两节缺失——实际本包 `guidelines-landing-page.md` §219/§230 已有且正文逐字一致，勿重复并入。
> 另两处官方标题 `Working with Design Styles`（仅指向 shared-styles，本包有对应文件）与
> `Ask User Confirmation (Gated)`（本包 1.7.2 有意放宽为「无 AskUserQuestion 也从默认结构先出」）
> 均为等价或有意分叉，**本次不作合并**。

> 📌 **复核 2026-12-14：1 条新增 / 0 条合并 / 冲突 0**。`design-rules.md` 新增 §Semantic Grouping（本地原创，硬规则）+ `SKILL.md` Essential Constraints 加「语义分组」行做路由入口。四项复核：①查重——`references/` 内无通用分组判据（仅表格 `Table→Row→Cell→Content` 场景层级），新规则显式声明不替代上游；②路由可达——SKILL 硬约束表已加入口，指向 `design-rules.md` §Semantic Grouping；③来源边界——源于真实 `.ardot` 文件问题，标注 local rule + 上游空白，非外部案例改写；④登记——B 表已更新。未升版本（规则增量，非发版）。

> 📌 **复核 2026-12-14（第二批）：5 条规则缺口修复 / 0 条合并 / 冲突 0**。基于外部审计报告逐条核对后，只修文件里可直接定位、无争议的 5 条（三段式作用域 / Spec Mode→style-guide 路由 / 评审 HTML 分支 / Pillow 单轮默认分支 / HTML 交付验证门），报告里"某某场景执行了没有"这类运行观察无法从仓库核验，未据此改规则。
> ①**查重**：三段式只在 `agents` + `SKILL.md` 各一处，未新增第三份；`style-guide.md` 判据不复制，只加入口与指针；HTML 双证据口径与 `code-review-workflow.md` 模式 B 同源（CSS 声明 + 渲染截图），不另立标准；Pillow 默认分支与 `code-review-workflow.md:171`、`icon-audit.py` 的降级口径一致，无冲突。
> ②**路由可达**：新锚点 `spec-mode.md` §二.7 / §四·五、`design-review-workflow.md` §0·5 均已在 `SKILL.md` 的 Reference Files 表加入口，且 `agents` 的 Spec Mode 段落与 Review 段落各有一处指向；`grep -rn '§四·五\|§0·5\|§二.7'` 全命中。
> ③**来源与边界**：5 条均为本地原创的**流程缺口修复**，非外部案例改写、不替代任何事实来源（`design-rules.md` / `style-guide.md` 仍是各自域内的事实来源）；无头浏览器命令为通用写法，不写本机绝对路径。报告的"图标阈值与红线互斥""表格四列不适用字体表""#6C5CE7 撞反默认紫"经核对不成立或未修，理由见本次交付说明。
> ④**登记**：无新增 / 删除 reference，B/C 表文件行已按改动补注；版本号三处仍为 1.8.9（规则修复，非发版）。`references/` 下嵌套 SKILL.md 数 = 0。未升版本。

> 📌 **复核 2026-12-14（第三批）：0 条新增 / 0 条合并 / 冲突 2，均已修**。同日两批改动自身引入的跨文件不一致：①`agents` 三段式作用域把无产物短回复指向 `Step 0`（确认文件就绪 / 会探测 MCP），而 `SKILL.md` 同一条指向 `Step -1`（意图分流、不探测）——已统一为 `Step -1`；②Pillow 单轮默认分支口径冲突——`SKILL.md` Step 8 写「两种走法都不许声称已程序化验证」（连真跑取色也否），`poster-multisize-pipeline.md` 写「本机装了就直接用」，且后者残留「一律标未程序化验证」旧文案——已统一为「装 / 跑过就照实写已验证，没装且装不了才标低置信度」。四项复核：①查重——未新增判据，只改既有条目；②路由可达——两处均为已登记入口内的措辞修正，无新锚点；③来源与边界——本地原创规则的自我纠错，不涉及上游 / 外部案例；④登记——无 reference 增删，版本号三处仍为 1.8.9（规则修复，非发版）。未升版本。

> 📌 **复核 2026-12-14（1.8.10）：3 处增量 / 2 条规则新增 / 1 条合并 / 冲突 1，已修**。按维护者补丁清单核对：清单第 1 条（Spec Mode→style-guide 入口）与第 4 条（三段式作用域）本日第二 / 第三批已修，本次不重复动；第 2 / 3 条为真实缺口。改动：①`spec-mode.md` §四·五 H5 由单宽度 1440 扩为 **1440 + 390 双宽度渲染**，两次都查横向溢出 / 文字裁切；②`anti-ai-slop-checklist.md` §2 B 类新增 **B4 假趋势 / 等高柱**（P1）、**B5 容器撑高 / 缺空状态**（P2），补"图表起伏""列表空状态"两处观感空白；③`spec-mode.md` §三.9 验收清单加对应两条勾选项作生成侧入口；④§三.4「视觉方向」补一句先读 `style-guide.md` §2/§3/§9 的落点指针（§二.7 已有总则，此处只加执行点，不复制判据）。四项复核：①**查重 / 冲突**——B5 初稿定 P1，与 `design-review-workflow.md:184` P2「缺空状态设计」冲突，按本清单 §0「P 级与 design-review 一致」降为 P2 并在动作里注明，冲突 1 已修；B4 全库无同判据（`grep 等高\|趋势\|图表` 仅命中风格词典品类词），不重复；H5 双宽度与 §四 HTML 规格的 1440 基线 merge 为一条，不算新增宽度规则；style-guide 指针与 §二.7 同源。②**路由可达**——B4/B5 经 `spec-mode.md` §三.9 + `anti-ai-slop-checklist.md` §5「无画布出规格」双入口可达，评审侧走 `design-review-workflow.md` §2；新增指针在 §三.4 文内，无需新注册。③**来源与边界**——两条均为本地原创观感判据，源于本次实测暴露的空白，不替代 `design-rules.md`（尺寸 / `hug_contents` 技术口径）与 `style-guide.md`（视觉事实来源）；B5 的 `hug_contents` 引自既有规则，不另造参数；图标阈值与「不许生成几何」红线互斥问题按用户决定缓议，未动。④**登记**——无 reference 增删，C 表 `anti-ai-slop-checklist.md` 与 `spec-mode.md` 行已补注；版本号三处同步升至 **1.8.10**（含新增规则的补丁版）；`references/` 下嵌套 SKILL.md 数 = 0。

> 📌 **复核 2026-12-14（1.8.11）：3 处措辞修订 / 0 条新增 / 0 条合并 / 冲突 0，互斥已解**。承接 1.8.10 记录里"缓议、未动"的图标互斥问题：维护者确认后按上轮给出的三处改法执行，只改措辞、不动架构。①`icon-production.md` §0 红线 1 由「几何不许生成」精确为「**几何不许从零生成**」——禁的是凭记忆写 `d` / 凭空造几何，明确取源后整体缩放 / viewBox 对齐 / `stroke-width` 适配属合法适配；②§6 三指标表加「**阈值不过的出口**」——按 §2 换源优先级（换库 / 换语义 / 统一单一来源），⛔ 不许改 path 硬凑，换源仍不达标就如实标失败；③§9 交付清单补「未达标已换源并记录原因」勾选项。四项复核：①**查重 / 冲突**——改后红线 1 与 `design-rules.md:465`「Copy from a verified source, then adapt stroke-width」口径一致（原文引用核对无误），与 §2 取源优先级、§6 阈值表无重复判据；三处措辞互相引用（§0↔§6↔§9）不矛盾。②**路由可达**——`icon-production.md` 在 `SKILL.md` 有 5 处入口（Reference Files 表 / Step 2 必读 / 任务路由 / 图标套装硬门 / 代码内联图标），本轮无新锚点。③**来源与边界**——本地原创规则的自我纠错，红线仍为本地原创（上游 8 个 topic 无 icon），未引入外部依赖、不替代 `design-rules.md`（画布插入语法）与 `style-guide.md`。④**登记**——无 reference 增删，C 表 `icon-production.md` 行已补注 1.8.11；版本号三处同步升至 **1.8.11**；`references/` 下嵌套 SKILL.md 数 = 0。

> 📌 **复核 2026-12-14（1.8.13）：2 条新增 / 0 条合并 / 冲突 1（已在文内加边界句解决）**。依据三轮海报实测的归因结论，**只补规则库里真正缺失的空白，不补"模型没执行"和"创意不够好"的项**。①**新增 §0.7 二维码最小尺寸**（竖版 / 方形 ≥ 200 px、横版 ≥ 120 px）——`grep 二维码|QR` 全库只有「QR 配文字号」，码本身尺寸确为零覆盖，上游 `posters` 原文亦无；同时明确量的是码图像节点渲染尺寸、挤不下时砍页脚不加缩码。②**新增 §0.8 占位主视觉标注**——生图不可用时必须 `G(…, "placeholder", "待补主视觉")` 且交付说明里附可直接生图的提示词，⛔ 不许用几何形 / 纯渐变块冒充 hero；只管「如实标注」，不管「好不好看」（创意不写规则）。执行入口三处：§0.3 硬禁各加 1 行、§0.5 收尾审计加第 7/8 项（原第 7 项顺延为 9）、§0.6 风险表加 2 行（QR 缩进页脚 / 几何填 hero）。四项复核：①**查重 / 冲突**——二维码尺寸全库零命中，非重复；占位做法 `poster-multisize-pipeline.md:283` 已有 `G(node,"placeholder","<≤20 字符>")`，本次**只补"必须附提示词 + 禁止几何冒充"缺的那半句**，不另立占位机制；与 `design-rules.md` §Images「生图不可用时用 `GRADIENT_LINEAR` 作占位」存在表面冲突（那条是 UI 区块占位），已在 §0.8 末条显式划界：UI 渐变占位仍合法，但海报 hero 不得用，且任何占位都不得声称是成品。**未新增的项及理由**：装饰小方块 / 线条穿字属既有规则（§1「Every element must justify its presence」+ §0.5 对齐审计）未执行，补规则无效；横图字号 < 28 待实测数字确认，规则已在 §0.1，不加新条；主视觉缺记忆点属创意范畴，规则写不出。②**路由可达**——`guidelines-poster.md` 在 `SKILL.md` 已有 4 处入口（Reference Files 表 / 任务路由 299 / 466 / 海报交付后动作 475 点名 §0.5），新增两节落在 §0 硬约束区与 §0.5 审计清单内，**无需新注册**；§0.1–§0.5 编号不变，既有外部引用（`poster-multisize-pipeline.md` 的 §0.1/§0.2/§0.5、`SKILL.md:475`）全部仍然有效。③**来源与边界**——两条均为本地原创，源于实测交付缺陷而非外部案例改写；不替代 `design-rules.md`（画布插入语法）与 `poster-multisize-pipeline.md`（多尺寸产线）。④**登记**——无 reference 增删，B 表 `guidelines-poster.md` 行已补注；版本号三处同步升至 **1.8.13**；`references/` 下嵌套 SKILL.md 数 = 0。

> 📌 **复核 2026-12-14（1.8.14）：0 条规则新增 / 5 段压缩 / 冲突 1（已修）**。目的：给「每次必读的入口文件」瘦身，**不动判据、不加规则**。上一轮把「规则库只增不减是漂移根因」记进本文件后，本次是它的落地执行——搬迁而非新增。①**五段压缩**：`SKILL.md` 的可移植性说明（3 行环境表 → 3 条内联）、宿主注入加载门（含约 700 字符跳过清单大表 → 3 步判定 + 指针）、五处实测纠正（5 条完整实测表述 → 5 条结论 + 指针）、宿主注入指令块（6 条表保留，说明注释合并）、家族分诊（删掉与 Reference Files 重复的 `fetch_guidelines` 段）。**48397 → 45744 B，531 → 518 行**。②**明细落地**：新建 `references/environment-matrix.md`（§1 跳过清单两张表 / §2 指令块全表 / §3 五处纠正全文 / §4 环境对照），内容逐条搬迁、未改写语义。③**冲突 1 已修**：`SKILL.md` 家族分诊原写「`fetch_guidelines` 与本地 `guidelines-*.md` 冲突时**以 `fetch_guidelines` 为准**」，与同文件五处纠正第 5 条、Reference Files 末尾「**以本地工作副本为准**」方向相反——按既有裁决（工作副本已替换失效链路、官方原文只作 diff 基线）删掉该段，改为指向第 5 条。④**重复处置**：五处纠正第 3 条（每批 ≤25 ops）与 Essential Constraints 同条并存，判定为**不重复**（一处是错误写法对照、一处是硬约束），两处均保留。四项复核：①**查重**——五段明细搬迁前 `grep` 全库确认无第二份同判据；`environment-matrix.md` 不含任何新判据。②**路由可达**——`environment-matrix.md` 在 `SKILL.md` 有 3 处指针（§4 / §1 / §3 各一）；`slides-workflow.md:122` 引用的「宿主注入加载门」**标题保留未删**，交叉引用不断。③**来源与边界**——纯本地重组，不涉及上游同步；搬迁内容全部来自 1.8.13 的 `SKILL.md`，判据仍以 `SKILL.md` + `design-rules.md` 为准。④**登记**——C 表新增 `environment-matrix.md` 行，B 表 `SKILL.md` 行补注；版本号三处同步升至 **1.8.14**；`references/` 下嵌套 SKILL.md 数 = 0。
>
> 📌 **复核 2026-12-14（1.8.15）：0 条规则新增 / 3 处口径写死 / 冲突 1（已修，1.8.10 引入）/ 版本断号 1（已补记）**。起因：维护者复核 1.8.10–1.8.14 整批后，实测发现两处「会让模型持续误判」的口径，均为措辞问题、不动规则强度。①**冲突 1 已修（H5 双宽度自相矛盾）**：`spec-mode.md` §四·五 H5 原要求「在 1440 与 390 两个宽度各渲染一次，两次都要确认无横向溢出」，但 §四 单轮分支与 H1 都规定产物是「**1440 固定宽单页**」，全库无任何响应式断点要求——固定 1440 布局在 390 视口必然横向裁切，该门每次必挂，模型只剩谎报 / 越规加 media query / 一律标低置信度三条路。实测证据：1440 固定宽典型产物在 `--window-size=390,844` 下标题被右侧切断、卡片只露首列（截图存临时目录 `D:/tmp-h5test/w390.png`，未入库、不随包）。改法：H5 拆**两套口径**——**1440 = 验收**（无溢出 / 无裁切 / 无错色 / 间距合规格 §7 才算过）；**390 = 冒烟**（只查 ① 能渲染非白屏 ② 无失控破版 ③ 无不可恢复内容丢失，**横向裁切不判失败**），并加两个反向禁令：⛔ 不许因为 390 裁切就把 1440 稿改写成响应式（超出规格）、⛔ 不许把 390 裁切当缺陷报给用户或据此判 H5 失败。②**Pillow 判定条件写死**：`SKILL.md` Step 8 与 `poster-multisize-pipeline.md` 原写「本机已装，或**当前环境允许安装**且属常规依赖，就直接装」——「环境是否允许」由模型自判，等于默认放行，受限网络 / 无 pip 环境会白跑。改为固定三步链：① `python -c "import PIL; print(PIL.__version__)"` 探 → ② 没探到**试装一次** `python -m pip install --quiet pillow`（不加 `--user`、失败不重试、不换镜像）→ ③ 装后再探一次（通过则回 ① 跑取色；仍失败则人工比对，交付说明标「Pillow 不可用：<一句话原因>」并继续交付）。两处判定链**同一套**，海报侧只写「同 `SKILL.md` Step 8」不另立口径；交互场景「先问用户能否安装」的原有礼貌保留不变。**探针命令已实测修正**：初稿写成 `python -c "import PIL, PIL.__version__ as v; print(v)"`，本机实跑报 `ModuleNotFoundError: No module named 'PIL.__version__'`（`import ... as` 不能绑定模块属性）——该错误形如"没装"，会让链路必然走到试装并误标不可用，故改为 `python -c "import PIL; print(PIL.__version__)"`（本机实跑输出 `12.3.0`），并补判据「只有 `No module named 'PIL'` 才算没装，其它报错按探不到处理且记原文」，两文件同步。③**版本断号补记**：1.8.10–1.8.14 同批一次提交，本文件有 1.8.10 / 1.8.11 / 1.8.13 / 1.8.14 四段记录，**1.8.12 全库零命中**（无记录 / 无提交 / 无引用）——该轮改动并入 1.8.13，1.8.12 未单独发版。按此登记，该号不再复用，版本链止于 1.8.15。四项复核：①**查重 / 冲突**——390 口径全库此前零覆盖（`grep 390` 仅命中 `--window-size` 命令示例），本条为首个显式口径；与 `design-review-workflow.md` §0·5（只写 1440 截图，未提 390）不冲突，两处指向同一截图命令；Pillow 三步链与 `icon-production.md` §6「有 Python + Pillow 就跑脚本，没有就手算」不冲突（那处不涉及安装动作）。②**路由可达**——H5 口径紧贴 §四·五 表格下方，原有入口（`SKILL.md` Reference Files 表、`agents/ardot-design-expert.md` Spec Mode 段）已指向 §四·五，无需新注册；Pillow 链在原位改写（`SKILL.md` Step 8 / `poster-multisize-pipeline.md` §第 2 项），`spec-mode.md` §四·五 末条的交叉引用自动指向新链。③**来源与边界**——两条均为本地实测驱动的口径修正，**1440 的验收强度未降**（只把 390 从"验收"降为"冒烟"，与 §四 的单页定义对齐）；不替代 `design-rules.md`（尺寸 / 属性口径）与 `design-review-workflow.md`（评审流程）。④**登记**——无 reference 增删，不新增文件表行；版本号三处同步升至 **1.8.15**；`references/` 下嵌套 SKILL.md 数 = 0。
>
> 📌 **复核 2026-12-17（1.8.16）：1 条规则新增（新 reference）/ 0 条合并 / 冲突 0**。起因：公众号案例《不会写代码也能做小程序？我用 Ardot + WorkBuddy 做「升糖镜」的产品实践》（@CY，2026-12-17，Ardot 案例征集）——7 个功能页拆 29 屏，多出来的是流程中间态（识别中 → 确认 → 修正 → 保存），而本包当时只有单屏/单页工作流（`spec-mode.md` 信息架构是单页区块树）与组件级状态机（`design-review-workflow.md` §4），**缺「多屏产品流程」入口**。改动：①新建 `references/multiscreen-flow-workflow.md`（local-only）：Phase A 页面清单（ID / 页面 / 主任务 / 入口 / 出口 / 优先级，一屏一主任务）、Phase B 流程状态屏最小必做集（空态 / 进行中+成功+失败 / 破坏性确认 / 自动识别须确认中间态 / 未授权态）、Phase C 网格排布（主流程同 y 横排、状态屏挂宿主屏正下方、基准屏先出、命名 `P01 · 首页` / `P02-S2 · 识别确认弹窗`）、Phase D 衔接对账表；另含参考截图轻量取风格（只取视觉特征、不复制文案 / 结构）、Spec Mode 与转码衔接、七条红线；②入口：`SKILL.md` Reference Files 表 / Specialized Workflows 路由表 / Step 2 创意分流各 1 条，`spec-mode.md` §三.2 加多屏先出页面清单的指针；`agents/ardot-design-expert.md` description 触发词 + Step 0 意图表 + Responsibilities 三处接通（沿用 1.8.5 图标教训：只接技能层不接专家层，自动路由不命中）。四项复核：①**查重 / 冲突**——全库 `多屏 | 页面清单 | PRD | 需求文档 | 信息架构` 检索零命中多屏流程规则（`信息架构` 仅 `spec-mode.md` 单页区块树 1 处，加指针不复制判据）；状态口径划界：组件状态变体属 `design-review-workflow.md` §4、单屏内三态属 `guidelines-mobile-app.md` §2 一句原则，本文件只管跨屏流程与整屏级状态屏；②**路由可达**——技能层 3 处 + 专家层 3 处入口，`grep -rn multiscreen` 全命中；③**来源与边界**——素材为公众号案例报告（作者自述成果未独立核验），文件头与 C 表已标「案例报告、非上游规则、非实测」，不替代 `design-rules.md`（画布事实来源）/ `spec-mode.md`（无画布交付）/ `design-review-workflow.md`（质量走查）；「自动识别须确认中间态」为跨类泛化（原文是健康产品边界），以整屏级硬门写入、不涉具体行业合规；④**登记**——C 表新增 `multiscreen-flow-workflow.md` 行、`spec-mode.md` 行已补注；版本号三处同步升至 **1.8.16**；`references/` 下嵌套 SKILL.md 数 = 0。

> 📌 **复核 2026-12-17（1.8.17）：0 条新规则 / 1 个文件泛化（平台无关）/ 冲突 0**。起因：维护者质询「这个流程只是小程序吗？能适配不同类型、客户、场景吗」——核对 1.8.16 稿：四阶段骨架（清单 → 状态 → 排布 → 对账）平台无关，但措辞与默认值偏移动端/小程序。仅改 `multiscreen-flow-workflow.md` + 三处入口措辞（SKILL.md 3 处、agents 3 处）：①§一「何时进入」去掉小程序限定，覆盖 Web 后台 / 多页站点 / 桌面大屏；②新增 §一·五 平台适配表（4 档平台 → 类型指南 / 屏幕基线 / 浮层形态 / 平台特有状态），跨端先按 `spec-mode.md` §三.2 定主指标；③Phase A 清单加「角色」列（多角色/多租户：先画最高权限主流程，差异以无权限态标注、不铺全矩阵）+ 规模档位（≤5 屏可省 / 6–15 全量 / >15 按模块分批循环 A→D）；④Phase B 状态表补筛选无结果 / 批量确认 / 403 无权限 / 异步处理含支付与计算，确认弹窗放宽为弹窗/二次确认，浮层形态跟平台走；⑤Phase C 尺寸按平台基线取、大产品按模块分区（模块间 y=200 + 模块标题）；⑥Phase D 加多角色主流程覆盖判据；⑦Out of scope 由「微信开发者工具真机测试」泛化为「真机/模拟器测试」。四项复核：①**查重 / 冲突**——平台差异只引用既有 `guidelines-*` 不复制其参数；「一屏一主任务」「空态不用暂无数据」沿用原判据，无冲突；②**路由可达**——改的是已登记入口内措辞，无新锚点，SKILL.md / agents 各 3 处 grep 命中；③**来源与边界**——仍为本地原创案例改写、非实测，标注未变；④**登记**——C 表多屏行已补注 1.8.17；版本号三处同步升至 **1.8.17**；嵌套 SKILL.md 数 = 0。

> 📌 **复核 2026-12-17（1.8.18）：2 条新增（均瘦身版）/ 0 条合并 / 冲突 0**。起因：首份真实多屏稿（订货与损耗管理，18 屏）评审归因——多数缺陷属于执行模型没有照既有规则做，流程空白只有「跨屏业务数字一致」和「对比度判据生成侧不可达」两处。改动：①`multiscreen-flow-workflow.md` Phase D 对账表加「数字一致」列 + 1 条硬判据（同一实体订单 / 损耗单 / 账单等在各屏的金额 · 项数 · 归属门店或角色 · 状态 · 时间逐项一致，明细加总 = 合计、局部汇总 = 全局数字；有数字才查、无数字整列写 "—" 不触发；⛔ 不做全量数据审计）；②`SKILL.md` Step 4 加第 5 条「文字对比度（硬门）」指针——文字 / 占位 / 标签色落画布前按 `design-review-workflow.md` §3 公式各算一次（正文 ≥4.5:1、大字 ≥3:1，不达标改色值，品牌色例外沿用），不复制公式。刻意瘦身：不新增 reference、不抄 WCAG 正文、不扩成数据审计流程。四项复核：①**查重 / 冲突**——`grep 数字一致 / 对比度` 全库此前无跨屏数字判据（design-review 的对比度只管评审侧）；新增对比度只引用 `design-review-workflow.md` §3 与 §2 一.2 同源口径，不另立阈值，无冲突；②**路由可达**——Phase D 新判据在既有入口内（`SKILL.md` 3 处 + agents 3 处）；Step 4 第 5 条位于每次选视觉必读步骤，直接指向已有 `design-review-workflow.md` §3，无新文件登记；③**来源与边界**——本地原创，源于真实多屏稿评审（金额合计 6,280 vs 3,120、损耗单归属错店、分页数对不上、120/422 对比度不达标），非上游、非实测；④**登记**——C 表 `multiscreen-flow-workflow.md` 行补注 1.8.18；版本号三处同步升至 **1.8.18**；嵌套 SKILL.md 数 = 0。

> 📌 **复核 2026-12-17（1.8.19）：0 条规则新增 / 4 组重复合并 / 冲突 1（随重复块删除已消失）**。起因：维护者要求按本文件「发布前规则复核」对全库做一次去重（延续 1.8.15 记的「规则库只增不减是漂移根因」）。做法：用 5-gram 覆盖率扫描 62 份 md 的 2077 条规则行，筛出跨文件高相似条目逐一裁决。**改动**：`design-rules.md` 有 4 段正文是逐字复制其它 reference（上游 5.12.3 在 `design-rules.md` 里原本只写「Not in this file → 加载 func-rule/xxx」，本地 fork 把指针扩成了整段复制）：① §Components and Instances（124 行 = `component-instance.md` 旧版，已漏掉后来加的 Composition Contract / `libraryKey` / 嵌套实例改文案等节）；② §Working with Design Variables（65 行 = `design-variables.md`）；③ §Node Property Schema（77 行 = `ardot-schema.md` 的压缩旧版，FRAME 行漏 `detachedInfo`、COMPONENT_SET 行漏 `defaultVariant`/`variantGroupProperties`）；④ §附录 Working with Shared Styles（26 行 = `shared-styles.md`）。四段全部改为一句指针（点名唯一事实来源文件），`design-rules.md` 759→482 行、47,502→30,456 B。**本地独有内容不丢**：① 内唯一本地条「Audit before copying」移入 `component-instance.md` §Composition Contract；② 内英文版 Bind Before Build 与 `design-variables.md` 已有中文版同义；④ 内五条中文规则与 `shared-styles.md` §Style Rules 逐条对应。**顺带消除的冲突**：`design-rules.md` §Variable Rules 写「STRING for content/**fontName**」，而 `design-variables.md` 与上游 5.12.3 均为 **fontFamily**——重复块删除后以 `design-variables.md` 为准，口径唯一。**同步描述**：`SKILL.md` Reference Files 行（design-rules 由「唯一事实来源」改为「画布操作总纲」并点名四个专项文件）、`AGENTS.md`、`README.md`、`canvas-expression-limits.md` 边界句、`design-variables.md` 互引行，以及 `SKILL.md` §Essential Constraints 与 C2D 路由行里的「属性 schema 以 design-rules 为准」。四项复核：①**查重 / 冲突**——本轮已合并 4 组；刻意未合并并记明理由的：`miora/**` 与 `style-*.md`、`guidelines-code.md`↔`guidelines-tailwind.md`（均为 verbatim，改了会破坏 sync-check，且是上游自身的重复，属上游问题）；`slides-agent-teams-workflow.md`↔`slides-workflow.md`（发给子 agent 的提示词须自带常量，非规则源重复）；`SKILL.md`↔`agents/ardot-design-expert.md` 与 `batch-edit-tool-usage.md`↔`design-rules.md`（分别是专家层摘要与工具文档摘要，需在未读技能/专项前独立可用）；②**路由可达**——四个专项文件在 `SKILL.md` Reference Files 表各有独立行且「改 INSTANCE / COMPONENT 前必读 `component-instance.md`」入口在位，design-rules 指针向它们汇聚，无新文件、无新入口要接；③**来源与边界**——判据强度零变化（只是去掉同一句话的第二份），`fontFamily` 以对应上游的 `design-variables.md` 为准；④**登记**——无 reference 增删，C 表 design-rules / component-instance / design-variables 三行补注；版本号三处同步升至 **1.8.19**；`references/` 下嵌套 SKILL.md 数 = 0。

> 📌 **复核 2026-12-19（1.8.20）：0 条规则新增 / 0 条合并 / 冲突 0**。起因：开放平台提审时校验「包内版本必须大于线上版本 1.8.19」，故递增至 1.8.20；本次包同时带上 2026-12-19 加在 `agents/ardot-design-expert.md` §Communication Style 的「失败兜底 · 被动强提示」（同一问题两轮未解决且用户表示放弃时，全程仅一次引导发邮件给开发者）。该条属专家层话术、不进 `references/`，无需规则库四项复核中的查重 / 路由项。四项复核：①**查重 / 冲突**——未新增 / 改动任何 `references/` 规则，无冲突；②**路由可达**——话术在专家层每次会话必加载的 Communication Style 段，无需 SKILL 入口；③**来源与边界**——维护者直接给定的行为话术，非外部案例改写、非上游规则；④**登记**——无 reference 增删，版本号三处（plugin.json / SKILL.md / 本文件「本地版本」）同步升至 **1.8.20**；嵌套 SKILL.md 数 = 0。

> 📌 **复核 2026-12-19（1.8.21）：6 条口径修订（提审驳回单逐条回应）/ 0 条合并 / 冲突 2（已修）**。起因：1.8.20 提审被驳回，六条意见——画布通道不可用时无自行安装 / 配置引导；确认硬门与 Assume-and-Build 自相矛盾；图标产线无收敛上限；派生尺寸无 token 档位；图标交付只出 SVG 不出 Markdown 验收表；规则遵从性项因通道卡死不可达。逐条落点：①**MCP 接入引导**：`SKILL.md`「环境不可用 → 规格交付」新增「Ardot MCP 接入引导（自检 / 安装 / 配置）」段（WorkBuddy 会话注入自检 → 新会话重试 → 管理员启用；Cursor / Claude Code / Cline 走该客户端 MCP 设置 + 新开会话；⛔ 不编造包名 / 命令 / URL / 端口），`agents/ardot-design-expert.md` Step 1 Spec Mode 段同步，`SKILL.md` 可移植性与通道探测第 4 条、`spec-mode.md` §一 例外改指该段；引导与规格同轮交付、不阻塞。②**确认硬门冲突 1 已修**：`design-to-code-workflow.md` Phase 0 删掉「No default fallbacks / missing or ambiguous answer is a hard blocker」，改为缺答取 Recommended 默认组合 + ≤3 条假设同轮进 Phase 1；`agents/ardot-design-expert.md` Assume-and-Build 增一条「Assume-and-Build outranks workflow confirmation gates」，明确技能内 MANDATORY 确认步骤与专家层冲突时以 Assume-and-Build 为准（唯一例外：用户明说「先别做，先问我」）。③**图标收敛上限 + 交付报告**：`icon-production.md` §6 加「收敛上限（硬门）」——同一图标换源 ≤2 轮（含首次 ≤3 个源）、整批复测 ≤2 轮，到上限停止取源并如实标未达标；新增 §9.1「交付报告（必出 · Markdown 决策与验收表）」九列表（图标 / 来源+版本+许可证 / 选中态信号 / 描边或面性 / 外框占比 / 墨迹覆盖率 / 中心偏移 / 判定 / 超阈值处理），规定数值带单位、判定列、超阈值必填处理、用户指定 Markdown 交付时报告即第一交付物、默认 `ICON-REPORT.md`；§9 清单、SKILL 图标路由行、agents Responsibilities 三处接入口同步。④**派生尺寸档位冲突 2 已修**：`spec-mode.md` §二 加硬规则 8「尺寸 / 间距落档位（可追溯）」——4px 基准档位（4/8/12/16/24/32/40/48/64）、派生尺寸立 token 名（`size-modal-md`）或写算式、禁 2px / 3px 散值与 `margin-left: 2px`；§三.5 token 表把「4 或 8 的倍数阶梯」改为同一档位表并列尺寸档位；§四·五 H3 门与 §五质量门同步扩到尺寸 / 间距 px；`SKILL.md` Essential Constraints 加「尺寸 / 间距档位」行（指针指回 §二.8，不复制判据）。⑤**多屏门（补）**：`multiscreen-flow-workflow.md` §一·五 未覆盖形态由「先问清再由用户确认」改为按最接近一档 + 一行假设直接继续；新增「流程门不阻塞首轮产出」条；Phase A 清单改为与第一批落稿同轮、缺信息 ≤3 条假设补齐、待确认不阻塞；红线首条补「清单与第一屏同轮，不是等确认的第二轮」；`SKILL.md` Step 2 与 agents Responsibilities 同步。⑥**分批 / 逐批校验 / 文本溢出**：`SKILL.md` Step 8 T4 行补「同批做文本溢出检查（固定高 / `maxLines` 致裁切 → `hug_contents` 或加高）」——通道不可用的根因由 ① 的接入引导 + ② 的非阻塞解掉，落地校验在 T4 显性化。四项复核：①**查重 / 冲突**——规格档位与 `design-rules.md` 无同判据（全库 `档位` 零命中）；`icon-production.md` §6 新上限与 §2 换源优先级一致（上限只管轮次，不改顺序）；Phase 0 改写后与 `agents` Assume-and-Build 逐句同向，原「缺答即阻塞」已删不留第二份；多屏门不再出现「等确认」硬门，与 SKILL Step -1 一致；保留 `SKILL.md` 破坏性操作等回答（Assume-and-Build 允许的例外）不动。②**路由可达**——接入引导在 SKILL 文末（通道探测第 4 条 + 可移植性 + spec-mode §一 指向）；§9.1 在 SKILL 图标路由行、agents Responsibilities、§9 清单三处指向；§二.8 在 SKILL Essential Constraints 行、§四·五 H3、§五质量门指向；多屏三条在 SKILL Step 2 + agents 指向，无新文件、无新锚点漏接。③**来源与边界**——均为本地原创口径修订，源于 1.8.20 提审驳回意见；不引入上游 / 外部依赖；`design-to-code-workflow.md` 为 fork 文件，本次改动属本地分叉（已在此登记）。④**登记**——无 reference 增删，C 表 `design-to-code-workflow.md` / `icon-production.md` / `spec-mode.md` / `multiscreen-flow-workflow.md` 四行补注；版本号三处（plugin.json / SKILL.md / 本文件「本地版本」）同步升至 **1.8.21**；`references/` 下嵌套 SKILL.md 数 = 0。

> ⚖️ **给下一位维护者的判据（本次确立）**：三次实测的共同规律是「规则写清楚的它基本都能做到（结构 / 取舍 / 配色约束 / 多尺寸一致），规则没写的全看模型自身审美与细心」。因此**看到单点不满意就直接加规则是错误的默认反应**——规则库只增不减会让每次加载变慢，而创意不会因此变好。加规则前先问三句：这是**空白**（全库零覆盖且可判定）吗？还是**已有规则没被执行**（该换更强模型 / 加强审计入口，不是加规则）？还是**审美问题**（规则写不出，不要写）？只有第一类才动 `references/`。

---

## 二、上游结构变化（5.8.x 与 5.7 的差别）

| 变化 | 上游做法 | 本包处置 |
|---|---|---|
| **技能拆分为「底座 + 领域」** | `ardot-design-core`（工作流/schema/规则/效果）+ 领域技能（ui / slides / poster / design-to-code / livestream），成对注入 | **不跟拆**。本包仍为单技能自包含，领域指南以 `guidelines-*.md` 平铺。拆分会破坏「任意 IDE 单文件可用」的目标 |
| **新增 `design-router`** | 先判交付形态（Ardot 可编辑稿 / Miora 纯像素）再选领域技能 | 本包 `SKILL.md` 已有等价内容「家族分诊」+ Miora 家族章节，不引入 router 文件 |
| **路径占位符 `{SKILL_ROOT}`** | 领域技能用 `{SKILL_ROOT}/references/…` 引用自身文件 | 本包统一写 `references/…`（相对本 SKILL.md） |
| **校验哲学转向 `capture_layout` 优先** | 截图降级为「稀缺的、仅视觉」资源，≤2 次/区块 | 已并入 `design-rules.md`，且保留本包更严的 T2b token 读回档 |
| **`G()` 收紧为 placeholder-only** | 真图改为「生图 → `register_assets` → PUT → `upload_images`」 | 已全量改写（SKILL.md + 5 份 reference），并写进回归自检 |
| **5.11.x 起 Miora 路径再变** | 四个 Miora 技能从独立插件 `skill-miora-*/<ver>/` 并入 `workbuddy-creative/<ver>/skills/miora-*/` | `tools/sync-check.sh` 已改为新路径优先、老路径兜底（1.8.6）。旧脚本会把 15 个 Miora 文件全误报为「缺文件」 |

---

## 三、文件分类（**改之前先看这里**）

> **1.6.2 结构调整**：4 个嵌套 `SKILL.md`（livestream-poster、miora/brand、miora/image、miora/video）
> 已改名为 `overview.md` 并去掉 frontmatter —— 它们只是参考资料，不应被当成独立技能入口。
> `sync-check.sh` 已移出技能目录到仓库 `tools/`，不再随包分发。
> 新增 `references/spec-mode.md`（本地原创）：无 Ardot MCP 时交付 `DESIGN-SPEC.md` 并询问用户下一步。
> 1.8.7 新增 `references/anti-ai-slop-checklist.md`（本地原创）：去 AI 味观感判据，供走查与规格模板共用。


### A. `verbatim` — 与上游逐字节一致（上游改动会覆盖回来）

这些文件**不要手改**：改了会在下次同步时被覆盖。发现上游有更新时，正确做法是接受上游版本。

| 本包文件 | 上游来源 |
|---|---|
| `references/ardot-schema.md` | `ardot-design-core/references/ardot-schema.md` |
| `references/effects-guide.md` | `ardot-design-core/rules/effects-guide.md` |
| `references/apply-variables-tool-usage.md` | `ardot-design-core/tool-usage/apply-variables.md` |
| `references/guidelines-code.md` | `ardot-design-to-code/references/guidelines-code.md` |
| `references/guidelines-tailwind.md` | `ardot-design-to-code/references/guidelines-tailwind.md` |
| `references/guidelines-table.md` | `ardot-ui-design/references/guidelines-table.md` |
| `references/guidelines-web-app.md` | `ardot-ui-design/references/guidelines-web-app.md` |
| `references/guidelines-slides.md` | `ardot-slides/references/guidelines-slides.md` |
| `references/extract-style-guide-from-web.md` | `ardot-design-to-code/workflows/extract-style-guide-from-web.md` |
| `references/miora/**`（15 个文件） | `skill-miora-creative-core` / `-brand-design` / `-image-generation` / `-video-generation` |
| `references/livestream-poster/**`（11 个文件） | `livestream-poster/`（SKILL + references + workflows） |
| `scripts/*.mjs`（2 个） | `livestream-poster/scripts/`（`fetch-operation-styles.mjs` / `fetch-operation-design.mjs`） |

> ⚠️ **例外**：`references/miora/**` 虽源自上游，但已做**本地化改造**
> —— 内部路径引用全部重写为本包路径（`Skill(miora-creative-core)` → `Read references/miora/creative-core.md`），
> `creative-core.md` 另加了「环境前置检查」护栏，其降级提示也改为「换到已注入 Miora 的会话，或改用
> `ImageGen` 出图」（模式≠工具可用性，实测已证伪）。
> **再同步时必须重新做这一步改造**，否则会退回成指向不存在 skill 的死链。

### B. `fork` — 本地分叉，本包为权威（上游更新时需人工合并）

| 本包文件 | 上游来源 | 分叉内容 |
|---|---|---|
| `references/design-rules.md` | `ardot-design-core/rules/design-rules.md` | **1.8.19 去重**：4 个主题章节（组件/实例、变量、共享样式、属性 schema）删掉本地复制的正文改回上游原本的指针写法（指向 `component-instance.md` / `design-variables.md` / `shared-styles.md` / `ardot-schema.md`），759→482 行、47.5→30.5KB；本地独有扩充（原则/坐标/flexbox/图标/表格/图片/效果/排障/校验/Forbidden Patterns/§Semantic Grouping）保留。修正上游 `screenShotDir`、`G() "ai"/"stock"` 等失效参数。1.5.1 加 `Bind Before Build`、`T2b` 校验档；**1.6.0 并入上游 `layout:"wrap"` 卡片网格、截图稀缺原则、空区告警复核、阻断性缺陷不得当成功交付**；**2026-12-14 新增 §Semantic Grouping（本地原创）**：语义单元必须建成单一容器 frame、附三条例外与 `batch_read(readDepth:3)` 读回校验；源于真实 `.ardot` 文件头像文字平铺到 top bar。上游无通用分组规则（仅表格等场景硬层级），本条填空白、不替代上游 |
| `references/style-guide.md` | `ardot-design-core/rules/style-guide.md` | 字体可用性回退（Inter 作兜底）、`G()` 枚举更正；**1.7.0 补 §9 破折号零容忍 + 中文 slop 词表 + 眉标预算** |
| `references/shared-styles.md` | `ardot-design-core/func-rule/shared-styles/SKILL.md` | 去 frontmatter，正文一致 |
| `references/component-instance.md` | `ardot-design-core/func-rule/component-instance/SKILL.md` | 小幅修订；1.6.0 补 `libraryKey` 不得传给 `open_design`/`create_design`；**1.8.19 起为组件/实例/变体主题唯一事实来源**，接收自 `design-rules.md` 移入的「Audit before copying（不从参考节点继承字面量债）」 |
| `references/design-variables.md` | `ardot-design-core/func-rule/design-variables/SKILL.md` | 小幅修订；「写画布前必做（Bind Before Build）」与 `resolveVariables` 读回口径；**1.8.19 起为变量绑定主题唯一事实来源**（`design-rules.md` 只留指针，原互引行改指本文件） |
| `references/ardot-workflow.md` | `ardot-design-core/workflows/ardot-workflow.md` | 不存在工具替换为 `batch_read` / `batch_edit` |
| `references/batch-edit-tool-usage.md` | `ardot-design-core/tool-usage/batch-edit.md` | 小幅修订；1.6.0 把 `G()` 段对齐为 placeholder-only + 上传管线 |
| `references/slides-workflow.md` | `ardot-slides/workflows/slides-workflow.md` | 流程细化；1.6.0 并入 **Phase 0.0 Research 门 / 0.2 研究执行 / `slide-research.md`** |
| `references/design-to-code-workflow.md` | `ardot-design-to-code/workflows/design-to-code-workflow.md` | 流程细化（Phase 0 平台澄清、双证据终验）；1.6.0 补 `export_nodes` 路径保真、无预览能力时的降级；**1.8.21 去阻塞**：Phase 0 删「No default fallbacks / 缺答即 hard blocker」，改缺答取 Recommended 默认组合 + ≤3 条假设同轮进 Phase 1（与 agents Assume-and-Build 对齐，仅「先别做，先问我」例外） |
| `references/guidelines-landing-page.md` | `ardot-ui-design/references/guidelines-landing-page.md` | `G()` 管线更正；1.6.0 并入 **Section Selection 硬门**；**1.7.0 补 Eyebrow Budget 硬门**；1.7.2 给 Brief Check 与 Section Selection 补「假设通行 / 无 AskUserQuestion 也从默认结构先出」出口 |
| `references/guidelines-mobile-app.md` | `ardot-ui-design/references/guidelines-mobile-app.md` | **2026-12-14 由 A 类移入**：§2 Content stacking order 后加「首屏放什么，看它是否承载本屏主任务」硬判据（本地原创：先分「来处理」/「来消费」两种场景，占位块按同一判据分主内容 / 附属视图，附自检句与 `DON'T cram…above the fold` 的边界说明，案例降为脚注不计入判据），原文其余部分逐字节保持。上游若更新此文件，**必须人工合并**——直接覆盖会丢掉本条 |
| `references/guidelines-poster.md` | `ardot-poster/references/guidelines-poster.md` | **1.6.4 由 A 类移入**：本地旧稿只到 §7，**整段缺 §8 多尺寸一致性**，已补入；§8.3 依赖的 `text_to_image` / `edit_image` / `ardot-poster` SKILL 在本通道均不存在，改写为 ImageGen 产线并指向 `poster-multisize-pipeline.md`。**1.8.13 新增 §0.7 二维码最小尺寸 + §0.8 占位主视觉标注**（本地原创，填上游空白：官方 `posters` 只规定二维码配文字号，未规定码本身多大），并在 §0.3 硬禁、§0.5 收尾审计、§0.6 风险表三处加执行入口；§0.6 引导句随之从「违反 28px」改为「违反 §0.1–§0.3」。上游若更新此文件，这三节须人工合并 |
| `SKILL.md` | —（本地原创） | 入口：MCP 探测、实测纠正、宿主指令块、分层校验、硬约束表、海报交付后动作。**1.8.14 瘦身**：可移植性 / 加载门 / 五处纠正 / 宿主指令块 / 家族分诊五段压为判定句 + 指针，明细移入 `references/environment-matrix.md`（48397 → 45744 B，531 → 518 行）；同时修掉「`fetch_guidelines` 冲突时以官方为准」与五处纠正第 5 条 / Reference Files 末尾的**方向矛盾**（统一为以本地工作副本为准） |

> **合并方向永远是「上游 → 本包」**：先看上游新增了什么，再决定是否并入本包。
> 反向（本包 → 上游）不成立，因为上游不归我们改。

> ⚠️ **`scripts/` 是可移植性的关键**：直播海报的「静默匹配视觉风格」靠这两个脚本拉远程风格目录。
> **不带上它们，直播海报的 style-matching 工作流在任何 IDE 上都跑不起来。**
> 两者只依赖 Node 内置 `fetch`（Node ≥ 18）+ 远程 JSON catalog，零本地依赖，已实测可跑。

### C. `local-only` — 本包独有（上游没有，不要删）

| 文件 | 用途 |
|---|---|
| `references/design-review-workflow.md` | 设计稿**本身**质量走查（6 维评分卡 + P0–P2）；**1.7.0 加硬指标计数**（破折号 / 眉标 / 中文空话）；1.8.7 加 §2「三点五」观感层入口；**1.8.9 加分栏/表格列对齐硬门**——必须 `batch_read` 读表头与首行数据逐列 x/width 比对、报告给数字，⛔ 禁止 `capture_layout`/目测放行（2026-12-11 dashboard 实测：手算列宽分批建表头与数据行，CPU/内存列各差数像素，目测与 capture_layout 均放行）；**2026-12-14 加 §0·5 HTML 单页评审分支**——声明侧换成 CSS + spec token、像素侧换成无头浏览器截图，不用「没画布」跳过双证据 |
| `references/anti-ai-slop-checklist.md` | **1.8.7 新增**：去 AI 味观感判据——换 App 测试 / 三大来源 / 五维度约束句式 / 参考拆解 10 组模板。素材为 Ardot 直播《有审美的设计·去 AI 味实战》，已改写为可判定条目并加品牌色例外；与 `design-review-workflow.md` 数值判据、`style-guide.md` §9 词表互补不冲突 |
| `references/canvas-expression-limits.md` | **1.8.8 新增**：画布表达边界与 C2D 风险清单（坐标基准 / 字形冒充图标 / 图片染色 / 细描边 / 文本截断 / 截图缓存 + 验证动作与降级路径）。素材为公众号案例《把老代码"画"回 Ardot 画布》（@岳漪凡），能力限制均标「案例报告、须实测」，**不替代** `design-rules.md` 事实来源。1.8.8 另给 `code-review-workflow.md` 模式 B 加偏差归因前置检查 |
| `references/spec-mode.md` | 画布不可用时的规格交付；1.8.7 加观感项；**1.8.8 加 §一·五 规格深度分流**（标准化页面压篇幅不减节、不动三问）+ §六 规范分层（通用规格 vs 场景专项规则，同一问题第 3 次出现即固化）；**2026-12-14 加 §二.7（生成侧必读 style-guide，与评审侧同源）+ §四·五（单轮 HTML 交付 H1–H5 验证门）**；**2026-12-14 再加 §三.2「同一产品多端：主指标只定一次、主次可随端偏移」硬判据**（本地原创：主指标跨端必须同一件事，摆放与主次偏移自由但要留理由，案例降为脚注），并给硬规则 5「不塞代码」补单轮例外说明；**1.8.16 加 §三.2 多屏产品指针**（多屏时先按 `multiscreen-flow-workflow.md` 列页面清单与状态屏，9 节不变）；**1.8.21 加 §二 硬规则 8「尺寸 / 间距落档位（可追溯）」**（4px 基准档位 4/8/12/16/24/32/40/48/64；派生尺寸立 `size-*` token 名或写算式；禁 2px/3px/`margin-left: 2px` 散值）、§三.5 token 表同步（间距档位 + 尺寸档位）、§四·五 H3 门与 §五质量门扩到尺寸 / 间距 px、§一 例外指向 Ardot MCP 接入引导 |
| `references/redesign-protocol.md` | **改版协议**：绿地 / 保留式 / 推翻式三模式、动手前审计、保留红线、7 级现代化杠杆、样板确认、对账验收 |
| `references/multiscreen-flow-workflow.md` | **1.8.16 新增（本地原创）**：多屏产品流程设计——需求 → 页面清单（Phase A）→ 流程状态屏最小必做集（Phase B）→ 画布网格排布与基准屏（Phase C）→ 衔接对账（Phase D）+ 参考截图轻量取风格 + Spec Mode / 转码衔接。**1.8.17 泛化为平台无关**：加 §一·五 平台适配表（移动 App/小程序、Web 后台/B 端、多页官网、桌面大屏，各给类型指南 / 屏幕基线 / 浮层形态 / 平台特有状态）、Phase A 角色列与规模档位（≤5 / 6–15 / >15 屏）、Phase B 通用底集 + 平台特有状态、Phase C 大产品按模块分区、Phase D 角色覆盖判据、红线加多角色条；**1.8.18 补 Phase D「数字一致」列与判据**（同一实体跨屏金额 · 项数 · 归属 · 状态一致、明细加总 = 合计、局部汇总 = 全局数字，无数字写 —）。素材来自公众号案例《不会写代码也能做小程序？…》（@CY，2026-12-17，Ardot 案例征集），属案例报告、非上游规则；不替代 design-rules / spec-mode / design-review-workflow。本文件不含 frontmatter，不是独立技能入口；**1.8.21 补多屏门**：§一·五 未覆盖形态改按最接近档位 + 一行假设直接继续（不等确认）、新增「流程门不阻塞首轮产出」、Phase A 清单与第一批落稿同轮（≤3 条假设补齐、待确认不阻塞）、红线首条注明「清单与第一屏同轮，不是等确认的第二轮」 |
| `references/code-review-workflow.md` | 设计↔代码**双向**校对（模式 A 还原度 / 模式 B 反向对齐） |
| `references/slides-agent-teams-workflow.md` | 幻灯片 Agent Teams 协作流程（多 agent，质量更高） |
| `references/style-guide-tags.md` | `search_style_guide` 英文关键词灵感库（替代不存在的 `fetch_style_guide_tags`） |
| `references/style-lexicon.md` | **风格词典**：20 个风格的名称 / 英文检索词 / 硬特征 / 配色取向 / 适用产品 + 产品类型反查 + L1–L4 分层 + **4 个高频风格的 token 兜底**。素材为维护者本人整理的 21 条 UI 风格分类，已结构化并修正原文第 20 条与第 3 条重复的问题 |
| `references/design-mode-equivalents.md` | **装配层等价物**：把 `ardot_file_directive` / `ardot_image_gen` / `ardot_design_style` 三个宿主注入块的默认行为，转写成可判定规则 + "何时才该问用户"的边界。宿主不注入时靠它保持行为一致 |
| `references/environment-matrix.md` | **1.8.14 新增（本地原创，纯搬迁不新增判据）**：`SKILL.md` 四节环境说明的明细存放处——§1 宿主注入跳过清单两张表（可跳过 / 仍须读）· §2 宿主注入指令块 6 条全表 + 单任务单次 create/open 约束 · §3 五处实测纠正完整表述 + 不存在工具清单 · §4 三类运行环境差异对照。目的：把「环境适配说明」从每次必读的入口文件移出，入口只留判定句与指针。**内容全部来自 1.8.13 的 `SKILL.md`，逐条搬迁、未改写语义**；规则判据本身仍在 `SKILL.md` 与 `design-rules.md`。本文件不含 frontmatter，不是独立技能入口 |
| `references/poster-multisize-pipeline.md` | **海报多尺寸可执行产线**（替代官方 §8.3 的失效链路）：母版 → 图生图派生 → 逐张回填 → 跨尺寸审计 → 降级路径；**2026-12-14 补 Pillow 缺失时单轮默认分支**（不阻塞、降级标注，与 SKILL.md Step 8 对齐） |
| `references/guidelines-logo.md` | Logo / 标识落地标准。⚠️ **非官方来源**——官方 8 个 topic 无 `logo`；含"无布尔运算 / 禁止凭记忆手写 path"能力边界 |
| `references/icon-production.md` | **图标生产判据（1.8.0 新增 / 1.8.1–1.8.3 扩充）**：取源优先级 + 许可证核验 / **选中态信号四选一**（形状·承载·重量·装饰；硬约束只有"非颜色的第二信号"，对应 WCAG 1.4.1）/ 描边→面性的唯一合法做法 + 节点卫生 / 尺寸与光学（光学修正四则 · 模数制图网格 · 介质下限）/ 三指标量化阈值 / **SVG 结构卫生**（语义分组 · `id` 前缀防冲突 · `currentColor` · 无 `<text>` · 命名式）/ 反模式。⚠️ **非官方来源**——`fetch_guidelines` 8 个 topic 里没有 icon，上游不提供任何图标规则。1.8.1 的光学修正、节点卫生、模数网格、介质下限，取自品牌标志设计的通用方法论；1.8.2 的状态分层与 SVG 结构卫生，取自「图标设计师」专家（`icon-designer`）的人设规范；1.8.3 把"选中=实心"从硬规则降级为四选一，只保留"必须有非颜色第二信号"为硬约束（该条为本地原创，依据 WCAG 1.4.1）。三批均已按图标场景改写，未引入任何外部包或脚本依赖。**1.8.4 = 首次真画布实测后的更正**（在用户 `.ardot` 文件中插入测试图标 → 读回 → 导出 PNG → 跑审计 → 删除，原稿零改动）：①`fetch_file_info` 对不存在的文件也返回 success，不能当通道探针（改用 `fetch_editor_state`）；②同一组不能混放描边与面性双态，否则墨量极差必假警（实测同一枚圆 outline 20% / 粗描边 43% / 实心 80%）；③SVG 插入画布后元素 `id` 不保留，子节点名退化为 `Ellipse` / `Rectangle`。**1.8.5 = 把图标入口接到专家层**：`agents/ardot-design-expert.md` 的 description 触发词、Step 0 意图表、Responsibilities 三处补齐——此前只接了技能层（SKILL.md 五处），专家级 description 零次提及 icon，自动路由不会命中图标需求。**1.8.11 = 解红线 1 与三指标阈值的互斥**：红线措辞精确为「几何不许从零生成」（禁凭记忆写 path / 凭空造几何），明确取源后整体缩放 / viewBox 对齐 / stroke-width 适配属合法适配、与 `design-rules.md` §Raw-code SVG 同口径；§6 增加阈值不过的换源出口、§9 交付清单补换源记录，消除"必须达标又不许改几何"的死局；**1.8.21 加收敛上限 + 交付报告**：§6 同一图标换源 ≤2 轮（含首次 ≤3 源）、整批复测 ≤2 轮，到上限停并如实标未达标；新增 §9.1「交付报告（必出 · Markdown 决策与验收表）」（九列表：图标 / 来源+版本+许可证 / 选中态信号 / 描边或面性 / 外框占比 / 墨迹覆盖率 / 中心偏移 / 判定 / 超阈值处理；用户指定 Markdown 交付时报告即第一交付物，默认 `ICON-REPORT.md`） |
| `scripts/icon-audit.py` | **图标一致性审计（1.8.0 新增）**：量外框占比 / 墨迹覆盖率 / 视觉中心偏移，按 `icon-production.md` §6 的阈值判失败。仅依赖 Pillow，缺依赖时明确报错不伪造通过 |

### D. `snapshot` — 官方原文快照（仅作 diff 基线，**不执行、不随包分发**）

`tools/official/` 存放 `fetch_guidelines` 的官方原文，用途是与上游对 diff，不是执行稿。

> 📦 **位置在 `tools/` 下是有意的**：打包只收 `.codebuddy-plugin/` `agents/` `avatars/` `skills/`，
> `tools/` 整体排除，所以这些文件**不会打进交付 zip**，也不会给用户一个打不开的路径。
> 代价是 `SKILL.md` 不得索引它们（已遵守）。开发/维护时照常 Read。

| 文件（仓库内） | 来源 | 说明 |
|---|---|---|
| `tools/official/posters.md` | `fetch_guidelines(topic:"posters")` 2026-10-26 | ✅ 逐字快照，含 §0–§8 全 13 个 Layout Contract 与 28px 下限 |
| `tools/official/README.md` | 本地原创 | 快照策略、刷新步骤、优先级裁决 |

> ⚠️ **为什么只有 1 张快照**：其余 7 个 topic 的官方原文**仍带失效指令**
> （`landing-page` 里的 `G(hero, "ai", ...)`、用 G 搜 Unsplash），逐字快照会把它们原样搬回仓库，
> 直接违反本文件 §四 第 2 条回归检查。**"逐字快照"与"不得声称 G() 支持 ai"互斥**，
> 故这 7 个 topic 以本地工作副本为准，不设快照。详见 `tools/official/README.md`。

> 📌 **2026-10-26 复核发现（上游缓存落后于服务端）**：已安装的 `skill-ardot-poster` 插件（5.6.2）里的
> `references/guidelines-poster.md` 与本地旧稿**逐字节一致（21350 B，均止于 §7）**；但 live
> `fetch_guidelines(topic:"posters")` 已多出 **§8 多尺寸一致性**。说明 `sync-check.sh` 只能对齐**磁盘缓存**，
> 对不上**服务端已更新的规则**——这两条线要分别核。同时确认：该插件 `SKILL.md` 里**没有** §8.3 所指的
> 「Step 5 → Multi-size shared master visual」，也没有 `text_to_image` / `edit_image`，
> 即 §8.3 是一处**任何环境下都悬空的引用**，不是本包缺依赖。

---

## 四、同步流程

```bash
bash tools/sync-check.sh    # 在仓库根目录执行
```

脚本会自动解析 `<cache>/ardot/` 与 `<cache>/skill-miora-*/` 下**最新版本**的目录；也可手动指定：

```bash
ARDOT_UPSTREAM=/path/to/ardot/5.8.3.../skills bash tools/sync-check.sh
MIORA_CACHE=/path/to/plugins/cache/workbuddy-builtin bash tools/sync-check.sh
```

输出分四类：

- **上游技能族清单** — 上游出现了新技能/新 SKILL.md 时，先判断是否需要并入。
- **`verbatim` / `SAFE-TO-OVERWRITE`** — 上游有更新，本包无改动。直接覆盖是安全的。
- **`FORK — MANUAL MERGE`** — 本包改过，上游也有更新。**必须人工看 diff**，把上游新增内容并进来。
- **`LOCAL-ONLY`** — 本包独有，勿删。

同步后必做回归（本包对上游做了本地化改造，机械覆盖会破坏）：

1. 复扫失效参数：`grep -rn "screenShotDir" references/`
2. 复扫 `G()` 非法枚举：`grep -rn 'G(.*"ai"' references/`（应 0 命中；命中只允许出现在「不存在 / 禁止」条款里）
3. 复扫不存在的工具：`grep -rn "scan_all_unique_properties\|substitute_all_matching_properties\|fetch_style_guide_tags" references/`
   （命中处必须是在「⛔ 不存在 / 禁止」的条款句里）
4. 复扫死链：`grep -rn "Skill(miora\|ardot-design-core/\|{SKILL_ROOT}" references/` 应为 0 命中
5. 若 `references/miora/**` 被覆盖，重做「A类例外」里的本地化改造
6. 若 `guidelines-poster.md` 被上游覆盖，**必须重做 §8.3 的改写**（上游原文引用 `text_to_image` /
   `edit_image` / `ardot-poster`，三者在当前通道均不存在），并保留 §8.1 / §8.2 / §8.4 原文
7. 复扫不存在的生图工具：`grep -rn "text_to_image\|edit_image" references/`
   （命中只允许出现在「不存在 / 已替代」的说明句里，不允许出现在执行步骤中）
8. 快照越界检查：`grep -n 'G(.*"ai"' tools/official/*.md`。**快照正文**（`posters.md` 及未来的
   `<topic>.md`）必须 0 命中；`README.md` 的命中可接受（那是在引用失效示例做说明，属"禁止"语境）。
   若快照正文命中，说明把带失效示例的 topic 存了快照，应删除该文件。
9. 索引覆盖检查：`references/*.md` 每个文件都必须出现在 `SKILL.md` 的 Reference Files 里
   （`for f in references/*.md; do grep -q "$f" SKILL.md || echo "MISSING $f"; done`）

---

## 五、双入口共存约定

在 WorkBuddy「设计创意」模式下，宿主会**额外**注入 `ardot-design-core` + 领域技能
（可能还带 `design-router`），与本包构成双份同源规则。**处置规则见 `SKILL.md` 的「宿主注入时的加载门」**：
verbatim 文件一律跳过不读，只读本包分叉部分。既避免规则冲突，也省 100KB+ 上下文。
