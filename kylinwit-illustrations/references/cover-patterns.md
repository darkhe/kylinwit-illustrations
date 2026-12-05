# 头图与封面模式规范（Cover & Header Mode · 独立杂志刊头版）

本规范用于 `kylinwit-illustrations` 的**文章头图 / 封面图 / 仓库 Banner** 生成。它与正文配图共享同一个 **「山瑞师兄」1A 人物与纯白黑线道具语言**，但刻意通过**暖瓷白纸面底色 + 专属头像杂志刊头 + 出血几何色块 + 人物破框层次**，让封面与纯白底正文配图在 0.1 秒内一眼分清——同源成套，又具备真正的独立专栏封面气场。

---

## 一、头图 vs 正文配图的四大明确分层

| 维度 | 正文配图（默认） | 头图 / 封面模式（独立杂志刊头版） |
|---|---|---|
| 背景底色 | **纯平白底 `#FFFFFF`**，无缝融入正文排版 | **暖瓷白纸面底色 `#F5EFE5`**（极轻暖白，带精装书/独立杂志印刷感，绝非脏旧泛黄） |
| 品牌刊头 | 无刊头 | 顶部全宽极简杂志刊头：左上 **`山瑞师兄简版头像圆标`（朱砂红圆底 + 黑白简版头像，官方资产 `<skill-dir>/assets/shanrui-avatar-logo.png`）+ 完整「山瑞师兄」**（四字完整不拆分、不加英文后缀），右上 **2–4 字中文栏目分类签**（如 `AI 思考` / `身体节律` / `AI 协作`，自动提炼、可指定或按需隐藏），下方一条极细 `#11100F` 水平分割线 |
| 色块与层次 | 严禁大色块背景；道具仅 0–1 处极克制点缀 | **1 个大面积哑光纯色几何色块**（朱砂 `#D94E34` / 玉石绿 `#00A86B` / 晴空青 `#43C6F3` 任选 1 色），向右侧或底部自然**出血裁切**（超宽 `2.35:1` 居中锚定）；山瑞师兄与道具**跨出/破出色块边缘**（Figure-Ground Overlap） |
| 标题与构图 | **严禁主标题**，2–6 处短批注；中远景占幅 45%–60% | 支持 **主副标题双层字阶**（4–10 字粗墨主标题 + 可选 6–12 字极简副标题）或 **纯图无字版**；推近中近景单一放大隐喻 |

---

## 二、全平台媒体尺寸、刊头与安全区规范

全平台默认统一启用**顶部全宽杂志刊头**（含公众号 `2.35:1` 头条），按平台精确锁定安全区：

