# Novel Skill Combo · 中文小说双 Skill 组合方案

> 让「极速初稿」和「工程化精修」两个独立开源 Claude Code Skill 流水线协作，从零到精修成稿。

中文小说创作里两个最强的开源 Skill 各管一头：[chinese-novelist](https://github.com/PenglongHuang/chinese-novelist-skill) 极速出整本初稿，[oh-story-claudecode](https://github.com/worldwonderer/oh-story-claudecode) 工程化精修。**本项目不是新 Skill，而是一份调度规范 + 启动器**——用 oh-story 自带的 `/story-import` 做桥梁，把两个 Skill 串成一条流水线。

---

## 它解决什么问题（为什么整合两个 Skill）

**chinese-novelist 单用的缺口**：答几个问题就能极速出一整本初稿，但产物是一堆扁平的分章 md——没有工程结构（设定/追踪/对标），初稿 AI 味重，长篇连贯性靠 prompt 软约束（40+ 章易崩）。**能写，但没法精修。**

**oh-story 单用的缺口**：工程化最强（拆文→学文风、确定性去 AI 味、多视角审查、一致性追踪、对标续写），但从零起步要自己搭骨架，不擅长一键出全稿。**能精修，但从零写慢。**

**缺口重叠处就是组合的价值**：chinese-novelist 的初稿进不了 oh-story 的精修流（格式不通），oh-story 想从零写要手搭骨架。本项目的核心发现是——**oh-story 自带的 `/story-import` 命令，正好能把 chinese-novelist 的扁初稿翻译成工程结构**，两个 Skill 就这么接上了。

结果：极速（chinese-novelist 出初稿）+ 精修（oh-story 工程化）闭环，1+1 > 2。实测一份 28 文件的 demo 跑通全流程（见 `实测验证/`）。

---

## 什么时候不需要这个项目（单用就够）

本组合不是万能的。以下场景**单用一个 Skill 更合适**：

| 场景 | 该怎么做 | 原因 |
|---|---|---|
| 只想速成一版初稿看看效果 | 单用 chinese-novelist | 不需要工程化精修，组合是多余开销 |
| 已有手稿/半成品，想续写或精修 | 单用 oh-story（`/story-import` 直接喂你的手稿） | 不需要 chinese-novelist 生成初稿 |
| 写短篇（< 3 万字） | 单用 oh-story 的 `story-short-*` | chinese-novelist 字数硬阈值 3000/章，不适配短篇 |
| 严肃长篇 + 剧情一致性优先 | 单用 oh-story（或借鉴 [story-skills](https://github.com/danjdewhurst/story-skills) 的连续性引擎思路） | 本组合偏网文/类型小说，严肃纯文学不适配 |
| 只想学某本书的文风 | 单用 oh-story 的 `/story-long-analyze` | 不需要初稿生成 |

---

## 什么时候该用这个项目

**甜点区**：从零开始 + 要"极速初稿 + 精修闭环" + 写中长篇（≥ 10 章 / ≥ 3 万字）中文网文/类型小说。

如果你的需求是"我没写过小说，想快速出一整本，然后再把它改好"——这个组合就是为你做的。

---

## 前置依赖

### 环境自检（先确认装好）

| 依赖 | 用途 | 必需 |
|---|---|---|
| Claude Code | 主要运行环境 | ✅ 必需 |
| Node.js ≥ 22 | skills CLI + oh-story 渲染 | ✅ 必需 |
| Python 3 | chinese-novelist 字数校验；mobi 对标书转 txt | ✅ 必需 |
| Anthropic 三档模型（Opus/Sonnet/Haiku） | oh-story 多 agent 分层 | ✅ 必需（Claude Code 默认即满足） |
| FFmpeg、edge-tts | oh-story 音频相关 | ⬜ 可选（不影响写作流程） |

### 两个前置 Skill

本组合调度两个独立开源 Skill，需先分别安装：

```bash
# 1. chinese-novelist（极速初稿）
npx skills add PenglongHuang/chinese-novelist-skill

# 2. oh-story（工程化精修）
npx skills add worldwonderer/oh-story-claudecode
```

装到 `~/.claude/skills/`，名称不冲突，各自原项目归原作者维护，本组合不修改它们。

另外：Stage 3 学文风需要一本你**合法持有**的同题材对标书（txt/mobi/epub），自备。

---

## 快速开始（Claude Code）

> 主要支持 **Claude Code**。Codex 见末尾「Codex 支持实验性」。

1. **另建写作工作区，别在 clone 的项目里跑**。clone 下来的 `novel-skill-combo` 是规范库（只读 + 拷启动 prompt），写作要另建空目录：
   ```bash
   mkdir 我的小说 && cd 我的小说
   ```
2. 按上面「前置依赖」装好两个 Skill、确认环境自检通过。
3. 在工作区目录启动 Claude Code：
   ```bash
   claude
   ```
4. 用编辑器打开 clone 下来的 `novel-skill-combo/启动prompt.md`，**复制全部内容**，粘进 Claude Code 对话框发送。
5. 按它引导从 Stage 0 推进。三个必须人工卡点（setup 后新开会话 / chinese-novelist 独立目录 / mobi 对标书先转 txt）**到点时启动 prompt 会逐步告诉你具体怎么操作**，不用提前记。

启动 prompt 是**自包含的**——它分 Stage 推进，每 Stage 完成停下汇报。规范细节见 `novel-combo-workflow.md`。

**成稿在哪**：跑完后你的小说在 `{书名}/正文/第NN章_*.md`（每章一个文件）；设定 / 大纲 / 追踪 / 对标在同级目录。

**要多久 / 多少钱**：Stage 1 出初稿几分钟到十几分钟（视章数）；全流程 Stage 0–6 视章数几十分钟到几小时。成本就是 Claude Code 的 API 用量或订阅额度，长篇比短篇多。

**出错怎么办**：先查 `novel-combo-workflow.md` 第 7 节「异常处理」（常见现象 / 原因 / 处理表），还卡就提 issue。

---

## 它怎么工作

```
chinese-novelist 出初稿  →  /story-import 建工程  →  /story-long-analyze 学对标文风
  （极速，独立目录）          （桥梁：扁初稿→工程结构）    （同题材对标书，合法持有）
                                                             ↓
/story-deslop 去 AI 味  ←  /story-review 审查  ←  /story-long-write 按文风续写
```

核心齿轮是 `/story-import`：把 chinese-novelist 的扁平分章 md，翻译成 oh-story 能精修的 `设定/大纲/正文/追踪/对标/` 工程结构。**两个 Skill 不直接对话，靠目录接力。**

详见 `novel-combo-workflow.md`。

---

## 示例

`examples/凌晨三点的便利店/` 是一份原创微缩 demo（3 章都市悬疑），完整跑过 Stage 0–6，含工程结构 + 审查报告 + 续写第 4 章。可照着看各 Stage 产物长什么样。

---

## 实测验证

`实测验证/` 下两份报告记录 Stage 0–6 全流程实测，含两次翻车纠错（R1 hook 行为、mobi 解析）和题材错配发现。关键数字：28 个产物文件、第 4 章 8 处 blocking AI 味、《神墓》767 章 / 277 万字提取（对标书由用户自备，仓库不含原文）。

---

## 合规与版权

- **不提供任何版权小说**：本仓库不含任何受版权保护的小说原文或其衍生拆解产物。`examples/` 只有原创 demo。
- **对标书用户自备**：Stage 3 学文风需要一本你**合法持有**的同题材对标书（txt/mobi/epub），仓库不提供也不引导获取。mobi/epub 用 `pip install mobi` 转 txt。
- **CDP 抓榜合规灰度**：oh-story 自带的 `/story-long-scan` 抓起点/番茄/晋江榜单属灰色地带，本组合默认走"导入合法持有文本"路径，不依赖抓榜。

---

## 局限

- 题材偏中文网文/类型小说，不适配严肃纯文学。
- oh-story 的多 agent 强依赖 Anthropic 三档模型（Opus/Sonnet/Haiku），用国产模型质量梯度会失配。
- 两个前置 Skill 均社区/个人维护，版本迭代可能破坏衔接契约，以实际 SKILL.md 为准。

---

## Codex 支持实验性

本组合**主要面向 Claude Code**。Codex CLI 上**不保证**跑通：

- **oh-story 单用**：可能可行（oh-story 声明支持 Codex，自带 `generate-codex-agents.py` 适配）。
- **chinese-novelist**：它的 SKILL.md 用了 Claude Code 特有 API（`AskUserQuestion`、子 Agent 派生、`TeamCreate`），Codex 无等价物，**Stage 1（极速初稿）可能跑不起来**。
- **启动 prompt**：用 `/story-setup` 等 Claude Code slash 命令，Codex 命令体系不同，需改写。
- **组合流程整体**：未在 Codex 实测验证。

结论：Codex 上组合流程不保证；想只用 oh-story 做工程化精修可以试。欢迎在 issue 反馈 Codex 实跑结果，帮助明确边界。

---

## 贡献

欢迎提 issue / PR：补充实测案例、适配新版 Skill、改进规范。见 `CONTRIBUTING.md`。

## 许可

MIT（见 `LICENSE`）。两个前置 Skill 各自归原作者许可，本组合仅提供调度规范。
