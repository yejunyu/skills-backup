# 大需求

按序调用以下七个技能，每个阶段读原文并执行。进入下一步前检查交付物。若用户仅要指定阶段，遵守范围。任务暂停后复用已有证据，不重复创建规格、工单或验证技能。

1. [reframe](~/.agents/sources/pstack/skills/reframe/SKILL.md) · 输入用户原话、项目资料及限制。将该技能产出的准确需求描述、依据和歧义传给下一步。
2. [grilling](~/.agents/sources/mattpocock/skills/productivity/grilling/SKILL.md) · 输入改写稿，核实事实，取得关键选择和用户确认。保留已决定、未决定的边界。没有共识的内容不写成定案。
3. [to-spec](~/.agents/sources/mattpocock/skills/engineering/to-spec/SKILL.md) · 输入确认后的决策和下方的跟踪配置。按技能模板形成规格，记录规格路径和可核验的用户行为。
4. [to-tickets](~/.agents/sources/mattpocock/skills/engineering/to-tickets/SKILL.md) · 读取实际规格。获得用户对拆分的确认后，按同一跟踪配置产出独立任务。将任务路径、依赖和对应验收条件交给开发阶段。
5. [tdd](~/.agents/sources/mattpocock/skills/engineering/tdd/SKILL.md) · 按依赖逐项执行，记录对应行为的失败、通过、重构和回归证据。把已实现路径与仍需真实验证的行为交给下一步。
6. [create-verification-skill](~/.agents/sources/pstack/skills/create-verification-skill/SKILL.md) · 调用生成器检查项目。已有适用的验证技能时打开并运行它，避免重复创建。确实缺少时按原文生成项目级验证技能并实际运行。保留真实用户路径、预期、实测和证据。失败回到相应任务修复重验，单纯生成文件不算验收。
7. [handoff](~/.agents/sources/mattpocock/skills/productivity/handoff/SKILL.md) · 输入前六步的路径、决策和证据，生成脱敏交接文件。交付文件路径，列出通过项、未验证项和风险。

## 规格和任务的跟踪配置

第 3、4 步先读取原作者的[本地跟踪规范](~/.agents/sources/mattpocock/skills/engineering/setup-matt-pocock-skills/issue-tracker-local.md)及[状态词表](~/.agents/sources/mattpocock/skills/engineering/setup-matt-pocock-skills/triage-labels.md)。默认使用该本地 Markdown 跟踪方式，状态为 `ready-for-agent`。项目已有合适的本地约定时沿用。否则使用本次任务独立的系统临时目录作为跟踪根，在其下使用 `.scratch/<feature-slug>/spec.md` 和 `.scratch/<feature-slug>/issues/`。把根路径交给后续步骤及用户，不改仓库设置。仅在用户明确授权时才用远端跟踪器。用户要求只讨论时不写文件、不发布。
