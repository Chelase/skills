---
name: project-rule-chain-init
description: "为任意软件项目初始化 Agent 规则链路。创建或合并 `.agent-rules/` 四层主干目录（rules/mechanisms/dev-plans/handoffs）与配套目录（docs/skills），生成 Claude、Codex 等 Agent 的桥接入口，让后续任务按需读取项目规则、机制、计划、交接，并按需加载项目专用技能。不要用它编写业务规则、梳理机制、维护开发计划、处理交接、编写具体技能内容、修改业务代码或执行除规则链路初始化以外的工作。"
---

# Agent 项目规则链路初始化

本技能面向任意软件项目，唯一能力是**初始化 Agent 规则链路**：铺设或合并项目根目录下的 `.agent-rules/` 目录和宿主 Agent 桥接入口。

不要用本技能编写业务规则、梳理机制、维护开发计划、处理交接、修改业务代码、运行构建测试，或执行任何规则链路初始化以外的工作。

> **TL;DR** — 本技能只初始化项目规则链路骨架。
> `.agent-rules/` 负责承载项目规则、机制、计划和交接，项目专用技能放 `skills/`，与 `rules/` 配合使用。
> Agent 先通过本链路知道该读什么，再按任务需要定位具体文档；不需要每次全量预读。

## 核心模型

```
宿主工具桥接入口（默认只生成以下两个）
  ├─ AGENTS.md        (Codex / 通用 Agent 桥接入口，简短，只指向 README)
  └─ CLAUDE.md        (Claude 桥接入口，简短，只指向 README)
        └──► .agent-rules/README.md   (项目规则总纲 + 机制索引 + 读取链路)
                ├─ rules/        项目执行规则（建议/约束）+ 可选的配套技能标注
                ├─ mechanisms/   项目稳定机制（系统如何协作 / 接口 / 字段 / 风险）
                ├─ dev-plans/    开发计划
                ├─ handoffs/     跨会话接力摘要（做到哪 / 未提交什么 / 下步怎么接）
                ├─ skills/       项目专用技能（规则说何时用，技能说怎么做）
                └─ docs/         参考资料（外部规范、技术参考、学习笔记）

额外 Agent 桥接入口（按需，由 Agent 自行决定文件名和内容）
  └─ <agent-decided>.md  (仅当 AGENTS.md / CLAUDE.md 不覆盖时，由当前 Agent 自建)
```

额外桥接入口创建约定：
- 初始化时告诉当前 Agent：如果你一定会读的入口文件名不是 `AGENTS.md` 也不是 `CLAUDE.md`，可以自行创建对应的桥接文件，文件名和内容由你决定，指向 `.agent-rules/README.md` 即可。
- 如果 `AGENTS.md` 或 `CLAUDE.md` 已经覆盖，不额外创建。

六个基础约定，初始化与后续维护时可参考：

1. **适用范围**：本技能适用于任意需要 Agent 协作的软件项目。若目标项目已有成熟的规则体系，按步骤 0 的冲突检查处理，尊重已有规则，不静默覆盖。
2. **能力边界**：本技能只初始化规则链路骨架，不负责编写规则、机制、计划、交接或具体技能内容，也不修改业务代码。
3. **统筹真来源**：项目级规则、机制梳理、开发计划和接力摘要集中放根 `.agent-rules/`。桥接文件只指路，不复制规则正文；项目专用技能的正文集中放 `.agent-rules/skills/`。
4. **按需读取链路**：开工前读桥接入口与根 `.agent-rules/README.md`，再按任务需要查 `rules/`、`skills/`、`mechanisms/`、`dev-plans/`、`handoffs/` 的相关文档即可，不必全量预读。
5. **优先级**：系统/宿主工具指令 > 用户当前要求 > 根 `.agent-rules/rules/` > 根 `.agent-rules/mechanisms/` > 根 `.agent-rules/skills/` > 桥接文件摘要 > 其他项目文档。
6. **分层判据**：
   - "必须/不要/优先"这类执行约束 → `rules/`
   - "系统现在如何工作、接口如何协作、字段如何解释" → `mechanisms/`
   - "本期改哪些文件、按什么步骤验收、进度如何" → `dev-plans/`
   - "上一轮做到哪、哪些文件未提交、下一轮怎么接" → `handoffs/`
   - "这件事具体怎么做"的可复用流程、脚本、模板 → `skills/`，可在相关规则里登记「配套技能」便于发现
   - "外部参考资料、技术规范摘要、学习笔记" → `docs/`

