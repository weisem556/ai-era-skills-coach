# AI 时代核心能力教练

一个面向 Codex 的长期个人能力训练 Skill：每天约 10 分钟，通过刻意练习、主动回忆、费曼式解释、间隔复习和变式迁移，训练五项可观察的核心能力。

## 五个训练模块

| 模块 | 训练目标 |
| --- | --- |
| 清晰表达 | 把事情讲清楚、组织观点、用证据支撑并回应追问 |
| 想法质量 | 找出有价值的问题、产生不同方案并验证关键假设 |
| 韧性 | 区分事实与解释，从挫折中恢复并继续有效行动 |
| 适应变化 | 识别失效假设，在条件变化后重构计划 |
| 主动推进 | 明确责任边界，把目标变成可执行且合规的最小行动 |

平时一次只练一个模块。每周可用一个真实场景串联两个或三个必要模块，但不要求五门课同时打卡。

## 内建机制

- 每天约 10 分钟：提取或回顾、具体示范、独立生成、证据反馈、修复或迁移。
- 挑战与修复罚则：用户作答前先声明挑战线和未达标后果；越线后立即做与漏洞相关、安全且限时的修复练习。
- L1—L4 训练条件：有引导、独立、压力与变化、现实实践。
- 证据优先：现实结果和实际行为比口头承诺、漂亮复盘更有说服力。
- 长期档案：记录证据、薄弱点、重练变化、现实行动、提取线索和复习时间。
- 不制造虚假精确感：不使用人格总分，也不会因为一次回答流畅就判定已经掌握。
- 安全边界：不替代心理治疗，不鼓励越权、违法或忽略他人的安全与权限。

## 安装

安装包包含两个目录，必须保持它们互为兄弟目录：

- `ai-era-skills-coach`：默认总教练
- `speaking-drill-coach`：总教练调用的清晰表达模块，也可显式调用

### 使用发布压缩包

在 PowerShell 中把压缩包解压到 Codex 技能目录：

```powershell
New-Item -ItemType Directory -Force "$HOME\.codex\skills" | Out-Null
Expand-Archive .\ai-era-skills-coach-1.1.0.zip -DestinationPath "$HOME\.codex\skills" -Force
```

如果设置了 `CODEX_HOME`，把目标路径替换为 `$env:CODEX_HOME\skills`。

### 从仓库安装

克隆仓库后，把两个技能目录一起复制到 Codex 技能目录：

```powershell
git clone https://github.com/weisem556/ai-era-skills-coach.git
Set-Location .\ai-era-skills-coach
Copy-Item .\skills\* "$HOME\.codex\skills\" -Recurse -Force
```

安装或更新后，开始一个新的 Codex 对话以重新加载技能。

## 使用

显式开始一次训练：

```text
$ai-era-skills-coach 查看我的训练档案，并安排今天的 10 分钟训练。
```

不知道练什么时：

```text
$ai-era-skills-coach 我不知道今天练什么，根据最近证据推荐一个模块。
```

准备真实任务：

```text
$ai-era-skills-coach 我明天要拒绝一个不合理的请求，只有 10 分钟，帮我练。
```

单独调用清晰表达模块：

```text
$speaking-drill-coach 帮我练一次工作汇报。
```

## 成长档案

成长档案默认位于：

```text
$CODEX_HOME/coach-data/ai-era-skills-coach/
```

未设置 `CODEX_HOME` 时位于：

```text
~/.codex/coach-data/ai-era-skills-coach/
```

档案与 Skill 代码分开保存，因此更新或重新安装 Skill 不会覆盖训练历史。只有完成正式训练并进入反馈或重练阶段后才会创建记录；用户明确说“不记录”时不会写入档案。

## 压力与惩罚

每日主训练默认在作答前声明一项可观察的挑战线，以及未达标后马上执行的修复罚练。默认罚练是缩短时限、撤去提示、重答原问题或完成同类变式，每次通常为 15—45 秒。

同一轮最多执行两级罚练；仍然失败时，教练必须降低难度或停止加压。体罚、危险动作、剥夺饮食睡眠、金钱处罚、公开羞辱、隐私暴露和无关任务都不允许使用。

## 仓库结构

```text
.
|-- LICENSE
|-- README.md
`-- skills/
    |-- ai-era-skills-coach/
    `-- speaking-drill-coach/
```

`skills/` 下的每个目录都可以独立复制到 Codex 的技能目录。由于总教练通过相对路径调用清晰表达模块，请始终同时安装两个目录。

## 版本

当前版本：`1.1.0`

## 许可证

[MIT](LICENSE)
