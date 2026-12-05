# KylinWit Illustrations 日常使用指南

> 这是一份给创作者写的实战手册，手把手教你在 **Codex、WorkBuddy、Antigravity、Claude Code** 等常见 AI 工具里，把 `kylinwit-illustrations` 真正用进每天的**「封面头图 + 正文配图」**写文流程。

---

## 一、10 秒搞懂：Skill 是怎么工作的？

把本仓库里的 `kylinwit-illustrations/` 文件夹放进 AI 工具的 `skills/` 目录后，AI 就自动掌握了你的全套「山瑞师兄」视觉规范——**封面与正文双层联动，同源成套又 0.1 秒分清主次**：

| 模式 | 默认底色与结构 | 核心职责 | 内置参考资产 |
|---|---|---|---|
| **头图 / 封面模式**（独立杂志刊头版） | 暖瓷白 `#F5EFE5` + 出血/居中品牌大色块 + 人物破框 + 顶部全宽刊头（左上 **`山瑞师兄头像圆标` + 完整「山瑞师兄」**，右上 **2–4 字中文栏目签**，下方一条完整细黑线与内容隔离） | 概括全文母题，在公众号 / 小红书 / 博客 / GitHub 信息流 0.5 秒抓人 | `kylinwit-illustrations/assets/shanrui-avatar-logo.png`（透明底官方头像 Logo）+ `assets/examples/cover-01..03` |
| **正文配图模式**（默认 1A 风格） | **纯平白底 `#FFFFFF`**、无刊头、无几何大色块、严禁主标题，山瑞师兄点彩 + 道具与配角纯白黑线 + 2–6 处短批注 | 解释文章中某一段的局部认知动作，无缝融入正文排版 | `kylinwit-illustrations/assets/examples/01-enough-is-enough.png` 等 6 张黄金校准样片 |

使用时只需要记住一条分水岭：

- **有内置生图能力的工具**（如 **Codex 配合生图能力、Antigravity、接入生图 MCP 的 WorkBuddy / Claude Code**）：一步到位帮你读文章 → 规划「封面 + 正文」清单 → 直接生成 PNG 图片。
- **纯文本对话环境**（未接入生图工具的客户端）：会自动触发本 Skill 的降级模式，帮你规划 Shot List 并吐出**可直接复制的完整英文生图 Prompt**；你只需连同参考图一起丢给支持中文手写字的生图模型（Gemini Image / GPT-Image-1 / 即梦 Seedream / Qwen-Image）即可出图：
  - 画**正文配图**时附带：`kylinwit-illustrations/assets/examples/01-enough-is-enough.png`
  - 画**杂志封面**时同时附带：`01-enough-is-enough.png` + `kylinwit-illustrations/assets/shanrui-avatar-logo.png`

---

## 二、在 Codex（桌面端 / CLI）里怎么用

### 1. 安装（一次性）

```bash
git clone https://github.com/darkhe/kylinwit-illustrations.git
cd kylinwit-illustrations

mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R ./kylinwit-illustrations "${CODEX_HOME:-$HOME/.codex}/skills/"
```

> **进阶省心法（推荐给本仓库作者）**：用软链接代替复制，以后只要修改仓库文件，Codex 立即自动生效，不用反复复制：
> ```bash
> ln -sfn "/你的仓库路径/kylinwit-illustrations/kylinwit-illustrations" "${CODEX_HOME:-$HOME/.codex}/skills/kylinwit-illustrations"
> ```

### 2. 日常怎么调用

打开 Codex 桌面端或命令行，直接输入 **`$kylinwit-illustrations`** 召唤它：

- **最稳的两步法（强烈推荐）**——先看规划，再出图：
  ```text
  Use $kylinwit-illustrations 先不要生图。
  请读下面这篇文章，给我输出完整 shot list：包含 1 张 16:9 独立杂志刊头封面（栏目：AI 思考）和 4 张 16:9 纯白正文配图，封面和正文隐喻不要重复。

  <直接粘贴文章正文，或贴本地 .md 文件路径>
  ```
  看完它给的构思，觉得满意直接回复：
  ```text
  封面和第 1、2、4 张很好，第 3 张换个更生活化的隐喻，确认后直接帮我逐张生成 PNG，存到 assets/ 这篇文章目录下。
  ```
- **赶时间的一步到位法**：
  ```text
  Use $kylinwit-illustrations 为这篇中文文章直接生成 1 张杂志刊头封面（3:4 小红书，栏目：身体节律）+ 4 张山瑞师兄 1A 纯白正文配图，每张单独生成。

  <粘贴文章>
  ```

---

## 三、在 WorkBuddy（腾讯 AI 办公助手）里怎么用

