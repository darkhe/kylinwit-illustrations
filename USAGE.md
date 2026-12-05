# KylinWit Illustrations 日常使用指南

> 这是一份给创作者写的实战手册，手把手教你在 **Codex、WorkBuddy、Antigravity、Claude Code** 等常见 AI 工具里，把 `kylinwit-illustrations` 真正用进每天的写文流程。

---

## 一、10 秒搞懂：Skill 是怎么工作的？

把本仓库里的 `kylinwit-illustrations/` 文件夹放进 AI 工具的 `skills/` 目录后，AI 就自动学会了你的全套「山瑞师兄 · 1A 编辑点彩」配图手册（画风、素白下摆穿搭、留白边距、多图姿态轮换、避坑检查清单）。

使用时只需要记住一条分水岭：

- **有内置生图能力的工具**（如 **Codex 配合生图能力、Antigravity、接入生图 MCP 的 WorkBuddy / Claude Code**）：一步到位帮你读文章 → 规划配图 → 直接生成 PNG 图片。
- **纯文本对话环境**（未接入生图工具的客户端）：会自动触发本 Skill 的降级模式，帮你规划 Shot List 并吐出**可直接复制的完整英文生图 Prompt**；你只需把 Prompt + 参考图 `kylinwit-illustrations/assets/examples/01-enough-is-enough.png` 丢给支持中文手写字的生图模型（Gemini Image / GPT-Image-1 / 即梦 Seedream / Qwen-Image）即可出图。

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
  请读下面这篇文章，找出最值得配图的 4 个认知锚点，给我输出 shot list。

  <直接粘贴文章正文，或贴本地 .md 文件路径>
  ```
  看完它给的 4 个隐喻构思，觉得满意直接回复：
  ```text
  第 1、2、4 张很好，第 3 张换个更生活化的隐喻，确认后直接帮我生成这 4 张 PNG，存到 assets/ 这篇文章目录下。
  ```
- **赶时间的一步到位法**：
  ```text
  Use $kylinwit-illustrations 为这篇中文文章直接设计并生成 4 张山瑞师兄 1A 正文配图，每张单独生成。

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
   请使用 kylinwit-illustrations 技能，先分析我发的这篇文章哪里适合配图，输出 4 张山瑞师兄 1A 风格的 shot list（先别生图）。
   ```
3. 确认清单后让它出图：
   - 如果你的 WorkBuddy 环境已开启生图工具 / MCP，直接说「按确认好的清单逐张生成 PNG」；
   - 如果当前环境没有生图工具，直接说「把这 4 张的完整英文生图 Prompt 逐条输出给我」，然后连同参考图 `kylinwit-illustrations/assets/examples/01-enough-is-enough.png` 一起发到你常用的生图工具里即可。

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
别一上来盲目生 6 张图。让 AI 先给清单，你只看 3 件事：
- **隐喻够不够一秒看懂？**（抽象概念有没有换成生活里摸得着的低科技物件）
- **连续几张的站位和姿势有没有错开？**（不要全员站在右边朝左）
- **标注词够不够短？**（每张 2–4 个短词最稳，字越少越不容易出怪字）

### 第 2 步：按发布平台一站式指定「独立杂志刊头封面 + 纯白正文配图」
> 封面默认启用**独立杂志刊头版**（暖瓷白 `#F5EFE5` 底 + 品牌几何色块 + 左上 `山瑞师兄简版头像圆标` + 完整 `山瑞师兄` 刊头 + 右上 2–4 字中文栏目签，自动与纯白 `#FFFFFF` 正文配图拉开视觉层级；如需指定或隐藏右上角栏目签，一句话说明即可）。

- **公众号整套**：`帮我生成 1 张 2.35:1 公众号头条封面（暖瓷白底 + 全宽头像杂志刊头 + 中央 1:1 安全区纯图核心）+ 4 张 16:9 纯白正文配图`
- **小红书整套**：`帮我生成 1 张 3:4 杂志刊头小红书首图（栏目：身体节律）+ 3 张 3:4 纯白竖版内页图`
- **博客 / Notion / X / B站**：`生成 1 张 16:9 杂志刊头封面（栏目：AI 思考，B站避开右下角时长区）+ 3 张纯白正文配图`
- **GitHub 仓库头图**：`生成 1 张 2:1（1280×640）GitHub Banner，暖瓷白底，顶部头像刊头，左侧项目名和一句话口号，右侧出血品牌色块 + 山瑞师兄核心动作`
- **视频号 / 抖音竖版封面**：`生成 1 张 9:16 杂志刊头竖版封面，刊头、标题与主体严格锁在中段 3:4 安全区`
- **技术文章**：直接说 **`保留 RAG / MCP / API 等短英文词`**，不需要强行翻译。

### 第 3 步：10 秒验收 & 一句话返工
拿到图后扫一眼，有小瑕疵直接用「保留其余不变，只改一点」的话术返工：
- 左上角莫名冒出“流程图/常见坑”标题 → `帮我编辑这张图，去掉左上角标题，用纯白填平，其他完全不变。`
- 人物站得太直、表情像摆拍 → `重画这版：让山瑞师兄蹲下/俯身/借力去真正操作物件，神态像干活途中自然抓拍，不要站直微笑。`
- 道袍底摆多了一圈红边 → `只去掉道袍底边的红边改成素米白，保留领边、袖口和鞋跟朱砂红，其他不变。`
- 文字有错字 → `把图里的错字改成「XXX」，或者精简成 2 个短词重生成。`

---

## 六、常用快捷指令小抄（直接复制）

**1. 只做配图策划**
```text
用 kylinwit-illustrations 技能，先不要生图。帮我读下面这篇文章，挑出 4 个最核心的认知锚点，输出 shot list（包含站位、姿态、低科技隐喻、功能色和短标注）。
```

**2. 多人协作文章**
```text
用 kylinwit-illustrations 为“产品和研发对齐需求”生成 1 张 16:9 配图：山瑞师兄点彩，同事严格用纯白黑线配角，不要给配角上色。
```

**3. 小红书竖版技术文**
```text
用 kylinwit-illustrations 为这篇文章生成 3 张 3:4 竖版配图，保留核心英文技术术语，保持 1A 纯白大留白风格。
```

**4. 一站式生成「公众号头图 + 正文配图」**
```text
用 kylinwit-illustrations 为这篇文章先出完整 shot list：包含 1 张 2.35:1 公众号头条纯图封面（主体锁在中央 1:1 安全区）和 4 张 16:9 正文配图，头图与正文隐喻不重复。
```

**5. 同步更新本机所有 AI 工具里的 Skill**
当本仓库以后拉取或修改了新规则，在仓库根目录跑一次即可全部更新：
```bash
for dir in ~/.codex/skills ~/.workbuddy/skills ~/.agents/skills ~/.claude/skills; do
  [ -d "$dir" ] && rm -rf "$dir/kylinwit-illustrations" && cp -R ./kylinwit-illustrations "$dir/"
done
```