| 发布平台 / 场景 | 比例 | 推荐像素参考 | 构图与安全区铁律 | 默认刊头与文字模式 |
|---|---|---|---|---|
| **公众号头条封面** | `2.35:1`（或 `21:9`） | `900 × 383` / `1410 × 600` | **核心主体（山瑞师兄 + 主道具 + 居中大色块锚点）必须 100% 锁在中央 `1:1` 正方形安全区内**；顶部采用**全宽刊头**，使左上 `[头像圆标] 山瑞师兄` 与右上栏目签自然落在中央 `1:1` 裁切框**外侧**——头条大图有完整杂志刊头，转发 `1:1` 卡片则干净裁出纯画面核心、不截半个字。 | **默认全宽顶部刊头 + 中央纯图无大标题** |
| **公众号次条 / 卡片 / 知识星球** | `1:1` | `1080 × 1080` | 顶部细线刊头 + 居中或右下出血几何色块，主体紧扣核心隐喻，四周留 10%–12% 干净边距。 | 默认完整刊头 + 4–8 字短标题（或纯图） |
| **博客 / Notion / X / 知乎 / 掘金头图** | `16:9` | `1376 × 768` / `1920 × 1080` | **顶部刊头 + 左右非对称杂志构图**：左侧粗墨主标题 + 极简副标题，右侧出血朱砂/青/绿大拱门或半圆 + 山瑞师兄破框动作。 | **默认完整杂志刊头 + 主副标题**（支持纯图版） |
| **GitHub Social Preview / README Banner** | `2:1` | `1280 × 640` | 顶部细线刊头 + 左侧项目名与一句话口号，右侧出血品牌色块 + 山瑞师兄核心隐喻动作，亮/暗模式卡片都一眼出挑。 | 默认完整刊头 + 项目名 + 一句话口号 |
| **小红书 / 竖版图文首图** | `3:4` | `900 × 1200` / `1080 × 1440` | **上 10% 极简刊头 + 上中 28% 主副标题区 + 下 62% 右下出血大拱门与山瑞师兄破框场景**；人物头部或道具自然破出弧线进入暖瓷白留白区。 | **默认完整杂志刊头 + 粗墨大标题 + 关键词手绘短下划线 + 可选副标题** |
| **B站 / YouTube / 视频号横版封面** | `16:9` | `1920 × 1080` | 同博客 `16:9` 杂志刊头构图，但**右下角 15% 保留干净色块/留白，严禁放关键脸部或文字**，避开视频时长角标。 | 默认完整杂志刊头 + 4–8 字大标题 |
| **视频号 / 抖音 / Reels 竖版封面** | `9:16` | `1080 × 1920` | 顶部刊头、主标题与核心画面**全部锁在画面中段 `3:4` 安全区内**，顶部留 18%、底部留 25% 暖瓷白留白，彻底避开平台标题栏与底部文案/按钮遮挡。 | 默认带刊头 + 4–8 字大标题 |

> **工程实操提示（像素级一致头像与 `2.35:1` 精准成图）**：
> 1. 官方透明底高清头像 Logo 存放在 `<skill-dir>/assets/shanrui-avatar-logo.png`（`512×512`）。生成封面时可同时附带该图作为头像徽章参考，或在生图后用脚本直接把 `shanrui-avatar-logo.png` 精准贴合到左上角圆标位置，实现跨篇 100% 像素级一致。
> 2. 若所用生图模型不原生支持 `2.35:1` 或 `2:1` 超宽比例，先按 `16:9` 生成纯画面核心（暖瓷白 `#F5EFE5` 底 + 居中大色块锚点锁在中央 `1:1` 安全区），再用脚本取精确背景色左右外扩至 `1410×600`（`2.35:1`）并叠加全宽顶部刊头（`shanrui-avatar-logo.png` + `山瑞师兄` + 右上栏目签 + 细黑线），最后切出中央 `600×600` 核验不裁头、不截字。

---

## 三、顶部杂志刊头与字体排版铁律

### 1. 顶部刊头规范（Masthead Lockup）
- **左上角（专属头像徽章 + 完整品牌名）**：
  - 左侧：官方 **山瑞师兄简版头像圆标**（`<skill-dir>/assets/shanrui-avatar-logo.png`：实心哑光朱砂红圆底 `#D94E34` + 极简高对比黑白版画风山瑞师兄头像，上翘短发、清朗眉眼、细胡与尖山羊胡、极简交领领口），**严禁把头像换成乱画的山峰图标或文字圆章**。
  - 右侧紧接：**完整连贯的四个深墨黑汉字 `山瑞师兄`**（干净现代黑体/优雅宋体，四字完整绝不拆开，**严禁附带英文 `KYLINWIT` 或多余圆点**）。
  - 圆标底部与下方细黑线之间保留清晰的呼吸间隙，绝不紧贴压线。
- **右上角（栏目分类签）**：默认放置 **2–4 个汉字** 的极细深墨灰/墨黑栏目分类签（按当前文章主题自动提炼，如 `AI 思考`、`身体节律`、`AI 协作`、`工具观察`、`系统方法`；用户可在指令中自定义栏目名，若用户说「不要右上角分类」则右上角保持纯留白）。
- **刊头底线与隔离铁律**：左右对齐的一条极细 `#11100F` 水平直线，将顶部刊头与下方封面正文清晰分隔，呈现 *Monocle* / 日系精装专栏感。**严禁任何下方元素（大几何色块顶端、拱门弧线、人物头顶、道具或主标题）触碰、穿透或覆盖这条横线**——横线下方必须保留至少约 **3%–5% 画布高度** 的纯暖瓷白 `#F5EFE5` 干净隔离带，上下通透不打架。

