# 极简超低温量子计算彩铅插画 Skill

## 目标

当用户需要生成“极简、手绘、彩色铅笔、科普配图感”的量子计算机或低温科研设备插画时，使用本 Skill。目标效果是：画面一眼能识别为量子计算/稀释制冷机，但不密集、不写实、不复杂，适合作为文章配图、课程封面、公众号插图或科普海报。

## 核心风格 DNA

- **媒介感**：彩色铅笔手绘、纸张纹理、轻微排线、柔和边缘。
- **构图**：正方形优先，主体居中或略偏左，四角和大面积背景留白。
- **复杂度**：极简化，不画满，不堆满线缆，不追求真实设备的全部细节。
- **主题符号**：吊灯式稀释制冷机、分层圆盘、少量竖杆、少量信号线、底部小量子芯片。
- **超低温意象**：浅蓝色冷雾、雪花、冰晶、淡紫色冷光、接近绝对零度的安静感。
- **色彩**：米白纸底、冰蓝、淡紫、靛蓝、金色、铜色，整体明亮、干净、冷静。
- **信息感**：可以加入少量中文注释和细引导线，但文字必须简短、稀疏、像科普图解。

## 适用场景

使用这个风格生成：

- 量子计算机科普图
- 稀释制冷机示意图
- 超低温实验装置插画
- 量子芯片在低温系统中的位置说明图
- 科技文章封面或章节配图
- 需要“科学、精密、冷感、但不压迫”的教育插画

## 默认画面结构

画面采用 1:1 正方形构图。

主体是一台极简化的吊灯式稀释制冷机：

1. 顶部：半透明浅蓝色圆筒，表示室温法兰、真空腔或外壳。
2. 上层金色圆盘：表示 50 K 预冷层。
3. 中上层圆盘：表示 4 K 层。
4. 中下层小圆盘：表示 Still 层。
5. 下层圆盘：表示 Cold Plate / Mixing Chamber 附近。
6. 最底部：小方形金色量子芯片，中心有蓝紫色微光。
7. 连接元素：少量金色竖杆、少量淡紫/蓝色细线，不要密集。
8. 背景：米白纸张，淡蓝冷雾，少量雪花和冰晶，保留大量空白。
9. 右侧可加注释：每一层用细虚线或浅蓝引线标注功能。

## 中文注释建议

如需要图解文字，只使用短标签，避免长句：

- 室温法兰 / 真空腔
- 50 K 层（预冷层）
- 4 K 层
- Still 层（~0.7–1 K）
- Cold Plate / Mixing Chamber
- 量子芯片（量子处理器）
- 最低温度：~10 mK
- 接近绝对零度

注意：图像模型可能会把中文文字画错。若用户对文字准确性要求很高，优先生成无文字版本，并在后期排版软件中添加文字。

## 通用提示词模板

将 `{主题}`、`{是否带注释}`、`{用途}` 替换为具体需求。

```text
正方形构图，极简彩色铅笔手绘插画，米白色纸张纹理背景，画面干净留白，主题是{主题}。中央是一台简化的吊灯式稀释制冷机，顶部半透明浅蓝色真空圆筒，下方有几层金色和铜色圆盘，少量竖直支撑杆，少量淡蓝和淡紫色信号线，最底部是一个小小的量子芯片，芯片中心发出柔和的蓝紫色微光。周围有淡淡的冰蓝色冷雾、稀疏雪花、冰晶和轻柔曲线，表现超低温、接近绝对零度。整体风格安静、精密、科学、科普图解感，不拥挤，不复杂，四角留白，细腻彩铅排线，柔和光感，适合作为{用途}。{是否带注释}
```

## 英文提示词模板

英文提示词通常更稳定，可以作为图像生成主提示词：

```text
A square-format minimal colored-pencil hand-drawn illustration on warm off-white paper texture. The subject is {subject}. In the center, show a simplified chandelier-like dilution refrigerator: a translucent pale-blue vacuum cylinder at the top, several clean gold and copper circular plates below, a few vertical support rods, only a small number of pale blue and violet signal lines, and a tiny square quantum chip at the bottom with a soft blue-purple glow. Add subtle cryogenic imagery: pale icy mist, sparse snowflakes, small ice crystals, and gentle flowing cold-air pencil strokes. Keep the composition airy with generous white space in all four corners. The mood is calm, precise, scientific, educational, and ultra-cold. Minimal detail, no clutter, no dense cables, no photorealism, no 3D render. {annotation_instruction}
```

