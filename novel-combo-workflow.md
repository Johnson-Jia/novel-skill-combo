# 小说双 Skill 组合工作流规范
## `oh-story-claudecode`（工程化精修） × `chinese-novelist-skill`（极速初稿）

> 本文档是写给 AI（Claude Code 等）直接执行的组合规范。读到本文件时，按其中规则协调两个 skill 的调用、目录与产物衔接。所有命令、路径、文件名均依据两个 skill 的实际 SKILL.md，非臆测。

---

## 0. 组合定位（为什么是这两个）

| 维度 | chinese-novelist-skill | oh-story-claudecode |
|---|---|---|
| 强项 | 从零到全稿的**自动化初稿生成**（答问题→大纲→逐章正文）、子 Agent 并行写长篇、中文方法论深 | **工程化精修**：拆文→文风闭环、确定性去 AI 味、多视角审查、一致性追踪 |
| 弱项 | 长篇连贯性靠 prompt 软约束、无工程结构、初稿 AI 味重、题材偏爽文 | 从零起步慢、部署重、不擅长"一键生成全稿" |

**互补逻辑**：chinese-novelist 负责"快速出一整本初稿"，oh-story 负责"把初稿工程化 + 学对标文风 + 去 AI 味 + 审查 + 续写"。两者**流水线串联，绝不同会话并行**。

---

## 1. 前置条件

- 两个 skill 均已安装到 `~/.claude/skills/`（`chinese-novelist/` 与 `story-*` 系列共存，名称不冲突）。
- **模型**：oh-story 的 7 个 agent 强依赖三档模型分层——`story-architect`=Opus，`narrative-writer`/`character-designer`/`story-researcher`=Sonnet，`consistency-checker`/`story-explorer`/`chapter-extractor`=Haiku。用国产模型时质量梯度会失配，需手动配。chinese-novelist 不挑模型。
- **Python 3**：chinese-novelist 的字数校验脚本 `check_chapter_wordcount.py` 需要（无 Python 时写作不阻塞，但字数校验失败）。

---

## 2. 规则（R1 软建议；R2–R5 硬冲突，必须遵守）

**R1｜建议 chinese-novelist 在独立目录跑（软建议，非硬冲突）。**
原因（2026-07-07 实测修正）：曾以为 oh-story 的 `guard-outline-before-prose.sh` 会阻断 chinese-novelist 写正文——实测读 hook 全文（141 行）发现**不成立**：该 hook 只拦"父目录名为「正文」且首次创建且缺细纲"的文件，而 chinese-novelist 产物父目录是「时间戳-书名」，hook 静默放行（28 文件 demo 已验证）。独立目录的真正价值是：① **CLAUDE.md 冲突隔离**——/story-setup 会合并项目 CLAUDE.md，可能干扰 chinese-novelist 指令；② **规避 PostToolUse hook 噪声**——`check-prose-after-write.sh` 等对非 oh-story 格式正文会报警告（不阻断，但污染反馈）；③ **产物隔离**——避免 `chinese-novelist/` 与 `{书名}/设定/...` 两套结构混在同一项目根。非强制，推荐遵守。

**R2｜oh-story 部署后必须新开会话。**
`/story-setup` 部署的 custom agent（`.claude/agents/*.md`）只在**新会话**才注册为 `subagent_type`。同会话直接调 `story-review` 等会降级为 solo，失去多视角能力。

**R3｜不在同一会话同时触发两个 skill 的写作循环。**
chinese-novelist 是"一气呵成全稿"的自驱会话；oh-story 是"人机协同分阶段确认"的会话。切换 skill 时开新会话。

**R4｜chinese-novelist 的 `00-人物档案.md`/`01-大纲.md` 不会被 oh-story 直接迁移。**
`/story-import` 是**从正文反推**角色/大纲/追踪，不读 chinese-novelist 的档案文件。这些档案只服务 chinese-novelist 自身。若想保留其中设定，导入后手动合并到 `{书名}/设定/`。

**R5｜题材预期对齐。** 两者都偏网文/类型小说（悬疑/言情/奇幻/科幻/历史/都市）。严肃纯文学、短篇集、散文不在适用范围，不要强行组合。

