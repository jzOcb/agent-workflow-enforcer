## 🚧 Workflow Enforcer

### Gate 门禁
任务开始前运行：
```bash
python3 ~/path/to/gate.py <type>
# type: content | code | deploy
```

### 强制输出格式

**任务开始** — 第一条回复必须包含：
```
📋 Task Checklist
□ 已跑 gate
□ 已读相关 skill
□ 已确认范围
```
没有这个块 = 不能开始任务。

**任务完成** — 必须包含：
```
📋 Pre-publish Checklist
□ 格式检查: ✅/❌
□ 风格检查: ✅/❌
```
任何一项 ❌ = 不能发布。

### 分段任务
- 有 style-context.yaml → 读取后继续
- 没有 → 先创建
