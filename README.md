# 破题 · Poti

> 通用问题解决器 | Universal Problem Solver for Kimi Code CLI

**破题**（Poti /pɔːˈtiː/）：破除僵局，直击要害。

一个为 [Kimi Code CLI](https://github.com/MoonshotAI/kimi-cli) 设计的通用问题解决 Skill。

不铺垫、不解释、不给选项，直接给出最优解。

---

## 为什么叫「破题」

**破题**原指科举考试中开篇点明题意——不绕弯子，一击即中。

这个 Skill 做的正是这件事：
- 面对复杂问题，**破除表象**，找到关键节点
- 面对模糊需求，**破除混乱**，定位真正要什么
- 面对多重选择，**破除犹豫**，给出最优路径

---

## 是什么

**破题**是你的**问题解决指挥官**。

遇到任何问题——技术难题、内容创作、决策分析、流程优化——它帮你：

1. **破题意**：找到真正要什么
2. **破模式**：跨领域找可迁移的解法
3. **破资源**：判断是否需要专门 Skill
4. **破方案**：最短路径 + 最小启动动作

---

## 为什么

大多数 AI 助手的毛病：
- ❌ 铺垫太长（"我理解你的问题..."）
- ❌ 给多个选项让用户选
- ❌ 只给信息，不给可执行的下一步

**破题的区别**：
- ✅ 直接给最优解（当前信息下的满意解）
- ✅ 结构自然，没有视觉标记
- ✅ 每个方案带「最小启动动作」——5 分钟内可做、不可逆

---

## 安装

```bash
# 克隆到 Kimi Code CLI 的 skill 目录
git clone https://github.com/taxue2025/poti-solver.git \
  ~/.config/agents/skills/poti-solver

# 或手动复制
mkdir -p ~/.config/agents/skills/poti-solver
cp SKILL.md ~/.config/agents/skills/poti-solver/
cp -r references/ ~/.config/agents/skills/poti-solver/ 2>/dev/null || true
```

---

## 使用

安装后，Kimi Code CLI 会自动识别。直接问任何问题：

```
用户：我想用 AI 写周报

Kimi：为什么写周报痛苦？

因为要从零组织语言...（省略）

具体怎么做？

养成随手记工作要点的习惯...
周五下午打开 AI...
生成后直接发...

直接可用：
[一段提示词模板]

前提：你有记录工作要点的习惯...

推进：你这周五的周报准备写什么内容？
```

---

## 配套 Skill

破题是**指挥官**，负责问题解码和资源分配。

### 公开发布

| Skill | 功能 | 触发条件 |
|-------|------|----------|
| **破题** | 通用问题解决 | 默认入口 |
| [哲思伙伴](https://github.com/taxue2025/companion-philosophy) | 深度对话/模式探索 | "为什么我总是..." |



## 设计原则

### 第一性原理

> 删掉它，AI 会做错吗？
> - 会 → 保留
> - 不会 → 删除

**最好的 Skill 是最短的 Skill。**

### 德鲁克：做正确的事

- 效能 > 效率
- 贡献思维：输出必须可执行
- 边界清晰：不归我管的，交给专家 Skill

### 西蒙：有限理性

- 满意解 > 最优解
- 4 步思考是启发式，不是必走全
- 最小启动动作降低决策成本

---

## 项目结构

```
poti-solver/
├── SKILL.md              # 核心工作流（~80 行）
├── references/
│   ├── commander-guide.md    # 扩展指南
│   ├── analysis-frameworks.md # 分析框架
│   └── writing-patterns.md    # 写作模式
├── README.md
└── LICENSE
```

遵循 [Skill Creator](https://github.com/MoonshotAI/kimi-cli/tree/main/skills) 的 Progressive Disclosure 原则：
- Metadata 始终加载
- SKILL.md 触发后加载
- References 按需加载

---

## 适用场景

| 场景 | 示例 |
|------|------|
| 技术问题 | "怎么调试这个报错？" |
| 内容创作 | "写一篇关于投资的文章" |
| 决策分析 | "该选 A 还是 B？" |
| 流程优化 | "怎么让周报更高效？" |
| 学习规划 | "3 个月学会 Python？" |

**不适用**：
- 需要深度心理探索 → 用 [哲思伙伴](https://github.com/taxue2025/companion-philosophy)
- 需要特定风格写作 → 自行设计或提 Issue
- 需要确定性文件操作 → 自行设计或提 Issue

---

## 贡献

欢迎提交 Issue 和 PR。

新增 Skill 建议先阅读 [Skill Creator 指南](https://github.com/MoonshotAI/kimi-cli/tree/main/skills/skill-creator)。

---

## 许可证

MIT

---

> **破题**：破除僵局，直击要害。
