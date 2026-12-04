# 头图与封面模式规范（Cover & Header Mode）

本规范用于 `kylinwit-illustrations` 的**文章头图 / 封面图 / 仓库 Banner** 生成。它与正文配图共享同一套 **「山瑞师兄 · 1A 纯白编辑点彩」** 视觉 DNA（纯白底 `#FFFFFF`、山瑞师兄素白下摆 1A 平涂点彩、道具纯白黑线、克制三功能色），但在**构图冲击力、安全区裁切与主标题规则**上专门为封面场景优化。

---

## 一、头图 vs 正文配图的核心区别

| 维度 | 正文配图（默认） | 头图 / 封面模式 |
|---|---|---|
| 视觉职责 | 解释文章中某一段的局部判断 | **概括全文核心冲突/母题**，在信息流里 0.5 秒抓人 |
| 标题文字 | **严禁主标题**，仅 2–6 处短批注 | 支持 **纯图无字版** 或 **醒目手写短主标题（4–10 字）** |
| 构图张力 | 克制局部动作，占幅 45%–60% | **单一放大核心隐喻**，构图更聚焦、主体更有杂志封面存在感 |
| 裁切约束 | 四边 15%–20% 均匀留白 | 严格遵守目标平台的**安全区规则**（防转发裁切、防按钮遮挡） |

---

## 二、全平台媒体尺寸与安全区规范

根据用户指定的发布平台自动匹配比例与构图布局：

| 发布平台 / 场景 | 比例 | 推荐像素参考 | 构图与安全区铁律 | 默认文字模式 |
|---|---|---|---|---|
| **公众号头条封面** | `2.35:1`（或 `21:9`） | `900 × 383` / `1880 × 800` | **核心主体（山瑞师兄 + 主道具 + 可选标题）必须锁在中央 `1:1` 正方形安全区内**；左右两侧仅保留大片纯白留白或可被裁掉的延伸地平线，确保朋友圈/消息卡片裁成 `1:1` 时不裁头、不截字。 | 纯图无字（或极短 4–6 字居中标题） |
| **公众号次条 / 卡片 / 知识星球** | `1:1` | `1080 × 1080` | 居中单焦点强隐喻，四周留 15% 白边；若有标题放在上方留白区。 | 纯图无字 / 4–8 字短标题 |
| **博客 / Notion / X / 知乎 / 掘金头图** | `16:9` | `1376 × 768` / `1920 × 1080` | 左右分栏（左主标题 + 右核心隐喻，或居中大隐喻），四边留 15%–18% 纯白边距。 | 按需有字 / 无字 |
| **GitHub Social Preview / README Banner** | `2:1` | `1280 × 640` | 左侧醒目项目名/一句话口号，右侧山瑞师兄代表性隐喻动作，四周留 15% 白边，适配亮/暗模式卡片展示。 | 有字（项目名 + 极短副标） |
| **小红书 / 竖版图文首图** | `3:4` | `1080 × 1440` | **上 30%–35% 醒目手写大标题区 + 下 65%–70% 山瑞师兄大隐喻场景**；上下左右留 12%–15% 纯白边距，避免紧贴边缘。 | 有字（4–10 字手写粗墨大标题） |
| **B站 / YouTube / 视频号横版封面** | `16:9` | `1920 × 1080` | 高辨识度单隐喻 + 粗墨手写大标题（4–8 字），**右下角 15% 留空避开视频时长角标**。 | 有字 |
| **视频号 / 抖音 / Reels 竖版封面** | `9:16` | `1080 × 1920` | 核心画面与主标题**严格锁在画面中段 `3:4` 安全区**内，顶部留 18%、底部留 25% 纯白留白，彻底避开平台标题栏与底部文案/互动按钮遮挡。 | 有字 |

> **工程实操提示**：若所用生图模型不原生支持 `2.35:1` 或 `2:1` 超宽比例，直接按 `16:9` 生成并在 Prompt 中要求将主体锁在中央 `1:1` 安全区、上下留白，然后用纯白背景无损裁切或左右外扩白边至精确的 `2.35:1`（如 `1410×600`）或 `2:1`（`1280×640`）即可。

---

## 三、头图文字排版规则（严格避免廉价海报感）

1. **纯图无字版**：画布上**不出现任何文字**（或最多 1 个极简物件短标），完全靠放大版物理隐喻和山瑞师兄动作撑起杂志封面气场。
2. **有字编辑封面版**：
   - **字数极短**：主标题严格控制在 **4–10 个汉字**（可分 1–2 行，允许夹带 `AI / RAG / MCP` 等短英文词），绝不写长句或副标题小作文。
   - **字体气质**：清晰、有力、略带编辑书卷气的**粗墨黑手写体（`#11100F`）**，禁止发光立体字、渐变艺术字、荧光色边框、粗笨海报色块底板。
   - **唯一色彩强调**：可在主标题关键词下方画一道克制的**朱砂（`#D94E34`）**或**玉石绿（`#00A86B`）**手绘短横线/圈标，与山瑞师兄领边或道具点缀色呼应。

