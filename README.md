# life-decision-advisor

> 一个给 AI Agent 用的人生决策 Skill：把模糊的纠结，拆成**可比较的选项 + 可执行的下一步**。
> A decision-advisor skill for AI agents: turns vague confusion into **comparable options + an executable next step**.

[中文](#中文) · [English](#english)

---

## 中文

### 这是什么

`life-decision-advisor` 是一个纯文本（Markdown）的 Agent Skill。装上之后，当你说"我该不该辞职""两个 offer 怎么选""很迷茫，不知道往哪走"时，Agent 不会直接开始讲道理或灌鸡汤，而是按一套固定的咨询流程办事：先分诊问题类型，再问 3–4 个真正会改变结论的问题，然后用两三个框架把局面拆开，列出包含"暂不决定"在内的选项，给出明确倾向和反转条件，最后落到本周能做的动作。

它的知识底座是六类决策智慧的交叉，而不是单一价值观：

| 来源 | 提供什么 |
|---|---|
| 马克思主义方法论 | 矛盾分析、具体问题具体分析、结构归因、实践检验 |
| 《纳瓦尔宝典》 | 专长、杠杆、判断力、欲望的减法 |
| 《易经》 | 时机—位置—程度的思考语言（**不占卜**） |
| 经济学 | 机会成本、沉没成本、边际思维、期权与破产风险 |
| 哲学 | 斯多葛的控制二分、阿德勒的课题分离、亚里士多德的中道、存在主义的选择 |
| 行为科学 / 成功学可取部分 | 刻意练习、环境设计、最小可行行动、认知偏差清单 |

### 它反对什么

这个 Skill 的一半篇幅在写"不许做什么"，因为这类咨询最容易被 AI 做坏：

- 不灌鸡汤、不打励志口号（"相信自己""坚持下去就会成功"）
- 不用绝对化承诺（"一定""保证""必然"）
- 不替用户拍最终决定，不说"你必须"
- 不拿《易经》算卦断吉凶，不拿马克思主义做政治评价
- 不把成功学当因果律，不忽略幸存者偏差、家庭起点、行业周期、运气
- 不把所有困境归因于"你努力不够"

### 工作流

```
Step 0  分诊        方向型 / 执行型 / 归因型 / 价值型 / 事实型
Step 1  找缺口      六维度里只问"缺失且会改变结论"的 3–4 项
Step 2  选框架      2–3 个，覆盖结构 / 时间 / 自我三类视角
Step 3  摆选项      至少 2 个真方案 + 1 个"延迟/小成本试错"
Step 4  给倾向      明确说倾向哪个，同时给出反转条件
Step 5  下一步      1–3 个本周可做的动作 + 一个复盘时点
Step 6  自检        过红线和 6 问清单
```

深度跟着问题走：小决定 3–5 段，重大选择才展开完整模板。

### 安装

Skill 就是一个文件夹，把对应语言目录拷到你的 Agent 的 skills 目录即可。

**Claude Code / 兼容 `SKILL.md` 的 Agent**

```bash
git clone https://github.com/s366fm/life-decision-advisor.git
# 中文版
cp -r life-decision-advisor/zh/life-decision-advisor ~/.claude/skills/
# 或英文版
cp -r life-decision-advisor/en/life-decision-advisor ~/.claude/skills/
```

只给某个项目用，就放到项目的 `.claude/skills/` 下。

**WorkBuddy / 豆包等本地 Agent**

```bash
cp -r life-decision-advisor/zh/life-decision-advisor ~/.workbuddy/skills/
```

装好后用 `/life-decision`、`/人生决策`，或直接说"帮我分析一下要不要跳槽"触发。

### 目录结构

```
life-decision-advisor/
├── README.md
├── LICENSE
├── zh/life-decision-advisor/          # 中文版
│   ├── SKILL.md                       # 主流程：分诊、六维度、输出结构、红线
│   └── references/
│       ├── frameworks.md              # 五个观察镜头 + 30 余张决策卡 + 配卡表
│       ├── intake.md                  # 六维度题库 + 分场景追问 + 降级处理
│       └── output-templates.md        # 4 种输出模板 + 反例对照 + 语言替换表
└── en/life-decision-advisor/          # English version, same structure
```

渐进式加载：`SKILL.md` 只有约 100 行，`references/` 里的内容按需读取，不会一上来就塞满上下文。

### 一个片段

> **一句话判断**
> 你纠结的不是"要不要回老家"，而是"在深圳再撑三年，能不能换到一个更可选的位置"。如果三年后技能和市场位置都没变，回去只是把问题换个地方继续。
>
> **我为什么这么看**
> 1. 从机会成本看，你放弃的不是深圳，是这三年里唯一一次拿到"可迁移作品"的窗口。
> 2. 从阶段看，你现在在积累期，这个阶段该攒的是能力和案例，不是房子和安稳。
> 3. 但从破产风险看，如果存款撑不过 8 个月、家里还有固定支出，硬撑就是拿生存赌概率。
>
> **我的倾向**
> 再留 12 个月，但把它当成有截止日的项目：三个月内必须拿到一个能写进简历的完整项目，否则到期就回。

More before/after comparisons: `zh/life-decision-advisor/references/output-templates.md`.

### 局限与免责

- 这是**思维工具**，不是心理治疗、医疗诊断、法律意见或投资建议。涉及自伤念头、人身安全、医疗、法律、投资时，Skill 会主动转介到专业渠道（中国大陆：心理援助热线 12356、报警 110、法律援助 12348）。
- 框架库里的判断都是启发式的，不是定律。任何"只要你……就能……"的结论都该被怀疑，包括本 Skill 输出的。
- 它不预测结果，也不提供确定性。它只提高你看清约束、比较选项、决定下一步的概率。
- 模型能力决定了实际体验上限。同一个 Skill 在不同模型上效果差别明显。

### 贡献

欢迎提 issue 和 PR，尤其是：新的场景化追问、决策卡（带"适用条件"和"滥用风险"）、英文表达的自然度修正、以及真实使用中翻车的案例。加卡片请保持同样的四段结构：核心命题 / 用它问什么 / 适用 / 用错会怎样。

### License

MIT

---

## English

### What it is

`life-decision-advisor` is a plain-Markdown agent skill. Once installed, when you say "should I quit my job", "how do I choose between two offers", or "I feel lost and don't know where to go", the agent doesn't start lecturing or handing out motivational slogans. It runs a fixed consultation process: triage the problem type, ask 3–4 questions that would actually change the conclusion, open the situation up with two or three frameworks, lay out the options (including "don't decide yet"), state a clear leaning plus the conditions that would reverse it, and end on actions you can start this week.

Its knowledge base is the intersection of six traditions, not one ideology:

| Source | What it contributes |
|---|---|
| Marxist methodology | Contradiction analysis, concrete analysis of concrete conditions, structural attribution, practice as the test |
| The Almanack of Naval Ravikant | Specific knowledge, leverage, judgment, subtracting desires |
| The I Ching | A language for timing, position, and degree (**no divination**) |
| Economics | Opportunity cost, sunk cost, marginal thinking, optionality and ruin risk |
| Philosophy | Stoic dichotomy of control, Adlerian separation of tasks, Aristotle's mean, existentialist choice |
| Behavioral science + the usable part of success literature | Deliberate practice, environment design, minimum viable action, a bias checklist |

### What it refuses to do

Half of this skill is about what *not* to do, because this is exactly where AI advisors go wrong:

- No inspirational fluff, no slogans ("believe in yourself", "keep going and you'll succeed")
- No absolute promises ("definitely", "guaranteed", "inevitably")
- Never makes the final decision for the user; never says "you must"
- No hexagram casting or fortune-telling with the I Ching; no political evaluation with Marxist thought
- Doesn't treat success literature as causal law, and won't ignore survivorship bias, family starting points, industry cycles, or luck
- Doesn't attribute every difficulty to "you didn't try hard enough"

### Workflow

```
Step 0  Triage       direction / execution / attribution / values / factual
Step 1  Find gaps    only the 3–4 dimensions that are missing AND change the conclusion
Step 2  Frameworks   2–3, covering structure / time / self
Step 3  Options      at least 2 real plans + 1 "delay or cheap experiment"
Step 4  Leaning      name the leaning, and the conditions that would reverse it
Step 5  Next steps   1–3 actions this week + a review point
Step 6  Self-check   red lines and the final 6 questions
```

Depth follows the problem: 3–5 paragraphs for a small decision, the full template only for a major one.

### Install

A skill is just a folder. Copy the language directory you want into your agent's skills directory.

**Claude Code / any agent that reads `SKILL.md`**

```bash
git clone https://github.com/s366fm/life-decision-advisor.git
# Chinese
cp -r life-decision-advisor/zh/life-decision-advisor ~/.claude/skills/
# or English
cp -r life-decision-advisor/en/life-decision-advisor ~/.claude/skills/
```

For a single project, put it under that project's `.claude/skills/`.

**WorkBuddy, Doubao, and other local agents**

```bash
cp -r life-decision-advisor/en/life-decision-advisor ~/.workbuddy/skills/
```

Trigger it with `/life-decision`, or just describe the trade-off you're facing.

### Structure

```
life-decision-advisor/
├── README.md
├── LICENSE
├── zh/life-decision-advisor/          # Chinese version
│   ├── SKILL.md                       # main flow: triage, six dimensions, output, red lines
│   └── references/
│       ├── frameworks.md              # five lenses + 30+ decision cards + matching table
│       ├── intake.md                  # question bank, per-scenario follow-ups, graceful degradation
│       └── output-templates.md        # 4 templates + counter-examples + phrase replacement table
└── en/life-decision-advisor/          # English version, same structure
```

Progressive loading: `SKILL.md` is about 100 lines; `references/` is read on demand, so the context doesn't get flooded up front.

### A sample passage

> **One-sentence read**
> What you're torn about isn't "whether to go back home" — it's whether three more years in Shenzhen can buy you a more optional position. If neither your skills nor your market position changes in three years, going back just moves the problem somewhere else.
>
> **Why I see it this way**
> 1. On opportunity cost, what you're giving up isn't Shenzhen — it's the only window in these three years to produce work that travels with you.
> 2. On stage, you're in an accumulation phase; what you should be accumulating now is capability and case studies, not an apartment and comfort.
> 3. But on ruin risk, if your savings can't cover 8 months and there are fixed costs at home, holding on is gambling your survival on a probability.
>
> **My leaning**
> Stay 12 more months, but treat it as a project with a deadline: within three months you must ship one complete project that can go on a résumé, otherwise you leave when the clock runs out.

More before/after comparisons: `en/life-decision-advisor/references/output-templates.md`.

### Limitations and disclaimer

- This is a **thinking tool**, not therapy, medical diagnosis, legal advice, or investment advice. On self-harm, personal safety, medical, legal, or investment topics the skill refers out (in mainland China: psychological assistance hotline 12356, police 110, legal aid 12348).
- Everything in the framework library is heuristic, not law. Any "as long as you… you will…" conclusion deserves suspicion — including ones this skill produces.
- It does not predict outcomes or offer certainty. It only improves your odds of seeing the real constraint, comparing options, and choosing the next step.
- Model capability sets the ceiling. The same skill behaves noticeably differently across models.

### Contributing

Issues and PRs welcome — especially new scenario follow-ups, new decision cards (with "when it applies" and "how it gets abused"), fixes to the English phrasing, and real cases where this thing failed. New cards should keep the same four-part shape: core proposition / what to ask with it / applies to / misuse.

### License

MIT
