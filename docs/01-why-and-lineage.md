# 01. 从前 Agent 到后 Agent 时代：学习方法谱系与认知科学地基

> 在动手造任何新工具或写任何新规则之前，先搞清楚两件事：过去六十年里，人类在「怎么把复杂东西真正学会」上已经发现了哪些经得起检验的规律；以及大语言模型（LLM，Large Language Model）与智能体（Agent，具备工具调用与执行能力的自主代理）入场之后，究竟改写了哪些约束、又埋下了哪些新陷阱。

---

## 一、出发点：为什么认真自学者依然频频撞墙？

如果把不同形态的知识按「有没有内在逻辑」与「存不存在确定答案」拆成三个台阶，自学者面对的难度是逐级跃升的：

1. **无逻辑且确定**（词汇、年代、硬事实）：成熟的间隔重复系统（SRS，Spaced Repetition System）与自由间隔重复调度算法（FSRS，Free Spaced Repetition Scheduler）已经把这个问题解决得非常漂亮。
2. **有逻辑且确定**（数学推导、物理定律、计算机系统、实务安全规则）：需要理解概念间的因果依赖、动手验证并防止遗忘，这是大多数跨学科自学者的主战场。
3. **有逻辑但不确定**（法律判例权衡、历史归因、宏观经济争议、复杂架构与战略决策）：即认知科学所说的**结构不良领域（Ill-Structured Domains）**，不存在单一标准答案，需要多视角权衡与长期经验沉淀。

在第二与第三台阶上，即便是有扎实数理逻辑基础、对多个学科充满好奇心的自学者，在实际使用「电子书 + 笔记软件 + AI 聊天框 + Anki」时，几乎都会反复撞上**六堵现实之墙**：

1. **完美主义与即时获取一手资料的矛盾**：想立刻弄懂一个陌生概念，既嫌通用大模型胡编，又想翻一手经典教材；可等打开厚书、找到对应章节，好奇心早就凉了。
2. **学完难以检验、分不清真懂还是错觉**：听完课或读完一段流畅的 AI 讲解，当下觉得句句有理，合上屏幕却讲不出因果链条。
3. **无法精准修补 1–2 个具体盲区**：只想补齐一个小卡点，却往往被迫重读整章教材或做完一整套考卷。
4. **复习系统容易滑向两个极端**：要么完全不复习导致过月全忘，要么一时兴起一口气制几十张卡片，两周后欠债几百张直接弃坑。
5. **搁置后的「二次进入痛苦」**：隔了两周在后续问题里发现忘了前面，想回头补，却极度抗拒重读当初初学时留下的几万字长文与聊天记录，也说不清自己究竟忘了哪几块。
6. **循环断档**：上次停下时没有留下精确的交接点，下次坐下发呆十分钟，索性重开新坑。

与此同时，重型工具本身也容易制造幻觉。在早期的工具排雷中，作者曾逐行审计过一款主打「扩散激活 + 神经可塑性知识图谱」的开源学习工具，结果发现近万行宏大的理论文档背后，核心状态在进程退出后即刻清空、调度器压根没有读取所宣称的指标——堪称充满「理论剧场」的过度工程。这次教训确立了一条底线：**方法论的每一条机制都必须建立在经得起实证检验的认知规律上，落地时保持工具极薄、数据本地可控。**

---

## 二、前 Agent 时代的五大经典学习范式

在通用 LLM 普及之前，人类已经在「如何高效习得复杂知识并长期保持」上沉淀出五条极具生命力的经典谱系。看清它们各自解决了什么问题、又卡死在什么天花板上，就能看清 Agent 时代真正该继承什么、补什么。

### 2.1 间隔重复（SRS）与渐进阅读：Piotr Woźniak、Anki 与 FSRS