WorkBuddy 原生兼容 `SKILL.md` 技能规范，有两种安装方式任选其一：

### 1. 安装方法

- **方式 A · 客户端界面导入（最简单）**：
  1. 打开 WorkBuddy 客户端，进入左侧 **「技能 (Skills)」** 面板；
  2. 点击 **「上传 / 创建」→「上传技能」**；
  3. 选择本仓库下的 **`kylinwit-illustrations/`** 文件夹（注意是包含 `SKILL.md` 的那个子目录，不是整个大仓库根目录）；
  4. 等待安全校验通过即可启用。
- **方式 B · 命令行复制到全局技能目录**：
  ```bash
  mkdir -p ~/.workbuddy/skills
  cp -R ./kylinwit-illustrations ~/.workbuddy/skills/
  ```
  复制完成后，重启 WorkBuddy 或在技能面板点击刷新，确认 `kylinwit-illustrations` 已处于**开启**状态。

### 2. 日常怎么调用

WorkBuddy 采用**自然语言意图触发**，不需要背复杂命令。新建对话后：

1. 直接把你的文章文档（`.md` / `.docx` / 粘贴文本）发给 WorkBuddy；
2. 明确点名技能，防跑偏：
   ```text
   请使用 kylinwit-illustrations 技能，先分析我发的这篇文章，输出「1 张公众号 2.35:1 封面 + 4 张 16:9 正文配图」的 shot list（先别生图）。
   ```
3. 确认清单后让它出图：
   - 如果你的 WorkBuddy 环境已开启生图工具 / MCP，直接说「按确认好的清单逐张生成 PNG」；
   - 如果当前环境没有生图工具，直接说「把封面和这 4 张正文配图的完整英文生图 Prompt 逐条输出给我」，再连同参考图 `01-enough-is-enough.png`（封面另附 `shanrui-avatar-logo.png`）发到你常用的生图工具里即可。

---

## 四、在 Antigravity / Claude Code 里怎么用

### 1. 安装路径对照表

| AI 工具 | 全局 Skills 目录 | 一键复制命令 | 触发方式 |
|---|---|---|---|
| **Codex** | `~/.codex/skills/` | `cp -R ./kylinwit-illustrations ~/.codex/skills/` | `Use $kylinwit-illustrations ...` |
| **WorkBuddy** | `~/.workbuddy/skills/` | `cp -R ./kylinwit-illustrations ~/.workbuddy/skills/` | 界面上传或自然语言点名 `kylinwit-illustrations` |
| **Antigravity** | `~/.agents/skills/` | `cp -R ./kylinwit-illustrations ~/.agents/skills/` | 自然语言说「用 kylinwit-illustrations 给这篇文章配图」（自带生图能力，直接出 PNG） |
| **Claude Code** | `~/.claude/skills/` | `cp -R ./kylinwit-illustrations ~/.claude/skills/` | `/kylinwit-illustrations` 或自然语言点名（无生图 MCP 时自动降级输出可复制 Prompt） |

---

## 五、推荐的「3 步高频写文配图法」

平时写公众号、博客、小红书，照着这 3 步跑最省时间、出图质量最稳：

### 第 1 步：先出 Shot List，花 30 秒把关隐喻
别一上来盲目生 6 张图。让 AI 先给清单，你只看 4 件事：
- **封面与正文是否错开？**（封面用高度凝练的全篇核心隐喻，正文图各自演一个局部判断，不撞车）
- **隐喻够不够一秒看懂？**（抽象概念有没有换成生活里摸得着的低科技物件）
- **连续几张的站位和姿势有没有错开？**（不要全员站在右边朝左）
- **标注词够不够短？**（正文每张 2–4 个短词最稳；封面主标题 4–10 字 + 可选 6–12 字副标题）

### 第 2 步：按发布平台一站式指定「独立杂志刊头封面 + 纯白正文配图」
> 封面默认启用**独立杂志刊头版**：暖瓷白 `#F5EFE5` 底 + 品牌几何大色块 + 左上 `山瑞师兄头像圆标`（`shanrui-avatar-logo.png`）+ 完整 `山瑞师兄` + 右上 2–4 字中文栏目签 + 一条干净无遮挡的水平黑细线。
> - 如需指定栏目名：直接写 `栏目：工具观察`；
> - 如不需要右上角分类签：直接加一句 `右上角不要栏目签`。

- **公众号整套**：`帮我生成 1 张 2.35:1 公众号头条封面（暖瓷白底 + 全宽头像杂志刊头 + 栏目：AI 协作 + 中央 1:1 安全区纯图核心）+ 4 张 16:9 纯白正文配图`
  > 说明：`2.35:1` 全宽刊头把左右标识放在中央 `1:1` 裁切框外侧——头条宽图有完整品牌刊头，转发 `1:1` 卡片自动干干净净裁出纯画面，零残字、不切头。
