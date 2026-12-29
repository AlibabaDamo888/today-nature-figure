---
name: nature-figure
description: "论文配图：用 Python/R 画多面板图、封面图，调字号/配色/分辨率到投稿级，可复用上游 style 规范。用户说「画论文配图」时用。"
metadata:
  version: "today.1"
  today:
    category: academic
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# nature-figure（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：论文主图、多面板配图
- **用**：把数据画成投稿级图
- **不用**：仪表盘、交互图
- **不用**：只算统计不画图（用 nature-statistics）

## 怎么做

1. 先说清：期刊要求（宽度、字体、分辨率）、几个面板、要传达的一句话。
2. 给代码（matplotlib/ggplot2 风格），注释每处设置。
3. 检查：字号、字重、色盲友好、误差线/重复点是否显示。

## 规则

- 不美化数据；误差线、样本量必须标。
- 配色用可色盲辨识组合。
