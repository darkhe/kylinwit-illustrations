# KylinWit Illustrations

> 基于 [Ian Xiaohei Illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations) 工作流体系定制的 **KylinWit 文章配图与头图 Skill**——以专属 IP **「山瑞师兄」** 为主角，一站式生成全平台文章头图/封面与正文配图，把文章里的判断、取舍、流程、节律与隐喻，变成一张张纯白底、清爽利落、有记忆点的 2D 手绘编辑插画。
>
> 正文配图 + 全平台头图封面 | 山瑞师兄 IP | 纯白编辑点彩（1A 风格） | 道具纯白黑线 | AI Agent Skill

---

## 这个仓库是什么？

**KylinWit Illustrations**（`darkhe/kylinwit-illustrations`）是一个 AI Agent Skill，用来指导 Codex、Claude Code、Antigravity 及其他支持 `SKILL.md` 的 Agent，为中文及双语文章、公众号、博客、Notion 文档和方法论内容生成正文配图。

它不是通用插画 prompt，也不是 PPT 信息图模板。它的核心目标是：先理解文章里的认知锚点，再把其中一个判断、取舍、流程、平衡或隐喻，变成一张清爽、克制、有辨识度的 2D 手绘解释图。

专属视觉 IP 是 **「山瑞师兄」**：约 4 头身 2D 编辑插画形象——向上微翘露耳黑色短发、清朗自然的眉眼、细小胡子与尖山羊胡、浅米白交领中式开衫道袍（仅领边与袖口为朱砂红 `#D94E34` 滚边，前下摆保持素米白）、深炭黑束脚裤与浅米白运动鞋（朱砂红鞋跟）。他像做事途中被随手抓拍的实干家，神态顺着动作自然流露，身体姿态富有真实重心与变化，绝不是站在角落摆拍的装饰。

一句话：**让 AI 不只是“配一张图”，而是让山瑞师兄把文章里的关键认知动作演给你看。**

---

## 视觉风格（1A 清爽白底编辑点彩版）

- **纯白画布与大留白**：纯平白底（`#FFFFFF`），不要米色纸纹、暖灰、阴影、渐变；场景占画面约 **45%–60%**，四周保留约 **15%–20%** 纯白呼吸边距
- **人物与道具的清爽分工**：
  - **山瑞师兄**：干净 2D 墨线 + 清爽平涂轻点彩，成为画面唯一视觉锚点
  - **概念道具与配角**：严格保持**纯白底 + 利落黑色手绘墨线（`#11100F`）**，不填底色、不加 3D 金属渐变，阅读极度清爽
- **克制的山瑞功能色**（道具上默认只启用 0–1 种功能色，确有双层对比时最多 2 种）：
  - **朱砂** `#D94E34`：关键点、卡点、裂缝与核对标记（与山瑞师兄领边呼应）
  - **玉石绿** `#00A86B`：已发生的有效变化、清晰产出、达成平衡
  - **晴空青** `#43C6F3`：衔接虚线、系统反馈与参照标记
- **短手写标注**：2–6 处墨黑短手写词（支持中文与双语技术词），不画指引弯线，不写左上角类型标题
- **自然抓拍与姿态错开**：连排多图主动轮换站位（左/中/右）、朝向与姿势（蹲、跪、盘腿坐、后仰、跨步），拒绝僵硬站直摆笑

---

## 示例效果（山瑞师兄 · 1A 黄金 6 张校准样片）

以下 6 张样片分别覆盖「产品取舍」「AI 溯源」「健康节律」「信任建立」「商业行动」「拆解复杂」六类高频中文文章题材，涵盖左右朝向、多种重心姿态以及朱砂 / 玉石绿 / 晴空青三类功能色：

### 01 · 够用就好（产品取舍）

![够用就好](kylinwit-illustrations/assets/examples/01-enough-is-enough.png)

### 02 · 溯源核对（AI 工作流）