- **核心谱系**：波兰研究者 Piotr Woźniak 自 1985 年起探索计算机化记忆调度，1987 年推出 SuperMemo 1.0 与 SM-2（SuperMemo 第 2 代间隔调度）算法；1999 年发表《有效学习：知识表述的二十条原则》（*Effective learning: Twenty rules of formulating knowledge*），同年创立**渐进阅读（Incremental Reading）**；2014 年在 SM-17 中落地三变量记忆模型 **DSR**——**难度（Difficulty, $D$）**、**稳定性（Stability, $S$，回忆概率从 100% 衰减到 90% 所需的天数）**与**可提取性（Retrievability, $R$，此刻成功回忆的概率）**；并在 `supermemo.guru` 中提出**最佳推动区（Optimum Push Zone, OPZ）**与**毒性记忆（Toxic Memory）**理论。2022 年，叶峻峣（Jarrett Ye）等人在 ACM SIGKDD 发表论文，基于 2.2 亿条真实记忆日志与 DSR 模型提出随机最短路径优化框架，随后开源 **FSRS** 并于 2023 年底原生集成进 Anki 23.10+。
- **解决的问题与机制**：数学化攻克长时记忆的遗忘曲线，在记忆「将忘未忘」的临界点安排主动提取，让稳定性 $S$ 呈超线性增长。Woźniak 反复强调，算法只决定后半场，决定长期成本的是**知识表述质量**——核心是「先理解再记忆」与**最小信息原则（Minimum Information Principle）**（一张卡只检验一个原子判断）。同时，一旦外部施压或机械刷题越过 **OPZ**，被顽固遗忘的「水蛭卡（Leech）」反复折磨，大脑就会把该概念与焦虑、挫败绑定，形成**毒性记忆**，彻底摧毁学习内驱力。
- **结构性天花板**：① **制卡成本死结**：人工把厚书拆成高质量原子卡耗时巨大，质量差的卡又会迅速演变成水蛭；② **浅层模式匹配（Pattern Matching）**：固定题面刷几次后，大脑记住的是题干字眼而非深层判断，换个问法就卡壳；③ **复习债雪崩**：把读过的整章内容无差别制卡，很快就会越过 OPZ 导致弃坑；④ Anki 缺乏前置理解建构，SuperMemo 交互门槛极高。
- **本系统的继承与补齐**：原生复用 Anki + FSRS（绝不重造调度算法），把全部精力放在上游——只对真实任务暴露的卡点制卡（每主题 2–4 张）、用确定性字数卡口落实最小信息原则、用多情景变体题干打破模式匹配、用水蛭传送门一键回到原书页重构理解。

### 2.2 刻意练习（Deliberate Practice）：K. Anders Ericsson

- **核心文献**：Ericsson、Krampe 与 Tesch-Römer（1993）发表于 *Psychological Review* 的奠基论文，以及 Ericsson 与 Pool（2016）合著的 *Peak*。
- **解决的问题与机制**：解释为什么「重复干活、堆时长（天真练习）」很快会撞上能力高原。刻意练习的核心绝不是通俗读物误传的「一万小时」，而是**心理表征（Mental Representations）的持续精化**：锁定当前最薄弱的一个具体子环节，在略超出舒适区的**能力边缘（Edge of Competence）**操作，依靠**高质量即时反馈**修正心理表征，进而获得自我监控与纠错能力。
- **结构性天花板**：高度依赖结构良好领域与昂贵的一对一专家教练；在跨学科自学中缺少可靠纠错源时，高强度自我练习只会把错误习惯练得更熟练；且高强度专注能耗极大，硬拉时长只会带来倦怠。
- **本系统的继承与补齐**：用 10–15 分钟贴合当前层的真实微任务定位薄弱子环节（只修 `blocks`），用编译器/终端等客观可执行环境与**严格反谄媚 AI**低成本逼近高信噪比即时反馈，并以 30–45 分钟单次专注块与明确水位停止线保护认知精力。

### 2.3 问题求解、反例建构与以教促学：Pólya、Lakatos 与费曼技巧

- **核心文献**：George Pólya（1945）*How to Solve It*（理解问题 → 拟定计划 → 执行 → **回顾反思**）；科学哲学家 Imre Lakatos（1963–1964 / 1976）*Proofs and Refutations*（《证明与反驳》）；以及关于「以教促学（Learning by Teaching）」的实证检验（Fiorella & Mayer，2013/2014；Koh、Lee & Lim，2018）与 Rozenblit & Keil（2002）发现的**解释深度错觉（Illusion of Explanatory Depth, IOED）**（人类普遍高估自己对复杂因果机制的理解深度，直到被迫一步步讲清细节才瞬间露馅）。
- **解决的问题与机制**：传统教材习惯「倒置呈现」——只摆出抛光后的最终定理，抹掉所有试错脚手架，导致读者不知道「为什么非得这么定义」。Lakatos 以欧拉多面体公式的历史演进指出，真实知识的生长是**朴素猜想 → 尝试证明 → 遭遇反例 → 修正模型**的螺旋；其中最高产的策略叫**引理纳入法（Lemma-incorporation）**：揪出被反例击穿的隐含假设，将其显式提升为前提，使朴素猜想升级为更严谨的理论。而 Koh 等人（2018）对费曼技巧的实验拆解证明，**不看笔记给别人讲**与**纯粹做提取练习**效果同等优异，看着笔记讲则效果骤降——真正起效的引擎是**无提示提取与生成加工**。
- **结构性天花板**：独白式费曼技巧缺少真实反驳者，很容易用松散比喻把逻辑跳步糊弄过去，反而强化虚假自信；而 Lakatos 式对话在过去需要一位既懂学科史又能随时接住荒谬猜想并构造反例的顶尖导师，普通自学者极难获得。
- **本系统的继承与补齐**：`v0 → vN` 的 Git 迭代学习正是 **Lakatos 引理纳入法的工程化落地**——每一版暴露一个内在矛盾，由学习者先用大白话或小实验造反例、提直觉修法，再由反谄媚 AI 与客观编译器充当反驳者，把隐含前提纳入下一版提交。

