# office-politics-marketplace · 职场罗盘插件市场

一个 Agent 插件仓库，包含插件 **office-politics（职场罗盘）**：把戈登·塔洛克（Gordon Tullock）《官僚体制的政治》（*The Politics of Bureaucracy*）的等级制分析框架，变成 AI 编程/办公助手日常对话里可用的职场局势分析技能。

## 这个插件是做什么的

装上之后，当你的 Agent 聊到任何工作话题——接下来要做的任务、工作交接、同事、领导、汇报、晋升、绩效、跨部门协作、带团队、站队、背锅——技能会自动触发，用书中的框架给出清醒、可操作的判断：

- **画利益地图**：谁是实际能奖惩你的领导、谁是观望者、谁是潜在同盟者
- **看穿信息流**：信息如何逐层失真、汇报应该从上级已知的因素搭起
- **识别实际奖励标准**：组织提拔人的真实依据 vs 宣称依据
- **场景化行动清单**：交接、汇报、站队、述职、背锅、躺平等十个高频场景

技能本身是纯 Markdown（`SKILL.md` + 三份参考文档），不含任何代码，可以装进几乎所有支持技能/规则/长期指令的 Agent。

### 立场

- 描述性分析工具，不是道德说教：假设组织中人人理性自利（自利 ≠ 只有升官，也包括安全、省力、避责），用它**预测行为**。
- 不教唆害人：阴暗手段只作防御性认知；主动建议限于正当手段。
- 分析可以冷，建议必须可执行。

## 仓库结构

```text
marketplace.json                            # 插件市场清单
office-politics/                            # 插件本体
  .zcode-plugin/plugin.json                 # 插件清单（ZCode 格式）
  skills/office-politics/
    SKILL.md                                # 技能入口：触发条件、分析流程、输出格式
    references/
      framework.md                          # 20 个核心概念（含章节出处）
      scenarios.md                          # 10 个高频场景手册
      quotes.md                             # 原文关键摘录
```

## 安装

### 方式一：ZCode 插件市场（原生方式）

1. ZCode → Plugin Marketplace → Add → Add Plugin Marketplace，粘贴本仓库地址
2. Personal → 找到该 marketplace → office-politics → Install
3. 安装后在技能选择器中确认 `office-politics` 可见

### 方式二：让你的 Agent 自己安装（通用 Prompt）

技能本体就是一个标准的 `SKILL.md` 目录，大多数主流 Agent（Claude Code、Kimi Code、Codex、Cursor、Gemini CLI……）都能直接消费。把下面的 Prompt 原样粘贴给你的 Agent 即可——它知道自己的能力体系，会自己选择合适的安装方式：

```text
请帮我安装一个 Agent 技能（skill）：

1. 克隆这个仓库到本地（已克隆过则 git pull 更新）：
   <本仓库的 Git 地址，例如 https://github.com/xxx/office-politics-marketplace>
2. 仓库中 office-politics/skills/office-politics/ 是一个标准技能目录，
   包含 SKILL.md 和 references/ 子目录，不要改动里面的文件。
3. 按你自己的技能机制安装它：
   - 如果你有技能目录（如 ~/.claude/skills、~/.agents/skills、~/.kimi-code/skills、
     ~/.codex/skills 等），把整个 office-politics 目录复制进去；
   - 如果你没有技能机制，就把 SKILL.md 的内容接入你的长期指令体系
     （如 AGENTS.md、全局规则文件），并在其中引用 references/ 下三个文件的绝对路径，
     需要时自己去读。
4. 装好后告诉我：如何触发这个技能，并用「我要接手一个离职同事的工作」这个场景
   简单验证一下它能正常工作。
```

#### 各 Agent 的技能位置速查

如果你知道自己的 Agent 的技能目录，可以把 Prompt 第 3 条换成对应的明确路径，装得更精确：

| Agent | 个人技能/规则位置 | 说明 |
|---|---|---|
| Claude Code | `~/.claude/skills/office-politics/` | 原生支持 SKILL.md，复制即用 |
| Kimi Code | `~/.kimi-code/skills/office-politics/` 或 `~/.agents/skills/office-politics/` | 原生支持 SKILL.md |
| Codex | `~/.codex/skills/`（如版本支持）；否则写入 `~/.codex/AGENTS.md` 并引用文件路径 | 无技能机制时走 AGENTS.md 引用 |
| Cursor | 全局规则或项目 `.cursor/rules/` 中引用 SKILL.md 及 references 路径 | 以规则形式接入 |
| Gemini CLI | 在 `~/.gemini/GEMINI.md` 中加入技能内容与 references 路径引用 | 以全局上下文接入 |
| GitHub Copilot | 仓库 `.github/copilot-instructions.md` 中引用 | 项目级接入 |
| 其他 Agent | 通用 Prompt 即可，它会自选机制 | — |

> 提示：「复制技能目录」方式下，references/ 里的三个文件由 SKILL.md 按相对路径引用，整个 `office-politics` 目录一起拷贝即可；「规则引用」方式下，需要把 SKILL.md 内容和三个 references 文件的绝对路径都写进规则文件。

## 本地开发 / 调试

把本目录（含 `marketplace.json`）作为本地 marketplace 添加到 ZCode 即可；或直接把 `office-politics/skills/office-politics/` 软链到你的 Agent 技能目录。

## 版本

- 0.1.0 初始版本

*基于《官僚体制的政治》[美] 戈登·塔洛克 著（中译本）整理。*