![溯源核对](kylinwit-illustrations/assets/examples/02-verify-the-source.png)

### 03 · 平时透支与周末补觉（健康与节律）

![平时透支与周末补觉](kylinwit-illustrations/assets/examples/03-sleep-debt.png)

### 04 · 证据铺桥（信任建立与方法论）

![证据铺桥](kylinwit-illustrations/assets/examples/04-trust-by-evidence.png)

### 05 · 准备万全却出不了门（商业行动与完美主义）

![准备万全却出不了门](kylinwit-illustrations/assets/examples/05-overprepared-doorway.png)

### 06 · 一团乱麻先抽一根（拆解复杂问题）

![一团乱麻先抽一根](kylinwit-illustrations/assets/examples/06-pull-one-thread.png)

### 头图 / 封面示例（独立杂志刊头版 · 暖瓷白 `#F5EFE5` + 出血色块 + 山瑞师兄专属头像刊头）

封面与纯白底正文配图刻意拉开层级：**暖瓷白底 + 品牌大色块 + 人物破框 + 顶部全宽杂志刊头（`朱砂圆底黑白简版山瑞师兄头像` + 完整 `山瑞师兄` + 右上角 2–4 字中文栏目签）**，0.1 秒一眼分清封面与内页；官方透明底头像 Logo 已内置在 `kylinwit-illustrations/assets/shanrui-avatar-logo.png`：

- **博客 / Notion / B站横版封面（`16:9` 专属头像杂志刊头 + 出血朱砂拱门 + 跨步破框）**：

![博客 16:9 杂志刊头封面](kylinwit-illustrations/assets/examples/cover-03-blog-16x9.png)

- **小红书竖版首图（`3:4` 专属头像杂志刊头 + 出血玉石绿拱门 + 头部破框）**：

![小红书 3:4 杂志刊头封面](kylinwit-illustrations/assets/examples/cover-02-xhs-vertical.png)

- **公众号头条封面（`2.35:1` 全宽头像杂志刊头 + 居中晴空青圆块，核心视觉锁在中央 `1:1` 转发安全区、左右刊头自动落在 `1:1` 裁切区外侧）**：

![公众号 2.35:1 暖瓷白头图封面](kylinwit-illustrations/assets/examples/cover-01-wechat-banner.png)

这些图片仅作画风与人物校准样例，不是构图模板。实际使用时应从当前文章重新发明物理隐喻，不要照抄已有案例的物件和构图。

---

## 适合谁用

特别适合：

- 写中文或双语文章、博客、公众号、Notion 文档，需要正文配图和文章插图的人
- 做 AI 工作流、产品思考、一人公司、方法论、健康与生活洞察内容的人
- 想把抽象判断画成具体、机智、低科技物理隐喻的人
- 想要一种比 PPT 信息图更轻、比火柴人更有质感、兼具东方现代书卷气的固定视觉语言的人
- 使用 Codex、Claude Code、Antigravity 或其他支持 `SKILL.md` 的 AI Agent 做内容生产的人

不适合：

- 想要 3D 盲盒、商业海报、品牌 KV 或华丽扁平矢量插画的人
- 想要传统 PPT 信息图、复杂系统架构图或密集流程图的人
- 想要儿童卡通、Q 版大头卖萌表情包风格的人
- 想把大段正文或完整课程页塞进一张图里的人
- 需要严格可编辑矢量源文件的人

---

## 它会产出什么

默认输出：