---

## 四、头图专用生图提示词模板

```text
Generate ONE standalone {aspect_ratio, e.g. 2.35:1 panoramic / 3:4 vertical portrait / 16:9 horizontal / 2:1 banner / 1:1 square / 9:16 vertical} editorial COVER illustration for a Chinese article.

Reference image rule (keep ONLY when attaching a reference image):
Use the attached reference image ONLY for Shanrui's facial identity, hairstyle, outfit details, and crisp 1A flat-spot-color ink linework. Completely IGNORE the reference image's props, crouching pose, and 16:9 layout; follow ONLY the new cover composition described below.

Visual DNA (1A Editorial Cover — Magazine Minimalism):
Pure flat white background (#FFFFFF). Clean, iconic New Yorker / Monocle editorial cover aesthetic — crisp hand-drawn black ink outlines (#11100F) with subtle organic pen character. All conceptual props must stay strictly crisp BLACK INK LINE ART on pure white paper with ZERO color fills, ZERO watercolor wash, and ZERO 3D metallic gradients, making Shanrui the unmistakable spot-colored visual anchor. NO gradients, NO paper texture, NO drop shadows, NO heavy poster backgrounds, NO UI frames.

Platform safe-zone & framing:
{根据平台填入安全区规则：
- 公众号 2.35:1: Keep Shanrui and the entire core metaphor strictly centered inside the middle 1:1 square safe zone of the wide 2.35:1 canvas, leaving expansive pure white breathing space on both far left and far right wings so square thumbnail cropping never cuts off Shanrui or key objects.
- 小红书 3:4: Place the bold handwritten Chinese title cleanly in the upper 30% white area and Shanrui's full conceptual scene in the lower 60%, preserving 12-15% clean white margins on all four sides.
- 博客/B站 16:9 或 GitHub 2:1: Clean balanced editorial spread with 15-18% pure white margins all around (for video covers keep the bottom-right corner completely blank).
- 竖版 9:16: Lock both title and Shanrui's action strictly inside the middle 3:4 safe zone, leaving at least 18% blank white at top and 25% blank white at bottom.}

Recurring IP character required:
Shanrui (山瑞师兄), ~4-head stylized 2D editorial-illustration young Chinese Daoist-modern practitioner: short spiky upward-swept black hair cropped cleanly above the ears, clean natural eyebrows, attentive eyes, subtle nose, thin mustache and neat pointed goatee. Hip-length open-front off-white cross-collar Chinese cardigan with cinnabar-red (#D94E34) trim ONLY on the lapel and sleeve cuffs — strictly PLAIN UNBORDERED CREAM BOTTOM HEM (NO thick red border along the bottom hem). Loose dark charcoal cuffed jogger pants and cream sneakers with a small cinnabar-red heel accent. Render Shanrui in crisp black ink outlines with clean flat spot colors only. Shanrui must be absorbed in ONE bold, instantly readable physical cover action with grounded physics and a natural candid mid-action expression (never stiffly posing or smirking at the camera).

Cover visual metaphor & action:
{一个概括全文核心冲突的放大版低科技物理隐喻 + 山瑞师兄的动作重心、朝向与单条干净地平线}

Functional accent color on props (0-1 color only):
{朱砂 #D94E34 / 玉石绿 #00A86B / 晴空青 #43C6F3 仅选 1 处克制点缀}

Cover typography:
{二选一：
- 纯图无字版: Strictly NO text, NO title, NO letters, and NO captions anywhere on the canvas.
- 有字封面版: Handwrite ONLY this exact bold clean black-ink Chinese editorial title "{主标题4-10字}" cleanly positioned in {位置，如 upper white area / left side}, optionally with ONE restrained hand-drawn {cinnabar #D94E34 / jade-green #00A86B} underline beneath the key word. No subtitles, no body paragraphs, no small tags.}

Strict negative constraints:
NO commercial poster gradients, NO neon/3D glowing text, NO colored background banners or text boxes, NO arrows or flowchart clutter, NO callout pointer lines, NO frames/borders, NO watermarks/signatures, NO floating unsupported objects, NO topknot/long hair/Hanfu sleeves/yin-yang symbols, NO red border along the bottom hem of the cardigan, NO anime sweat drops/sparkles/speech bubbles. Never print the character's name unless explicitly part of the title.
```

---

## 五、头图 QA 额外核验点（叠加通用 QA 清单）

- **公众号 `2.35:1`**：脑内把图从中间裁出一个正方形，确认山瑞师兄与核心隐喻 100% 落在正方形内、不切头不切核心物件。
- **小红书 `3:4` / 竖版 `9:16`**：缩到手机信息流卡片宽度，确认大标题 0.5 秒可读、零错字、没有被压缩到边缘。
- **高级感检查**：背景是否依然是纯粹清爽的 `#FFFFFF` 杂志留白？如果变成了俗气的网感营销大字报或色块海报，立刻重生成。
