# KylinWit Illustrations

> 基于 [Ian Xiaohei Illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations) 工作流体系定制的 **KylinWit 中文正文配图 Skill**——以专属 IP **「山瑞师兄」** 为主角，把文章里的判断、取舍、流程、平衡与隐喻，变成一张张纯白底、清爽利落、有记忆点的 2D 手绘编辑插画。
>
> 16:9 横版 | 山瑞师兄 IP | 纯白编辑点彩（1A 风格） | 道具纯白黑线 | AI Agent Skill

---

## 这个仓库是什么？

**KylinWit Illustrations**（`darkhe/kylinwit-illustrations`）是一个 AI Agent Skill，用来指导 Codex 及其他支持 `SKILL.md` 的 Agent 为中文文章、公众号、博客、Notion 文档和方法论内容生成正文配图。

它不是通用插画 prompt，也不是 PPT 信息图模板。它的核心目标是：先理解文章里的认知锚点，再把其中一个判断、取舍、流程、平衡或隐喻，变成一张清爽、克制、有辨识度的 16:9 手绘解释图。

专属视觉 IP 是 **「山瑞师兄」**：2D 轻手绘编辑点彩形象——刺猬感上翘黑色短发、清朗眉眼、细小胡子与尖山羊胡、浅米白交领中式道袍配朱砂红领边袖口、深炭黑束脚裤与运动鞋。他不是角落摆拍的吉祥物，而是亲手蹲下来折回多余功能、拉开巨型原稿核对原句、推近杠杆恢复平衡、逐块铺出信任之桥的冷静实干家。

一句话：**让 AI 不只是“配一张图”，而是让山瑞师兄把文章里的关键认知动作演给你看。**

---

## 视觉风格（1A 清爽白底编辑点彩版）

- **纯白画布**：纯平白底（`#FFFFFF`），不要米色纸纹、暖灰、阴影、渐变
- **人物与道具的清爽分工**：
  - **山瑞师兄**：干净 2D 墨线 + 清爽平涂轻点彩（约 4 头身编辑插画比例），成为画面唯一视觉锚点
  - **概念道具**：严格保持**纯白底 + 利落黑色手绘墨线（`#11100F`）**，不厚涂、不加 3D 金属渐变，阅读极度清爽
- **克制的山瑞功能色**（道具上默认只启用 0–1 种功能色）：
  - **朱砂** `#D94E34` / `#FF5A36`：关键点、卡点、核对标记（与山瑞师兄领边呼应）
  - **玉石绿** `#00A86B`：已发生的有效变化、达成平衡、校准刻线
  - **晴空青** `#43C6F3`：反馈回路、参照线、衔接提示
- **大量留白与极简批注**：主体场景占画面约 45%–60%，配 2–6 处墨黑短手写中文批注
- **一张图只讲一个核心隐喻**：山瑞师兄必须亲手承担核心动作，沉稳冷幽默，不卖萌、不 PPT

---

## 示例效果（山瑞师兄 · 1A 校准样片）

以下 6 张样片分别覆盖「产品取舍」「AI 溯源」「系统平衡」「信任建立」「信息筛选」「排查卡点」六类高频中文文章题材，完整示范 3 种山瑞功能色（朱砂 / 玉石绿 / 晴空青）与 6 种动作联动微表情（了然浅笑 / 认真发力 / 笃定微笑 / 专注温润 / 无奈淡笑 / 好奇挑眉）：

### 01 · 够用就好（产品取舍 · 了然浅笑）

![够用就好](examples/images/01-enough-is-enough.png)

### 02 · 溯源核对（AI 工作流 · 认真发力）

![溯源核对](examples/images/02-verify-the-source.png)

### 03 · 调节用力（健康与系统平衡 · 笃定微笑）

![调节用力](examples/images/03-adjust-daily-load.png)

### 04 · 证据铺桥（信任建立与方法论 · 专注温润）

![证据铺桥](examples/images/04-trust-by-evidence.png)