- **正文配图**：默认 `16:9` 横版正文配图（一篇文章 4–8 张，含站位朝向、身体姿态、物理隐喻、功能色与短标注）
- **全平台头图 / 封面（独立杂志刊头版）**：暖瓷白 `#F5EFE5` 纸面底 + 出血品牌色块 + 人物破框 + 顶部专属头像杂志刊头（`shanrui-avatar-logo.png` + 完整 `山瑞师兄` + 2–4 字中文栏目签），支持公众号头条 `2.35:1`（全宽刊头 + 中央 `1:1` 裁切安全区）、公众号次条/卡片 `1:1`、博客/Notion/B站 `16:9`、小红书 `3:4`、GitHub Banner `2:1`、短视频 `9:16`（中段 `3:4` 安全区）
- 最终 PNG 图片，保存到你的项目目录 `<workspace>/assets/<article-slug>-illustrations/`（头图命名 `00-cover-<platform>.png`）
- 若当前 Agent 环境无内置生图工具，则自动降级输出完整 Shot List + 可直接复制的单张生图 Prompt 与参考图路径

默认不输出：

- PPTX / PDF / Keynote
- SVG / Mermaid / HTML 可编辑架构图
- 商业海报或大段文字型信息图

---

## 安装与日常使用

> 想看 **Codex、WorkBuddy、Antigravity、Claude Code** 从安装到日常写文配图的完整保姆级操作手册，直接查看 **[USAGE.md](USAGE.md)**。

克隆本仓库：

```bash
git clone https://github.com/darkhe/kylinwit-illustrations.git
cd kylinwit-illustrations
```

### Codex

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R ./kylinwit-illustrations "${CODEX_HOME:-$HOME/.codex}/skills/"
```

安装后在 Codex 中调用：

```text
Use $kylinwit-illustrations 为这篇中文文章设计并生成 5 张山瑞师兄正文配图。
```

### WorkBuddy / Claude Code / Antigravity

```bash
# WorkBuddy（也可在客户端「技能 -> 上传技能」直接导入 ./kylinwit-illustrations）
mkdir -p ~/.workbuddy/skills
cp -R ./kylinwit-illustrations ~/.workbuddy/skills/

# Claude Code
mkdir -p ~/.claude/skills
cp -R ./kylinwit-illustrations ~/.claude/skills/

# 通用 Agent Skills 目录（如 Antigravity）
mkdir -p ~/.agents/skills
cp -R ./kylinwit-illustrations ~/.agents/skills/
```

安装后直接对 Agent 说明「使用 `kylinwit-illustrations` 为这篇文章规划/生成正文配图」即可，详细话术见 [USAGE.md](USAGE.md)。

---

## 生图模型与人物一致性建议

- **中文手写标注兼容性**：本 Skill 依赖模型稳定渲染少量中文手写字，推荐使用中文排版能力强的生图模型（如 **Gemini Image / GPT-Image-1 / Seedream / Qwen-Image**）；DALL·E 3、原生 SDXL 等弱中文字体模型容易出现乱码。
- **人物一致性最佳实践**：
  - **支持参考图模式（推荐）**：生成每张图时附带 `kylinwit-illustrations/assets/examples/01-enough-is-enough.png` 锁定山瑞师兄长相、1A 素白下摆道袍与笔触，并在 Prompt 中保留参考图隔离指令（只取人物和画风，忽略参考图道具与站位）。
  - **纯文生图模式**：直接使用 `prompt-template.md` 里的完整不变特征描述，如工具支持图生图续画，可将本篇第 1 张满意成图作为后续几张的人物锚点。

---

## 怎么用

### 只做配图规划

```text
Use $kylinwit-illustrations 先不要生图。
请分析下面这篇文章哪里值得配图，输出 5 张左右的 shot list。
每张图写清楚：放在哪段后、主题、核心意思、结构类型、站位与朝向、山瑞师兄的姿态动作、建议中文标注词。

<粘贴文章>
```

### 直接生成正文配图

```text
Use $kylinwit-illustrations 把下面这篇文章生成 4 张山瑞师兄正文配图。
要求：16:9 横版、纯白背景大留白、黑色手绘墨线、山瑞师兄清爽平涂点彩、道具纯白黑线、少量克制点缀色。

