# 日常优化

1. [improve-codebase-architecture](~/.agents/sources/mattpocock/skills/engineering/improve-codebase-architecture/SKILL.md) · 输入范围与行为基线。按原文调用 [codebase-design](~/.agents/sources/mattpocock/skills/engineering/codebase-design/SKILL.md)。需要用户选择方案时再加载 [grilling](~/.agents/sources/mattpocock/skills/productivity/grilling/SKILL.md) 和 [domain-modeling](~/.agents/sources/mattpocock/skills/engineering/domain-modeling/SKILL.md)。保留架构报告、证据和候选项。性能优化先记录可复现基线。
2. [retro](~/.agents/sources/mattpocock/skills/engineering/retro/SKILL.md) · 使用 [writing-for-agents](~/.agents/sources/mattpocock/skills/productivity/writing-for-agents/SKILL.md) 和本次会话的证据复盘。将有依据的结构问题、工具缺口、重复规则分开。授权实施时逐项验证，性能前后使用相同输入和环境。
3. [no-prose](~/.agents/sources/pstack/skills/no-prose/SKILL.md) · 只处理范围内的规则。按其要求加载 [principle-encode-lessons-in-structure](~/.agents/sources/pstack/skills/principle-encode-lessons-in-structure/SKILL.md)。需要盲测时按原文引用的 [Eval playbook](~/.agents/sources/pstack/skills/poteto-mode/playbooks/eval.md) 和 [Arena 分组、评审规则](~/.agents/sources/pstack/skills/arena/SKILL.md) 执行。没有实验权限或证据时保留原文，注明未完成。

仅审查时只给发现与建议，不修改项目。没有待处理的规则时明确说明。不能把未执行的评测或优化写成已验证。
