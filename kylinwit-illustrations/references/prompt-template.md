# 生图提示词模板（山瑞师兄 · 1A 编辑点彩版）

> **重要防泄漏原则**：`主题`、`结构类型`、`核心观点` 只留在 Shot List 规划阶段，**绝不写入发给图像模型的 Prompt 正文里**，避免模型把这些元数据印到画布左上角。

每张图单独生成。若工具支持附带参考图，附带 `<skill-dir>/assets/examples/01-enough-is-enough.png` 并保留下方 `Reference image rule` 段落；若为纯文生图工具，直接删除 `Reference image rule` 一行即可。

```text
Generate ONE standalone {aspect_ratio, default: 16:9 horizontal} editorial article illustration.

Reference image rule (keep ONLY when attaching a reference image):
Use the attached reference image ONLY for Shanrui's facial identity, hairstyle, outfit details, and crisp 1A flat-spot-color ink linework. Completely IGNORE the reference image's props, crouching pose, and right-side placement; follow ONLY the new scene and placement described below.

Visual DNA (1A Editorial Ink Line + Spot Color):
Pure flat white background (#FFFFFF) with generous 18-20% empty white margins on all four sides (top, bottom, left, right); keep the entire working scene around 45-60% of the canvas. Crisp hand-drawn black ink outlines (#11100F) with subtle organic pen character — like a clean New Yorker / Monocle / Japanese magazine editorial illustration. Use a single clean ground line where needed (never conflicting double baselines). All conceptual props must stay strictly crisp BLACK INK LINE ART on pure white paper with ZERO color fills, ZERO watercolor wash, and ZERO 3D metallic gradients, contrasted cleanly against Shanrui's flat spot colors.

Recurring IP character required:
Shanrui (山瑞师兄), a stylized 2D editorial-illustration young Chinese Daoist-modern practitioner (~4 heads tall proportions — NOT a stick figure, NOT 3D/Pixar, NOT cute chibi/anime). Keep his exact invariant features: short spiky upward-swept black hair cropped cleanly above the ears, clean natural eyebrows, attentive eyes, subtle nose, thin mustache and neat pointed goatee. He wears a hip-length open-front off-white cross-collar Chinese cardigan with cinnabar-red (#D94E34) trim ONLY on the lapel and sleeve cuffs — strictly PLAIN UNBORDERED CREAM BOTTOM HEM (NO thick red border along the bottom hem of the cardigan). He wears loose dark charcoal cuffed jogger pants and cream sneakers with a small cinnabar-red heel accent. Render Shanrui in crisp black ink outlines with clean flat spot colors only (no heavy shading or 3D lighting). Shanrui must be fully absorbed in physically performing the core action with realistic body weight, grounded physics, and varied posture (crouching, kneeling, sitting, leaning back, striding, bracing — never standing stiffly beside an object just pointing or reaching passively). Let his face follow the moment naturally like a candid mid-action snapshot — never a blank poker face, never a forced posed smile/smirk.

Supporting characters (include ONLY when the concept requires 2+ people; omit for solo scenes):
Any secondary person must be drawn strictly in prop style — crisp black ink line art with pure white interior and ZERO color fills, distinct simple modern hair and plain clothes, NO goatee and NO Daoist cardigan, so Shanrui remains the sole spot-colored anchor.

Scene, placement & physical action:
{明确写出山瑞师兄的画面站位与朝向（左/中/右，朝左/朝右）、具体身体姿态与发力接触点、1-2 个低科技纯黑线稿物件、以及可信的物理因果关系}

Functional accent color on props (0-1 color by default; at most 2 only for explicit two-layer contrast):
{仅选 0-1 处克制点缀：朱砂 #D94E34 标关键卡点/裂缝/核对处；或 玉石绿 #00A86B 标清晰产出/有效变化；或 晴空青 #43C6F3 标衔接虚线/反馈气泡/参照线。注意避免把液体水花大片涂红以免像血迹}

Handwritten labels (render ONLY these exact short strings in clean dark-ink handwriting, anchored cleanly beside their targets; 2-6 labels total):
- "{文案1}" neatly {位置1，例如 above / beside / beneath ...}
- "{文案2}" neatly {位置2，例如 above / beside / beneath ...}

Strict negative constraints:
NO top-left title, NO structure-type label, NO arrows, NO callout pointer/leader lines, NO numbered step badges (①②③ or 1/2/3), NO frames/borders, NO watermarks or signatures, NO paper texture/beige wash/drop shadows/gradients, NO PPT slide layout, NO commercial flat vector style, NO realistic UI screenshots, NO floating unsupported objects or impossible physics, NO topknot/hair bun/long hair/wide flowing Hanfu sleeves/yin-yang symbols, NO red border along the bottom hem of the cardigan, NO anime sweat drops/anger veins/speed lines/speech bubbles/thought clouds/starry eyes. Represent tiny unreadable text on papers or scrolls as minimal wavy ink squiggles only — never gibberish pseudo-characters. Never print the character's name unless explicitly listed in the labels above.
```

## 图像编辑与迭代模板

### 1. 去掉多余标题、指引线或穿帮线条

```text
Edit the provided image. Remove ONLY {要删除的局部元素，例如: the handwritten title "流程图" in the top-left corner / the curved pointer line beneath "顺手加的" / the redundant upper horizontal background line}. Fill the removed area seamlessly with pure flat white (#FFFFFF) matching the surrounding blank canvas. Preserve everything else identically: Shanrui's face, outfit, pose, black-line props, accent mark, remaining labels, and framing. Do not add any new elements.
```

### 2. 修正动作参与感、姿态或物理逻辑

```text
{若支持图生图: Edit/Regenerate based on the provided image; 若纯文生图: Generate a fresh version of this scene} keeping the same core concept and 1A pure-white ink-and-spot-color style, but fix {具体问题，例如: make Shanrui kneel solidly on the left ledge pushing the wooden plank across instead of standing passively / remove the floating unsupported brick so physics is 100% grounded}. Keep generous 18-20% white margins on all four sides, keep props strictly crisp black line art on white, and let Shanrui's face follow the action naturally like a candid mid-action snapshot.
```

### 3. 校准人物穿搭（1A 素白下摆）与画风纯度

```text
Edit the provided image to strictly match the 1A Shanrui standard: ensure pure flat white background (#FFFFFF) with zero paper texture or shadows and generous white margins all around; ensure Shanrui has short spiky black hair, thin mustache + pointed goatee, off-white cardigan with cinnabar-red (#D94E34) trim ONLY on the lapel and sleeve cuffs and a PLAIN UNBORDERED CREAM BOTTOM HEM, dark charcoal cuffed jogger pants, and cream sneakers with a small red heel accent; keep all props strictly crisp black ink line art on white with no color fills or 3D shading. Preserve the scene, pose, and labels: {保留的标签文案}.
```