<粘贴文章>
```

### 去掉图里的标题或多余线条

```text
Use $kylinwit-illustrations 帮我编辑这张图，去掉左上角的“流程图”标题，其他内容保持不变。
```

更多示例见 [examples/prompts.md](examples/prompts.md)。

---

## 目录结构

```text
.
├── README.md
├── USAGE.md
├── LICENSE
├── NOTICE.md
├── assets/
│   └── kylinwit-qrcode.png
├── examples/
│   └── prompts.md
└── kylinwit-illustrations/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    ├── assets/
    │   ├── shanrui-avatar-logo.png
    │   └── examples/
    │       ├── 01-enough-is-enough.png
    │       ├── 02-verify-the-source.png
    │       ├── 03-sleep-debt.png
    │       ├── 04-trust-by-evidence.png
    │       ├── 05-overprepared-doorway.png
    │       ├── 06-pull-one-thread.png
    │       ├── cover-01-wechat-banner.png
    │       ├── cover-02-xhs-vertical.png
    │       └── cover-03-blog-16x9.png
    └── references/
        ├── style-dna.md
        ├── shanrui-ip.md
        ├── composition-patterns.md
        ├── cover-patterns.md
        ├── prompt-template.md
        └── qa-checklist.md
```

真正需要安装到 Agent 的是 Skill 子目录 `kylinwit-illustrations/`。根目录的 `README.md`、`LICENSE`、`NOTICE.md` 和 `examples/prompts.md` 是仓库说明与示例文档。

---

## 注意事项

- 图片里的中文文字越短越稳定，一般控制在 2–6 处短词，绝不塞进元数据标题。
- 每张图只讲一个核心结构，保持四边 15%–20% 纯白边距，不要把文章做成说明书。
- 山瑞师兄必须亲手承担核心物理动作，物理逻辑要自洽；多人协作场景中，配角严格保持纯白黑线不着彩。
- 概念道具坚持纯白黑线 + 极克制功能色，不要涂满杂乱彩色。
- 示例图只用于校准人物形象、1A 素白下摆画风、线条密度和留白比例，不要复刻构图。

---

## 定制进度（Roadmap）

- [x] Fork 并同步上游 `helloianneo/ian-xiaohei-illustrations` 仓库基线
- [x] 将 Skill 目录与调用名迁移为 `kylinwit-illustrations`
- [x] 定义 KylinWit 专属 IP「山瑞师兄」与 1A 清爽编辑点彩风格 DNA
- [x] 完成红队验收，修复提示词防泄漏、多人配角、多比例/双语与 1A 穿搭一致性规范
- [x] 升级并精修 6 张「山瑞师兄」1A 黄金校准样片，消除重复二进制冗余
- [x] 升级全平台「头图 / 封面模式」为**独立杂志刊头版**（暖瓷白 `#F5EFE5` + 出血品牌色块 + 专属简版头像 Logo `shanrui-avatar-logo.png` 与完整 `山瑞师兄` 刊头 + `2.35:1` / `3:4` / `16:9` 三套官方样图）
- [ ] 按需同步上游工作流改进并持续扩展实战示例库

---

## 联系与关注

扫码关注 / 交流：

<p>
  <img src="assets/kylinwit-qrcode.png" alt="KylinWit 二维码" width="160">
</p>

---

## 致谢与来源（Attribution）

本项目由 [darkhe](https://github.com/darkhe) 维护，Fork 并二次定制自 **Ian (伊恩)** 创作的开源项目 [helloianneo/ian-xiaohei-illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations)。

本仓库沿用并改编了原项目的文章配图工作流与 Skill 组织架构，同时已将视觉 IP、风格 DNA 与内置校准示例图全面替换为 KylinWit 专属的「山瑞师兄」与 1A 清爽编辑点彩体系。关于原项目版权与品牌权利说明详见 [NOTICE.md](NOTICE.md)。

原作者链接：

- GitHub：[helloianneo](https://github.com/helloianneo)
- Website：[ianneo.xyz](https://www.ianneo.xyz)
- X/Twitter：[@ianneo_ai](https://x.com/ianneo_ai)

---

## License

MIT License. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
