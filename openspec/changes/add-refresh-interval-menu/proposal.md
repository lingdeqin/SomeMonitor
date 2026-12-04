# Proposal

## Why

刷新间隔目前只能编辑 `config.jsonc` 的 `refresh_seconds` 并重启应用才能调整；日常想临时放慢或加快轮询（例如想让 DeepSeek 差值记账采样更密）都必须动配置文件，摩擦大，且与悬浮窗其余运行时可调项（不透明度、置顶、自启）的交互体验不一致。

## What Changes

- 右键菜单新增「刷新间隔」子菜单，提供五档：**30 秒 / 1 分钟 / 2 分钟 / 5 分钟 / 10 分钟**，以勾选标记当前生效值
- 选中**即时生效**（无需重启），并持久化到 `state.json`；生效优先级沿用既有 `state.json > config.jsonc > 内置默认` 链
- 启动时定时器间隔改读 `_effective_setting`（此前只读 config 一次）；`refresh_seconds` 的 5 秒下限钳制保留
- `config.jsonc` 的 `refresh_seconds` 保持为默认来源：从未在菜单选过时 config 值即生效值；精确自定义值（如 47 秒）仍走 config，不在菜单做输入框
- 已知且接受的副作用（与不透明度行为一致）：菜单选过之后 `state.json` 的值压过 `config.jsonc`，此后改 config 中的 `refresh_seconds` 不生效，除非删除 state.json 中对应键

## Capabilities

### New Capabilities

（无）

### Modified Capabilities

- `quota-widget`: 新增「刷新间隔运行时可调」需求——菜单五档调节、勾选当前值、选中即时生效并持久化、`state.json > config.jsonc` 优先级、下限钳制保留

## Impact

- `app/ui/window.py`：定时器间隔读取改为 `_effective_setting("refresh_seconds", 60)`；`_build_menu` 新增「刷新间隔」子菜单（五档、勾选态、选中即 `setInterval` 并写 state）
- `state.json`：新增 `refresh_seconds` 运行时键（读写复用既有持久化机制）
- `tests/`：新增菜单交互、即时生效与优先级测试
- `README.md` / `config.example.jsonc`：补充「刷新间隔」菜单说明
- **不动** `app/service.py`、任何 Provider；不做按厂商独立间隔、失败退避（明确排除）
