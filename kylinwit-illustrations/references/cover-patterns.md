# 头图与封面模式规范（Cover & Header Mode · 独立杂志刊头版）

本规范用于 `kylinwit-illustrations` 的**文章头图 / 封面图 / 仓库 Banner** 生成。它与正文配图共享同一个 **「山瑞师兄」1A 人物与纯白黑线道具语言**，但刻意通过**暖瓷白纸面底色 + 品牌杂志刊头 + 出血几何色块 + 人物破框层次**，让封面与纯白底正文配图在 0.1 秒内一眼分清——同源成套，又具备真正的独立专栏封面气场。

---

## 一、头图 vs 正文配图的四大明确分层

| 维度 | 正文配图（默认） | 头图 / 封面模式（独立杂志刊头版） |
|---|---|---|
| 背景底色 | **纯平白底 `#FFFFFF`**，无缝融入正文排版 | **暖瓷白纸面底色 `#F5EFE5`**（极轻暖白，带精装书/独立杂志印刷感，绝非脏旧泛黄） |
| 品牌刊头 | 无刊头 | 顶部极简杂志刊头：左上 **`朱砂圆标「山」+ 瑞师兄`**（圆标里的「山」直接充当姓名首字，不重复写「山瑞师兄」，不加英文后缀），右上 **2–4 字中文栏目分类签**（如 `AI 思考` / `身体节律` / `工具观察`，自动提炼、可指定或按需隐藏），下方一条极细 `#11100F` 水平分割线 |
| 色块与层次 | 严禁大色块背景；道具仅 0–1 处极克制点缀 | **1 个大面积哑光纯色几何色块**（朱砂 `#D94E34` / 玉石绿 `#00A86B` / 晴空青 `#43C6F3` 任选 1 色），向右侧或底部自然**出血裁切**；山瑞师兄与道具**跨出/破出色块边缘**（Figure-Ground Overlap） |
| 标题与构图 | **严禁主标题**，2–6 处短批注；中远景占幅 45%–60% | 支持 **主副标题双层字阶**（4–10 字粗墨主标题 + 可选 6–12 字极简副标题）或 **纯图无字版**；推近中近景单一放大隐喻 |

---

## 二、全平台媒体尺寸、刊头与安全区规范

根据用户指定的发布平台自动匹配比例、刊头策略与安全区：

| 发布平台 / 场景 | 比例 | 推荐像素参考 | 构图与安全区铁律 | 默认刊头与文字模式 |
|---|---|---|---|---|
| **公众号头条封面** | `2.35:1`（或 `21:9`） | `900 × 383` / `1410 × 600` | **核心主体（山瑞师兄 + 主道具 + 居中大色块锚点）必须 100% 锁在中央 `1:1` 正方形安全区内**；左右两侧仅保留大片暖瓷白 `#F5EFE5` 呼吸留白或延伸地平线，确保朋友圈/消息卡片裁成 `1:1` 时不裁头、不截字。 | **默认纯图无字、无刊头**（防 `1:1` 裁切误伤边缘；若用户明确要刊头可按需开启） |
| **公众号次条 / 卡片 / 知识星球** | `1:1` | `1080 × 1080` | 顶部细线刊头 + 居中或右下出血几何色块，主体紧扣核心隐喻，四周留 10%–12% 干净边距。 | 默认带刊头 + 4–8 字短标题（或纯图） |
| **博客 / Notion / X / 知乎 / 掘金头图** | `16:9` | `1376 × 768` / `1920 × 1080` | **顶部刊头 + 左右非对称杂志构图**：左侧粗墨主标题 + 极简副标题，右侧出血朱砂/青/绿大拱门或半圆 + 山瑞师兄破框动作。 | **默认完整杂志刊头 + 主副标题**（支持纯图版） |
| **GitHub Social Preview / README Banner** | `2:1` | `1280 × 640` | 顶部细线刊头（或左侧项目名 + 极简一句话口号），右侧出血品牌色块 + 山瑞师兄核心隐喻动作，亮/暗模式卡片都一眼出挑。 | 默认带项目名 + 一句话口号（刊头按需） |
| **小红书 / 竖版图文首图** | `3:4` | `900 × 1200` / `1080 × 1440` | **上 10% 极简刊头 + 上中 28% 主副标题区 + 下 62% 右下出血大拱门与山瑞师兄破框场景**；人物头部或道具自然破出弧线进入暖瓷白留白区。 | **默认完整杂志刊头 + 粗墨大标题 + 关键词手绘短下划线 + 可选副标题** |
| **B站 / YouTube / 视频号横版封面** | `16:9` | `1920 × 1080` | 同博客 `16:9` 杂志刊头构图，但**右下角 15% 保留干净色块/留白，严禁放关键脸部或文字**，避开视频时长角标。 | 默认完整杂志刊头 + 4–8 字大标题 |
| **视频号 / 抖音 / Reels 竖版封面** | `9:16` | `1080 × 1920` | 顶部刊头、主标题与核心画面**全部锁在画面中段 `3:4` 安全区内**，顶部留 18%、底部留 25% 暖瓷白留白，彻底避开平台标题栏与底部文案/按钮遮挡。 | 默认带刊头 + 4–8 字大标题 |