### 2. 主副标题字阶规范（拒绝廉价营销海报）
- **主标题**：严格控制在 **4–10 个汉字**（可自然分 1–2 行，允许 `AI / RAG / MCP` 等短英文词），采用有力、清爽、带编辑书卷气的**粗墨黑手写体或厚重宋体（`#11100F`）**。
- **副标题（可选）**：6–12 个汉字的一句短句（字号约为主标题的 1/3–2/5），冷静点题，绝不写多行小作文。
- **唯一色彩强调**：可在主标题关键词下方画一道克制的**同色系手绘笔触短横线**（如玉石绿或朱砂红），与大几何色块呼应。
- **严禁元素**：发光立体字、渐变艺术字、粗笨海报矩形色块底板、爆炸贴纸、多重阴影边框。

---

## 四、头图专用生图提示词模板（路线 3 专属头像杂志刊头版）

### 模板 A · 杂志刊头封面（适用 `16:9` / `3:4` / `1:1` / `2:1` / `9:16`）

```text
Generate ONE standalone {aspect_ratio, e.g. 16:9 horizontal / 3:4 vertical portrait / 1:1 square / 2:1 banner / 9:16 vertical} independent editorial MAGAZINE COVER illustration for a Chinese article, inspired by Monocle and refined Japanese hardcover magazine aesthetics.

Reference image rule (keep ONLY when attaching reference images):
- Use the character reference image (01-enough-is-enough.png) ONLY for Shanrui's facial identity, hairstyle, outfit details, and crisp 1A flat-spot-color ink linework; completely IGNORE its props, crouching pose, pure-white background, and layout.
- Use the official circular logo reference image (shanrui-avatar-logo.png, when attached) ONLY for the small circular Shanrui avatar badge in the top-left masthead.

Cover Visual DNA (Warm Porcelain Editorial Magazine Cover):
- Background: Clean flat warm archival porcelain paper background (#F5EFE5) — subtle calm warmth clearly distinguishing this cover from pure-white interior illustrations, completely clean and smooth (NO dirty grunge stains, NO heavy paper grain, NO gradients, NO drop shadows).
- Geometric brand color block (1 color only): Place ONE bold, flat, matte solid {cinnabar red #D94E34 / jade green #00A86B / sky cyan #43C6F3} geometric half-arch or asymmetric curve that bleeds cleanly off the right and bottom edges of the canvas.
- Figure-ground overlap: Shanrui and the crisp white-paper black-ink conceptual prop MUST intentionally cross or break out of the color block's boundary edge (e.g., Shanrui stepping out from the color field into the porcelain space, or his head/shoulders rising cleanly above the arch curve) for modern magazine depth.
- All conceptual props remain strictly crisp BLACK INK LINE ART (#11100F) filled with pure crisp WHITE (#FFFFFF) so they pop starkly against the matte brand color field.

Minimalist Top Magazine Masthead:
- Across the top of the canvas (with comfortable 5-6% top and side margins), draw ONE ultra-thin crisp horizontal black hairline rule (#11100F).
- Strictly protect the masthead hairline rule: leave a clean, empty warm-porcelain (#F5EFE5) breathing gap (~3-5% of canvas height) strictly BELOW the horizontal hairline rule so NO geometric color block, NO arch top, NO character hair, NO prop, and NO title ever touches, crosses, or overlaps the rule.
- Above the rule on the far top-left (with crisp breathing space above the rule): place the small solid cinnabar-red (#D94E34) circular avatar badge containing a bold simplified black-and-white graphic portrait of Shanrui (matching shanrui-avatar-logo.png: spiky short hair, mustache + pointed goatee, cross-collar neckline — NO generic mountain icons and NO Chinese character inside the circle), immediately followed to its right by the complete, intact, unbroken four crisp black Chinese characters "山瑞师兄" (strictly NO English text "KYLINWIT", NO splitting the name).
- Above the rule on the far top-right: {默认填：the clean, small, minimalist dark-ink Chinese column tag "{2-4字栏目签，如 AI 思考 / 身体节律 / 工具观察}" right-aligned to the rule | 若用户不要分类签则改为：leave the top-right above the rule completely blank}.

Platform safe-zone & typography:
- {根据平台填入构图：
  - 16:9 横版：Left side clean warm porcelain space holds the bold editorial Chinese title "{主标题，可分行}" in deep ink black (#11100F), with a smaller refined deck subline "{可选6-12字副标题}" underneath. Right side holds the bleeding matte color arch and Shanrui's active metaphor. (For Bilibili/video covers, keep bottom-right corner free of faces/text.)
  - 3:4 竖版：Upper-middle warm porcelain zone (below the masthead rule) holds the bold 2-line Chinese title "{主标题}" with ONE restrained matching-color hand-drawn brushstroke underline beneath the key phrase, plus an optional clean smaller deck line "{可选副标题}". Lower 60% holds the right-and-bottom-bleeding matte color arch with Shanrui and the white black-ink prop breaking dynamically above the curve.
  - 9:16 竖版：Lock the masthead, title, color block, and Shanrui strictly inside the middle 3:4 safe zone, leaving at least 18% blank #F5EFE5 at top and 25% blank #F5EFE5 at bottom.}

Recurring IP character required:
Shanrui (山瑞师兄), ~4-head stylized 2D editorial-illustration young Chinese Daoist-modern practitioner: short spiky upward-swept black hair cropped cleanly above the ears, clean natural eyebrows, attentive eyes, subtle nose, thin mustache and neat pointed goatee. Hip-length open-front off-white cross-collar Chinese cardigan with cinnabar-red (#D94E34) trim ONLY on the lapel and sleeve cuffs — strictly PLAIN UNBORDERED CREAM BOTTOM HEM (NO thick red border along the bottom hem). Loose dark charcoal cuffed jogger pants and cream sneakers with a small cinnabar-red heel accent. Render Shanrui in crisp black ink outlines with clean flat spot colors only. Shanrui must be caught mid-action in ONE bold, instantly readable physical cover metaphor with grounded physics and a natural candid expression (never stiffly posing or smirking at the camera).

Cover visual metaphor & action:
{一个概括全文核心冲突的放大版低科技物理隐喻 + 山瑞师兄的破框动作重心、朝向与干净地平线}

Strict negative constraints:
NO commercial poster gradients, NO neon/3D glowing text, NO heavy text boxes or stickers, NO English text "KYLINWIT", NO mountain-peak icons or text characters inside the red logo circle, NO splitting "山瑞师兄" into separate pieces, NO geometric color block / arch / character / prop touching, crossing, or overlapping the top masthead hairline rule, NO arrows or flowchart clutter, NO callout pointer lines, NO outer borders/frames, NO watermarks/signatures, NO floating unsupported objects, NO topknot/long hair/Hanfu sleeves/yin-yang symbols, NO red border along the bottom hem of the cardigan, NO anime sweat drops/sparkles/speech bubbles.
```

