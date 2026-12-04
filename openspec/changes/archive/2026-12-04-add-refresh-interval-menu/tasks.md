# Tasks

## 1. 生效链改造（启动读取）

- [x] 1.1 `app/ui/window.py` 定时器间隔读取改为 `_effective_setting("refresh_seconds", 60)`（保留 5 秒下限钳制）；验证：新增单测覆盖「state 无键时取 config 值」「state 有键时压过 config」「config 缺省时取 60」三种取值
- [x] 1.2 单测验证钳制行为：config 配置 `refresh_seconds: 3` 时生效间隔按 5 秒下限钳制

## 2. 「刷新间隔」子菜单

- [x] 2.1 `_build_menu` 在「立即刷新」之后新增「刷新间隔」子菜单：五档（30 秒 / 1 分钟 / 2 分钟 / 5 分钟 / 10 分钟）用排他 QActionGroup 实现，勾选态仅在生效值恰好等于档位值时标记；验证：单测断言五档文案齐全、生效 60 时仅「1 分钟」勾选、生效 90（非五档）时全不勾选
- [x] 2.2 选中档位的处理：立即 `timer.setInterval`（活动定时器重置倒计时）并写入 state.json 持久化；验证：单测模拟选中「5 分钟」后 interval 为 300_000、state 写入 300，且再次构建菜单时「5 分钟」为勾选态（重启读取路径复用 1.1 的生效链）

## 3. 文档

- [x] 3.1 README「显示定制」节与 `config.example.jsonc` 注释补充：「刷新间隔」五档菜单说明、`state.json > config.jsonc` 优先级、菜单选过后 config 改动不生效的已知行为与恢复方法；验证：文档五档清单与实现常量一致

## 4. 集成验证

- [x] 4.1 `python -m pytest` 全量通过（含本变更新增测试）；`openspec validate add-refresh-interval-menu --strict` 通过

## Workflow follow-up

- 全部任务完成后归档本变更（`/opsx-archive add-refresh-interval-menu`，规格同步进主 specs）