> **工程实操提示**：若所用生图模型不原生支持 `2.35:1` 或 `2:1` 超宽比例，直接按 `16:9` 生成（主体严格锁在中央 `1:1` 安全区、暖瓷白 `#F5EFE5` 背景），再用脚本取背景精确 RGB 值（`#F5EFE5`）左右无损外扩/上下微裁至精确的 `2.35:1`（如 `1410×600`）或 `2:1`（`1280×640`），最后切出中央 `1:1` 预览核验不裁头。

---

## 三、顶部杂志刊头与字体排版铁律

### 1. 顶部刊头规范（Masthead Lockup）
- **左上角（固定品牌印记）**：1 枚精致的实心朱砂红圆标（`#D94E34`），内部反白写清晰的中文「**山**」字，紧接右侧平排 3 个干净利落的深墨黑中文「**瑞师兄**」（即 **`[山] 瑞师兄`**——圆标里的「山」直接作为名字首字，**严禁重复写「山瑞师兄」**，**严禁附带英文 `KYLINWIT` 或多余圆点**）。
- **右上角（栏目分类签）**：默认放置 **2–4 个汉字** 的极细深墨灰/墨黑栏目分类签（按当前文章主题自动提炼，如 `AI 思考`、`身体节律`、`工作流`、`工具观察`、`系统方法`；用户可在指令中自定义栏目名，若用户说「不要右上角分类」则右上角保持纯留白）。
- **刊头底线**：左右对齐的一条极细 `#11100F` 水平直线，将顶部刊头与下方封面正文清晰分隔，呈现 *Monocle* / 日系精装专栏感。

### 2. 主副标题字阶规范（拒绝廉价营销海报）
- **主标题**：严格控制在 **4–10 个汉字**（可自然分 1–2 行，允许 `AI / RAG / MCP` 等短英文词），采用有力、清爽、带编辑书卷气的**粗墨黑手写体或厚重宋体（`#11100F`）**。
- **副标题（可选）**：6–12 个汉字的一句短句（字号约为主标题的 1/3–2/5），冷静点题，绝不写多行小作文。
- **唯一色彩强调**：可在主标题关键词下方画一道克制的**同色系手绘笔触短横线**（如玉石绿或朱砂红），与大几何色块呼应。
- **严禁元素**：发光立体字、渐变艺术字、粗笨海报矩形色块底板、爆炸贴纸、多重阴影边框。

---

## 四、头图专用生图提示词模板（路线 3 杂志刊头版）

### 模板 A · 杂志刊头封面（适用 `16:9` / `3:4` / `1:1` / `2:1` / `9:16`）

```text
Generate ONE standalone {aspect_ratio, e.g. 16:9 horizontal / 3:4 vertical portrait / 1:1 square / 2:1 banner / 9:16 vertical} independent editorial MAGAZINE COVER illustration for a Chinese article, inspired by Monocle and refined Japanese hardcover magazine aesthetics.

Reference image rule (keep ONLY when attaching a reference image):
Use the attached reference image ONLY for Shanrui's facial identity, hairstyle, outfit details, and crisp 1A flat-spot-color ink linework. Completely IGNORE the reference image's props, crouching pose, pure-white background, and layout; follow ONLY the new magazine cover composition described below.

Cover Visual DNA (Warm Porcelain Editorial Magazine Cover):
- Background: Clean flat warm archival porcelain paper background (#F5EFE5) — subtle calm warmth clearly distinguishing this cover from pure-white interior illustrations, completely clean and smooth (NO dirty grunge stains, NO heavy paper grain, NO gradients, NO drop shadows).
- Geometric brand color block (1 color only): Place ONE bold, flat, matte solid {cinnabar red #D94E34 / jade green #00A86B / sky cyan #43C6F3} geometric half-arch or asymmetric curve that bleeds cleanly off the right and bottom edges of the canvas.
- Figure-ground overlap: Shanrui and the crisp white-paper black-ink conceptual prop MUST intentionally cross or break out of the color block's boundary edge (e.g., Shanrui stepping out from the color field into the porcelain space, or his head/shoulders rising cleanly above the arch curve) for modern magazine depth.
- All conceptual props remain strictly crisp BLACK INK LINE ART (#11100F) filled with pure crisp WHITE (#FFFFFF) so they pop starkly against the matte brand color field.

Minimalist Top Magazine Masthead:
- Across the top of the canvas (with comfortable 5-6% top and side margins), draw ONE ultra-thin crisp horizontal black hairline rule (#11100F).
- Above the rule on the far top-left: a small solid cinnabar-red (#D94E34) circular stamp containing the crisp white Chinese character "山", immediately followed to its right by ONLY the three crisp black Chinese characters "瑞师兄" (reading together as "山瑞师兄" without repeating "山", and strictly NO English brand text).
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
NO commercial poster gradients, NO neon/3D glowing text, NO heavy text boxes or stickers, NO English text "KYLINWIT", NO repeating "山" after the red "山" circle seal, NO arrows or flowchart clutter, NO callout pointer lines, NO outer borders/frames, NO watermarks/signatures, NO floating unsupported objects, NO topknot/long hair/Hanfu sleeves/yin-yang symbols, NO red border along the bottom hem of the cardigan, NO anime sweat drops/sparkles/speech bubbles.
```

