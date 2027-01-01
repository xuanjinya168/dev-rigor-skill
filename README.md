# dev-rigor-skill

**轻量但严谨的 AI 编程五步工作流 Skill**：用最少的 Token，让编程智能体（OpenCode / Claude Code / Cursor / Codex）按「需求对齐 → 方案设计 → 最小改动实现 → 对抗式审查 → 根因修 Bug」闭环交付，并强制用真实运行证据验收。

> 设计灵感融合了 [xstongxue/best-skills](https://github.com/xstongxue/best-skills)（`dev-workflow` 五步闭环与演进式落盘）与 [cursor/plugins/pstack](https://github.com/cursor/plugins/tree/main/pstack)（架构先行、爆炸半径检查、对抗式审查与真实验证铁律），去掉了重型多模型 PK 的高昂 Token 消耗，专为日常业务迭代打磨。

## 为什么做这个 Skill

日常让 AI 写业务代码，最容易踩四个坑：
1. **没对齐需求就狂写代码**：写完一大堆才发现理解错了边界。
2. **只看当前文件，改坏别处**：改一个公共方法把其他调用方搞挂。
3. **过度设计或偷懒省略**：动不动套三层抽象，或写 `// 其余逻辑同上`。
4. **口头宣称“已完成”**：只看“能编译”，没跑真实测试也没验证边界。

`dev-rigor` 用一份轻量规范解决这四个问题，并**按任务规模自动分档**：改动不超过 2 个业务代码文件（测试与文档不计）、不动对外契约的小任务走快速通道（跳过需求与方案文档，仍按实现或修复剧本做最小改动加真实验证），只有复杂任务才走完整五步。

```mermaid
flowchart LR
    A["01 需求理解<br/>复述对齐 · 验收标准"] --> B["02 方案设计<br/>选型对比 · 契约与影响面"]
    B --> C["03 代码实现<br/>最小改动 · 真实验证"]
    C --> D["04 对抗审查<br/>并发 · 幂等 · 爆炸半径"]
    D --> E["05 根因修 Bug<br/>先复现 · 追根因 · 回归"]
```

## 五条核心工程铁律

1. **先对齐再动笔**：先用自己的话复述目标与“本期不做”边界，需求与方案落盘确认后再写代码。
2. **先查影响面（Blast Radius）**：改已有代码前必须检索全仓库调用方与上下游，列出可能波及的模块。
3. **最小改动原则**：优先贴合项目现有规范（如 `AGENTS.md`）做最小必要改动，禁止无理由新增抽象层与过度设计。
4. **对抗式挑刺审查**：审查重点攻破并发锁、幂等防重、多租户隔离、空值边界、事务回滚与历史数据兼容。
5. **真实验证才算完成**：必须运行真实测试或拿真实运行结果作为证据，禁止以“编译通过”或口头推断代替验证；没条件运行的必须显式标注「未验证」。

## 自动文档落盘规范

标准流程下，需求和方案默认自动落盘到当前项目的 `docs/<feature>/` 目录（已有同功能目录时沿用），文件编号与阶段编号一致，采用**演进式更新**：主文件永远保持最新完整版，并维护修订记录表。旧版本在 git 仓库中由 git 历史保存；只有不在 git 管理下的项目才复制归档到 `archive/`。

```text
docs/
└── <feature>/
    ├── 01-需求理解.md          # 需求阶段自动写入
    ├── 02-方案设计.md          # 方案阶段自动写入
    ├── 04-代码审查.md          # 仅在用户要求落盘时写入
    ├── 05-bug修复.md           # 仅在用户要求落盘时写入
    └── archive/                # 仅非 git 项目再次更新时归档旧版本
```

## 安装方式

### 方式一：使用 `npx skills` 一键安装（推荐）

```bash
npx skills add https://github.com/xuanjinya168/dev-rigor-skill
```

### 方式二：手动复制到本地 Skills 目录

克隆仓库后，将 `skills/dev-rigor` 复制到对应工具的全局 skills 目录即可：

| 工具 | 全局目录 | 项目级目录 |
| --- | --- | --- |
| Claude Code | `~/.claude/skills/dev-rigor/` | `.claude/skills/dev-rigor/` |
| OpenCode | `~/.config/opencode/skills/dev-rigor/`（也兼容 `~/.claude/skills/`） | `.opencode/skills/dev-rigor/` |
| Cursor | `~/.cursor/skills/dev-rigor/` | `.cursor/skills/dev-rigor/` |
| Codex | `~/.agents/skills/dev-rigor/` | `.agents/skills/dev-rigor/` |
| Antigravity | `~/.gemini/config/skills/dev-rigor/` | `.agents/skills/dev-rigor/` |

> 各工具的 skills 目录可能随版本调整，以其官方文档为准。Windows 下 `~` 即 `C:\Users\<用户名>`。

```bash
git clone https://github.com/xuanjinya168/dev-rigor-skill.git
# Windows PowerShell 示例（安装到全局 skills 目录）
Copy-Item -Recurse -Force .\dev-rigor-skill\skills\dev-rigor "$HOME\.claude\skills\dev-rigor"
```

## 使用示例

安装后无需记忆命令，直接用自然语言对话即可触发（也可以显式说「用 dev-rigor …」）：

| 阶段 | 对话示例 | 产出 |
| --- | --- | --- |
| **需求理解** | 「我想在 POS 里加一个结账赠品校验功能，帮我整理需求」 | 追问模糊点，落盘 `docs/<feature>/01-需求理解.md` |
| **方案设计** | 「需求可以，帮我做方案设计」 | 读现有代码、查影响面、对比方案，落盘 `docs/<feature>/02-方案设计.md` |
| **代码实现** | 「按方案开始写代码」 | 按最小改动实现并跑真实测试，输出改动与验证证据 |
| **快速通道** | 「登录按钮文案拼错了，修一下」 | 不写文档，查引用后直接修改并给出验证结果 |
| **代码审查** | 「帮我审查刚才改的代码，重点看影响面和并发」 | 对抗式挑刺清单 + 爆炸半径评估 |
| **Bug 修复** | 「这里报错了：xxx，帮我排查修复」 | 先复现、定位根因、修复并补回归测试 |

安装后可用 [examples/trigger-tests.md](./skills/dev-rigor/examples/trigger-tests.md) 中的对话自测触发、分档与落盘行为是否符合预期。

## 目录结构

```text
dev-rigor-skill/
├── README.md
├── LICENSE
├── .gitignore
└── skills/
    └── dev-rigor/
        ├── SKILL.md
        ├── examples/
        │   └── trigger-tests.md
        └── references/
            ├── 01-requirement.md
            ├── 02-design.md
            ├── 03-implementation.md
            ├── 04-review.md
            └── 05-bugfix.md
```

## 开源协议

[MIT License](./LICENSE)