- **小红书整套**：`帮我生成 1 张 3:4 杂志刊头小红书首图（栏目：身体节律）+ 3 张 3:4 纯白竖版内页图`
- **博客 / Notion / X / B站**：`生成 1 张 16:9 杂志刊头封面（栏目：AI 思考，B站避开右下角时长区）+ 3 张纯白正文配图`
- **GitHub 仓库头图**：`生成 1 张 2:1（1280×640）GitHub Banner，暖瓷白底，顶部头像刊头，左侧项目名和一句话口号，右侧出血品牌色块 + 山瑞师兄核心动作`
- **视频号 / 抖音竖版封面**：`生成 1 张 9:16 杂志刊头竖版封面，刊头、标题与主体严格锁在中段 3:4 安全区`
- **技术文章**：直接说 **`保留 RAG / MCP / API 等短英文词`**，不需要强行翻译。

### 第 3 步：10 秒验收 & 一句话返工
拿到图后扫一眼，有小瑕疵直接用「保留其余不变，只改一点」的话术返工：

**封面专项返工：**
- 刊头细黑线被下方色块/拱门顶穿或粘连 → `把下方大色块和主画面整体微微下移，让刊头细黑线下方留出干净的暖瓷白空隙，严禁任何图形触碰或覆盖横线，其余不变。`
- 左上角头像失真 / 冒出 `KYLINWIT` / 名字被拆开 → `只修正左上角刊头：用官方 shanrui-avatar-logo.png 朱砂圆底黑白山瑞师兄头像 + 完整「山瑞师兄」四字，去掉多余英文，横线保持完整连续，其余不变。`
- 公众号 `2.35:1` 主体偏出中央 `1:1` 安全区 → `把山瑞师兄、道具和背景圆块严格居中缩进中央 1:1 安全区内，左右留足暖瓷白翼边，保持顶部全宽刊头不变。`

**正文配图专项返工：**
- 左上角莫名冒出“流程图/常见坑”标题 → `帮我编辑这张图，去掉左上角标题，用纯白填平，其他完全不变。`
- 人物站得太直、表情像摆拍 → `重画这版：让山瑞师兄蹲下/俯身/借力去真正操作物件，神态像干活途中自然抓拍，不要站直微笑。`
- 道袍底摆多了一圈红边 → `只去掉道袍底边的红边改成素米白，保留领边、袖口和鞋跟朱砂红，其他不变。`
- 文字有错字 → `把图里的错字改成「XXX」，或者精简成 2 个短词重生成。`

---

## 六、常用快捷指令小抄（直接复制）

**1. 只做「封面 + 正文」整套策划**
```text
用 kylinwit-illustrations 技能，先不要生图。帮我读下面这篇文章，规划 1 张 16:9 独立杂志刊头封面（给出主标题、副标题、右上角 2-4 字栏目签与核心隐喻）+ 4 张纯白正文配图 shot list（包含站位、姿态、低科技隐喻、功能色和短标注）。
```

**2. 一站式生成「公众号 2.35:1 头图 + 4 张正文配图」**
```text
用 kylinwit-illustrations 为这篇文章先出完整 shot list：包含 1 张 2.35:1 公众号头条封面（暖瓷白底 + 全宽头像杂志刊头 + 栏目：AI 协作，主体与圆块严格锁在中央 1:1 转发安全区）和 4 张 16:9 纯白正文配图，头图与正文隐喻不重复。
```

**3. 小红书 3:4 杂志首图 + 竖版内页整套**
```text
用 kylinwit-illustrations 为这篇文章生成 1 张 3:4 独立杂志刊头小红书首图（栏目：效率方法，暖瓷白底 + 头像刊头 + 出血品牌色块 + 破框动作，注意刊头横线下方留足空隙不重叠）和 3 张 3:4 纯白竖版正文配图，保留核心英文技术术语。
```

**4. 多人协作文章单图**
```text
用 kylinwit-illustrations 为“产品和研发对齐需求”生成 1 张 16:9 纯白正文配图：山瑞师兄点彩，同事严格用纯白黑线配角，不要给配角上色。
```

**5. 同步更新本机所有 AI 工具里的 Skill**
当本仓库以后拉取或修改了新规则，在仓库根目录跑一次即可全部更新：
```bash
for dir in ~/.codex/skills ~/.workbuddy/skills ~/.agents/skills ~/.claude/skills; do
  [ -d "$dir" ] && rm -rf "$dir/kylinwit-illustrations" && cp -R ./kylinwit-illustrations "$dir/"
done
```