### 模板 B · 公众号头条超宽纯图封面（`2.35:1` 安全区专用）

```text
Generate ONE standalone 16:9 horizontal (to be cleanly extended/cropped to 2.35:1 WeChat panoramic cover) pure-visual editorial COVER illustration with NO text anywhere.

Reference image rule (keep ONLY when attaching a reference image):
Use the attached reference image ONLY for Shanrui's facial identity, hairstyle, outfit details, and crisp 1A flat-spot-color ink linework. Completely IGNORE the reference image's props, pose, pure-white background, and layout.

Cover Visual DNA & WeChat 1:1 Center Safe Zone:
- Background: Clean flat warm archival porcelain paper background (#F5EFE5) with ZERO texture, ZERO gradients, ZERO shadows.
- Centered geometric anchor: Place ONE large, flat, matte solid {sky cyan #43C6F3 / cinnabar red #D94E34 / jade green #00A86B} circle or rounded arch strictly centered inside the middle 1:1 square safe zone of the canvas.
- Framing & Safe Zone: Keep Shanrui (and any crisp black-ink uncolored supporting character + pure-white black-ink conceptual prop) in a closer medium-close framing strictly inside the middle 1:1 square safe zone, slightly overlapping the circle's boundary for editorial depth, while leaving generous blank #F5EFE5 breathing space on both left and right wings so 1:1 WeChat card cropping never clips heads or key objects.

Recurring IP character required:
Shanrui (山瑞师兄), ~4-head stylized 2D editorial-illustration young Chinese Daoist-modern practitioner: short spiky upward-swept black hair cropped cleanly above the ears, clean natural eyebrows, attentive eyes, thin mustache and neat pointed goatee. Hip-length open-front off-white cross-collar cardigan with cinnabar-red (#D94E34) trim ONLY on the lapel and sleeve cuffs — strictly PLAIN UNBORDERED CREAM BOTTOM HEM. Dark charcoal cuffed joggers, cream sneakers with small cinnabar heel accent. Natural candid mid-action expression, grounded physics on one clean horizontal ground line.

Cover visual metaphor & action:
{一个概括全文核心冲突的居中放大版低科技物理隐喻与动作}

Strict negative constraints:
Strictly NO text, NO title, NO masthead, NO letters, NO numbers anywhere on the canvas. NO gradients, NO shadows, NO frames/borders, NO watermarks, NO topknot/long hair/Hanfu sleeves, NO red border along the bottom hem of the cardigan, NO anime sweat drops/sparkles/speech bubbles.
```

---

## 五、头图 QA 额外核验点（叠加通用 QA 清单）

- **刊头防错核验**：左上角是否严格为 **`[山] 瑞师兄`**（红圆标里一个「山」+ 右侧「瑞师兄」三个字，无多余「山」、无 `KYLINWIT`、无乱码）？右上角栏目签是否清晰无错字且与底线齐平？
- **封面辨识度检查**：暖瓷白底色 `#F5EFE5` + 出血几何大色块 + 人物破框层次是否完整到位？把它和纯白底正文配图并排放在一起，是否 0.1 秒就能区分谁是封面、谁是内页？
- **公众号 `2.35:1` 裁切核验**：把图从正中裁出一个 `1:1` 正方形，确认山瑞师兄与核心隐喻 100% 落在正方形内、不切头不切核心物件。
- **字阶与可读性**：缩到手机信息流卡片宽度，确认主标题 0.5 秒可读、零错字、没有贴边拥挤。
