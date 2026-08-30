# 八讲六爻解读 · liuyao-eight-lesson-interpreter

> 按《基础知识》《起卦》《增删一至六》八讲录音课程的封闭规则，读取卦面与问题并生成可核对的判断。每次解卦强制先给出「不含术语的总结」。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Skill](https://img.shields.io/badge/skill-opencode%20%7C%20claude--code-blue)](SKILL.md)

本仓库完整收录本地 `~/.config/opencode/skills/liuyao-eight-lesson-interpreter` 的 Skill 内容，开箱即用，支持 [OpenCode](https://opencode.ai) 与 [Claude Code](https://docs.anthropic.com/claude-code) / 其他兼容 Agent Skills 的平台。

---

## 特性

- **封闭课程边界**：只使用本仓库 `SKILL.md` + `references/` 明写的八讲规则，不混入其他流派、神煞或外部记忆
- **截图即读**：支持排盘截图 / 照片 / 文字排盘，自动归一为 `初爻→上爻` 内部记录
- **强制白话先行**：每次对具体卦面作答，第一节必为 `## 不含术语的总结`（3–6 句白话，零术语）
- **权限先于吉凶**：先画清日月/动变/暗动的作用箭头，再谈旺衰与合冲
- **可核对输出**：区分 `卦面事实 / 课程明示规则 / 案例类推 / 安全边界`，不足时明确说缺什么
- **高风险保护**：医疗/法律/财务等题只给趋势，不作诊断、证据或收益保证

## 目录结构

```
.
├── SKILL.md                      # Skill 主契约（强制输出格式、判断主线、读取规则）
├── references/
│   ├── chart-and-lookup.md       # 五行/六亲/世应/投币/六合六冲/旬空 硬表
│   ├── interpretation-engine.md  # 取用/作用权限/元忌仇/力量平衡/白话翻译
│   ├── timing-and-strength.md    # 月日/旺衰/空破/进退/长生墓绝/时间窗口
│   ├── special-patterns.md       # 合住/三合/三刑/反吟伏吟/整卦化生克/六神/游魂归魂
│   ├── course-cases.md           # 课程案例判断链与 7 项前向行为测试
│   └── source-audit.md           # 八份文字稿来源审计、ASR 归一、已降级内容
└── agents/
    └── openai.yaml               # OpenAI / Codex 侧显示名与默认提示词
```

## 快速安装

### OpenCode

```bash
# 1. 克隆
git clone https://github.com/lemonteaau/liuyao-eight-lesson-interpreter.git

# 2. 以 Skill 形式安装（任选其一）
# 方式 A：直接放到用户 skills 目录
mkdir -p ~/.config/opencode/skills
cp -r liuyao-eight-lesson-interpreter ~/.config/opencode/skills/

# 方式 B：项目级安装
cp -r liuyao-eight-lesson-interpreter .opencode/skills/
```

重启 `opencode` 后，在对话中显式触发：

> 使用 $liuyao-eight-lesson-interpreter，根据我给出的卦面和问题做解读。

或在 `opencode.json` 中配置 skills 自动发现。

### Claude Code

```bash
mkdir -p ~/.claude/skills
cp -r liuyao-eight-lesson-interpreter ~/.claude/skills/
# 或项目级
mkdir -p .claude/skills
cp -r liuyao-eight-lesson-interpreter .claude/skills/
```

触发词相同，或直接 `/skill liuyao-eight-lesson-interpreter`。

## 使用方法

1. **准备卦面**：优先提供完整软件排盘截图（含月支/日支/旬空/六爻六亲地支/动变/世应）。若只有六次投币结果，按课程背面数记录法提供。
2. **说明问题**：谁问、问谁、问什么（人/钱/职位/关系…）、关心的时间范围。
3. **在对话中指定本 Skill**：例如  
   `按八讲课程帮我看这个卦：[贴图] 问下周面试能否通过`  
   或显式调用 `$liuyao-eight-lesson-interpreter`
4. **阅读输出**：第一节必为 `## 不含术语的总结`，直接给倾向与建议；后续 `## 课程内判断` / `## 时间与现实核对` 再展开术语与可核对条件。

> 未提供月日/旬空/动变等关键字段时，Skill 会保留白话总结并列出所需补项，不靠模型记忆手算。

## 输出契约（节选自 SKILL.md）

```markdown
## 不含术语的总结
# 3–6 句白话，直接回答倾向/支持/阻力/建议，零术语

## 课程内判断
- 核心对象：...
- 主要支持：...
- 主要阻力：...
- 变化与结果：...

## 时间与现实核对
...
```

无课程内应期依据时，只写“这套课程没有给出足够的具体时间依据”。

## 课程边界与免责

- 本 Skill 仅为《增删》体系八讲课程的规则封装，不代表任何科学或宿命结论
- 不用卦象证明疾病、死亡、怀孕、犯罪、出轨、法律结果、投资收益等现实事实
- 医疗/法律/财务/人身安全等高风险问题，请以检查检测、正式文件、专业意见和当事人沟通为准
- 古例中的死亡/重刑等断语不会作为新问题的结论复现

## 开发与校验

```bash
# 检视 Skill 完整性
ls -R .
cat SKILL.md
```

参考 `references/course-cases.md` 末尾的 7 项前向测试（输出契约/信息不足/变爻越权/静爻越权/医疗高风险/结构冲突/反吟）做回归。

## 许可

[MIT](LICENSE) © Terry Cheng

## 致谢

- 课程来源：2026-08-22 由 Sokki 生成的八份文字稿（约 70,459 字符），详见 `references/source-audit.md`
- 原 Skill 维护于 `~/.config/opencode/skills/liuyao-eight-lesson-interpreter`