## 汇报

面向用户的汇报以清晰、简洁、结论先行为默认；内容复杂时按需要展开，不必为精简牺牲必要信息。

## 项目技能与规则的搭配约定

`skills/` 是本次链路里的操作层，与 `rules/` 配合使用，初始化时只落约定和空索引：

- **分工**：`rules/` 说"什么时候用、允不允许用、用之前过哪些检查"；`skills/` 说"具体怎么做"。规则优先级更高，技能是操作手册，不得绕过规则中的安全与隐私底线。
- **登记（可选）**：技能被新增后，可以在相关规则里写「配套技能」段便于发现，推荐五列表格：`技能 | 何时使用 | 何时不要用 | 怎么用 | 关联章节`。没有这段标注的技能仍可通过 `skills/README.md` 索引按需使用。
- **单一真来源**：技能正文集中放 `.agent-rules/skills/<name>/SKILL.md`，不复制到 `CLAUDE.md`、`AGENTS.md` 或宿主原生技能目录。需要宿主原生发现时另建软链接指回本目录，不复制正文。
- **不做的事**：初始化阶段不预设任何技能、不替用户写技能内容、不填写索引表。技能应由真实开发过程沉淀产生：同一套流程重复多次且形态稳定时值得固化，判据与流程见预置规则 `rules/skill-capture.md`。

技能单元与规则侧标注的推荐格式见模板 `skills/README.md` 与 `rules/README.md`。

### 步骤 0：确认目标项目与冲突检查

1. 确认目标项目根目录（默认当前工作目录）。非软件项目目录时提醒用户确认。
2. **总览问答**：向用户确认以下配置（用一句话汇总提问，不要逐项单独问）：
   - **项目名称**：检测到目录名为 `{dir}`，用这个作为项目名称吗？（默认取目录名，用户可改）
   - **桥接入口**：你使用哪些 Agent？选项：① Claude Code（生成 CLAUDE.md）② Codex / 其他（生成 AGENTS.md）③ 两个都生成（默认）
   - 将用户选择记为变量，后续步骤 2 按选择生成。
3. 检查是否已存在根 `.agent-rules/` 和目标宿主 Agent 使用的桥接文件（如 `AGENTS.md`、`CLAUDE.md`）：
   - **不存在** → 直接铺设模板。
   - **已存在但结构不完整**（缺少 `rules/`、`mechanisms/`、`dev-plans/`、`handoffs/` 中任意一个子目录或其 README）→ 告知用户"检测到已有 `.agent-rules/`，但标准四层目录不完整"，汇报哪些目录/文件缺失，用户选择：
     - **补齐**（推荐）：只创建缺失的目录和文件，不动已有内容。
     - **跳过**：保持现状，不补充。
   - **主干完整但缺配套目录**（缺 `docs/README.md` 或 `skills/README.md`）→ 提示一次"缺少配套目录：`skills/README.md` 不存在时，`rules/` 里的「配套技能」标注难以落地"，用户选择补齐（推荐）或跳过。补齐只创建缺失的 README，不改动已有文件。
   - **已存在且结构完整** → 按以下约定逐文件处理，不静默覆盖：
     - **技能预置规则文件**（`git-operations.md`、`complex-feature-mechanism.md`、`project-onboarding.md`、`skill-capture.md`）：
       1. 读取工作区现有版本和技能模板版本。
       2. 若工作区版本缺少模板中新增的章节或规则条目 → 告知用户"技能模板已更新，以下内容在工作区中缺失"，列出缺失内容，用户选择：
          - **合并**（推荐）：按章节结构合并——找到缺失内容在模板中的位置，插入到工作区文件的**对应章节位置**（而非末尾追加），保留用户已有的所有修改、占位符填充和自定义内容。若用户在某章节内有自定义扩展，该章节整体保留不动，只在缺失处补入模板新增的子项。
          - **跳过**：保持工作区版本不变。
       3. 若工作区版本与模板一致（忽略占位符差异）→ 跳过，不提示。
       4. 若工作区版本有模板中没有的自定义内容 → 保留用户自定义内容，不删除。
       5. 保护已有内容：不覆盖用户已填充的占位符值、不删除用户自定义章节、不把整个文件直接替换为模板版本。
     - **用户自行添加的规则文件**（不在上述预置列表中）→ 不触碰，不提示，不删除。
     - **README.md（总纲）**：同预置规则逻辑，但合并时更保守——只补充技能模板新增的章节标题和索引条目，不覆盖用户已填充的具体内容。
     - **`CLAUDE.md` 已存在时特别处理**：告知用户"我们的 CLAUDE.md 包含项目规则入口（指向 `.agent-rules/`）和通用行为准则两部分。如果保留你的 CLAUDE.md，这些行为准则可能不会生效。"让用户选择：
       - **合并**：把我们的"项目规则"段合并到现有 CLAUDE.md 中（推荐）。
       - **覆盖**：用我们的 CLAUDE.md 替换现有文件。
       - **跳过**：保留现有 CLAUDE.md，不修改。