### 05 · 过滤噪音（信息过载与筛选 · 无奈淡笑）

![过滤噪音](examples/images/05-filter-the-noise.png)

### 06 · 排查卡点（效率诊断与瓶颈 · 好奇挑眉）

![排查卡点](examples/images/06-find-the-bottleneck.png)

这些图片仅作画风与人物校准样例，不是构图模板。实际使用时应从当前文章重新发明物理隐喻，不要照抄已有案例的物件和构图。

---

## 适合谁用

特别适合：

- 写中文文章、博客、公众号、Notion 文档，需要正文配图和文章插图的人
- 做 AI 工作流、产品思考、一人公司、方法论、健康与生活洞察内容的人
- 想把抽象判断画成具体、机智、低科技物理隐喻的人
- 想要一种比 PPT 信息图更轻、比火柴人更有质感、兼具东方现代书卷气的固定视觉语言的人
- 使用 Codex 或其他支持 `SKILL.md` 的 AI Agent 做内容生产的人

不适合：

- 想要 3D 盲盒、商业海报、品牌 KV 或华丽扁平矢量插画的人
- 想要传统 PPT 信息图、复杂系统架构图或密集流程图的人
- 想要儿童卡通、Q 版大头卖萌表情包风格的人
- 想把大段正文或完整课程页塞进一张图里的人
- 需要严格可编辑矢量源文件的人

---

## 它会产出什么

默认输出：

- 16:9 横版正文配图
- 一篇文章的 4–8 张 shot list
- 每张图的主题、核心意思、结构类型、山瑞师兄动作和中文标注建议
- 最终 PNG 图片，保存到 workspace 的 `assets/<article-slug>-illustrations/`

默认不输出：

- PPTX / PDF / Keynote
- SVG / HTML / Canvas 可编辑图
- 商业海报或封面 KV
- 大段文字型信息图

---

## 安装

克隆本仓库：

```bash
git clone https://github.com/darkhe/kylinwit-illustrations.git
cd kylinwit-illustrations
```

复制 skill 到 Codex skills 目录：

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R ./kylinwit-illustrations "${CODEX_HOME:-$HOME/.codex}/skills/"
```

安装后，在 Codex 里使用：

```text
Use $kylinwit-illustrations 为这篇中文文章设计并生成 5 张山瑞师兄正文配图。
```

---

## 怎么用

### 只做配图规划

```text
Use $kylinwit-illustrations 先不要生图。
请分析下面这篇文章哪里值得配图，输出 5 张左右的 shot list。
每张图写清楚：放在哪段后、主题、核心意思、结构类型、山瑞师兄在做什么、建议中文标注词。

<粘贴文章>
```

### 直接生成正文配图

```text
Use $kylinwit-illustrations 把下面这篇文章生成 4 张山瑞师兄正文配图。
要求：16:9 横版、纯白背景、黑色手绘墨线、山瑞师兄清爽平涂点彩、道具纯白黑线、少量克制点缀色。

