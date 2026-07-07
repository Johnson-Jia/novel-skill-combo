# ClipForge 教程视频制作指令（双 Skill 组合写小说·不录屏版）

> 适配 video-clipforge，**教程向 + 不录屏**。在装了 ClipForge 的 Claude Code 里 `/clipforge` 触发，把【制作指令】贴进去。所有操作用 terminal / nest_tree / timeline_flow 等组件动画呈现，节奏紧凑，不录屏。

---

## 用法

1. Claude Code 进入 video-clipforge 目录（项目级安装）或任意目录（用户级）。
2. （建议）先建分类：`/clipforge-category-setup`，领域=AI 技术教程，风格=科技深色，音色=沉稳男声/中性。内置分类无技术教程类。
3. `/clipforge`，贴下面【制作指令】。
4. 内容源在 `D:\AI-Agent\novel-combo-test\`，用绝对路径让 ClipForge 读；或复制到 `workspace/sources/双skill实测/`。

---

## 制作指令（复制下面分隔线之间全部内容，喂给 `/clipforge`）

---

制作一期 6–8 分钟的**教程长视频**（拆 8–10 场景，单次渲染合成）。

定位：教程向——看完观众能用两个开源 skill 组合，从零写出一本中文小说。**不录屏**——所有命令/输出/文件变化用组件动画呈现（terminal 打字、nest_tree 目录生长、scan_line 逐行扫），禁止任何录屏素材和模拟等待。

【内容源——只读真实素材，所有数据和结论只能从这里来，不得编造】
- D:\AI-Agent\novel-combo-test\实测报告.md（Stage 0-2：双 skill 衔接 + R1 实测）
- D:\AI-Agent\novel-combo-test\实测报告-Stage3-6.md（对标学文风 + 去AI味 8 处 + 题材错配）
- D:\AI-Agent\novel-combo-workflow.md（6 Stage 组合方案，R1–R5 规则）
- D:\AI-Agent\novel-combo-test\project\拆文库\神墓\文风.md（辰东文风四标志）
- D:\AI-Agent\novel-combo-test\组合讲解与启动prompt.md（双 skill 接力机制 + 观众可复制 prompt）

关键数字（必须用这些，来自实测，不改不编）：277 万字（《神墓》全本）、767 章、前 30 章拆解、第 4 章 8 处 blocking AI 味、28 个产物文件、三个必须人工卡点、两次翻车（R1、mobi）。

【学习目标（场景 1 一屏打出）】
看完你会：①装两个 skill ②用 chinese-novelist 出整本初稿 ③用 oh-story 把初稿工程化 ④学对标书文风 ⑤去 AI 味 ⑥避开三个坑

【场景拆解——操作流，每场指定真实组件】

场景 1 · 钩子 + 学习目标（约 30s）
- 组件：terminal 打字出粉丝留言"下期出小说 skill、文笔 skill"；verdict_box 给 5 条学习目标。
- 旁白要点：粉丝要的这东西真有，今天带你从头跑通，不录屏，全是真操作可视化。

场景 2 · 前置准备（约 40s）
- 组件：num_grid 列依赖（Claude Code / chinese-novelist / oh-story / Python）；alert_border 预告三个坑。
- 旁白要点：装好这些；三个坑先记心里（setup 后新开会话 / 独立目录 / mobi 转 txt），后面每步会提醒。

场景 3 · Step 1 装环境（约 50s）
- 组件：terminal 打字 `/story-setup` → scan_line 逐行扫输出（部署 hooks/agents/CLAUDE.md）→ verdict_box 弹"装完必须新开一个会话"。
- 坑 A：alert_border 标红——不新开会话，多 agent 不注册，审查降级单视角。

场景 4 · Step 2 极速初稿（约 60s）
- 组件：terminal 打字"使用 chinese-novelist 帮我写一部关于…的小说，大约 N 章" → nest_tree 长出扁平初稿目录（第01章/第02章…）→ alert_border "必须在独立目录跑"。
- 坑 B：alert_border 标红——别在 oh-story 项目目录里跑，CLAUDE.md 会打架。
- 旁白要点：答它几个问题，它一头扎进去写完整本，不用你管。

场景 5 · Step 3 建工程（约 60s，核心齿轮）
- 组件：terminal 打字 `/story-import` → nest_tree 从扁平变形为工程结构（设定/大纲/正文/追踪/对标五条枝）。
- 旁白要点：这一步是翻译齿轮——把 chinese-novelist 那堆扁平分章，变成 oh-story 能精修的工程结构。两个 skill 不对话，靠这个目录接力。

场景 6 · Step 4 学对标文风（约 60s）
- 组件：terminal 打字 `/story-long-analyze` → hero_card 四宫格展辰东文风四标志（序引诗定调 / 墓碑列神 / 长排比+短感叹 / 章尾三重钩）+ 各配一句原文短锚点。
- 坑 C：alert_border 标红——对标必须同题材（玄幻文风套都市悬疑会毁质感，实测翻过车）；mobi/epub 先 `pip install mobi` 转 txt。

场景 7 · Step 5 去 AI 味（约 50s，最有冲击力）
- 组件：terminal 打字 `/story-deslop` → terminal+scan_line 逐行扫出 8 处 blocking（破折号、"不是X是Y"）→ score_compare 改写前后对比（左红右绿）。
- 旁白要点：LLM 初稿满是这两类毛病，确定性脚本一抓一个准。这一步是 oh-story 的硬核价值。

场景 8 · Step 6 审查 + 续写（约 40s）
- 组件：timeline_flow 回顾 6 Stage 全流程（当前步高亮）→ verdict_box "续写时按对标文风召回"。

场景 9 · 三个坑总结 + 观众交付（约 40s）
- 组件：alert_border×3 卡点回顾（A 新开会话 / B 独立目录 / C mobi 转 txt）→ verdict_box 给可复制启动 prompt 的获取路径（`组合讲解与启动prompt.md`）。

场景 10 · 收尾金句（约 20s）
- 组件：verdict_box + kinetic_text 出金句"这不是一键全自动，是 LLM 推进 + 人卡点。凡是宣称一键全自动的，多半没真跑过。"

【风格——硬性，违反则返工】
- 教程语气：面向学习者，"带你做"不是"看我秀"。每个命令紧跟一句大白话：/story-setup=部署基建、/story-import=把初稿翻译成工程结构、/story-deslop=去 AI 味、/story-long-analyze=拆对标书学文风。
- **不录屏铁律**：所有命令/输出/文件用 terminal/nest_tree/scan_line 动画呈现，禁止录屏画面、禁止模拟"等待加载"的空镜。节奏由文案字数和动画时长控制，紧凑不拖。
- 不夸大、禁营销词：不用"最强/秒杀/颠覆/保姆级/闭眼入/封神"。
- 数字必须来自上面实测报告，不许改不许编。
- 合规口径：涉及 oh-story 的 CDP 抓榜，只说"导入合法持有的小说文本"，不描述抓取登录态。
- 不出现公司/雇主/平台真名，UP 主用"Johnson"代称。
- token 统一写"词元"。
- 诚实讲三个卡点，别美化成全自动。

【视觉风格与组件选配】
- 配色：科技深色底（bg 层 dark_cipher / scan_grid / hex_grid），代码绿 + 警示橙点缀。
- 每场 = 1 bg + 0–1 fx（scan_line 配 terminal、alert_border 配坑、lightning 仅在翻车处用）+ 1 content（terminal / nest_tree / timeline_flow / verdict_box / hero_card / score_compare / num_grid / kinetic_text）。
- 所有组件用 `D:\AI-Agent\video-clipforge\.claude\commands\clipforge\components\` 里真实存在的（terminal、nest_tree、timeline_flow、verdict_box、hero_card、score_compare、num_grid、kinetic_text、alert_border、scan_line 均已确认在库）。

【交付】
B 站横屏（确认 stage6 渲染尺寸 16:9，ClipForge 默认竖屏，需切换横屏参数）。生成封面 + B 站文案 + 机器评分。

---

## 制作完成后

- ClipForge 自动输出：成片 + 封面 + 平台文案 + `score_report.json`（机器预测评分）。
- 发布 1–2 天导 B 站播放数据 → `/clipforge-feedback` 校准评分（自进化闭环）。
- 教程类新鲜度通常偏低（操作流程相似），若评分新鲜度低，下次换选题角度或加新坑/新组件。

## 混剪（可选，多数情况不用）

ClipForge 一次出整片，自动合成，通常不需要混剪。若要加片头片尾 / 换配乐 / 拼多段，用 FFmpeg（ClipForge 已依赖）：

```bash
# 拼接片头+正片+片尾
printf "file 'intro.mp4'\nfile 'main.mp4'\nfile 'outro.mp4'\n" > list.txt
ffmpeg -f concat -safe 0 -i list.txt -c copy merged.mp4

# 裁剪某段（10s–70s）
ffmpeg -ss 00:00:10 -to 00:01:10 -i main.mp4 -c copy clip.mp4

# 给纯旁白版重新配乐
ffmpeg -i voiceover.mp4 -i bgm.mp3 -filter_complex "[1:a]volume=0.25[bg];[0:a][bg]amix=inputs=2:duration=first" out.mp4
```

或丢剪映/达芬奇手动细剪。但 ClipForge 自带的场景合成 + BGM 一般够用。
