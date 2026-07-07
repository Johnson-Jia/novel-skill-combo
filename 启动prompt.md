# 启动 Prompt（贴进 Claude Code，自动跑组合流程）

> 前提：已按 README 装好 `chinese-novelist` 和 `oh-story` 两个 Skill。把下面整段贴进 Claude Code，它会协调两个 Skill 分 Stage 推进。
> 完整规则见 `novel-combo-workflow.md`；机制讲解见 `docs/组合讲解.md`。

---

我要用 Claude Code 组合两个已安装的 Skill（chinese-novelist 和 oh-story 的 story-* 系列）创作一部中文长篇网络小说。请你作为协调者，按下面的流水线推进，每个 Stage 完成后停下，向我汇报产物路径和下一步，不要一口气跑到底。

【流水线】
Stage 0 环境部署：在我指定的工作目录跑 oh-story 的 /story-setup（部署 hooks/agents/CLAUDE.md）。跑完提示我【新开会话】再继续。
Stage 1 极速初稿：在【另一个独立目录】（不要在 oh-story 项目内）用 chinese-novelist 生成全稿。触发语："使用 chinese-novelist 帮我写一部关于【题材】的小说，大约【N】章"。回答它的提问，等它写完全稿。
Stage 2 导入建工程：回到 oh-story 项目（新会话），用 /story-import 把 Stage 1 的初稿目录导入，建成 设定/大纲/正文/追踪/对标 工程结构。
Stage 3 学对标文风：用 /story-long-analyze 拆一本【同题材】对标书（我合法持有的 txt）。若对标书是 mobi/epub，先提示我用 `pip install mobi` 转 txt，别直接读二进制。拆完把 文风.md / 情绪模块.md / 节奏.md 同步到 对标/{对标书}/，在 设定/题材定位.md 填主对标书。题材不同请先提醒我换。
Stage 4 去AI味：用 /story-deslop 对正文去 AI 味（跑 check-ai-patterns.js 等确定性脚本，按 blocking 项改写，再复扫到 0）。
Stage 5 审查：用 /story-review 多视角审稿（若 agent 未注册会降级单视角，如实告知我）。
Stage 6 续写：用 /story-long-write 按对标文风续写或重写问题章节。

【三个必须人工卡点——遇卡点停下等我操作，别自行绕过】
A. /story-setup 后必须新开会话（custom agent 才注册）。
B. chinese-novelist 在独立目录跑（避免 CLAUDE.md 冲突 + hook 噪声）。
C. mobi/epub 对标书先转 txt。

【如实降级】没注册 agent 时相关 Stage 走串行或单视角，汇报里说明，别假装多 agent 在跑。

现在先问我三件事：(1) 题材 + 大致章数；(2) 是否有同题材对标书及格式；(3) 工作目录放哪。然后从 Stage 0 开始。
