# Skills 清单

换机时按下面命令安装或更新。本仓库只记来源和用法，不保存公开 skill 的文件快照。

换机只恢复中文开发工作流时，直接看 [dev-flow 换机安装](#dev-flow-换机安装)。下方通过 `npx skills` 安装的其他技能需要 Node.js。装完重启 Codex，或重新打开 Cursor。

```bash
npx skills update -g -y          # 更新已装的全部全局 skill
npx skills find <关键词>         # 搜索；目录 https://skills.sh/
```

---

## dev-flow 换机安装

可以把下面这句话交给新电脑上的 AI。

> 请按本仓库 README 的「dev-flow 换机安装」配置三条中文工作流。先检查已有安装，复用同源仓库，保留个人配置。只装这部分，不要安装后面的工具清单。用临时样例验证上游技能确实被调用，并报告两套来源的版本。

### 首次安装

[dev-flow](./dev-flow/SKILL.md) 只负责选流程和传递结果。三份 [playbook](./dev-flow/playbooks/) 直接引用用户目录中两套上游技能，依赖模板和参考资料也从原仓库读取。需要 Git，无需 Node.js、ZIP、安装脚本或全局 AGENTS.md。

1. 在本机长期保留这份 skills-backup 仓库。进入仓库根目录，确认有 `dev-flow/SKILL.md`。检查下方三个目标，连同软链接一起检查。命令适用于 macOS / Linux 的空目标，已有项按下一节处理。
2. 安装 [pstack 镜像](https://github.com/backnotprop/pstack) 和 [Matt Pocock](https://github.com/mattpocock/skills) 的完整上游目录，再链接本仓库的入口。两个来源放在技能自动发现目录外，避免把全部子技能暴露给普通请求。

```sh
mkdir -p "$HOME/.agents/sources" "$HOME/.agents/skills"
git clone --depth 1 https://github.com/backnotprop/pstack.git "$HOME/.agents/sources/pstack"
git clone --depth 1 https://github.com/mattpocock/skills.git "$HOME/.agents/sources/mattpocock"
ln -s "$PWD/dev-flow" "$HOME/.agents/skills/dev-flow"
```

3. 确认 `~/.agents/skills/dev-flow/SKILL.md` 可读。客户端若不扫描该目录，将它的用户技能目录下的 `dev-flow` 链接到同一入口，例如 Claude Code 的 `~/.claude/skills/dev-flow`。不支持链接时只复制本仓库的 `dev-flow/`，以后更新入口需重新复制。Windows 上使用对应的用户主目录和目录联接。
4. 重新打开会话。若客户端不识别中文口令，手动选择 `dev-flow` 再发送请求。只点名入口时按任务自动选流程。需要确认时在原会话回答。普通开发、部署、验收和讨论口令不应进入流程。

### 已有安装与更新

- 同源 Git 仓库可以直接复用。若在其他位置，将上面对应的空目标链接到该仓库根目录。核对 `git remote get-url origin`、分支和 `git status --short`。出现本地改动、分叉、不同来源或同名目录时保留现场，避免强制覆盖。旧版入口含内置 skills 时，先移到技能搜索目录外保存，再链接新入口。已正确指向的链接不用重建。
- 更新时在工作区干净的前提下分别执行下列命令。skills-backup 中的入口通过链接生效。上游更新后新会话直接读取新文件，无需重打包。只更新下方清单中的独立插件或运行 `npx skills update` 不会更新这两个 Git 目录。

```sh
git pull --ff-only
git -C ~/.agents/sources/pstack pull --ff-only
git -C ~/.agents/sources/mattpocock pull --ff-only
```

### 让 AI 验收

先检查入口和三份 playbook 的全部路径，核对技能名称及上游来源。两套都有 tdd，工作流选用 Matt 的 `skills/engineering/tdd`。如果上游改名或移动，说明缺失的路径和受影响阶段，核实替代项后再更新链接。不要复制旧版正文来补缺。

每条用独立会话和临时样例运行，核对实际读取的上游文件、测试输出和交付物。禁止操作真实部署、外部工单或生产数据。

| 口令示例 | 依次调用 | 核对结果 |
| --- | --- | --- |
| 小需求 修复等于补货线时库存清单和计数漏项 | in-your-own-words → tdd → correct | 复现漏项，测试先失败再通过 |
| 大需求 为账本添加分类汇总和 CSV 导出 | reframe → grilling → to-spec → to-tickets → tdd → create-verification-skill → handoff | 确认需求后核对规格、任务、实际导出、回读和交接 |
| 日常优化 检查重复判断、补回归测试并精简规则 | improve-codebase-architecture → retro → no-prose | 核对报告、回归保护和保留的操作限制 |

再去掉「小需求」口令做一次对照，检查是否打开了 playbook 或执行了子技能。若客户端倾向于提前提及入口，可在个人规则中选填下句。

> 仅在我明确选择 dev-flow，或将「小需求」「大需求」「日常优化」「帮我想想」「打磨需求」「防止再犯」「交接」「说人话」用作开头口令时加载它。只延续同一未完成任务。普通请求或讨论口令时不加载、不提及。

---

## 新机器安装

### 编程

```bash
# 公开 skill
npx skills add github/awesome-copilot -g -y -s excalidraw-diagram-generator

# Matt Pocock 工程套件（安装时务必带上 setup-matt-pocock-skills）
npx skills add mattpocock/skills -g -y

# 用图把当前话题讲清楚
npx skills add https://github.com/humanlayer/skills -g -y --skill show-me

# 输出风格：i-have-adhd（装了不自动生效，要显式开）
npx skills add ayghri/i-have-adhd -g -y                        # Codex / Cursor / 通用
cp -R ~/.cursor/skills/i-have-adhd ~/.workbuddy/skills/        # WorkBuddy：npx skills 不认，手动复制后重启
~/.bun/bin/pi install https://github.com/ayghri/i-have-adhd    # Pi 原生包（pi 不在 PATH，二进制在 ~/.bun/bin/pi）

# 自维护：学习教练（本仓库）
# 复制 learning-coach/ 到 ~/.codex/skills/learning-coach
# Cursor 再用一份：~/.cursor/skills/learning-coach/

# 自维护：Figma 高保真还原（独立仓库）
# git clone https://github.com/yejunyu/figma-ui-fidelity-kit.git
# cd figma-ui-fidelity-kit && ./install.sh --with-figwright && ./doctor.sh

# 工具（不是 npx skills）
# brew install rtk && rtk init -g --codex     # Cursor: rtk init -g --agent cursor
# Codex Ponytail:
#   codex plugin marketplace add DietrichGebert/ponytail
#   codex plugin add ponytail@ponytail
# pstack（Cursor 插件，聊天里）:
#   /add-plugin pstack
# AnySearch（会要你粘贴 API key）:
# ./scripts/install-anysearch.sh
```

### 非编程（Obsidian）

```bash
# kepano，4 个
npx skills add kepano/obsidian-skills -g -y \
  -s defuddle,obsidian-bases,obsidian-cli,obsidian-markdown

# Axton 可视化，3 个（替代 json-canvas）
npx skills add axtonliu/axton-obsidian-visual-skills -g -y

# 文档/代码库 → Obsidian 知识库 → 测验
npx skills add RoundTable02/tutor-skills -g -y
```

---

## 编程

### 日常写代码：Matt Pocock

来源：[mattpocock/skills](https://github.com/mattpocock/skills)

小而可组合的工程 skill，不接管整个开发流程。装完后，**每个仓库先跑一次** `/setup-matt-pocock-skills`：选 issue tracker（GitHub / Linear / 本地文件）、triage 标签、文档存放位置。

最常用的一条线：

1. **对齐**：改代码前用 `/grill-with-docs`。它会追问方案，并顺手维护项目的 `CONTEXT.md` 和 ADR（共享术语，减少 agent 啰嗦）。非代码话题用 `/grill-me`。
2. **落成规格**：讨论清楚后 `/to-spec`（写成 issue），或 `/to-tickets`（拆成带依赖的小票）。
3. **实现**：`/implement`。它按约定的缝用 `/tdd`（先红后绿），结束前用 `/code-review`（标准轴 + 规格轴，两个子 agent 并行）。
4. **卡住**：难 bug 或变慢用 `/diagnosing-bugs`（先做出能复现的红灯，再缩小、假设、打点、修、补回归）。
5. **太大**：一轮会话装不下的工作用 `/wayfinder`，在 tracker 上画决策地图，一次只解一张票。
6. **不知道用哪个**：`/ask-matt`。某句话没听懂：`/wait-what`。换会话：`/handoff`。

隔几天跑一次 `/improve-codebase-architecture`：扫「接口小、行为深」的加深机会，出 HTML 报告，再挑一个 grilling。它是巡检，不会替你拆泥球。

| 你说 | 它做什么 |
| --- | --- |
| `/grill-with-docs` | 追问 + 更新领域文档 |
| `/tdd` | 红-绿-重构，一次一个垂直切片 |
| `/code-review` | 对照仓库规范和原规格审 diff |
| `/prototype` | 用可丢弃的原型回答设计问题 |
| `/research` | 查一手来源，写成带引用的 Markdown |
| `/wizard` | 生成只有人能做的步骤的交互 bash（填 key、点控制台） |

### 把当前话题画出来：show-me

来源：[humanlayer/skills](https://github.com/humanlayer/skills) 的 `show-me`

只在你点名时用（不会自动抢对话）。说 `/show-me` 或「画一下」。它少写散文，用最小的图说明当前问题：伪代码、调用树、组件树、文件树、Mermaid，或一个聚焦的 HTML 文件并打开。一次通常只用一两种，不要全上。

### 其它 skill

#### excalidraw-diagram-generator

[github/awesome-copilot](https://github.com/github/awesome-copilot/tree/main/skills/excalidraw-diagram-generator)

说「画流程图 / 架构图 / 思维导图 / 时序图」，它产出可在 Excalidraw 打开的 `.excalidraw`。支持流程图、关系图、思维导图、架构、数据流、泳道、类图、时序、ER。Obsidian 里手绘风格用下面的 `excalidraw-diagram`。

#### i-have-adhd

[ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd)

改的是**回复的形状**，不是写代码的方法。默认装了不生效，必须显式开：

- Codex：`$i-have-adhd`
- Cursor / WorkBuddy：`/i-have-adhd`
- Pi：`/i-have-adhd` 切换，状态栏出现 `● ADHD ON`；`pi --adhd` 直接以该模式启动；`stop adhd mode` 或 `normal mode` 关

十条规则的要点：第一行就是能执行的动作；多步就编号、每步一个动作；结尾只留一个两分钟内能做的下一步；每轮重述「第 3 步 / 共 5 步」；时间给具体单位，不说「一会儿」；压住跑题，第二件事等第一件做完再单独提；错误只说位置、原因、修法；列表不超过 5 条；不要开场白和收尾客套。

想默认常开：Pi 用 `touch ~/.pi/agent/.i-have-adhd-always`（或写 `~/.pi/agent/i-have-adhd.json` 的 `alwaysOn: true`）；其它 agent 把那 10 条贴进各自的 User Rules / `AGENTS.md`。常开之前先想清楚——它会一直改所有回复的语气。

### 自维护

#### learning-coach

本仓库 [`learning-coach/`](./learning-coach/)。一个入口，按目标选择两种模式：

| 模式 | 用途 | 例子 |
| --- | --- | --- |
| 简报 | 多视角检索、梳理分歧和盲点，交付修订后的一页判断 | 「用 learning-coach 帮我了解这个领域，只要简报」 |
| 课程 | 提炼核心概念、排课、讲解与练习、测验过关、结业任务和速查表 | 「用 learning-coach 系统学 xxx，边学边做，不要直接给答案」 |

简报之后可以继续进入课程，沿用同一份材料和进度。练习和测验由用户作答；没有掌握证据不记为通过。

新主题默认放在 `~/code/learning/<主题>/`，按阶段保存简报、课程、大纲、作业、速查表和进度。已有项目 `.learning/`、`loop.md` 或 `path.md` 时继续原位置，不自动迁移或复制。

检索使用当前环境已有的工具；偏好的工具不可用时说明后使用已有替代，不依赖额外安装的搜索技能。这里只保存技能文件，使用前按需要复制到客户端的技能目录；本次合并不会安装到客户端。

#### figma-ui-fidelity

[yejunyu/figma-ui-fidelity-kit](https://github.com/yejunyu/figma-ui-fidelity-kit)

```bash
git clone https://github.com/yejunyu/figma-ui-fidelity-kit.git
cd figma-ui-fidelity-kit
./install.sh --with-figwright
./doctor.sh
```

Figma 桌面版导入 [Figwright](https://github.com/awdr74100/figwright/releases/latest) 插件，打开目标文件并保持 Connected。不要只丢截图。

工作流：给**精确节点链接**、**真实路由**和**视口**（例如 1440×900 与 375×812）。实现以 Figma 结构为准，验收以页面截图 diff 为准。在被测项目里装 Playwright，全局装 `odiff-bin`，再用 kit 里的 `scripts/shoot.mjs` 和 `scripts/diff.sh`。触发词：`figma`、`还原这个 Frame`、`UI 还原`、`走查`。

### 工具（不是 Agent Skill）

#### RTK

[rtk-ai/rtk](https://github.com/rtk-ai/rtk)

压缩 agent 读到的 **shell 输出**（`git`、`ls`、测试日志），不是整张账单。

```bash
brew install rtk
rtk init -g --codex              # Codex
rtk init -g --agent cursor       # Cursor；若报 ~/.claude 不存在，先 mkdir -p ~/.claude
```

之后 agent 跑 `git status` 会被改写成 `rtk git status`，返回压缩结果。看节省：`rtk gain`。内置的 Read/Grep 不经过这个 hook。crates.io 上另有同名包，用 Homebrew 或官方安装脚本。

#### Ponytail

[DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail)

让 agent 少写代码：能复用就不新建，能一行就不写框架。

```bash
# Codex
codex plugin marketplace add DietrichGebert/ponytail
codex plugin add ponytail@ponytail
# 然后在 /hooks 里信任它的两个生命周期钩子，开新线程

# Cursor：先 clone，再
node ponytail/scripts/cursor-hooks.js install
```

对话里发 `/ponytail lite`、`/ponytail full`、`/ponytail ultra` 或 `/ponytail off` 切换强度。需要本机有 `node`。

#### pstack

来源：[cursor/plugins `pstack/`](https://github.com/cursor/plugins/tree/main/pstack)。Cursor 插件，不要用 `npx skills add`。

聊天里 `/add-plugin pstack`。日常只记两个命令：先 `/setup-pstack` 选模型，再 `/poteto-mode` 说目标和可检查的完成条件。其余 skill 由 mode 按 playbook 调用。新话题要说 `new task`，否则会接着上一件做。

用法、和本仓库其它 skill 的接法见 [`research/pstack.md`](./research/pstack.md)。

#### AnySearch

[认证](https://www.anysearch.com/docs/auth) · [MCP](https://www.anysearch.com/docs/mcp-install) · [Skill](https://www.anysearch.com/docs/skill-install)

统一搜索，不绑某一个 agent。带 key 走付费配额；key 无效会 401/403，不会悄悄变成匿名。**本仓库不存 API key**；换机后重新跑脚本粘贴。key 只写到本机 `~/.anysearch/.env` 和各 skill 目录的 `.env`。

```bash
./scripts/install-anysearch.sh
```

脚本会打开控制台让你粘贴 key，再逐项问装到哪（回车是装，`n` 是跳过）：

- skill：`~/.codex/skills/anysearch`、`~/.agents/skills/anysearch`、`~/.cursor/skills/anysearch`
- WorkBuddy：脚本不认。从上面某个目录复制到 `~/.workbuddy/skills/anysearch`，然后重启
- MCP：各客户端自己的配置，见[安装文档](https://www.anysearch.com/docs/mcp-install)。脚本这一步只写入 Cursor 的 `~/.cursor/mcp.json`（`mcp-remote` + Bearer）；Codex 在 `~/.codex/config.toml`

装完重载对应的客户端。之后让那个 agent 用 AnySearch 搜，而不是自己猜 API 参数。

### Codex 自带（一般不用从这里装）

| Skill | 用途 |
| --- | --- |
| `openai-docs` | 查 OpenAI 官方文档（MCP） |
| `skill-creator` | 新建 skill |
| `skill-installer` | 从 GitHub 装 skill |

仓库：[openai/skills](https://github.com/openai/skills) 的 `skills/.system`。

---

## 非编程（Obsidian）

现阶段除了 Obsidian，其余一律放编程。

### kepano 四件套

来源：[kepano/obsidian-skills](https://github.com/kepano/obsidian-skills)

| Skill | 什么时候 | 怎么用 |
| --- | --- | --- |
| `obsidian-markdown` | 写/改库里的 `.md` | 直接让它处理 wikilink、embed、callout、properties；不要当普通 Markdown 乱改 |
| `obsidian-bases` | 写 `.base` | 视图、过滤、公式、汇总 |
| `obsidian-cli` | 在已打开的 Obsidian 里搜笔记、改属性、调试插件 | 先 `obsidian help`；常用 `obsidian search`、`read`、`create`、`daily:append` |
| `defuddle` | 用户给了普通网页 URL，要读正文 | 用 `defuddle parse <url> --md`，不要用网页抓取把导航一起吞进来。`.md` 链接直接抓原文 |

### 可视化三件套

来源：[axtonliu/axton-obsidian-visual-skills](https://github.com/axtonliu/axton-obsidian-visual-skills)

替代原先的 `json-canvas`。说「画 Canvas / Mermaid / Excalidraw」时用；默认写进 Obsidian 库。

| Skill | 什么时候 | 怎么用 |
| --- | --- | --- |
| `obsidian-canvas-creator` | 写 `.canvas`（思维导图或自由布局） | 说「Canvas」「思维导图」；它会调间距、上色、分组，避免节点重叠 |
| `mermaid-visualizer` | 要流程图 / 时序图 / 状态图，并在 Obsidian 里渲染 | 说「Mermaid」「时序图」；内置语法纠错 |
| `excalidraw-diagram` | 要手绘风格图，在 Obsidian 里打开 | 说「Excalidraw」「画图」；默认出 `.md`。独立 `.excalidraw` 仍用编程侧的 `excalidraw-diagram-generator` |

### tutor-skills

[RoundTable02/tutor-skills](https://github.com/RoundTable02/tutor-skills)

把文档或代码库变成 Obsidian StudyVault，再用测验暴露知识盲区。两步：

1. `/tutor-setup`：扫描当前目录（PDF / Markdown / 网页 / 代码库），生成带笔记、仪表盘、练习题的 `StudyVault/`。
2. `/tutor`：无提示测验，按概念记进度；弱项再钻。

`learning-coach` 的课程模式用于讲解、练习和章节过关；这里的 tutor-skills 用于先建 Obsidian 知识库，再反复测验。

---

## Pi 插件（19 个）

Pi 的 package 不等于 skill：一个包可以同时带 extension、命令和 skill。全部登记在 `~/.pi/agent/settings.json` 的 `packages`，换机逐条装：

```bash
P=~/.bun/bin/pi # pi 不在 PATH

$P install npm:pi-mcp-adapter
$P install npm:pi-web-access
$P install npm:@dietrichgebert/ponytail
$P install npm:@tintinweb/pi-subagents
$P install npm:pi-simplify
$P install npm:pi-memory
$P install npm:@narumitw/pi-plan-mode
$P install npm:@narumitw/pi-btw
$P install npm:@narumitw/pi-file-context
$P install npm:@narumitw/pi-statusline
$P install npm:@narumitw/pi-goal
$P install npm:pi-calm
$P install npm:pi-hashline-edit
$P install npm:@getpipher/vision
$P install npm:@ff-labs/pi-fff
$P install npm:@juicesharp/rpiv-ask-user-question
$P install npm:@juicesharp/rpiv-todo
$P install git:github.com/tmustier/pi-extensions
$P install https://github.com/ayghri/i-have-adhd
```

核对与更新：`pi list`、`pi update`；单独关掉某个包里的 extension / skill 用 `pi config`，或把 `packages` 里那行写成对象形式 `{"source":"npm:xxx","skills":[]}`。

装之前要知道的坑（都踩过）：

- **`/goal` 只能有一个主人**。`pi-goal-list-loop-audit` 和 `@narumitw/pi-goal` 都注册 `goal`，pi 遇到重名会给**两个都**加后缀（`/goal:1`、`/goal:2`），裸 `/goal` 直接失效。现在只装后者（前者带 `/list`、`/loop`、审计，要它就删掉 `@narumitw/pi-goal`）。
- **状态栏只能有一个主人**。`pi-observability` 和 `@narumitw/pi-statusline` 都 `setFooter()` 替换整条 footer，装两个会互相抢。只想留状态栏就装 `pi-statusline`；要成本面板装 `pi-observability`（可用 `/obs-toggle` 只关 bar 不卸载）。
- **同名 skill first-wins**：`~/.pi/agent/skills` > `~/.agents/skills` > package 自带。`~/.pi/agent/skills` 里指向 `~/.agents/skills` 的必须用软链，放实体副本会变成两份、且旧的那份赢。
- **fff**：`~/.pi/agent/pi-fff.json` 写 `{"enableHomeDirScanning":true,"warnOnHomeDirScan":false}` 只静音家目录警告；写成 `false` 会在 `$HOME` 启动时直接 init 失败（`Can not run certain FFF features in a file system root or home directories`）。真要少索引就在项目目录里开 pi。
- `git:github.com/tmustier/pi-extensions` 一个包带 13 个 extension（含小游戏、tab-status、files-widget 等），不想要的在 `pi config` 里单独关。

本机现无自写 extension（`~/.pi/agent/extensions/` 为空），32 个 extension 全部来自上面 19 个包。

---

## 装到哪里

| Agent | 路径 |
| --- | --- |
| Codex | `~/.codex/skills` |
| Cursor | `~/.cursor/skills` 或项目 `.cursor/skills` |
| 通用 | `~/.agents/skills` |
| WorkBuddy | `~/.workbuddy/skills` |
| Pi | `~/.pi/agent/skills`；GitHub 包用 `pi install <url>`（二进制在 `~/.bun/bin/pi`，不在 PATH），登记在 `~/.pi/agent/settings.json` 的 `packages` |

`npx skills add -g` 按已安装的 agent 写入对应目录，**不认 WorkBuddy** —— 要手动从上面某个目录复制（`cp -R <源>/<skill> ~/.workbuddy/skills/`），装完重启 WorkBuddy 才会加载。

新增条目：在「新机器安装」和对应章节（编程 / 非编程）各写一次来源、安装命令、最常用的一步。除了 Obsidian 都放编程。自维护的学习 skill 留在本仓库；Figma kit 只记 GitHub；pstack 的接法记在 `research/pstack.md`。