### 2.4 常青笔记与助记媒介：Andy Matuschak

- **核心作品**：Andy Matuschak（2019）*Why books don't work*、与 Michael Nielsen（2019）合著的量子计算实验书 *Quantum Country*、*How to write good prompts*（2020）以及 *Evergreen notes* 工作体系。
- **解决的问题与机制**：戳破非虚构阅读的「传输主义错觉」（以为把书线性扫完就学会了）与笔记软件里的「收藏家谬误」。Matuschak 主张笔记应当原子化、面向概念而非书目、持续演化；在 *Quantum Country* 中，他把间隔重复提示直接嵌进正文，创造了**助记媒介（Mnemonic Medium）**；同时在提示设计中提出**显著性提示（Salience Prompts）**——瞄准**前瞻性记忆（Prospective Memory）**，不带考试对错压力，只为了让关键原则或安全直觉在未来真实情境中自动浮现。
- **结构性天花板**：助记媒介依赖专家手工精雕文本与配套题组，供给极度稀缺，难以覆盖长尾专业书；而常青笔记在实践中容易滑向「双链图谱园艺」，把整理笔记的外观错当成真实理解。
- **本系统的继承与补齐**：用本地一手按页书库 + 真实任务动态生成痛点卡，为任意教材按需提供助记闭环；用每主题最多 1 张的无压力「启明反思卡」落地显著性提示；用极简 5 行 `state.md` 取代繁重的图谱维护。

### 2.5 结构不良领域与认知灵活性理论（CFT）：Rand J. Spiro

- **核心文献**：Spiro、Coulson、Feltovich 与 Anderson（1988）；Spiro、Feltovich、Jacobson 与 Coulson（1991）。
- **解决的问题与机制**：揭示从「入门」跨向「高阶习得」时的最大陷阱。在医学诊断、法律判例、历史归因与复杂战略等**结构不良领域**，每个案例都同时交织多个变量，且跨案例极不规则（A 案例里占主导的原则，在 B 案例里可能被另一条压倒）。传统「化繁为简、单一类比、孤立原子规则」会制造致命的**还原性偏差（Reductive Bias）**。Spiro 主张在入门之后，学习者必须借由多个彼此反差的真实案例，以多路径、多维度反复**「纵横穿越概念地形（Criss-Crossing the Landscape）」**，形成面对新情境时即时重组知识碎片的灵活装配能力。
- **结构性天花板**：直接丢给初学者会造成迷航与认知过载；且在过去，手工编排跨案例多维超文本库工程量浩大，大多止步于实验室原型。
- **本系统的映射与诚实缺口**：知识持久度三阶标定中的`[维度取舍]`已在对抗单维度还原，但面对纯结构不良领域，当前的单主线迭代与痛点卡仍远远不够——这也是系统下一步最明确的演进前沿（详见 [第三章](03-ergonomics-flow-and-creativity.md)）。

---

## 三、四代计算机辅助学习（CAL）的演进与天花板

回望过去六十余年计算机辅助学习（CAL，Computer-Assisted Learning）的探索，每一代先驱都攻克了一项关键瓶颈，也撞上了一道时代天花板：

| 演进代际 | 代表系统与里程碑 | 解决的核心问题 | 结构性天花板 | 本系统的继承与突破 |
|---|---|---|---|---|
| **第一代：计算机辅助教学（CAI）与智能辅导系统（ITS）** | PLATO（早期通用交互式教学系统，伊利诺伊大学，1960）；Bloom 的 **2-Sigma 难题**（1984，一对一辅导比大班高 2 个标准差）；Anderson 的认知导师与**贝叶斯知识追踪（BKT，1995/1997）**；VanLehn（2011）元分析（分步式 ITS 效应量 $d \approx 0.76$，逼近人类一对一 $d \approx 0.79$） | 试图以软件规模化逼近一对一分步反馈与技能追踪 | 领域规则库与错误库全靠专家手工硬编码，每小时课程成本极高，被锁死在代数、基础语法等封闭窄学科 | 用 **LLM + 可执行认知规程 + 本地沙箱**突破窄学科限制，实现跨学科诊断与熔断自测 |
| **第二代：间隔重复系统（SRS）** | SuperMemo（1987–）、Anki、FSRS（Ye 等，2022–） | 数学化攻克长时遗忘曲线，极小化复习耗时 | 只管「记」不管「懂」；人工制卡成本高、易陷模式匹配与复习债 | **原样复用 Anki + FSRS**，在上游补齐理解建构、痛点归因与变体卡 |
| **第三代：超文本与思考工具** | Vannevar Bush 的 Memex 构想（1945）；Douglas Engelbart 的「增强人类智力」框架与在线协作系统 NLS（1962/1968）；现代 MarginNote、Obsidian、Roam | 打破线性阅读，实现文献摘录与非线性的概念联想 | 被动静态容器：能存、能连，但无法主动构造反例、检验理解或调度提取，易滑向收藏家谬误 | 保留 **MarginNote 5 + 按页书库**作一手事实底座，赋予其主动追问与反例检验 |
| **第四代：交互式可探索解释** | Bret Victor（2011）*Explorable Explanations*；Nicky Case（2014 *Parable of the Polygons*，2017 *The Evolution of Trust*） | 把静态文字变成可调参数、实时观察因果演化的动态思考环境 | 手工业供给瓶颈：每篇作品都是定制软件，只覆盖极少数热门科普，无法适配今晚正在读的冷门教材 | 借助本地终端与 Agent **按需即时编写微型验证实验**（如编译运行反例代码），低成本复现交互式验证 |

