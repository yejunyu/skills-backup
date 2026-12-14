# 小需求

1. [in-your-own-words](~/.agents/sources/pstack/skills/in-your-own-words/SKILL.md) · 以原始需求和项目现状为输入，得到一句可验收的目标。修复先在真实入口复现，记录原表现和期望结果。
2. [tdd](~/.agents/sources/mattpocock/skills/engineering/tdd/SKILL.md) · 把目标和复现条件交给该技能，按正文实现改动，回原入口复验并检查正常路径。无可执行逻辑的文案、样式或配置直接验证实际效果，说明未运行测试的原因。
3. [correct](~/.agents/sources/pstack/skills/correct/SKILL.md) · 输入根因和回归证据，检查是否存在反复出现的同类错误。没有重复证据时不新增约束。有证据时仅在本次授权范围内修复并用旧反例与正常样例验证。

交付原场景和回归结果。无法复现或证据不足时说明限制。
