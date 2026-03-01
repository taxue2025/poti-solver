---
name: 千机-系统调试
description: You MUST use this when encountering ANY bug, error, test failure, or unexpected behavior BEFORE proposing fixes. This is a sub-skill of 千机. Systematic debugging ensures root cause is found before fixing, preventing random patches and new bugs. Use when user says 'bug', 'error', 'fail', 'broken', 'crash', '不工作', '报错', '失败', '异常'.
---

# 千机-系统调试

**没有找到根因，不提出修复方案。**

---

## 铁律

```
NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST
```

**违反此流程 = 违反调试精神。**

---

## 四阶段调试流程

```dot
digraph debug {
    rankdir=TB;
    
    "Phase 1\n根因调查" [shape=box, style=filled, fillcolor="#ffcccc"];
    "Phase 2\n分析定位" [shape=box, style=filled, fillcolor="#ffffcc"];
    "Phase 3\n修复实现" [shape=box, style=filled, fillcolor="#ccffcc"];
    "Phase 4\n验证交付" [shape=box, style=filled, fillcolor="#ccccff"];
    
    "Phase 1\n根因调查" -> "Phase 2\n分析定位" -> "Phase 3\n修复实现" -> "Phase 4\n验证交付";
}
```

---

## Phase 1: 根因调查 (强制)

**在尝试任何修复之前，必须完成：**

### 1.1 仔细阅读错误信息

- [ ] 不跳过任何错误/警告
- [ ] 完整阅读堆栈跟踪
- [ ] 记录：行号、文件路径、错误代码
- [ ] 错误信息往往包含解决方案

### 1.2 稳定复现问题

- [ ] 能可靠触发问题吗？
- [ ] 具体步骤是什么？
- [ ] 每次都发生吗？
- [ ] 不可复现 → 收集更多数据，不猜测

### 1.3 检查最近变更

- [ ] Git diff / 最近提交
- [ ] 新依赖、配置变更
- [ ] 环境差异

### 1.4 多组件系统诊断

**系统有多个组件时（API → 服务 → 数据库）：**

**添加诊断日志，确定故障位置：**

```python
# 每层边界添加日志
print(f"=== Layer X: Input = {data}")
print(f"=== Layer X: Output = {result}")
print(f"=== Layer X: State = {state}")
```

**运行一次，收集证据 → 确定故障组件 → 深入调查**

---

## Phase 2: 分析定位

### 根因分析

**问自己：**
1. 为什么会发生这个错误？
2. 代码的哪个部分导致了它？
3. 数据/状态在哪里出错了？

### 输出

```markdown
## 根因分析

**现象**: [观察到的错误]
**根因**: [根本原因，不是表面症状]
**故障组件**: [具体文件/函数/行]
**触发条件**: [什么情况下发生]
```

---

## Phase 3: 修复实现

### TDD 方式修复

```
1. 写测试复现 bug（测试必须失败）
2. 修复代码（最小改动）
3. 测试通过
```

### 修复检查清单

- [ ] 修复针对根因，不是症状
- [ ] 改动最小化
- [ ] 不引入新行为
- [ ] 代码风格一致

---

## Phase 4: 验证交付

### 验证

- [ ] 原问题已修复
- [ ] 所有测试通过
- [ ] 无回归问题
- [ ] 边界情况处理

### 输出

```markdown
## 修复完成 ✅

**问题**: [描述]
**根因**: [原因]
**修复**: [改动]
**验证**: [测试结果]
```

---

## 常见陷阱

| 陷阱 | 正确做法 |
|------|----------|
| "看起来 obvious" |  obvious 的修复往往错，先调查 |
| "先试试这个" | 随机尝试浪费时间，先定位 |
| "时间紧，先 patch" | 系统调试比反复尝试更快 |
| "之前遇到过" | 每个 bug 都是独立的，重新调查 |

---

## 红线

- ❌ 未调查根因就提修复方案
- ❌ 基于猜测的修复
- ❌ 不验证就标记完成
- ❌ 修复后不检查回归

---

## 示例

**用户**: "登录功能报错了"

**千机-系统调试**:
```
启动系统调试流程。

## Phase 1: 根因调查

1. **错误信息**: 
   - 错误: `TypeError: Cannot read property 'password' of undefined`
   - 位置: `auth.js:42`

2. **复现步骤**:
   - 输入用户名密码
   - 点击登录
   - 100% 复现

3. **最近变更**:
   - 昨天重构了用户模型

4. **诊断**:
   - 检查 `auth.js:42`
   - 发现 `user` 对象为 undefined
   - 追溯数据来源...

## Phase 2: 分析定位

**根因**: 重构时 `findUser` 返回格式变更，从 `{user}` 变为直接返回 `user`，但调用处仍解构 `user`

**故障组件**: `auth.js:42`

## Phase 3: 修复实现

1. 写测试复现
2. 修复调用处代码
3. 测试通过

## Phase 4: 验证交付

✅ 登录功能正常
✅ 所有测试通过
✅ 无回归
```