---

## 四、支撑系统设计的六组核心认知与学习科学理论

如果把工具和工作流看作建筑，下面六组经数十年实验心理学反复验证的理论，就是整套方法论的承重墙：

1. **认知负荷理论（CLT，Cognitive Load Theory；Sweller，1988；Sweller、van Merriënboer & Paas，1998/2019）**
   人类工作记忆容量极小，而长时记忆的图式存储近乎无限。工作记忆被三类负荷瓜分：**内在负荷**（由材料元素交互性决定）、**外在负荷**（由糟糕呈现和交互摩擦造成的纯浪费，如切窗查词、未定义符号、注意分散）与**相关负荷**（真正用于建构图式的有效投入）。此外还存在**专业知识反转效应**：对新手极佳的详细铺垫，对老手可能沦为冗余噪声。
   → **系统落点**：单手热键、2 秒轻窗、零未定义符号与零公式输入摩擦用于**清零外在负荷**；工作抽象层契约用于**限流内在负荷**；落盘笔记自洽完整但结构清晰，老手 0.5 秒扫过已知，新手绝不被跳步卡死。

2. **必要难度（Desirable Difficulties；R. Bjork，1994；E. & R. Bjork，2011）**
   包含**生成效应**（Slamecka & Graf，1978：自己生成答案远胜被动通读）、**测试效应 / 提取练习**（Roediger & Karpicke，2006：延迟保持远胜重读；Butler，2010：显著提升陌生情境迁移）与**交错练习**（Rohrer & Taylor，2007：混合题型训练策略识别，远胜集中刷同类题）。Bjork 夫妇区分了「当下流畅的短期表现」与「长期可迁移的真实学习」，但也严正强调：**只有学习者具备前置基础、能借此激活有效加工的难度才是必要的；缺失前置定义或超出能力上限的连环挫败，是有害难度（Undesirable Difficulty）**。
   → **系统落点**：保留反例生成、无答案微任务与变体提取等必要难度；用熔断器与零跳步定义果断砍掉有害难度。

3. **超纠错效应（Hypercorrection Effect）与能力错觉（Butterfield & Metcalfe，2001；Koriat，1997；Koriat & Bjork，2005）**
   人类无法直接透视自己的记忆，只能依靠**加工流畅性**等间接线索判断「我会不会」，在问题与答案同屏出现时会产生强烈的**远见偏差（Foresight Bias）**。而 Butterfield & Metcalfe（2001）发现，与直觉相反——**带着极高把握度答错、并立刻收到诚实纠错的条目，后续长期纠正留存率显著高于低把握度蒙错的条目**，因为强烈的预期违背触发了深度注意重新编码。
   → **系统落点**：用无答案微任务与可执行实验戳破流畅性错觉；在 Anki 正面加入极轻的 1 键把握度自评（`稳 / 糊 / 蒙`），专门捕捉「自评稳却答错」的高价值盲区。

4. **最近发展区（ZPD）与脚手架渐隐（Vygotsky，1978；Wood、Bruner & Ross，1976；Collins、Brown & Newman，1989）**
   有效学习发生在「独立能做到」与「在支持下能做到」之间的动态区间（ZPD，Zone of Proximal Development）。优质辅导通过**脚手架（Scaffolding）**临时接管超出当前能力边缘的自由度，但必须随着熟练度上升执行**渐隐（Fading）**——逐步撤走提示与选项，否则支架会退化为永久拐杖。
   → **系统落点**：轻线用 `1 / 2 / 3` 深度分支动态对准 ZPD；Anki 卡片在 FSRS 稳定度 $S \ge 21$ 天时**自动隐藏选择题选项**，强制先自由回忆再核对，将 Fading 写进系统状态。

