# Quantum Pencil Skill · 极简超低温量子计算彩铅插画

一个供 Claude / 其他大模型图像生成使用的 Skill，用于生成 **极简 · 彩色铅笔 · 科普插画风** 的量子计算机 / 稀释制冷机配图。

![参考风格](assets/reference_style.png)

## 它能做什么

- 量子计算机科普图
- 稀释制冷机示意图
- 超低温实验装置插画
- 量子芯片在低温系统中的位置说明图
- 科技文章封面 / 章节配图
- 公众号、课程封面、科普海报配图

风格 DNA：彩铅手绘 · 米白纸底 · 冰蓝淡紫 · 大面积留白 · 不写实 · 不密集 · 不赛博。

## 用法

### 1. 在 Claude Skills 中使用

将本目录作为 Skill 加载（`SKILL.md` 即入口），Claude 会按其中的提示词模板生成插画或派发到图像模型。

### 2. 在任何图像生成工具中直接复用

- 中文 / 英文提示词模板见 [`SKILL.md`](SKILL.md)
- 注释版 / 无文字版 / 横版片段可按需拼接
- 负面提示词列表用于压制写实、赛博朋克、密集线缆等反风格元素
- `assets/reference_style.png` 可作为支持图生图工具的风格参考

## 目录结构

```
.
├── SKILL.md                    # Skill 主文档（提示词、风格 DNA、检查清单）
├── assets/
│   └── reference_style.png     # 参考风格图
├── LICENSE                     # MIT
└── README.md
```

## License

[MIT](LICENSE) — 自由使用、修改、二次分发。