---

## 3. 目录布局（推荐）

```
写作工作区/
├── 我的小说/                  ← oh-story 项目（跑过 /story-setup，含 hooks+agents）
│   ├── 设定/ 大纲/ 正文/ 追踪/ 对标/ 参考资料/   ← /story-import 产出
│   ├── .claude/agents/...     ← /story-setup 部署
│   └── .active-book
└── 初稿工坊/                  ← chinese-novelist 独立目录（无 hook，独立会话）
    └── chinese-novelist/{时间戳}-{书名}/
        ├── 00-人物档案.md
        ├── 01-大纲.md
        ├── 02-写作计划.json
        └── 第NN章-*.md        ← 分章正文
```

---

## 4. 主流水线（6 个 Stage，按序执行）

### Stage 0｜环境部署（仅一次）
- 在 `写作工作区/我的小说/` 开一个新会话。
- 触发：`/story-setup`（或 `/准备写书`）。
- 完成后**关闭会话**（满足 R2）。
- **Stage 0 与 Stage 1 相互独立、可任意顺序**——Stage 1（chinese-novelist 出初稿）在独立的「初稿工坊」目录跑，不依赖本 Stage。两者都做完后，新开一个会话进入 Stage 2。
- 产物：`hooks/`、`.claude/agents/*.md`、`CLAUDE.md` 合并、`.story-deployed` 标记。

### Stage 1｜极速初稿（chinese-novelist，独立目录 + 独立会话）
- 切到 `写作工作区/初稿工坊/`，新开会话（遵循 R1 软建议、R3）。
- 触发（自然语言）：
  > 使用 chinese-novelist 帮我写一部关于【题材：校园恐怖悬疑】的小说，大约【20】章。
- Phase 1 回答 3–8 个递进问题（题材/主角/冲突/世界观/视角/主题/读者/章数；可"跳过/随机/默认"加速）。
- Phase 2 确认 `01-大纲.md` + `00-人物档案.md` + `02-写作计划.json`。
- **第 2.5 步选写作模式**：
  - `serial` 逐章串行（稳，慢）
  - `subagent-parallel` 子 Agent 并行（快，长篇推荐）
  - `agent-teams` 多 Agent 协作（实验性）
- Phase 3–4 自动写完全稿并校验（无需确认）。
- 产物：`初稿工坊/chinese-novelist/{时间戳}-{书名}/第NN章-*.md` 全稿。

### Stage 2｜桥接导入（oh-story `/story-import`）
- 切回 `写作工作区/我的小说/`（已部署、新会话）。
- 触发：`/story-import`，提供 Stage 1 产物路径。两种喂法都行：
  - **目录模式**（推荐）：给 `初稿工坊/chinese-novelist/{时间戳}-{书名}/`，story-import 按文件名排序合并、按"第X章"切分。
  - **单文件模式**：先把正文章节按序合并成一个 `初稿全文.md` 再喂（章节标题保持"第X章"格式，便于切分）。
- 意图选择：**「做成可续写的写作工程」**（不要选"仅拆文库"）。
- 篇幅判定：长篇（≥ 3 万字，约 chinese-novelist 默认 10 章 × 3000 字）走长篇路径；短篇（< 3 万字）走短篇路径（story-short-*）。精确阈值以 story-import 的 `references/length-routing.md` 实测为准。
- 内部行为：story-import 会跑 `/story-long-analyze` 完整管道（Stage 0–6），把初稿当"半成品/完本"拆解，产出 `拆文库/{书名}/`（含 `文风.md`、`剧情/情绪模块.md`、`剧情/节奏.md`），再迁移为 `{书名}/设定/大纲/正文/追踪/对标/` 工程结构。
- 产物：完整写作工程 + `.active-book` 指向本书 + 导入报告（含待补充项清单）。

### Stage 3｜对标文风学习（可选，但强推——这是"文笔"的核心）
> chinese-novelist 初稿文风是泛化的；要贴近某爆款，需单独学对标。