### 模板 B · 公众号头条超宽封面（`2.35:1` 全宽刊头 + 中央 `1:1` 安全区两步法）

> **最佳实践**：先用下方 Prompt 生成 `16:9` 纯核心画面（无字、主体严格锁在中央 `1:1` 安全区），再通过轻量脚本用精确背景色 `#F5EFE5` 外扩至 `1410×600`（`2.35:1`）并叠加全宽顶部刊头（左上 `<skill-dir>/assets/shanrui-avatar-logo.png` + `山瑞师兄`，右上 2–4 字栏目签，下方极细黑线）——这样既保证 `2.35:1` 头条大图拥有像素级一致的品牌刊头，又保证中央 `600×600` 转发卡片 100% 不截字、不切头。

```text
Generate ONE standalone 16:9 horizontal (to be extended to 2.35:1 WeChat panoramic cover with a full-width masthead added outside the center 1:1 crop) pure-visual editorial COVER centerpiece with NO text anywhere.

Reference image rule (keep ONLY when attaching a reference image):
Use the attached reference image ONLY for Shanrui's facial identity, hairstyle, outfit details, and crisp 1A flat-spot-color ink linework. Completely IGNORE the reference image's props, pose, pure-white background, and layout.

Cover Visual DNA & WeChat 1:1 Center Safe Zone:
- Background: Clean flat warm archival porcelain paper background (#F5EFE5) with ZERO texture, ZERO gradients, ZERO shadows.
- Centered geometric anchor: Place ONE large, flat, matte solid {sky cyan #43C6F3 / cinnabar red #D94E34 / jade green #00A86B} circle or rounded arch strictly centered inside the middle 1:1 square safe zone of the canvas, leaving at least 18% blank #F5EFE5 space at the very top for the masthead rule.
- Framing & Safe Zone: Keep Shanrui (and any crisp black-ink uncolored supporting character + pure-white black-ink conceptual prop) in a closer medium-close framing strictly inside the middle 1:1 square safe zone, slightly overlapping the circle's boundary for editorial depth, while leaving generous blank #F5EFE5 breathing space on both left and right wings.

Recurring IP character required:
Shanrui (山瑞师兄), ~4-head stylized 2D editorial-illustration young Chinese Daoist-modern practitioner: short spiky upward-swept black hair cropped cleanly above the ears, clean natural eyebrows, attentive eyes, thin mustache and neat pointed goatee. Hip-length open-front off-white cross-collar cardigan with cinnabar-red (#D94E34) trim ONLY on the lapel and sleeve cuffs — strictly PLAIN UNBORDERED CREAM BOTTOM HEM. Dark charcoal cuffed joggers, cream sneakers with small cinnabar heel accent. Natural candid mid-action expression, grounded physics on one clean horizontal ground line.

Cover visual metaphor & action:
{一个概括全文核心冲突的居中放大版低科技物理隐喻与动作}

Strict negative constraints:
Strictly NO text, NO title, NO letters, NO numbers anywhere on the canvas (masthead will be composited cleanly in post-processing). NO gradients, NO shadows, NO frames/borders, NO watermarks, NO topknot/long hair/Hanfu sleeves, NO red border along the bottom hem of the cardigan, NO anime sweat drops/sparkles/speech bubbles.
```