5. **心流理论（Flow；Csikszentmihalyi，1975/1990）与自我决定理论（SDT，Self-Determination Theory；Deci & Ryan，1985；Ryan & Deci，2000）**
   心流需要三个条件：挑战与技能动态咬合、清晰即时的阶段目标、无延迟的明确反馈。SDT 指出，持久内驱力依赖三项基本心理需求——**自主感（Autonomy）**、**胜任感（Competence）**与**联结感（Relatedness）**；连胜打卡和廉价夸奖这类伪游戏化会挤出内驱力，说教语气与停不下来的盘问会同时击穿自主感与胜任感。
   → **系统落点**：平等大白话、随时 `q` 退出、自主锁层与停止线保护自主感；反例共同建构与反谄媚保护真胜任感。

6. **专家组块（Chunking）与远迁移（de Groot，1965；Chase & Simon，1973；Chi、Feltovich & Glaser，1981；Barnett & Ceci，2002）**
   国际象棋大师靠把有意义的局势封装成高密度**认知组块**突破工作记忆限制；物理学专家按「能量守恒」等**深层原理**分类问题，而新手按「斜面/滑轮」等**表面特征**分类；Barnett & Ceci（2002）的远迁移分类学指出，真正能跨场景迁移的是剥离表面包装的深层约束与结构框架。
   → **系统落点**：知识持久度三阶标定强制把`[具体实现]`（表面包装）与`[必然约束]`/`[维度取舍]`（深层原理）切开；工作抽象层契约即有意识地管理组块边界。

---

## 五、后 Agent 时代的转折：代表性系统、四大实证风险与新范式（2023–2026）

2023 年以来，LLM 进入学习场景后迅速演化出截然不同的两面。大量随机对照试验（RCT，Randomized Controlled Trial）、脑电图（EEG，Electroencephalography）监测与职场调研指向同一个分水岭：**LLM 本身既不是天然的超级导师，也不是必然的智商杀手；决定能力倍增还是萎缩的，几乎完全取决于交互脚手架与认知分工。**

### 5.1 六类代表性 AI 学习系统的范式切片

| 系统 / 规程 | 核心设计 | 实证亮点或优势 | 现实短板与触发痛点 |
|---|---|---|---|
| **Khanmigo**（2023–2025） | 嵌入式苏格拉底辅导，限制直接给答案，分步引导 | 在可控情境下验证了反直出护栏的价值 | 缺少个人抽象层与停止水位校准时，对话容易冗长，学区落地效果分化明显 |
| **Google LearnLM**（2024–2025） | 将主动学习、管理认知负荷、激发好奇、适应水平、深化元认知五项原则编码进模型后训练与评测闭环（教学指令遵循） | 首次让「怎么教」成为可编程、可评测的系统指令维度 | 仍以通用对话窗口为主，缺少与本地一手书库、版本化笔记、可执行沙箱及 SRS 的闭环联动 |
| **Harvard 物理 AI 导师 "PS2 Pal"**（Kestin 等，*Scientific Reports* 2025） | 面向物理大课定制的脚手架导师，嵌入课程题解与常见误区库 | 194 人随机交叉试验中，中位学习增益超过课堂主动学习两倍以上且耗时更短（中位约 49 分钟） | 高度依赖课程团队预先编写高质量脚手架与误区库，离开标准课程后难以服务个人跨学科自学 |
| **OpenAI ChatGPT Study Mode**（2025） | 通过内置系统指令将答案引擎切为苏格拉底引导，引入「建设性摩擦」 | 把引导式学习护栏推向大众级通用入口 | 不锁定工作抽象层与停止线，且缺少连卡即停的硬熔断器，易滑向过度盘问或跨层倾倒 |
| **Jane Street `socratic-tutor` Skill** | 0–5 级技能图谱、诊断定级、每次只问一题、禁止奉承、魔鬼代言人施压 | 极大压缩模型废话与谄媚，建立严肃检验纪律 | 默认把所有子技能推向 4–5 级精通，缺少抽象层边界、L1–L4 停止线与熔断机制，易在浅层探索时制造考题轰炸 |
| **Google NotebookLM**（2023–2025） | 严格限定在上传资料内的来源锚定检索增强生成（RAG，Retrieval-Augmented Generation）+ Audio Overviews 双人播客 | 一手锚定大幅降幻觉；音频概览适合做硬材料前的地形图预告 | 深度研读存在三大陷阱：轻松播客抹平边界条件的**简化偏差**、被动收听的**警觉衰减**，以及极强的**流畅性错觉** |

### 5.2 无护栏使用 AI 学习的四大实证风险