4. **Git 工具检测**：检测项目使用的 Git 远端类型：
   - 检查 `git remote -v`，根据远端域名判断平台：
     - **GitHub**（`github.com`）→ 推荐安装 `gh`（GitHub CLI），说明其 PR/Issue/CI 管理能力。若用户选择安装 → 安装后执行 `gh auth login` 引导认证，记录 `gh` 状态用于填充 `rules/git-operations.md`。
     - **GitLab**（`gitlab.com` 或自建域名）→ 推荐安装 `glab`（GitLab CLI），说明其 MR/Issue/流水线管理能力。若用户选择安装 → 安装后收集 GitLab 配置信息（实例地址、用户名、协议偏好），执行 `glab auth login` 引导认证，并在 `rules/git-operations.md` 中替换 glab 相关占位符。**自建 GitLab** 需额外确认域名和 Personal Access Token。
     - **Gitea**（自建实例，常见特征：非 `github.com` / `gitlab.com` 的私有域名或端口号、`/admin/<repo>.git` 路径形态）→ 协作工具用 `tea`（Gitea < 28）或 `gt`（Gitea ≥ 28）。需确认服务端 Gitea 版本以选工具：`< 28` 用 `tea`（`scoop install tea` / `brew install tea`），`≥ 28` 用 `gt`。安装后执行 `tea login add --name <登录名> --url <实例地址> --token <令牌>`（`gt` 用 `gt auth login`）引导认证，并在 `rules/git-operations.md` 中填充 `{{TEA_STATUS}}`、Gitea 版本选择表与常用命令。**注意**：`gh` / `glab` 不能操作 Gitea 仓库的 Issue/PR。
     - **其他平台**或**无远端** → 仅保留通用 Git 约定（约定式提交、中文提交），工具占位符按「未配置」状态填充。
   - 用户可同时选择多个工具（项目同时使用 GitHub 和 GitLab / Gitea 时），也可只选一个或都不装。
   - 填充 `rules/git-operations.md` 时，删除未选用的平台小节，只保留对应平台段落，并把 `{{GIT_PLATFORM}}` 替换为平台描述、`{{GIT_PLATFORM_BLOCK}}` 替换为该平台的仓库远端与工具说明。

### 步骤 1：铺设 `.agent-rules/` 骨架

把 `templates/agent-rules/` 整棵目录复制到项目根的 `.agent-rules/`：

