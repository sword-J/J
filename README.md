# README.md

This repository now targets Codex skills and keeps the original Claude version only as migration source material.

## 项目概述

本项目是一个 **Codex skill**，提供专业的中国传统八字命理分析能力。当前可供 Codex 使用的技能定义在 `.codex/skills/bazi-analysis/`，原 `.claude/skills/bazi-analysis/` 保留为迁移参考。项目本身没有构建系统、测试框架或编译步骤。

## 项目结构

```text
.codex/skills/bazi-analysis/
├── SKILL.md                 # Codex skill 主说明
├── agents/openai.yaml       # Codex UI 元数据
└── references/
    ├── city-longitude.md    # 全国主要城市经度表（真太阳时校正用）
    ├── 节气表.md             # 节气精确时间（月柱/起运计算用）
    ├── 地支藏干表.md          # 十二地支藏干完整表
    ├── 冲合刑害表.md          # 六冲、六合、三合、三刑、六害速查表
    └── 格局详解.md           # 八正格、从格、专旺格判断细则
```

## 技能调用机制

技能通过 `.codex/skills/bazi-analysis/SKILL.md` 的 frontmatter 触发：
- **触发条件**：用户提供出生信息（姓名、性别、出生日期、出生时间、出生地）并请求命理分析
- **触发关键词**：八字、命理、大运、流年、排盘、用神、格局、运势预测、四柱、五行分析、算命

## 分析流程架构（十步法）

`SKILL.md` 定义了完整的分析链路，顺序不可跳过：

| 步骤 | 内容 | 关键依赖 |
|------|------|----------|
| 第一步 | 信息采集与真太阳时校正 | `references/city-longitude.md` |
| 第二步 | 四柱排盘（年月日时柱） | 以立春/节为界换年月 |
| 第三步 | 五行力量量化统计 | 天干100%/本气75%/中气50%/余气25%/月令×1.5 |
| 第四步 | 日主强弱判断 | 子平正宗体系 |
| 第五步 | 格局与用神确定 | `references/格局详解.md` / `references/地支藏干表.md` |
| 第六步 | 大运排列（至少8步） | 阴阳年+性别决定顺逆 |
| 第七步 | 当前大运分析 | 前5年天干/后5年地支 |
| 第八步 | 流年逐年分析 | `references/冲合刑害表.md` |
| 第九步 | 人生节点预判 | 五行对应脏腑速查 |
| 第十步 | 综合建议 | 用神五行对应行业/方位/颜色 |

## 迁移说明

- Codex 版本已放在 `.codex/skills/bazi-analysis/`
- 原 Claude 版本暂时保留在 `.claude/skills/bazi-analysis/`，便于比对与回溯
- `agents/openai.yaml` 已补充，便于 Codex UI 展示技能名称、简介与默认提示

## 修改技能时的注意事项

- **SKILL.md 是权威来源**：分析步骤、推导顺序、质量检查清单均以 Codex 版本为准
- **参考文件按需读取**：详细资料放在 `references/`，避免把大量静态知识直接堆进 `SKILL.md`
- **质量检查清单**：每次分析完成前须逐一确认 SKILL.md 末尾的10项检查项，特别是真太阳时校正、大运顺逆方向、流年生克依据
- **免责声明**：每次分析末尾必须附上 SKILL.md 中的免责声明模板

## 扩展技能时的建议方向

- 在 `SKILL.md` 对应步骤章节中修改分析逻辑，例如细化流年分析粒度
- 在 `references/` 下新增参考文件，并在 `SKILL.md` 中补充使用时机
- 如需新增其他命理体系，建议新增独立 skill 或独立章节，而不是破坏现有十步法主链路