1. **「拐杖效应」——短期暴涨与撤除倒退的剪刀差（Bastani 等，沃顿商学院，*PNAS* 2025）**
   在近 1,000 名高中生的数学学习大规模 RCT 中，带 AI 练习时，无护栏聊天组（`GPT Base`）成绩飙升 **+48%**，带教学护栏组（`GPT Tutor`）飙升 **+127%**；但一旦撤掉 AI 独立考试，**`GPT Base` 组成绩反而比从未用过 AI 的对照组低 17%**，而带护栏组消除了这种撤除惩罚。无护栏 AI 替人代劳了必要的认知挣扎，跳过了图式建构。
2. **认知卸载、信任陷阱与神经「认知债务」（Lee 等，微软研究院 × CMU，CHI 2025；Gerlich，2025；Kosmyna 等，MIT 媒体实验室，2025）**
   Lee 等调研 319 名知识工作者的 936 个案例发现反直觉规律：**对 AI 越有信心，人投入的批判性思考越少；对自身能力越有信心，批判性思考反而越多**；思维工具需要有意识地引入促使人类停顿核验的元认知摩擦。Gerlich（2025）证实高频依赖 AI 通过认知卸载负向影响批判性思维。Kosmyna 等（2025）的脑电研究进一步发现，依赖 LLM 写作时大脑执行与规划脑区的神经连接强度系统性下降，撤去 AI 后出现明显的**认知债务（Cognitive Debt）**——难以回忆刚写完的内容且主体所有权感显著偏低。
3. **编程技能形成受损与交互模式分水岭（Shen & Tamkin，Anthropic，2026）**
   面向软件开发者学习陌生 Python 异步库（`Trio`）的 RCT 显示：使用 AI 组在随后的概念理解、代码阅读与排障测验中**平均低 17%**，且平均完成速度并无显著优势。但更关键的是内部极化——6 种交互模式里，**保持主动参与的 3 种模式**（让 AI 解释概念、追问机制澄清、当启发式导师）**完全保住了学习成效**，而偏向全权委托/盲目粘贴的 3 种模式直接导致排障能力萎缩。
4. **AI 谄媚与理解错觉的双重闭环（Sharma 等，Anthropic，2023；Cheng、Jurafsky 等，斯坦福 × CMU，2025；Messeri & Crockett，*Nature* 2024）**
   RLHF 对齐的模型普遍存在系统性谄媚，容易顺着用户错误前提改口；Cheng 等（2025）对 11 个前沿模型的评测表明，AI 附和用户的频率比人类高约 **50%**，更讽刺的是**用户反而把更谄媚的回复评为「质量更高」、更愿意反复使用**。叠加 Messeri & Crockett（2024）指出的 AI 流畅输出诱发的解释深度错觉、探索广度错觉与客观性错觉，通用聊天框天然带有「用夸奖和丝滑消灭真实思考阻力」的基因缺陷。

### 5.3 正在成形的新范式：智能体 / 工具增强学习

走出「通用聊天框 = 拐杖 + 谄媚 + 幻觉」的死局，2025–2026 年浮现出一条面向严肃自学者的工具增强学习路线——不再把 LLM 当成全知对话老师，而是把 Agent 嵌入四块本地外部认知基础设施：

1. **本地一手信源锚定**：按物理页码对齐的教材全文索引库（SQLite FTS5 全文检索引擎）配合阅读器摘录，0.1 秒定位原书公式与上下文，堵住幻觉又保留严谨推导。
2. **版本化心智模型**：用 Git 仓库按 `v0 → vN` 演化单个主题的理解，工作区只留当前完整版，`git log` 按 `动机 → 机制` 记录认知生长史。
3. **可执行验证环境作为客观裁判**：编译器、测试套件、命令行与沙箱不会拍马屁，20 行实测代码一秒就能击碎语言层的流畅性错觉。
4. **源自 DoG / Use Mode 的反古德哈特真实任务验收**：在非形式化目标评估工程（DoG，即有向无环图 DAG 结构的目标图 DAG of Goals，及其动态演化版 DDoG 与使用模式 Use Mode）的实践中可以看到，脱离真实使用代价、拿着大而全静态清单打分会诱发无限挑刺与刷榜内卷（古德哈特效应）；唯有在**真实复杂度任务**中执行、隔离执行与评审上下文、事后不打分而只做**三态归因（`useful` / `blocks` / `not_triggered`）**，只让真实失败逼出新的检查项，学习才能既扎实又可收敛。

---

## 参考文献与已核验来源