<粘贴文章>
```

### 为单个概念生成一张图

```text
Use $kylinwit-illustrations 为“信任不是喊出来的，而是一块证据一块证据铺过去的”生成一张正文配图。
画面保持纯白留白，山瑞师兄必须亲手承担核心动作。
```

### 去掉图里的标题或错误文字

```text
Use $kylinwit-illustrations 帮我编辑这张图，去掉左上角的“流程图”标题，其他内容保持不变。
```

更多示例见 [examples/prompts.md](examples/prompts.md)。

---

## 工作流程

这个 skill 的核心流程是：

1. 读取文章、Markdown、Notion 内容、截图或用户给的主题
2. 提炼核心观点、认知转折、流程结构和适合视觉化的段落
3. 先输出 shot list：每张图只选一个认知锚点
4. 为每张图选择结构类型：Workflow、系统局部、前后对比、角色状态、概念隐喻、方法分层、地图路线或小漫画分镜
5. 重新发明一个低科技、机智但成立的物理隐喻
6. 让山瑞师兄亲手承担核心动作
7. 每张图单独调用图像模型生成（可附带 `assets/examples/01-enough-is-enough.png` 锁定人物与 1A 画风）
8. 按 QA checklist 检查：纯白底、人物一致、道具纯白黑线、动作参与、中文标注、非 PPT 感、非旧案例复刻
9. 保存最终 PNG，并报告用途和路径

---

## 目录结构

```text
.
├── README.md
├── LICENSE
├── NOTICE.md
├── assets/
│   └── kylinwit-qrcode.png
├── examples/
│   ├── images/
│   │   ├── 01-enough-is-enough.png
│   │   ├── 02-verify-the-source.png
│   │   ├── 03-adjust-daily-load.png
│   │   ├── 04-trust-by-evidence.png
│   │   ├── 05-filter-the-noise.png
│   │   └── 06-find-the-bottleneck.png
│   └── prompts.md
└── kylinwit-illustrations/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    ├── assets/
    │   └── examples/
    │       ├── 01-enough-is-enough.png
    │       ├── 02-verify-the-source.png
    │       ├── 03-adjust-daily-load.png
    │       ├── 04-trust-by-evidence.png
    │       ├── 05-filter-the-noise.png
    │       └── 06-find-the-bottleneck.png
    └── references/
        ├── style-dna.md
        ├── shanrui-ip.md
        ├── composition-patterns.md
        ├── prompt-template.md
        └── qa-checklist.md
```

真正需要安装到 Agent 的是 Skill 子目录 `kylinwit-illustrations/`。根目录的 `README.md`、`LICENSE`、`NOTICE.md` 和 `examples/` 是仓库说明与示例文档。

---

## 注意事项

- 图片里的中文文字越短越稳定，一般控制在 2–6 处短词。
- 每张图只讲一个核心结构，不要把文章做成说明书。
- 山瑞师兄必须承担核心动作；如果擦掉人物画面仍然完全成立，说明他只是装饰。
- 概念道具坚持纯白黑线 + 极克制功能色，不要涂满杂乱彩色。
- 示例图只用于校准人物形象、1A 画风、线条密度和留白比例，不要复刻构图。
- AI 图像模型可能出现人物走形、错字、幻觉标签或多余标题，生成后需按 QA 清单检查。

---

## 定制进度（Roadmap）

- [x] Fork 并同步上游 `helloianneo/ian-xiaohei-illustrations` 仓库基线
- [x] 将 Skill 目录与调用名迁移为 `kylinwit-illustrations`
- [x] 定义 KylinWit 专属 IP「山瑞师兄」与 1A 清爽编辑点彩风格 DNA
- [x] 生成并替换为 6 张「山瑞师兄」1A 校准示例图（覆盖 6 种微表情）与 Prompt 样例
- [ ] 按需同步上游工作流改进并持续扩展多题材示例库

---

## 联系与关注

扫码关注 / 交流：

<p>
  <img src="assets/kylinwit-qrcode.png" alt="KylinWit 二维码" width="160">
</p>

---

## 致谢与来源（Attribution）

本项目由 [darkhe](https://github.com/darkhe) 维护，Fork 并二次定制自 **Ian (伊恩)** 创作的开源项目 [helloianneo/ian-xiaohei-illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations)。

本仓库沿用并改编了原项目的文章配图工作流与 Skill 组织架构，同时已将视觉 IP、风格 DNA 与内置校准示例图全面替换为 KylinWit 专属的「山瑞师兄」与 1A 清爽编辑点彩体系。关于原项目版权与署名说明详见 [NOTICE.md](NOTICE.md)。

原作者链接：

- GitHub：[helloianneo](https://github.com/helloianneo)
- Website：[ianneo.xyz](https://www.ianneo.xyz)
- X/Twitter：[@ianneo_ai](https://x.com/ianneo_ai)

---

## License

MIT License. See [LICENSE](LICENSE) and [NOTICE.md](NOTICE.md).
