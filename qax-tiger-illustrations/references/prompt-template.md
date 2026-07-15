# 生图与改图模板

## 单图生成

将 `assets/tiger-fullbody-transparent.png` 作为角色参考图，并替换变量：

```text
Generate one standalone {aspect_ratio} Chinese cybersecurity illustration.

Use the provided tiger reference as the recurring character identity. Preserve these non-negotiable anchors: bright yellow anthropomorphic tiger; thick deep cobalt-blue crayon outlines; three stacked blue zigzag markings centered on the forehead; one broad blue eye-mask marking; white oval eyes with blue vertical pupils; white rounded muzzle; three pointed white cheek-fur tufts on each side; yellow ears with orange-red inner ears; blue cheek, arm, and tail stripes; curved striped tail; deep-blue short-sleeve polo shirt and navy trousers. Friendly, reliable, professional security-helper personality. Do not redesign the character.

Visual style:
Visible colored-pencil and oil-pastel grain, slightly uneven hand-filled color, tactile waxy strokes, warm white or clean white background, simple rounded hand-drawn forms. Palette dominated by safety yellow #FFC61A, cobalt blue #064DA8, navy #173B78, warm white #FFFDF2, with warning orange-red #F05A28 used sparingly. No smooth vector gradients, no 3D plastic rendering, no photorealism, no anime, no cyberpunk neon, no dense PPT infographic.

Theme: {主题}
Core security idea: {核心安全概念，确保专业准确}
Composition: {小虎的位置、动作、关键物件、风险或信息如何流动}
Character expression: {专注 / 警觉 / 耐心解释 / 克制庆祝}
Chinese handwritten labels: {3-6 个短标注}

Keep one core concept per image. Make the tiger perform the central security action. Keep the scene readable at article size. Do not add a title, logo, watermark, long paragraph, fake UI, or unrelated decoration. Preserve the exact tiger identity and crayon texture while allowing pose and props to change.
```

## 角色走样修复

```text
Edit the provided illustration without changing its composition or security meaning. Restore the tiger to match the character reference exactly: yellow body, cobalt-blue crayon outline, three stacked blue forehead zigzags, broad blue eye-mask marking, white muzzle and three white cheek-fur tufts per side, blue Polo shirt, navy trousers, striped curved tail, friendly professional expression, and visible colored-pencil texture. Change only the character identity errors. Preserve all correct objects, labels, paths, aspect ratio, and background.
```

## 局部编辑

```text
Edit only {指定区域或对象}. Preserve the tiger's identity, pose, facial expression, clothing, crayon texture, composition, other objects, readable Chinese labels, aspect ratio, and background exactly. Do not add new text, logos, or decorations.
```

## 去除错误文字

```text
Remove only the incorrect Chinese text "{文字}" and its underline or callout. Reconstruct the same surrounding crayon texture or clean background. Preserve the tiger, all other labels, objects, paths, composition, aspect ratio, and image quality. Do not add replacement text unless explicitly provided.
```