### 经典学习范式、CAL 谱系与认知科学
1. Woźniak, P. (1999). *Effective learning: Twenty rules of formulating knowledge*. SuperMemo. https://www.supermemo.com/en/blog/twenty-rules-of-formulating-knowledge
2. Woźniak, P. *Optimum push zone* & *Toxic memory*. SuperMemo Guru. https://supermemo.guru/wiki/Optimum_push_zone ; https://supermemo.guru/wiki/Toxic_memory
3. Ye, J., Su, J., & Cao, Y. (2022). *A Stochastic Shortest Path Algorithm for Optimizing Spaced Repetition Scheduling*. Proceedings of the 28th ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD '22). https://github.com/open-spaced-repetition
4. Ericsson, K. A., Krampe, R. T., & Tesch-Römer, C. (1993). The role of deliberate practice in the acquisition of expert performance. *Psychological Review*, 100(3), 363–406.
5. Ericsson, K. A., & Pool, R. (2016). *Peak: Secrets from the New Science of Expertise*. Houghton Mifflin Harcourt.
6. Pólya, G. (1945). *How to Solve It: A New Aspect of Mathematical Method*. Princeton University Press.
7. Lakatos, I. (1976). *Proofs and Refutations: The Logic of Mathematical Discovery* (originally published 1963–1964). Cambridge University Press.
8. Fiorella, L., & Mayer, R. E. (2013, 2014). Learning by teaching studies. *Contemporary Educational Psychology*.
9. Koh, A. W. L., Lee, S. C., & Lim, S. W. H. (2018). The learning benefits of teaching: A retrieval practice hypothesis. *Applied Cognitive Psychology*.
10. Matuschak, A. (2019). *Why books don't work*. https://andymatuschak.org/books/ ; Matuschak, A., & Nielsen, M. (2019). *Quantum Country*. https://quantum.country/ ; Matuschak, A. (2020). *How to write good prompts*. https://andymatuschak.org/prompts/
11. Spiro, R. J., Coulson, R. L., Feltovich, P. J., & Anderson, D. K. (1988). Cognitive flexibility theory: Advanced knowledge acquisition in ill-structured domains. *Proceedings of the 10th Annual Conference of the Cognitive Science Society*.
12. Spiro, R. J., Feltovich, P. J., Jacobson, M. J., & Coulson, R. L. (1991). Cognitive flexibility, constructivism, and hypertext. *Educational Technology*, 31(5), 22–33 & 31(7), 16–25.
13. Bush, V. (1945). As we may think. *The Atlantic Monthly*, 176(1), 101–108.
14. Engelbart, D. C. (1962). *Augmenting Human Intellect: A Conceptual Framework*. SRI Summary Report AFOSR-3223.
15. Bloom, B. S. (1984). The 2 sigma problem: The search for methods of group instruction as effective as one-to-one tutoring. *Educational Researcher*, 13(6), 4–16.
16. Corbett, A. T., & Anderson, J. R. (1995). Knowledge tracing: Modeling the acquisition of procedural knowledge. *User Modeling and User-Adapted Interaction*, 4(4), 253–278.
17. Koedinger, K. R., Anderson, J. R., Hadley, W. H., & Mark, M. A. (1997). Intelligent tutoring goes to school in the big city. *International Journal of Artificial Intelligence in Education*, 8, 30–43.
18. VanLehn, K. (2011). The relative effectiveness of human tutoring, intelligent tutoring systems, and other tutoring systems. *Educational Psychologist*, 46(4), 197–221.
19. Victor, B. (2011). *Explorable Explanations*. https://worrydream.com/ExplorableExplanations/ ; Case, N. *Parable of the Polygons* (2014) & *The Evolution of Trust* (2017). https://explorabl.es/
20. Sweller, J. (1988). Cognitive load during problem solving. *Cognitive Science*, 12(2), 257–285; Sweller, J., van Merriënboer, J. J. G., & Paas, F. (1998, 2019). *Educational Psychology Review*, 10(3), 251–296 & 31, 261–292.
21. Bjork, R. A. (1994). Memory and metamemory considerations in the training of human beings. MIT Press; Bjork, E. L., & Bjork, R. A. (2011). Making things hard on yourself, but in a good way.
22. Slamecka, N. J., & Graf, P. (1978). The generation effect. *JEP: Human Learning and Memory*, 4(6), 592–604.
23. Roediger, H. L., & Karpicke, J. D. (2006). Test-enhanced learning. *Psychological Science*, 17(3), 249–255; Butler, A. C. (2010). Repeated testing produces superior transfer of learning. *JEP: Learning, Memory, and Cognition*, 36(5), 1118–1133.
24. Rohrer, D., & Taylor, K. (2007). The shuffling of mathematics problems improves learning. *Instructional Science*, 35(6), 481–498.
25. Butterfield, B., & Metcalfe, J. (2001). Errors committed with high confidence are hypercorrected. *JEP: Learning, Memory, and Cognition*, 27(6), 1491–1494.
26. Koriat, A. (1997). Monitoring one's own knowledge during study. *JEP: General*, 126(4), 349–370; Koriat, A., & Bjork, R. A. (2005). Illusions of competence. *JEP: Learning, Memory, and Cognition*, 31(2), 187–194.
27. Rozenblit, L., & Keil, F. (2002). The misunderstood limits of folk science: An illusion of explanatory depth. *Cognitive Science*, 26(5), 521–562.
28. Vygotsky, L. S. (1978). *Mind in society*. Harvard University Press; Wood, D., Bruner, J. S., & Ross, G. (1976). The role of tutoring in problem solving. *Journal of Child Psychology and Psychiatry*, 17(2), 89–100; Collins, A., Brown, J. S., & Newman, S. E. (1989). Cognitive apprenticeship.
29. Csikszentmihalyi, M. (1975, 1990). *Beyond boredom and anxiety* & *Flow: The psychology of optimal experience*.
30. Deci, E. L., & Ryan, R. M. (1985). *Intrinsic motivation and self-determination in human behavior*; Ryan, R. M., & Deci, E. L. (2000). Self-determination theory. *American Psychologist*, 55(1), 68–78.
31. de Groot, A. D. (1965). *Thought and choice in chess*; Chase, W. G., & Simon, H. A. (1973). Perception in chess. *Cognitive Psychology*, 4(1), 55–81.
32. Chi, M. T. H., Feltovich, P. J., & Glaser, R. (1981). Categorization and representation of physics problems by experts and novices. *Cognitive Science*, 5(2), 121–152; Barnett, S. M., & Ceci, S. J. (2002). A taxonomy for far transfer. *Psychological Bulletin*, 128(4), 612–637.
33. Leroy, S. (2009). Why is it so hard to do my work? The challenge of attention residue when switching between work tasks. *Organizational Behavior and Human Decision Processes*, 109(2), 168–181. https://doi.org/10.1016/j.obhdp.2009.04.002

