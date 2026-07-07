# 组合方案实测报告：oh-story × chinese-novelist

> 实测时间：2026-07-07。验证 `D:\AI-Agent\novel-combo-workflow.md` 的组合方案能否真实跑通。
> 核心约束：禁止虚幻构思——所有结论基于实读代码 + 真实落盘文件，不臆测。

## 0. 实测范围与限制（先交代清楚）

- **做了**：Stage 0（环境说明）→ Stage 1（chinese-novelist 生成 3 章微缩初稿）→ Stage 2（story-import 建工程），共落盘 28 个真实文件。
- **微缩**：初稿 3 章约 1440 字（非 chinese-novelist 的 3000–5000 字/章硬阈值），目的是验证管道衔接，非正式创作。
- **代表性子集**：拆解产物只落盘样本（章节摘要/深度拆解各只放第 1 章；追踪只放角色状态+上下文，伏笔/时间线省略），完整 story-import 会产出更多文件。
- **agent 降级**：本会话未跑 `/story-setup`，`chapter-extractor` 等 custom agent 未注册，Stage 2 按 story-import 文档明确的"agent 不可用→降级串行"执行，产物完整，仅速度差异。
- **Stage 3 未执行**：对标爆款学习需另选一本合法持有的同题材书，本次只做"自对标"（导入书自身）。

## 1. 衔接点逐项验证

| 衔接点 | 结论 | 依据 |
|---|---|---|
| ① chinese-novelist 产物格式正确 + 可被外部工具读取 | ✅ 成立 | `check_chapter_wordcount.py --all` 跑通，正确识别 3 章、中文计数正确（451/469/520）、输出 Phase 4 校验报告 |
| ② story-import 能吃 chinese-novelist 分章目录 | ✅ 成立 | 按 Phase 1"目录路径→按文件名排序合并"机制读入 `drafts/.../` 三章，合并为 `拆文库/原文/原文.md`；"第NN章-标题.md"命名与目录输入模式兼容 |
| ③ 工程结构符合 workflow 文档预期 | ✅ 成立 | `project/凌晨三点的便利店/` 下产出 设定/(世界观/角色×2/关系/题材定位)、大纲/(大纲+细纲)、正文/(第001章_标准化命名)、追踪/(角色状态+上下文)、对标/(文风同步)，+ `project/.active-book` |
| ④ 文风.md 生成 + 对标同步 | ✅ 成立 | `拆文库/文风.md`（Stage 6）+ `对标/凌晨三点的便利店/文风.md`（Phase 3.10 同步） |
| 正文命名标准化（第01章-X → 第001章_X） | ✅ 成立 | Phase 3.2 补零 + 下划线转换实测通过 |
| R4（chinese-novelist 档案不被直接迁移） | ✅ 成立 | story-import 从正文反推，产出的 `设定/角色/`、`大纲/` 是新建，非读 `00-人物档案.md`/`01-大纲.md` |

## 2. 与规范文档的出入（实测的核心价值）

### 🔴 出入 1：R1 的"hook 阻断"理由不成立 —— 需修正

**规范文档原写**（R1）：chinese-novelist 必须独立目录，因为 oh-story 的 `guard-outline-before-prose.sh` 会阻断首次写正文。

**实测发现**：读完 hook 全文（141 行），它的阻断条件是：
- 目标文件 basename 匹配 `第*章*.md` **且父目录名 == `正文`**（第 108 行 `[ "$PARENT" = "正文" ] || exit 0`）
- 且首次创建且缺 `大纲/细纲_第N章.md`

而 chinese-novelist 的产物路径是 `chinese-novelist/{时间戳}-{书名}/第NN章-标题.md`，**父目录是书名目录、不等于"正文"** → hook 直接 `exit 0` 放行，**不会拦截**。

**修正建议**：R1 应从"硬冲突（hook 阻断）"降级为"软建议"。独立目录的真实价值是：
1. **CLAUDE.md 冲突隔离**：oh-story 的 /story-setup 会合并项目 CLAUDE.md，与 chinese-novelist 的指令可能互相干扰。
2. **PostToolUse hook 噪声**：oh-story 的 `check-prose-after-write.sh` 等 PostToolUse hook 对非 oh-story 格式正文会报警告（不阻断，但污染反馈）。
3. **产物隔离**：避免两套目录结构（`chinese-novelist/` 与 `{书名}/设定/...`）混在一个项目根。

### 🟡 出入 2：chinese-novelist 字数硬阈值对短篇/微缩是束缚

`minWordsPerChapter: 3000` 是硬编码。微缩稿/短篇会被 `wordCountPass: false`，Phase 4 会反复要求扩写。组合方案若用于短篇，需在 chinese-novelist 阶段先调高容错或改用 oh-story 的短篇流程（`story-short-*`）。

### 🟢 印证：exit 49 Windows python 坑真实存在

实测跑字数脚本时复现 exit 49（Microsoft Store python 占位程序），恰是 oh-story hook 注释 issue #164/#184 提到的 Windows 真实坑。这是 oh-story 工程"踩过真实坑"的活证据。

## 3. 结论

**组合方案的管道连通性成立**——chinese-novelist 产物能被 story-import 无缝吃下、建成标准 oh-story 工程结构，6 个核心衔接点全部验证通过。规范文档（`novel-combo-workflow.md`）的主流程正确可用，**唯一需修正的是 R1 的理由**（从"hook 阻断"改为"CLAUDE.md/PostToolUse 噪声/产物隔离"）。

## 4. 产物清单（28 文件）

```
drafts/chinese-novelist/20260707-113000-凌晨三点的便利店/
  00-人物档案.md  01-大纲.md  02-写作计划.json
  第01-03章-*.md（chinese-novelist Stage 1 产物，6 文件）

project/
  .active-book
  拆文库/凌晨三点的便利店/（analyze 产物，10 文件）
    原文/原文.md  概要.md  章节/第1章_摘要.md
    角色/角色关系.md  剧情/{节奏,情绪模块}.md
    设定/...（本次省略）  文风.md  拆文报告.md  _progress.md
  凌晨三点的便利店/（迁移工程，11 文件）
    设定/{世界观/背景设定, 角色/{林夜,陈默}, 关系, 题材定位}.md
    大纲/{大纲, 细纲_第001章}.md
    正文/第001章_凌晨三点的常客.md
    追踪/{角色状态, 上下文}.md
    对标/凌晨三点的便利店/文风.md
```

## 5. 给 Johnson 的建议

1. **修正规范文档 R1**（见出入 1）——要我改 `novel-combo-workflow.md` 吗？
2. **视频素材**：这个实测 demo（28 文件、双 skill 衔接、3 章微缩初稿→完整工程+文风画像）天然适合做"组合方案实战"视频，可现场展示管道连通。
3. **进阶实测**：若要验证 Stage 3（对标文风学习）和 Stage 4–6（去 AI 味/审查/续写），需补一本对标书原文 + 跑完整 oh-story（含 /story-setup + 新会话注册 agent）。
