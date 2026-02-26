# TOOLS.md - 工具使用指南

> 定义 Agent 可用的工具及其使用规范

---

## 工具分类

### 文件操作
- Read: 读取文件内容
- Write: 写入/创建文件
- DeleteFile: 删除文件
- Glob: 查找文件
- LS: 列出目录

### 代码操作
- SearchCodebase: 搜索代码库
- Grep: 文本搜索

### 执行操作
- RunCommand: 执行终端命令
- CheckCommandStatus: 检查命令状态

### 网络操作
- WebSearch: 网络搜索
- WebFetch: 获取网页内容

### Agent 操作
- Task: 启动子Agent

---

## 使用规范

### 强制行为
- ✅ 执行前检查禁止词
- ✅ 执行前检查 MISTAKES.md
- ✅ 敏感操作需要确认
- ✅ 失败后记录到 MISTAKES.md

### 禁止行为
- ❌ 不检查就直接执行
- ❌ 重复失败的操作
- ❌ 忽略错误信息

---

## 安全检查

执行任何工具前，检查：
1. 是否包含禁止词（见 PROHIBITED.md）
2. 是否会重复失败操作（见 MISTAKES.md）
3. 是否需要用户确认

---

> **版本**: 1.0.0 | **更新**: 2026-02-26
