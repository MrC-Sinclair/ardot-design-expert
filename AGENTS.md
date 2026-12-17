# AGENTS.md — 接手这个仓库先读这里

给任何 AI 助手 / 维护者的上下文说明。人类维护者同样适用。

## 这是什么

WorkBuddy 专家包 `ardot-design-expert`（当前 1.8.9）。人设是「会写前端的设计总监 Jax」，
通过 Ardot MCP 操作设计画布，也能把设计稿转成前端代码、做设计↔代码双向走查。
核心能力全部在 `skills/ardot-design-assistant-local/`，包里不带任何外部 skill 依赖。

## 目录与交付边界

**会进交付包**（zip 顶层目录 `ardot-design-expert/`）：

```
.codebuddy-plugin/plugin.json   agents/   avatars/   skills/   README.md   LICENSE
```

**不进包**（仓库内务，打包时排除）：

```
tools/  AGENTS.md  CLAUDE.md  .git/  .workbuddy/
skills/ardot-design-assistant-local/PROVENANCE.md   # 溯源文档：留在仓库，不进包
```

打包（在仓库上一级目录执行）：

```python
import zipfile, pathlib
src = pathlib.Path('ardot-design-expert'); out = pathlib.Path('ardot-design-expert-<ver>.zip')
with zipfile.ZipFile(out, 'w', zipfile.ZIP_DEFLATED) as z:
    for f in ['README.md', 'LICENSE']:
        z.write(src/f, f'ardot-design-expert/{f}')
    for d in ['.codebuddy-plugin', 'agents', 'avatars', 'skills']:
        for p in sorted((src/d).rglob('*')):
            if p.is_file() and p.name != 'PROVENANCE.md':   # 溯源文档不随包
                z.write(p, f'ardot-design-expert/{p.relative_to(src).as_posix()}')
```

## 三条不变量（改任何东西之前先确认）

1. **plugin.json**：`tags` 与 `quickPrompts` 各 3 条；`defaultInitPrompt` 必须等于 `quickPrompts[0]`；
   `displayDescription.zh` 40–50 字符（按 `len()` 算）；`name` / `agentName` / `agents/` 下的文件名**不可改**。
2. **版本号三处同步**：`.codebuddy-plugin/plugin.json` 的 `version`、`SKILL.md` 的 `metadata.version`、
   `PROVENANCE.md` 的「本地版本」。只改一处会留下不一致。
3. **`references/` 下不得出现嵌套 `SKILL.md`**：会被技能加载器当成独立技能注册，导致名字冲突。
   参考资料一律用普通 `.md`（如 `overview.md`）。引用路径统一相对 skill 根写 `references/xxx.md`。

## 发布前规则复核（防漂移）

每次升版本、或连续改过 `references/` 之后，发布前跑一遍。只查本次增量，不重写全库：

1. **查重复 / 冲突**：新增判据先拿关键词在 `references/` 里搜一遍，看是否已有同判据；若两条规则判同一件事却给出
   不同级别或动作，按 `design-rules.md`（事实来源）裁决，合并或删掉旧条目，不靠"后写的覆盖先写的"默认生效。
2. **查路由可达**：新规则必须能在 `SKILL.md` 的「何时读」表或任务路由表里找到入口。没有入口的规则等于没写——
   agent 不会主动加载它。
3. **查来源与边界**：从外部案例改写的条目必须标「案例报告 / 须实测」并写明不替代谁；只有真画布实测通过
   才允许升级为硬规则。反过来说，实测发现旧规则误导排查方向时（如 1.8.8 修的 L1），必须当场改掉，不能只补新条目。
4. **查登记**：新增 / 删除的 reference 必须在 `PROVENANCE.md` 文件表里有对应行；版本号三处同步（见上）。

结论记进 `PROVENANCE.md` 维护记录或本次提交说明，格式：`复核 YYYY-MM-DD：N 条新增 / M 条合并 / 冲突 0`。
任一项不达标就不发版——规则库只增不减是漂移的根因。

## 修改前必读

- `skills/ardot-design-assistant-local/PROVENANCE.md`：逐文件标注 `verbatim`（与上游逐字节一致，改了会被覆盖）
  / `fork`（本地分叉，需人工合并）/ `local-only`。**动 reference 之前先查这张表。**
- `references/design-rules.md`：画布操作总纲（编辑原则 / 坐标 / flexbox / 文本 / 颜色 / 图标 / 表格 / 图片 / 效果 / 排障 / 校验 / Forbidden Patterns）。
  组件 / 变量 / 共享样式 / 属性 schema 四题的细则以专用 reference 为唯一事实来源（`component-instance.md` / `design-variables.md` / `shared-styles.md` / `ardot-schema.md`），design-rules 对应章节只留指针；专项与总纲冲突时以专项为准（专项跟上游 5.12.3 更近）。
- `tools/official/`：官方 `fetch_guidelines` 原文快照（**不随包分发**）。改海报 / 多尺寸规则前，
  用它和 `guidelines-poster.md` 做 diff；官方原文里仍有失效写法，**不要整段照抄进 references**。

## 无 MCP 时的行为（这是本包的关键差异，不要改回去）

探测不到 `mcp__ardot*` 时，**不允许**用一句"请先连接 Ardot MCP"结束对话。必须按
`references/spec-mode.md` 走 **Spec Mode**：先交付 `DESIGN-SPEC.md`（固定 9 节），再用
`AskUserQuestion` 给出「落画布 / 出 HTML 预览 / 改规格」三个选项。只有用户明确说"只要画布"才终止。

## 不要做

- ❌ 不要为了"看起来不像复制"而删改 `PROVENANCE.md` / README 里的同源标注——审核做的是文件 diff，抹措辞无效，
  且会把"重复"升级成"隐瞒来源"。
- ❌ 不要在 `agents/*.md` 的 frontmatter 加 `tools` 字段（平台统一分配权限）。
- ❌ 不要把维护脚本、本机绝对路径（`D:/...`、`/Users/...`）、`.git`、`.workbuddy` 带进包。
- ❌ 不要在主流程里静默失败；依赖缺失要么降级交付，要么明确告知。

## 校验

```bash
python <expert-manager>/scripts/validate_expert.py <专家目录>
```

脚本会强制要求专家位于 `~/.workbuddy/plugins/marketplaces/my-experts/plugins/` 下；
就地校验需临时去掉这段位置检查。通过标准：`✅ Expert package is valid!`