- 仍在 `我的小说/` 会话。
- 触发：`/story-long-analyze`，提供一本**对标爆款**的原文路径（用户合法持有的文本）。
- 用「**完整拆解、一次跑完、不要停下询问**」模式驱动，让它跑完 Stage 0–6。
- 产物：`拆文库/{对标书名}/文风.md` + `剧情/情绪模块.md` + `剧情/节奏.md`。
- 同步到项目：把上述产物复制到 `我的小说/对标/{对标书名}/`（story-import 的对标同步逻辑可参考；手动 cp 也可）。
- 在 `设定/题材定位.md` 的 `主对标书` 字段填这本对标书名。
- 效果：后续 `/story-long-write` 日更会按 canonical read order 召回对标文风、情绪模块、节奏。

**Stage 3 注意事项（实测补充 2026-07-07）**：
1. **对标书格式预处理**：analyze 管道只吃纯文本（按"第X章"切分）。对标书是 mobi/epub 时必须先转 txt——无 calibre 可 `pip install mobi`（走代理）后用 `mobi.extract()` 提取；手写 PalmDOC 解析器易因 EXTH flag 字段不可靠而出错，不推荐。
2. **长篇必须截取**：>200 章的对标书单会话拆不完（story-long-analyze 文档自述）。建议拆"黄金三章深度 + 抽样若干章 + 整体文风"或分多轮会话；整本拆解用 chapter-extractor 并行需 `/story-setup` 后新开会话。
3. **对标须同题材**：文风/词汇/世界观层不可跨题材套用（如玄幻文风套都市悬疑会破坏写实质感）。只有"章尾钩子结构""金句锚定情绪""悬念递进"等**结构技法**可跨题材迁移。题材错配时，`设定/题材定位.md` 应明确标注警告，写作召回时只取结构层、不取词汇层。

### Stage 4｜去 AI 味精修（oh-story `/story-deslop`）
- 触发：`/story-deslop`（或 `/去AI味`、「这篇太 AI 了」）。
- 目标：`正文/第NN章_*.md`（chinese-novelist 初稿 AI 味通常较重，这步价值最大）。
- 机制：检测并清除 AI 写作痕迹（翻转句式/破折号/碎句号/四字成语堆砌/"不是X而是Y"句式等），并由确定性脚本 `check-ai-patterns.js`、`check-degeneration.js`、`normalize-punctuation.js` 做模型无关兜底。
- 逐章或批量均可。

### Stage 5｜多视角审查（oh-story `/story-review`）
- 触发：`/story-review`（或 `/审查`）。
- 机制：4 个 agent 多视角审稿 + 起点番茄知乎 rubric 评分 + 毒点排查。产出审查报告与具体重写指令。
- 产物：问题清单（设定漏洞、节奏拖沓、人物 OOC、毒点等）。

### Stage 6｜续写 / 重写（oh-story `/story-long-write`）
- 触发：`/story-long-write` + "日更"（接着初稿续写后续章节）或"重写第N章"（针对 Stage 5 报告的问题章节）。
- 写前会读取 `追踪/角色状态.md`、`对标/{书名}/文风.md`、`对标/{书名}/剧情/情绪模块.md` 等，保证连贯 + 贴文风。
- 注：guard-outline hook 会要求先有细纲——`story-import` 已生成 `大纲/细纲_第NN章.md`，续写可顺；新章节会自动补细纲。

---

## 5. 产物映射表（chinese-novelist → oh-story 工程结构）

| chinese-novelist 产物 | oh-story 工程去向 | 迁移方式 |
|---|---|---|
| `第NN章-标题.md`（分章正文） | `{书名}/正文/第NNN章_章名.md` | story-import 正文标准化（补零、统一命名） |
| `00-人物档案.md` | `{书名}/设定/角色/{角色名}.md` | story-import **从正文反推**重建，不直接读档案（如需保留，手动合并，见 R4） |
| `01-大纲.md` | `{书名}/大纲/大纲.md` + `卷纲_*.md` + `细纲_*.md` | story-import 从剧情/摘要反推 |
| `02-写作计划.json` | 不迁移 | 仅 chinese-novelist 内部状态用 |
| （无） | `{书名}/追踪/{伏笔,时间线,角色状态,上下文}.md` | story-import 反推生成（oh-story 独有，补 chinese-novelist 短板） |
| （无） | `{书名}/对标/{书名}/文风.md` 等 | Stage 3 单独学对标后同步（oh-story 独有） |

