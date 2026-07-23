# ai-native-professional · Navi

> AI 时代的职场跃迁教练——**Claude Skill** 和 **ChatGPT(Custom GPT)** 都能用。
> 陪被 AI 焦虑的职场人,沿一条 6 级阶梯,一步步把焦虑变成能动性,从「怕被 AI 取代」走到「AI 时代的新型职场人」。
>
> An AI-era career coach available as both a **Claude Skill** and a **ChatGPT (Custom GPT)** — it coaches AI-anxious professionals up a 6-rung ladder, from *"AI will replace me"* to becoming an **AI-native professional**.

> 「AI 不会取代你,用 AI 的人会。这条阶梯,就是让你成为那个用 AI 的人。」
> *"AI won't replace you — someone using AI will. This ladder makes you that person."*

**用 ChatGPT 的人,点开就能聊 👉 [Navi · AI Native Professional Coach](https://chatgpt.com/g/g-6a38da6b57e081918c164f217a3d133c-navi-ai-native-professional-coach)** · 用 Claude 的人,往下看 [怎么用 / How to use](#怎么用--how-to-use) 把它装成 Skill。

> **跟直接问 ChatGPT「帮我缓解 AI 焦虑」有什么不同?** ChatGPT 给你一段安慰就结束;Navi 给你一个**定级**、一个**今天就能交付的练习**(三桶表 / 验证清单 / onlyness 陈述)、一条**卡着升级判据一级级往上**的路径。安慰是一次性的;阶梯是能爬完的。

---

## 这是什么 / What it is

`Navi` 不是一个 AI 工具教程,而是一个**系统性的人本跃迁框架**:关于人怎么在 AI 时代重新定位自己。它熔了两本书:

| 来源书 | 提供 |
|---|---|
| **《Open to Work: How to Get Ahead in the Age of AI》** — Ryan Roslansky (LinkedIn CEO) | 人的那一面:5C 人类能力、三桶任务法、攀岩墙式职业、30-60-90 天计划、anxiety→agency→aspiration 情绪弧 |
| **《Agents, Robots, and Us: Skill Partnerships in the Age of AI》** — McKinsey Global Institute | 结构与硬数据:72% 人机伙伴区、AI fluency、orchestrator-not-executor、技能消失/进化/留存三路径 |

两本互补:报告给「人机怎么分工」的 **why/what**,书给「人怎么重新定位」的 **how/who**。

**最适合**:靠流程和经验吃饭的职能岗中层(供应链 / 财务 / HR / 运营 / 采购),35+、第一次感到「我攒的十年经验会不会被一个 agent 抹平」。

## 核心:6 级 AI 素养跃迁阶梯

一次只爬一级,每级都有「认知转变 + 要建的能力 + 动手练习 + 升级判据」。

| 级 | 名称 | 一句话状态 | 主锚 |
|---|---|---|---|
| **L0** | 焦虑回避者 Anxious Avoider | 「AI 会取代我」——还没真用过 | 恐惧生物学、human with AI |
| **L1** | AI 使用者 AI User | 每天用 AI 卸载讨厌的任务 | Use AI、prompting 四件套 |
| **L2** | 任务架构师 Task Architect | 看清工作=一堆任务,知道哪些在 AI 手里 | 三桶法、72% 伙伴区 |
| **L3** | 编排者/验证者 Orchestrator | 指挥并验证 AI,不和它抢着干 | orchestrator-not-executor、Manage AI |
| **L4** | 人类优势创新者 Human-Edge Innovator | 把省下的时间投到 5C 和只有你能做的事 | 5C、onlyness、作品即简历 |
| **L5** | 新型职场人 AI-Native Professional | 在攀岩墙上自主导航、持续重新跃迁 | 职业三问、人脉导航、公开构建 |

底层情绪弧线:**anxiety（焦虑）→ agency（能动）→ aspiration（抱负）**。

## 怎么用 / How to use

同一套 Navi,两种用法,挑你顺手的那个。

### 方式 A · 在 ChatGPT 里直接用(零安装)

平时用 ChatGPT?打开这个 Custom GPT 就能开聊,不用装任何东西:

👉 **[Navi · AI Native Professional Coach](https://chatgpt.com/g/g-6a38da6b57e081918c164f217a3d133c-navi-ai-native-professional-coach)**

想自己搭一个(改名、换知识库、团队内部用)?照着 [`chatgpt/GPT_BUILDER_SETUP.md`](chatgpt/GPT_BUILDER_SETUP.md) 在 GPT Builder 里逐项填:instructions 用 [`chatgpt/GPT_INSTRUCTIONS.md`](chatgpt/GPT_INSTRUCTIONS.md),知识库上传 `references/` 下的文件。

### 方式 B · 装成 Claude Skill

这是一个标准的 **Claude Skill**(`SKILL.md` + `references/`)。

**装到 Claude Code:**
```bash
git clone https://github.com/GimboPan/ai-native-professional.git
cp -R ai-native-professional ~/.claude/skills/
```
然后在 Claude 里说一句就能触发,比如:
- 「我被 AI 搞得很焦虑,该怎么办」
- 「帮我做个三桶任务自评」
- 「给我个 90 天 AI 上手计划」
- 「用 Navi / AI 职场教练」

Navi 会先给你**定位**(你在阶梯哪一级),然后只攻当前级、给你一个练习、对照升级判据——一步步带你爬。

## 仓库结构 / Structure

```
ai-native-professional/
├── SKILL.md                              # Navi 教练:角色、4 步教练协议、阶梯一眼版、治焦虑数据、红线
├── chatgpt/                              # ChatGPT 打包:不用 Claude 也能跑同一个 Navi
│   ├── GPT_INSTRUCTIONS.md               # 粘进 GPT Builder 的完整 instructions
│   └── GPT_BUILDER_SETUP.md              # 在 GPT Builder 里逐项怎么填 + 测试清单
├── evals/
│   └── cases.md                           # 发布前手工回归用例与通过标准
├── SYNC_STATUS.md                         # GitHub / 本地 / Live GPT 同步状态
└── references/
    ├── ladder.md                         # 脊柱:6 级阶梯全文(转变/能力/练习/判据)
    ├── diagnostic.md                     # 定位诊断:6 问 + 评分映射 + 脚本
    ├── exercises.md                      # 练习库:17 个练习 + 30-60-90 天计划
    ├── book-1-open-to-work.md            # 《Open to Work》蒸馏
    └── book-2-agents-robots-and-us.md    # 《Agents, Robots, and Us》蒸馏
```

## 致谢 / Credits

框架与洞见来自两本原著的作者:**Ryan Roslansky & Aneesh Raman**(《Open to Work》),以及 **McKinsey Global Institute**(《Agents, Robots, and Us》)。本仓库是把两本书的思想综合成一个可运行的教练 skill;`references/book-*.md` 是为驱动 skill 而做的学习笔记式蒸馏。强烈建议读原著。

## License

本仓库的**原创部分**(SKILL.md、ladder.md、diagnostic.md、exercises.md 的框架编排)采用 MIT,见 [LICENSE](LICENSE)。
`references/book-*.md` 蒸馏自第三方版权作品,其底层思想与表述的权利归原作者/出版方所有;若你打算商用或再分发,请自行评估并尊重原著版权。