- `README.md` — 项目规则总纲（含读取链路、优先级、分层判据、维护约定）。
- `rules/README.md` — 项目规则层说明 + 规则文件清单占位。
- `rules/git-operations.md` — Git 操作约定（预置，替换 `{{GIT_PLATFORM}}`、`{{GIT_PLATFORM_BLOCK}}` 及 gh / glab / tea 相关占位符，并删除未选用的小节）。
- `rules/complex-feature-mechanism.md` — 复杂功能可参考的机制文档约定（预置）。
- `rules/project-onboarding.md` — 项目速览模板（预置，由 Agent 首次分析项目时填充）。
- `rules/skill-capture.md` — 技能沉淀建议（预置：重复多次且形态稳定的流程值得固化为本项目技能，含判据、参考流程与废弃建议）。
- `mechanisms/README.md` — 机制层说明 + 机制文档清单占位（含推荐七段结构与建议避免的内容）。
- `dev-plans/README.md` — 开发计划层说明（命名约定、结构建议、归档方式、在册清单占位）。
- `handoffs/README.md` — 交接层说明 + 命名约定。
- `skills/README.md` — 项目专用技能层说明（与 `rules/` 的配合约定、`SKILL.md` 结构、技能清单占位）。
- `docs/README.md` — 参考资料层说明（外部规范、技术参考、学习笔记）。
- `dev-plans/archived/.gitkeep` — 占位，保留归档目录。

替换 `{{PROJECT_NAME}}` 和 `{{SKILL_VERSION}}`（读取技能仓库 `VERSION` 文件）和 `{{INIT_DATE}}`（当前日期）占位符。`rules/git-operations.md` 中的占位符在步骤 0 收集到信息后替换。主干目录只放 README 索引和预置规则，**不预置机制/计划/交接条目，也不预置任何技能**。这些要靠后续真实工作沉淀，避免一开始就塞进没人验证过的规则。

### 步骤 2：落桥接入口

根据步骤 0 用户确认的选择生成桥接文件：

- **用户选了 Codex / 其他**：复制 `templates/bridge/AGENTS.md` -> 项目根 `AGENTS.md`。
- **用户选了 Claude Code**：复制 `templates/bridge/CLAUDE.md` -> 项目根 `CLAUDE.md`。
- **用户选了两个都生成**（默认）：两个都复制。

两个桥接模板本身不含 `{{PROJECT_NAME}}` 等占位符，复制后无需替换。桥接文件保持简短，指向 `.agent-rules/README.md` 即可，不复制四层正文。

> **额外桥接入口（按需）**：初始化时告诉当前 Agent —— 如果你一定会读的入口文件名不是 `AGENTS.md` 也不是 `CLAUDE.md`，可以自行创建对应的桥接文件，文件名和内容由你决定，指向 `.agent-rules/README.md` 即可。如果 `AGENTS.md` 或 `CLAUDE.md` 已经覆盖，不额外创建。
>
> 注意：`templates/bridge/CLAUDE.md` 只含"项目规则"入口段落。若目标项目已有一份带通用行为准则的 CLAUDE.md，应把入口段落**合并**进去，而不是整文件覆盖。

### 步骤 3：自检

铺完后逐项核对：

- [ ] `.agent-rules/README.md` 存在，且四层主干目录均建好。
- [ ] `rules/ mechanisms/ dev-plans/ handoffs/ skills/ docs/` 各有 README。
- [ ] `skills/README.md` 的技能清单为空，未预置任何技能，且已写明与 `rules/` 的配合约定。
- [ ] `rules/skill-capture.md` 已铺设，且与 `skills/README.md` 中的沉淀说明一致。
- [ ] 已生成或合并的所有桥接入口都指向 `.agent-rules/README.md`，表述一致。
- [ ] 优先级链在 README 与所有桥接入口中一致，且包含 `skills/` 的位次。
- [ ] 没有残留 `{{...}}` 占位符（除模板里明确保留的示例占位清单）。
- [ ] 没有覆盖用户原有的任何规则文件（如有冲突，已按步骤 0 处理）。

### 步骤 4：向用户交付