---

## 五、头图 QA 额外核验点（叠加通用 QA 清单）

- **专属头像刊头核验**：左上角是否严格为 **`[山瑞师兄朱砂圆底黑白头像] 山瑞师兄`**（头像清晰无变形、四字完整连贯不拆分、无 `KYLINWIT`、圆标与下方细线之间有明显呼吸间隙）？右上角栏目签是否清晰无错字且与底线齐平？
- **刊头防遮挡核验**：水平细黑线上下是否完全干净通透？下方大几何色块顶端、人物、道具与主标题是否都与横线保持清晰暖瓷白空隙（零触碰、零穿透、零覆盖）？
- **封面辨识度检查**：暖瓷白底色 `#F5EFE5` + 品牌几何大色块 + 人物破框层次是否完整到位？把它和纯白底正文配图并排放在一起，是否 0.1 秒就能区分谁是封面、谁是内页？
- **公众号 `2.35:1` 裁切核验**：把图从正中裁出一个 `1:1` 正方形，确认山瑞师兄与核心隐喻 100% 落在正方形内、不切头不切核心物件，且左上角刊头名与右上角栏目签完全落在 `1:1` 裁切框外侧不出现残字。
- **字阶与可读性**：缩到手机信息流卡片宽度，确认主标题 0.5 秒可读、零错字、没有贴边拥挤。
