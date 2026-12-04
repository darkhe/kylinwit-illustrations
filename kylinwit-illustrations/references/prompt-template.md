# 生图提示词模板（山瑞师兄 · 1A 编辑点彩版）

每张图单独生成。根据正文内容替换变量，不要把多张图拼在一起。如果生图工具支持附加风格参考图，建议附上 `assets/examples/01-enough-is-enough.png` 锁定角色长相与 1A 笔触，同时明确声明「仅参考画风与人物，不复用参考图的物件和构图」。

```text
Generate ONE standalone 16:9 horizontal Chinese editorial article illustration.

Visual DNA (1A Editorial Ink Line + Spot Color):
Pure flat white background (#FFFFFF). Absolutely NO paper texture, NO beige/cream tint, NO watercolor wash background, NO drop shadows, NO gradients, NO complex scenery. Crisp hand-drawn black ink outlines (#11100F) with subtle organic pen character — like a clean New Yorker / Monocle / Japanese magazine editorial illustration. Generous empty pure-white breathing space: keep the entire working scene around 45%-60% of the canvas with broad calm blank white space around and above. Props and conceptual objects must stay strictly crisp BLACK INK LINE ART on pure white paper (no color fills, no shading, no 3D metallic gradients), contrasted against the lightly flat-colored main character.

Recurring IP character required:
Shanrui (山瑞师兄), a stylized 2D editorial-illustration young Chinese Daoist-modern practitioner (~4 heads tall proportions — NOT a stick figure, NOT 3D/Pixar, NOT cute chibi/anime). Keep his exact signature features: upward-swept spiky dark hair, expressive clean eyebrows, lively observant eyes, subtle nose, thin mustache and neat pointed goatee. He wears an off-white cross-collar Chinese cardigan robe with clean cinnabar-red (#D94E34) lapel and cuff trim, loose dark charcoal cuffed jogger pants, and cream sneakers with a small cinnabar-red heel accent. Render Shanrui in crisp black ink linework with clean, restrained flat spot colors only (no heavy shading or 3D lighting). Shanrui must physically perform the core conceptual action with realistic leverage — never standing passively in the corner as decoration. Avoid stiff blank poker faces: match his eyebrows, gaze direction, and subtle mouth expression naturally to the physical effort or wit of the moment (restrained, warm, alive editorial nuance — never exaggerated anime/meme faces).

Character expression:
{微表情：根据动作选择——了然浅笑（单眉轻挑+嘴角轻扬）/ 认真发力（眉心微蹙+眼微眯+嘴角抿紧）/ 笃定微笑（眉眼舒展+温和浅笑）/ 专注温润（低眉聚焦+柔和笑意）/ 好奇挑眉 / 无奈淡笑}

Theme:
{正文配图主题}

Structure type:
{结构类型：Workflow / 系统局部 / 前后对比 / 角色状态 / 概念隐喻 / 方法分层 / 地图路线 / 小漫画分镜}

Core idea:
{这张图要表达的核心意思}

Composition:
{具体画面：山瑞师兄在哪里、以什么姿势发力、核心低科技物件是什么、物理变化或因果关系如何体现}

Suggested elements:
{元素1} / {元素2} / {元素3}

Chinese handwritten labels:
{标注词1} / {标注词2} / {可选标注词3}

Color use:
Black ink (#11100F) for all linework, white-interior conceptual props, and neat handwritten Chinese labels. Flat restrained spot colors on Shanrui only (cinnabar-red #D94E34 trim, dark charcoal hair/pants, soft off-white tunic, light natural skin tone). On the props, use at most ONE tiny restrained functional accent color: cinnabar-red (#D94E34 / #FF5A36) for key focal points/problems/matches, OR jade-green (#00A86B) for achieved balance/effective change, OR sky-cyan (#43C6F3) for feedback/alignment/reference marks.

Constraints:
One image explains only one core idea. Keep Chinese handwritten labels minimal (2-5 short phrases, 2-6 characters each) in clean dark ink. Do not write a title in the top-left corner. Do not write the structure type on the image. Do not use heavy flowchart arrows, boxes, PPT layouts, commercial vector style, realistic UI screenshots, or cute mascot styling. Do not copy prior example compositions unless explicitly requested; invent a fresh low-tech metaphor for this specific article. Never print the character's name unless it is part of the user's requested label.
```

## 图像编辑提示

### 去掉左上角标题或多余文字

```text
Edit the provided image. Remove only the handwritten title "{要删除的文字}" and any underline from the top-left corner. Fill that area with pure flat white (#FFFFFF) matching the surrounding blank canvas. Preserve everything else exactly: Shanrui's face, outfit, pose, black-line props, accent mark, remaining labels, and 16:9 composition. Do not add any new elements.
```

### 强化山瑞师兄的核心动作参与感

```text
Regenerate this 16:9 editorial illustration with the same core idea and clean white 1A ink-and-spot-color style, but make Shanrui (山瑞师兄) directly perform the physical action that drives the metaphor rather than standing beside it. Keep props strictly pure white with black ink outlines and at most one tiny accent mark, preserve generous white space, and give Shanrui a natural, lively micro-expression (eyebrows, gaze, mouth) that clearly matches the physical action instead of a stiff blank face.
```

### 校准人物与 1A 清爽画风

```text
Regenerate this illustration keeping the exact same metaphor and Chinese labels, but strictly enforce the 1A editorial style: pure flat white background (#FFFFFF) with zero paper texture or shadows, crisp black ink outlines, Shanrui in clean flat spot color (~4-head proportions with spiky upward hair, thin mustache + pointed goatee, off-white robe with cinnabar-red trim, dark charcoal jogger pants, cream sneakers), and all conceptual props rendered purely as crisp black line art on white without color fills or 3D shading.
```
