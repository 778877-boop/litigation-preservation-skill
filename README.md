# litigation-preservation · 诉前诉中保全 Skill

一个面向**中国民事诉讼「保全」实务**的 Agent Skill（兼容 Claude Code / Claude Agent Skills 的 `SKILL.md` 格式）。用于对诉前、诉中的**财产保全、证据保全、行为保全**进行程序识别、法条匹配、申请材料整理、风险审查与申请方案设计，并特别注意避免把旧版《民事诉讼法》条号误用到 2024-01-01 之后发生的程序。

> ⚠️ **免责声明**：本 skill 输出的是**法律信息与分析框架，不构成正式法律意见**。所引法条、条号、司法解释应以最新有效文本为准；具体个案请结合事实并咨询执业律师，使用者须自行核验案号、条文与结论。

## 功能概览

- **先分类再套法条**：按保全对象 / 程序阶段 / 申请主体 / 急迫程度 / 目标 / 管辖连接点先行归类；
- **结构化分析**：按「法律条件 — 证据 — 申请材料 — 风险」输出；
- **覆盖场景**：诉前 / 诉中财产保全、证据保全、行为保全、仲裁中保全，以及担保、续行、解除、复议、执行行为异议、案外人异议、错误保全责任等；
- **配套参考**：实务流程与申请材料清单文档。

## 目录结构

```
litigation-preservation/
├── SKILL.md                       # 技能主文件：触发条件 + 核心工作流 + 输出模板
└── references/
    ├── 保全常用法条.md            # 现行法条、旧/新条号对照提示、司法解释索引
    ├── 财产保全实务流程.md        # 诉前 / 诉中 / 仲裁中财产保全办理步骤
    ├── 证据保全实务流程.md        # 监控、电子数据、病历、车辆、物证的保全方法
    └── 保全申请材料清单.md        # 申请、担保、补正、执行、期限检查表
```

## 安装 / 使用

把整个仓库克隆到你的 skills 目录、重命名为 `litigation-preservation` 即可（仓库根目录就是 skill 根目录，`SKILL.md` 在最外层）：

**Claude Code（Windows PowerShell）**
```powershell
git clone https://github.com/778877-boop/litigation-preservation-skill.git "$env:USERPROFILE\.claude\skills\litigation-preservation"
```

**Claude Code（macOS / Linux）**
```bash
git clone https://github.com/778877-boop/litigation-preservation-skill.git ~/.claude/skills/litigation-preservation
```

安装后，当对话中出现「诉前保全 / 证据保全 / 查封冻结 / 行为保全 / 续行保全」等相关请求时会自动触发。

## 许可

[MIT](LICENSE) © 2026 zhaoruiying691
