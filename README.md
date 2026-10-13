# Logic Review · 逻辑审查

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Checklist](https://img.shields.io/badge/checklist-11%2B7_dimensions-blue)
![Self-contained](https://img.shields.io/badge/dependencies-none-brightgreen)
![Agent CLIs](https://img.shields.io/badge/works_with-Claude_Code%20%7C%20Codex%20%7C%20Kimi-orange)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)

**简体中文** | [English](#english)

---

## 简体中文

> AI 把活干完，跟你说"做完了"。
> 装修队说干完了，你会找个验收员再入住——
> 这个 skill 就是给 AI 配的验收员：不轻信、按清单查、每个问题都拿证据说话。

一句话：给所有用 AI 干活的人（**不要求你会写代码**）一个"审查按钮"——AI 交活之前，先按 18 张检查单过一遍；有问题的地方指到具体文件哪一行、说清楚会出什么事；没有证据的问题，不许写进报告。

### 它解决什么问题

用 AI 写代码、写方案，最常见的三种翻车：

| 翻车 | 你遇到的 | 本 skill 替你查 |
|------|---------|----------------|
| **说做完就做完了** | AI 自信满满宣布完成，其实测试没跑、页面根本打不开 | 提交前强制核验证据：没有本轮跑出来的命令输出，"完成"两个字不成立 |
| **问题藏在细节里** | 密钥写死在代码里、数据量一大接口就卡死、你没要的功能被偷偷做了一堆 | 代码 11 维 + 内容 7 维逐项过单：边界条件、安全红线、性能、需求对齐全在单子上 |
| **报告看不懂、不敢信** | "建议加强错误处理"——哪儿？多严重？不改会怎样？不知道 | 每条问题带 `文件:行号` + 后果链：谁会踩到、怎么坏、修好之后变成什么样 |

### 它是怎么做到的

| | 机制 | 一句话 |
|---|------|--------|
| 📋 | **18 维双清单** | 代码 11 维（功能正确性/安全/性能/需求对齐/测试覆盖/结构与冗余……）+ 内容 7 维（设计合理性/可运行性/一致性/残留物……），按场景自动裁剪，不拿大炮打蚊子 |
| 🔍 | **证据纪律** | 每条问题必须带 `文件:行号` 和后果链；说不出具体坏结果的，不许进报告——专治 AI 审查的"看起来没问题"和"感觉挺严重" |
| 🚦 | **分级 + 只审不修** | 🔴 阻断 / 🟡 警告 / ⚪ 待核实，级别跟着已指证的后果走；默认一个字都不改，输入 `--fix` 才授权修复，且有 3 轮硬上限防止死循环 |
| 🧩 | **自包含** | 区间审查两轴、技术选型联网核验、安全深扫、验证纪律全部内置——克隆即用，不依赖任何其他 skill |

### 真实报告长什么样

以下为浓缩样例，格式与真实输出一致：

```markdown
## ⚠️ 逻辑审查不通过 — 1 blocking / 1 warning

审查范围：工作区 3 文件 +120/−45 ｜ 模式：code ｜ 修复轮 0/3

| ID | 级别 | 维度 | 位置 | 一句话后果 |
|----|------|------|------|-----------|
| B1 | 🔴 | 性能 | `src/list.ts:42` | 列表过千后接口 3s+ 超时，前端白屏 |
| W1 | 🟡 | 残留物 | `src/x.ts:12` | 日志噪音，可能带出敏感字段 |

### B1 · 性能 · `src/list.ts:42`
用户列表接口逐用户查询，50 个用户就是 51 次往返；当前数据量小只有 80ms，
列表涨到千级会拖到 3 秒以上，前端表格超时白屏——上线时不炸，数据涨了才炸。
改成一次 `IN` 批量查询后，任何规模稳定两次往返，延迟不再随数据量增长。

下一步（回复其一）：`修`＝清白名单项并跑测试 ｜ `修 B1`＝指定项处理
｜ `详谈 B1`＝展开后果分析 ｜ `过`＝放行
```

注意最后那行——报告永远把选择权留给你：修哪些、详谈哪个、还是放行。

### 30 秒上手

```bash
# 克隆到 agent CLI 的 skills 目录（以 Claude Code 为例）
git clone https://github.com/2021291696/logic-review.git ~/.claude/skills/logic-review
```

然后在对话里直接开口：

| 你说 | 发生什么 |
|------|---------|
| "帮我审查一下" | 自动判断场景、选审查范围，出报告 |
| "审查一下代码" / `--code` | 只查代码（11 维） |
| "审查一下方案" / `--content` | 只查方案/文档/页面（7 维） |
| "全部审查" / `--full` | 代码 + 内容全查（宣称完成、上线前用这个） |
| "修吧" / `--fix` | 授权自动修复：安全类小问题直接修并跑测试验证，大问题仍停下来等你拍板 |

支持 Claude Code / Codex CLI / Kimi Code 等任何读 `SKILL.md` 的 agent 环境。
审查过程数据全在本地，不上传你的代码。

### 什么时候用

- ✅ AI 说"我做完了 / 修好了"——先审查再验收
- ✅ 提交代码、发 PR 之前
- ✅ 方案、计划、需求文档刚写完，想找人挑刺
- ✅ 做了个页面，想查有没有占位符残留、有没有打不开的坑
- ❌ 它不替你写代码——是验收员，不是施工队

### 工作原理（给想深究的人）

1. **上下文检测**——看 git 状态和对话信号自动选模式（刚写完小功能 / 模块完成 / 宣称完成 / 提交前），判断不了就一句话反问，不瞎猜。
2. **按时机裁剪维度**——小改动只查高相关几维；模块完成、提交前才全量 18 维 + 项目级扫描，控制每次审查的成本。
3. **两态证据纪律**——问题分「确证」（触发条件、受害者、坏结果全部可指证，必须带位置）和「待核实」（缺一个外部事实：只告诉你缺什么、去哪核实，不定级不吓唬人）。
4. **修复闭环**——只有"纯安全类"修复（清理调试输出、替换占位符、修对比度数值）会自动动手，修完必跑测试，测试挂了就回滚并如实报告；动结构、动行为的修复一律列为建议等拍板；3 轮修不好就停下来升级给人，禁止无限循环。
5. **报告纪律**——位置格式可点击、后果按真实严重度写、禁止"提升代码质量"式空话、禁止无证据打勾、级别说不出具体坏结果就降档。

### 常见问题

**Q：它会不会乱改我的代码？**
默认完全不动。`--fix` 之后也只有白名单内的纯安全修复会自动执行且必跑测试验证；大改动永远先问。

**Q：不懂代码能用吗？**
能。报告是给人看的：一行"一句话后果" + 通俗解释，你只需要决定修不修。

**Q：和直接让 AI"帮我看看代码有什么问题"有什么区别？**
随口一问得到随口的答案："看起来没问题"。区别在于三件事全部定死：**查什么**（清单定死）、**什么算问题**（证据纪律定死）、**多严重**（级别锚点定死）——不随 AI 心情波动。

---

## English

> The AI finishes the job and tells you "done".
> When a renovation crew says they're done, you bring in an inspector before moving in —
> this skill is the inspector for your AI: no blind trust, checklist-driven, every finding backed by evidence.

One line: a "review button" for everyone who gets work done with AI (**no coding required**) — before the AI hands over, it runs the work through 18 checklist dimensions; every finding points to the exact file and line and explains what will go wrong; findings without evidence are not allowed in the report.

### The problems it solves

| Failure mode | What you experience | What this skill checks for you |
|--------------|--------------------|------------------------------|
| **"Done" means nothing** | AI confidently declares completion — but tests never ran, the page doesn't even open | Mandatory evidence gate before commit: without fresh command output from this round, "done" doesn't count |
| **Trouble hides in details** | Hardcoded API keys, an API that times out once data grows, features you never asked for | Code 11 dimensions + content 7 dimensions, item by item: edge cases, security red lines, performance, requirement alignment |
| **Reports you can't trust** | "Consider improving error handling" — where? how bad? what happens if ignored? | Every finding carries `file:line` + a consequence chain: who hits it, how it breaks, what it becomes after the fix |

### How it works

| | Mechanism | In one line |
|---|-----------|-------------|
| 📋 | **Dual checklists, 18 dimensions** | Code: 11 dimensions (correctness / security / performance / requirement alignment / test coverage / structure & redundancy…). Content: 7 dimensions (design soundness / runnability / consistency / leftovers…). Auto-trimmed to the occasion — no cannon for mosquitoes |
| 🔍 | **Evidence discipline** | Every finding must carry `file:line` and a consequence chain; if you can't name the concrete failure, it doesn't enter the report — the antidote to "looks fine" and "feels serious" |
| 🚦 | **Severity + review-first** | 🔴 blocker / 🟡 warning / ⚪ needs-verification, severity follows demonstrated consequences; by default it changes nothing — `--fix` authorizes repair, with a hard 3-round cap against infinite loops |
| 🧩 | **Self-contained** | Two-axis diff-range review, web-validated tech choices, deep security sweep, verification discipline — all built in. Clone and use; no other skills required |

### What a real report looks like

Condensed sample, same format as real output:

```markdown
## ⚠️ Logic review failed — 1 blocking / 1 warning

Scope: working tree, 3 files +120/−45 ｜ Mode: code ｜ Fix round 0/3

| ID | Severity | Dimension | Location | Consequence in one line |
|----|----------|-----------|----------|------------------------|
| B1 | 🔴 | Performance | `src/list.ts:42` | Past 1k rows the API takes 3s+, frontend shows a white screen |
| W1 | 🟡 | Leftovers | `src/x.ts:12` | Log noise; may leak sensitive fields |

### B1 · Performance · `src/list.ts:42`
The user-list endpoint queries per user — 50 users means 51 round trips. At today's
volume that's 80ms; at a thousand users it drags past 3 seconds and the frontend table
times out to a white screen. It won't break on launch day — it breaks when data grows.
Switch to one batched `IN` query and it stays at two round trips at any scale.

Next (reply with one): `fix` = auto-fix whitelist + run tests ｜ `fix B1` = handle one item
｜ `discuss B1` = expand the analysis ｜ `pass` = approve
```

Note the last line — the report always leaves the decision with you.

### 30-second setup

```bash
# Clone into your agent CLI's skills directory (Claude Code shown)
git clone https://github.com/2021291696/logic-review.git ~/.claude/skills/logic-review
```

Then just talk to your agent:

| You say | What happens |
|---------|-------------|
| "review it" | Auto-detects the context, picks a scope, produces the report |
| `--code` | Code only (11 dimensions) |
| `--content` | Plans / docs / pages only (7 dimensions) |
| `--full` | Both (use before claiming done, before shipping) |
| `--fix` | Authorizes auto-repair: safe small fixes get applied and verified by tests; big decisions still stop and ask you |

Works with any agent that reads `SKILL.md` — Claude Code, Codex CLI, Kimi Code, and friends.
Everything stays local; your code is never uploaded.

### When to use it

- ✅ The AI says "done / fixed" — review before you accept
- ✅ Before committing code or opening a PR
- ✅ A plan / spec / PRD is freshly written and you want it stress-tested
- ✅ A page was just built — check for leftover placeholders and broken flows
- ❌ It does not write code for you — it's the inspector, not the crew

### Under the hood (for the curious)

1. **Context detection** — reads git state and conversation signals to pick a mode (small feature just written / module complete / claiming done / pre-commit); when signals are unclear it asks one question instead of guessing.
2. **Dimension trimming by occasion** — small changes review only the relevant dimensions; full 18 + project-level scans run at module completion and pre-commit, keeping review cost proportional.
3. **Two-state evidence discipline** — findings are either **confirmed** (trigger, victim, and consequence all demonstrable, location mandatory) or **needs-verification** (one external fact missing: the report tells you which fact and how to check it — never graded, never dramatized).
4. **Repair loop** — only "purely safe" fixes (debug output cleanup, placeholder replacement, contrast values) run automatically and must pass tests afterward — a failing test rolls the fix back and reports honestly. Structural and behavioral fixes are always suggestions awaiting your call. A hard cap of 3 rounds escalates to a human instead of looping forever.
5. **Report discipline** — clickable locations, consequences written at true severity, no "improve code quality" filler, no checkmarks without evidence, severity downgrades when no concrete failure can be named.

### FAQ

**Q: Will it mess with my code?**
Not by default. Even with `--fix`, only whitelist-safe repairs run automatically and each must pass tests; big changes always ask first.

**Q: Can I use it without knowing how to code?**
Yes. Reports are written for humans: one-line consequence + plain explanation — your only job is deciding what gets fixed.

**Q: How is this different from just asking the AI "any issues in my code?"**
A casual question gets a casual answer: "looks fine." The difference is that three things are fixed by design: **what gets checked** (the checklist), **what counts as a problem** (evidence discipline), and **how severe it is** (severity anchors) — none of it subject to the AI's mood.

---

## License

[MIT](LICENSE) © 2021291696