用一段话说明：建了什么、读取链路是什么、接下来怎么往各层目录里填真实规则/机制/计划，技能如何与规则配合（规则写「何时用/何时不用」，技能写「怎么做」，可在规则里登记便于发现），达到沉淀条件的流程怎么按 `rules/skill-capture.md` 固化为技能，以及后续 Agent 完成分析或梳理后可按需更新机制文档并通过索引定位文档。
**不要主动跑构建或提交**。是否提交由用户决定。

## 维护提示（交付给用户的长期约定）

以下是初始化产物中的长期约定，不代表本技能能代替用户完成后续维护：

- 新的项目级长期执行约束 → 根 `rules/`，并在 `rules/README.md` 索引追加一行。
- `rules/project-onboarding.md`（项目速览）→ 建议 Agent 首次分析项目时填充，内容包括：技术栈、目录结构、核心模块、特殊机制、常用开发路径、构建命令。后续项目结构重大变更时同步更新。
- 复杂跨模块功能实施时，可参考 `rules/complex-feature-mechanism.md` 的触发场景，按需在实施前/中/后维护机制文档，防止后期链路断裂。
- Agent 完成分析、梳理、排障复盘、架构理解或项目链路确认后，若得到可复用稳定事实，建议按 `mechanisms/README.md` 的推荐结构新增或更新 `mechanisms/` 下的机制文档。推荐结构为：结论、涉及对象、运行链路、使用点、修改点、关键约束、维护方式；建议避免大段代码、方案论证、DDL、长篇背景或明显过长的篇幅。
- 新的稳定机制梳理 → `mechanisms/`，并在 `mechanisms/README.md` 与根 `.agent-rules/README.md` 索引追加一行。
- 新的开发计划 → `dev-plans/`，可链接相关机制文档，并在 `dev-plans/README.md` 在册清单追加。
- 跨会话接力摘要 → `handoffs/`，命名 `YYYY-MM-DD-主题-handoff[-agent].md`。
- 新沉淀的项目专用技能 → `.agent-rules/skills/<name>/SKILL.md`（frontmatter 建议写 `name`、`description`），在 `skills/README.md` 索引登记，并可在相关规则文件补「配套技能」段（可选，便于发现）。
- 沉淀门槛参考 `rules/skill-capture.md`：同一流程在本项目重复多次（例如 ≥3 次）且形态稳定时值得固化为技能。
- 规则与技能配套关系变化时，同步相关规则侧表格和 `skills/README.md` 索引即可。
- 桥接文件保持简短，只指向 `.agent-rules/`；不同 Agent 入口只需文件名不同，规则正文维护一份。
- 文档很多时先读目录 `README.md` 索引，用关键词定位后再精读；不必全量读取或逐个文件盲找。
- **规模化目录组织（建议）**：
  - 当 `rules/`、`mechanisms/` 或 `dev-plans/` 单目录文件数明显变多（例如超过 12 个，或已需滚动查找）时，可按所属域/层级/阶段拆分子目录：
    - `rules/`：可按规则层级拆分为 `core/`（愿景、阶段目标与排期裁决）、`safety/`（安全隐私与生产红线）、`workflow/`（工程协作、立项、Git 与文档纪律）。
    - `mechanisms/`：按业务域/子系统拆分（如 `cluster/`、`transport/`、`execution/`、`entry/`、`memory/`、`operations/`）。
    - `dev-plans/`：活跃计划按里程碑/阶段拆分子目录，已完成或已关线计划归档到 `archived/`（或 `_archive/`）。
  - **索引同步**：子目录可放独立 `README.md`（覆盖范围、文件清单、推荐读取顺序与上级索引入口）；新增、移动或归档文档时，同步更新**子目录 `README.md` → 该层 `README.md` → 根 `.agent-rules/README.md`**。
  - **迁移与链接校验**：拆分或归档优先使用 `git mv` 保留历史，同步修正跨文档相对链接（含桥接入口 `AGENTS.md`/`CLAUDE.md` 与代码注释中的路径引用），并顺手校验链接。
- 索引与实际文件、计划顶部的配套机制链接是最容易漂移的两处，可定期核对。

## 技能自身安装

当用户要求"安装 project-rule-chain-init 技能"时，使用全局软链接安装，不复制文件：

### 软链接拓扑

