# today-nature-figure

```yaml
skill: nature-figure
repo: https://github.com/AlibabaDamo888/today-nature-figure
for: Today (todayai.cn) local skill
category: academic
what: "论文配图：用 Python/R 画多面板图、封面图，调字号/配色/分辨率到投稿级，可复用上游 style 规范。"
use_when:
  - "论文主图、多面板配图"
  - "把数据画成投稿级图"
not_for:
  - "仪表盘、交互图"
  - "只算统计不画图（用 nature-statistics）"
triggers:
  - "画论文配图"
  - "这个图怎么排版"
  - "做个多面板图"
skill_path: ~/.today/skills/user/nature-figure/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-nature-figure.git ~/.today/skills/user/nature-figure
commands:
  - "读 references/upstream-skill.md 的完整流程（Yuan1z0825/nature-skills）"
input: "数据 + 目标期刊图规"
output: "绘图代码 + 预览说明 + 图注草稿"
runtime: "纯提示词（写作/审稿类）；含脚本的子技能只带文档，见 README 实测"
upstream: https://github.com/Yuan1z0825/nature-skills
upstream_stars: "58,491"
upstream_license: Apache-2.0
license: Apache-2.0
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills)（2026-12-28：58,491 ★ · Apache-2.0）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-nature-figure.git ~/.today/skills/user/nature-figure
```

## 实测（2026-12-28，Today Linux 沙箱）

纯提示词为主；上游包内 scripts/tests 未搬（只在 references 留原文），本版不运行脚本。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[Yuan1z0825/nature-skills](https://github.com/Yuan1z0825/nature-skills)

## 许可证

Apache-2.0，见 `LICENSE`。
