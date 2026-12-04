# Design

## Context

见 proposal.md（动机：免重启调间隔）。现状约束：定时器间隔在 `ui/window.py` 启动时从 config 一次性读取（`setInterval(max(5, refresh_seconds) * 1000)`）；项目已有成熟的「菜单即时生效 + state.json 持久化」模式（不透明度、置顶、自启），优先级链 `state.json > config.jsonc > 默认` 由 `_effective_setting` 实现。

## Goals / Non-Goals

**Goals:**

- 右键菜单「刷新间隔」五档子菜单，选中即时生效并持久化
- 完全复用既有运行时调节模式，零新机制

**Non-Goals:**

- 不做按厂商独立间隔、失败退避（见 proposal 排除项）
- 不做菜单输入框 / 滑块——精确值仍走 `config.jsonc`
- 托盘右键菜单不加刷新间隔——托盘保持精简（显示/隐藏、立即刷新、退出）

## Decisions

**D1：五档硬编码，不做自由输入。**
托盘/右键菜单里塞输入框或滑块交互笨重；五档覆盖 30 秒（DeepSeek 记账党）到 10 分钟（arkcli 党）两端，精确自定义值有 config 这个既有出口。代价是加档要改代码——接受。

**D2：勾选态只在生效值恰好等于档位值时标记。**
config 配了 47 秒这类非五档值时，子菜单全部不勾选，而不是勾一个「最接近」的档——勾选项必须如实反映生效值，否则误导。缺点：此时菜单没有视觉锚点——接受（五档全不勾本身就是「当前为自定义值」的信号）。

**D3：持久化与优先级完全走 `_effective_setting` 既有链。**
`refresh_seconds` 作为 state 键写入既有持久化机制；启动读取从 `config.get` 改为 `_effective_setting("refresh_seconds", 60)`。不发明新状态文件、新键名空间。

**D4：选中档位即 `timer.setInterval(...)`（活动定时器改间隔会重置倒计时）。**
Qt 语义：对运行中的 QTimer 调 `setInterval` 等效重置计时。用户刚选完档位后，下一轮刷新最迟在一个新间隔后发生——符合直觉，无需补偿逻辑。5 秒下限钳制保留（五档全部 ≥ 30 秒，钳制实际只为 config 通道兜底）。

**D5：菜单结构上「刷新间隔」子菜单放在「立即刷新」之后。**
与「立即刷新」语义相邻；单选组用 `QActionGroup`（exclusive）实现勾选互斥。

## Risks / Trade-offs

- [state 压过 config 造成困惑：菜单选过后改 config 不生效] → 与不透明度行为一致；README「已知行为」处一句话说明，删 state.json 键可恢复
- [五档不含用户想要的中值（如 3 分钟）] → config 通道兜底；用户反馈多了再加档（改一行常量表）
- [改间隔重置倒计时，若用户频繁切换会推迟刷新] → 影响极小；必要时可手动「立即刷新」

## Migration Plan

无迁移：无状态格式变化（state.json 新增一个普通键）、无接口变化。回滚 = 还原代码即可，残留的 state 键被旧代码忽略。
