# Agent Workflow Enforcer

让 AI Agent 的执行流程稳定可控。

## 问题

AI Agent 会"忘"规则：
- Context 压缩后，早期指令被淡化
- 写在 prompt 里的规则是"建议"，Agent 可以不听
- 分段任务时风格不一致

## 解决方案

**把规则写进流程，没过检查点 = 不能继续。**

三个机制：
1. **Gate 门禁** — 任务开始前强制检查
2. **强制输出格式** — 回复必须包含审计块
3. **Style Context** — 分段任务风格持久化

## 快速开始

### Claude 用户

复制 `claude-skill.md` 内容到 Custom Instructions。

### OpenClaw 用户

```bash
clawdhub install agent-workflow-enforcer
# 或
git clone https://github.com/jzOcb/agent-workflow-enforcer ~/clawd/skills/agent-workflow-enforcer
```

### 手动集成

1. 复制 `scripts/gate.py` 到你的项目
2. 复制 `templates/agents-snippet.md` 内容到你的 AGENTS.md 或 system prompt

## 文件结构

```
agent-workflow-enforcer/
├── SKILL.md              # OpenClaw Skill 文件
├── claude-skill.md       # Claude Custom Instructions
├── scripts/
│   └── gate.py           # 门禁脚本
└── templates/
    ├── style-context.yaml  # 风格持久化模板
    └── agents-snippet.md   # AGENTS.md 代码片段
```

## 核心原则

> 规则写在 prompt 里 = 建议，Agent 可以不听
> 
> 规则写在输出格式里 = 强制，没有格式块 = 回复不完整
> 
> 规则写在 gate 脚本里 = 硬门禁，没跑脚本 = 后续不执行

**不是靠 AI "记住"，是靠流程卡死。**

## License

MIT