```
~/.claude/skills/project-rule-chain-init  →  ~/.agents/skills/project-rule-chain-init  →  <本仓库根目录>
```

- **~/.claude/skills/** — Claude Code 的技能扫描目录（必须装到这里 Claude 才能识别）。
- **~/.agents/skills/** — 其他 Agent（Codex、OpenClaw 等）的共享技能目录。
- `.claude` 下的链接指向 `.agents`，`.agents` 下的链接指向仓库源码真身。
- 双跳设计确保各 Agent 各自扫描到同一份源，且改源码即时生效，无需重装。

### 安装步骤

1. **定位仓库路径**：确认本技能仓库的绝对路径（即本文件所在目录 `<REPO>`，如 `D:\code\skills\project-rule-chain-init`）。验证 `<REPO>/SKILL.md` 存在且 frontmatter `name:` 值与目录名一致。

2. **清理残留**：检查 `~/.agents/skills/project-rule-chain-init` 和 `~/.claude/skills/project-rule-chain-init` 是否已存在：
   - 若为**软链接**（`lrwxrwxrwx`，`readlink` 可解引用）→ 删除旧链。
   - 若为**真实目录**（`drwxr-xr-x`）→ 这是过时拷贝，删除整个目录。
   - 若不存在 → 跳过。

3. **创建原生软链接**：
   ```
   MSYS=winsymlinks:nativestrict ln -s <REPO> ~/.agents/skills/project-rule-chain-init
   MSYS=winsymlinks:nativestrict ln -s ~/.agents/skills/project-rule-chain-init ~/.claude/skills/project-rule-chain-init
   ```
   **重要**：Windows 下需要设置 `MSYS=winsymlinks:nativestrict`，否则 `ln -s` 会静默退化为**目录拷贝**（`drwxr-xr-x` 而非 `lrwxrwxrwx`），导致改源码不生效且之后无法自动更新。macOS / Linux 直接用原生 `ln -s` 即可。

4. **验证**：
   - `ls -ld <每个链接>` 输出以 `lrwxrwxrwx` 开头（是软链接，不是目录）。
   - `readlink ~/.agents/skills/project-rule-chain-init` 返回 `<REPO>` 绝对路径。
   - `grep "name:" ~/.claude/skills/project-rule-chain-init/SKILL.md` 看到 `name: project-rule-chain-init`（通过链接链成功读到源码）。
   - 不要触碰 `~/.agents/.skill-lock.json`（软链接安装不入册，该文件只登记远程安装的技能）。

5. **告知用户**：说明已安装、链接拓扑、改源码即时生效。提醒**重启 Agent 会话**后技能列表中才会出现。

### 卸载

删除两个软链接即可，不删源码：

```
rm ~/.claude/skills/project-rule-chain-init
rm ~/.agents/skills/project-rule-chain-init
```

## 文件清单

```
project-rule-chain-init/
├─ SKILL.md                                  # 本文件
├─ agents/
│  └─ openai.yaml                            # OpenAI / Codex 技能接口描述
└─ templates/
   ├─ agent-rules/
   │  ├─ README.md                           # 链路总纲模板
   │  ├─ rules/README.md
   │  ├─ rules/git-operations.md             # 预置规则：Git 操作
   │  ├─ rules/complex-feature-mechanism.md  # 预置规则：复杂功能机制文档建议
   │  ├─ rules/project-onboarding.md         # 预置规则：项目速览模板
   │  ├─ rules/skill-capture.md              # 预置规则：技能沉淀建议
   │  ├─ mechanisms/README.md                # 含推荐七段结构与建议避免的内容
   │  ├─ dev-plans/README.md
   │  ├─ dev-plans/archived/.gitkeep
   │  ├─ handoffs/README.md
   │  ├─ skills/README.md                     # 项目专用技能层（与 rules 配合）
   │  └─ docs/README.md
   └─ bridge/
      ├─ AGENTS.md                           # Codex / 通用 Agent 桥接入口模板（默认生成）
      └─ CLAUDE.md                           # Claude 桥接入口模板（默认生成）
```