## 注释版提示词片段

当需要图解标注时，在提示词末尾追加：

```text
Add a small number of neat Chinese educational labels on the right side with thin pale-blue leader lines. Use short labels only: 室温法兰 / 真空腔, 50 K 层, 4 K 层, Still 层, Cold Plate / Mixing Chamber, 量子芯片. Keep the labels sparse, elegant, and secondary to the illustration.
```

## 无文字版提示词片段

当需要后期自己加字或避免文字错误时，在提示词末尾追加：

```text
No text, no labels, no logos. Leave clean blank space on the right side and in the corners for later typography.
```

## 横版配图提示词片段

当需要文章横版配图时追加：

```text
Wide horizontal composition, 16:9 aspect ratio. Place the simplified quantum refrigerator on the right third of the image, leave large clean blank space on the left for title text, keep the corners airy, with subtle pale-blue cryogenic mist and sparse snowflakes.
```

## 负面提示词 / 避免项

生成时明确避免：

```text
Avoid dense cables, overly complex machinery, crowded laboratory backgrounds, realistic photo style, 3D rendering, cyberpunk neon overload, server racks, ordinary computer cases, dark sci-fi mood, excessive glowing particles, messy annotations, heavy black outlines, full-page details, text covering the artwork.
```

## 直接可用示例：带中文注释的正方形图解

```text
正方形构图，极简彩色铅笔手绘插画，米白色纸张纹理背景，画面干净留白。中央是一台简化的吊灯式量子计算机稀释制冷机，顶部半透明浅蓝色真空圆筒，下方有五层简洁的金色和铜色圆盘，少量竖直支撑杆，少量淡蓝和淡紫色信号线，最底部是一个小小的金色量子芯片，芯片中心发出柔和蓝紫色微光。周围有淡淡冰蓝冷雾、稀疏雪花、冰晶和轻柔冷气曲线，表现超低温、接近绝对零度。右侧加入少量整洁中文科普标注，用细浅蓝引线指向每一层，标签包括：室温法兰 / 真空腔、50 K 层、4 K 层、Still 层、Cold Plate / Mixing Chamber、量子芯片。整体安静、精密、科学、清爽，不拥挤，不复杂，四角留白，细腻彩铅排线，柔和光感。
```

## 直接可用示例：无文字版正方形配图

```text
A square-format minimal colored-pencil hand-drawn illustration on warm off-white paper texture. A simplified quantum computer dilution refrigerator hangs vertically in the center: a translucent pale-blue vacuum cylinder at the top, five clean gold and copper circular plates, a few vertical support rods, only a small number of pale blue and violet signal lines, and a tiny square quantum chip at the bottom glowing softly in blue-purple. Add subtle ultra-cold imagery: pale icy mist, sparse snowflakes, tiny ice crystals, and gentle flowing cold-air pencil strokes. Keep the composition airy with generous white space in all four corners. Calm, precise, scientific, educational, elegant, minimal. No text, no labels, no logos, no clutter, no dense cables, no photorealism, no 3D render.
```

## 质量检查清单

生成后检查：

- 是否是正方形或用户指定比例？
- 画面是否留白充足，四角没有被画满？
- 是否看得出是吊灯式稀释制冷机？
- 线缆是否足够少，不显得密密麻麻？
- 底部是否有小量子芯片？
- 是否有超低温意象：雪花、冷雾、冰蓝色、淡紫光？
- 是否保持彩色铅笔手绘质感，而不是照片、3D 渲染或赛博朋克？
- 如果有文字，文字是否简短、位置清楚、没有喧宾夺主？

## 参考图

本 Skill 附带一张参考图：`assets/reference_style.png`。使用支持参考图的图像生成工具时，可将该图作为风格参考；如果不支持参考图，则使用上方提示词即可。