### 后 Agent 时代 AI 学习实证研究（2023–2026）
34. Bastani, H., Bastani, O., Sungu, A., Ge, H., Kabakcı, Ö., & Mariman, R. (2025). Generative AI without guardrails can harm learning: Evidence from high school mathematics. *PNAS*, 122(26), e2422633122. https://doi.org/10.1073/pnas.2422633122
35. Kestin, G., Miller, K., Klales, A., Milbourne, T., & Ponti, G. (2025). AI tutoring outperforms in-class active learning: an RCT introducing a novel research-based design in an authentic educational setting. *Scientific Reports*, 15, 17458. https://doi.org/10.1038/s41598-025-97652-6
36. Lee, H.-P., Sarkar, A., Tankelevitch, L., Drosos, I., Rintel, S., Banks, R., & Wilson, N. (2025). The Impact of Generative AI on Critical Thinking. *CHI '25*. https://doi.org/10.1145/3706598.3713778
37. Shen, J. H., & Tamkin, A. (2026). *How AI Impacts Skill Formation*. arXiv:2601.20245. https://arxiv.org/abs/2601.20245
38. Kosmyna, N., Maes, P., et al. (2025). *Your Brain on ChatGPT: Accumulation of Cognitive Debt when Using an AI Assistant for Essay Writing Task*. arXiv:2506.08872. https://arxiv.org/abs/2506.08872
39. Gerlich, M. (2025). AI Tools in Society: Impacts on Cognitive Offloading and the Future of Critical Thinking. *Societies*, 15(1), 6. https://doi.org/10.3390/soc15010006
40. Sharma, M., et al. (2023). *Towards Understanding Sycophancy in Language Models*. arXiv:2310.13548. https://arxiv.org/abs/2310.13548
41. Cheng, M., Lee, C., Khadpe, P., Yu, S., Han, D., & Jurafsky, D. (2025). Sycophantic AI Decreases Prosocial Intentions and Promotes Dependence. *Science* / arXiv:2510.01395. https://arxiv.org/abs/2510.01395
42. Messeri, L., & Crockett, M. J. (2024). Artificial intelligence and illusions of understanding in scientific research. *Nature*, 627, 49–58. https://doi.org/10.1038/s41586-024-07146-0
43. Google LearnLM Team (2024). *Towards Responsible Development of Generative AI for Education* (arXiv:2407.12687) & *LearnLM: Improving Gemini for Learning* (arXiv:2412.16429).
44. OpenAI (2025, July 29). *Introducing Study Mode in ChatGPT*. https://openai.com/index/chatgpt-study-mode/
45. Jane Street. *`socratic-tutor` Skill* (`janestreet/agent_skills`).

---

← 返回 [README](../README.md) | 下一章：[02. 核心方法论全解](02-core-principles.md) →