---

## 6. 三种典型用法（按需选路径）

**用法 A｜全流程（初稿→精修）**：Stage 0→1→2→3→4→5→6。适合"从零做一本精修过的网文"。

**用法 B｜只工程化已有手稿**：跳过 Stage 1，把已有小说文本直接喂 Stage 2 的 `/story-import`，再走 3→4→5→6。适合"我手上已有半成品/完本，想建工程续写或精修"。

**用法 C｜只要极速初稿**：只跑 Stage 1（chinese-novelist 单用），不进 oh-story。适合"先快速要一版全稿看看效果"。

**用法 D｜只要去 AI 味 / 审查**：把任意来源的正文丢进 oh-story 项目，单跑 Stage 4 或 5。

---

## 7. 异常处理

| 现象 | 原因 | 处理 |
|---|---|---|
| chinese-novelist 与 oh-story 指令互相干扰 / PostToolUse hook 对初稿正文频发警告 | 两 skill 在同项目根混用（R1） | 移到独立目录重跑 chinese-novelist；干扰严重时临时禁用 oh-story 的 PostToolUse hook（注：`guard-outline-before-prose.sh` 实测**不会**拦截 chinese-novelist，原"写正文被拦截"异常不成立） |
| `/story-review` 只有一个视角、没有多 agent | agent 未注册（违反 R2） | `/story-setup` 后**新开会话**再调 |
| 章节字数不达标被反复重写 | chinese-novelist 字数硬阈值 3000–5000 | 接受扩写；或写短篇集时改用 oh-story 的短篇流程 |
| `/story-import` 提示缺 `剧情/节奏.md` 或 `情绪模块.md` | 拆解管道未跑全 Stage 3 | 重跑 `/story-long-analyze` Stage 3+ 补齐（v12 契约必备） |
| 续写时角色状态对不上 | `追踪/角色状态.md` 缺失或未对齐模板 | 检查 story-import 是否生成了该文件；手动补齐 |
| 文风召回 fail-fast | `对标/{书名}/文风.md` 缺失 | Stage 3 学对标后确认文件已同步到 `对标/` |

---

## 8. 启动咒语（AI 读到此段，若用户说"按组合方案开始"，直接从 Stage 0 执行）

```
用户要按"oh-story × chinese-novelist 组合方案"创作一部中文长篇网文。
请按 novel-combo-workflow.md 的 Stage 0→6 主流水线推进，遵守全部规则 R1–R5（R1 为软建议，R2–R5 为硬规则）：
1. 先确认工作区目录布局（oh-story 项目目录 + chinese-novelist 独立初稿目录）。
2. 若项目未部署，跑 /story-setup 后提醒我新开会话。
3. 在独立目录用 chinese-novelist 生成全稿初稿。
4. 用 /story-import 把初稿建成写作工程。
5. 询问我是否要学对标文风（Stage 3），若要，让我提供对标书原文路径。
6. 依次 /story-deslop → /story-review → /story-long-write 精修续写。
每完成一个 Stage 停下向我汇报产物路径与下一步选择，不要一口气跑完全程。
```

---

## 9. 边界与合规提醒

- **CDP 抓榜合规**：oh-story 的 `browser-cdp` 复用登录态抓起点/番茄/晋江榜单属灰色地带。组合方案默认走"导入合法持有的文本"路径（Stage 2/3），不依赖抓榜。若用 `/story-long-scan` 抓榜，自行承担合规责任。
- **题材边界**：组合方案面向中文网文/类型小说，不适用严肃纯文学。
- **维护风险**：两个仓库均为社区/个人维护（oh-story 2 人主力、chinese-novelist 个人项目），版本迭代可能破坏上述衔接契约，以实际 SKILL.md 为准。
