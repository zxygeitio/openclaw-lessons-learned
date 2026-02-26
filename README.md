# OpenClaw Lessons Learned

> 错误学习与长期记忆系统 - 解决 OpenClaw 记忆丢失和重复犯错问题

## 快速开始

```bash
# 复制 Skill 到 OpenClaw 工作区
cp -r skills/lessons_learned/ ~/.openclaw/workspace/skills/
cp -r memory/ ~/.openclaw/workspace/
cp MEMORY.md AGENTS.md SOUL.md USER.md TOOLS.md ~/.openclaw/workspace/
```

## 核心功能

| 功能 | 描述 |
|------|------|
| 禁止词触发 | 危险操作自动检测并阻止 |
| 紧急停止 | 用户可直接停止所有操作 |
| 习惯养成 | 用户偏好自动学习执行 |
| 错误记录 | 失败操作自动记录到 MISTAKES.md |
| 强制持久化 | 关键信息必须写入 MEMORY.md |
| 操作前检查 | 执行前检查历史失败记录 |

## 三层防护体系

```
┌─────────────────────────────────────────┐
│  预防层: 禁止词 → 立即停止              │
├─────────────────────────────────────────┤
│  检查层: 习惯匹配 → 自动执行            │
├─────────────────────────────────────────┤
│  确认层: 敏感操作 → 用户确认            │
└─────────────────────────────────────────┘
```

## 文件结构

```
openclaw-lessons-learned/
├── skills/
│   └── lessons_learned/
│       ├── SKILL.md           # 技能定义
│       ├── metadata.json      # 元数据
│       └── README.md          # 使用说明
├── memory/
│   └── lessons/
│       ├── MISTAKES.md            # 错误记录
│       ├── LESSONS_LEARNED.md     # 强制规范
│       ├── PROHIBITED.md          # 禁止词列表
│       ├── HABITS.md              # 用户习惯
│       └── SYSTEM_PROMPT.md       # 注入模板
├── MEMORY.md                      # 长期记忆
├── AGENTS.md                      # 操作规范
├── SOUL.md                        # 人格定义
├── USER.md                        # 用户画像
├── TOOLS.md                       # 工具指南
└── README.md                      # 本文件
```

## 核心机制

### 触发式执行

不需要思考，遇到情况直接触发：

- 删除/清空/格式化 → 立即停止
- 发送/提交 → 需确认
- 停止/取消 → 立即停止
- 用户说中文 → 中文回复
- 用户给文件路径 → 先读取

### 禁止词机制

将犯过的错变成违规词，遇到就自动防止：

```markdown
### [NEW] 新触发词
| 触发词 | 禁止动作 | 原因 |
|--------|----------|------|
| xxx | 执行xxx | 危险 |
```

### 习惯养成

自动提取用户偏好并执行：

- "我喜欢..." → 记录并执行
- "不要..." → 记录并遵守
- "记住..." → 持久化到 MEMORY.md

## 文档

- 技能说明: [skills/lessons_learned/README.md](skills/lessons_learned/README.md)
- 技能定义: [skills/lessons_learned/SKILL.md](skills/lessons_learned/SKILL.md)

## 版本

- **版本**: 2.0.0
- **更新**: 2026-02-26
