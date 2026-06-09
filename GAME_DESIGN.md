# 群聊文字 Roguelike 设计文档

这是一个面向群聊机器人的低频异步 Roguelike 游戏。

玩家每天投入积分并选择远征策略，系统在每天 `17:50` 统一结算。游戏运行过程中不调用 AI，所有生死、收益、掉落和事件都由代码规则决定。

核心体验：

```text
投入积分 -> 选择风险策略 -> 等待 17:50 统一结算 -> 生还暴富或死亡清空本轮
```

## 文档目录

- [01-overview.md](design/01-overview.md)：游戏定位、设计原则、玩家结构、第一版边界。
- [02-core-loop-and-commands.md](design/02-core-loop-and-commands.md)：每日循环、结算时间、指令、公会大厅提示。
- [03-points-and-entry.md](design/03-points-and-entry.md)：积分投入、倍率、梭哈、报名修改和异常边界。
- [04-resolution-and-progression.md](design/04-resolution-and-progression.md)：远征策略、生还率、死亡判定、层数推进。
- [05-relics.md](design/05-relics.md)：遗物系统、品质、掉落率、词条、效果上限。
- [06-world-boss.md](design/06-world-boss.md)：世界 Boss、裂隙净化、污染值和特殊事件。
- [07-announcements-and-ranking.md](design/07-announcements-and-ranking.md)：群公告、个人战报、遗物查询、远征排行。
- [08-implementation-spec.md](design/08-implementation-spec.md)：结算顺序、随机取整和指令解析规则。
- [09-message-copy.md](design/09-message-copy.md)：系统文案总入口，具体文案已拆分到 `design/copy/`。
- [10-content-library.md](design/10-content-library.md)：遗物名、死因、Boss 名称和事件文案素材池。
- [11-formula-summary.md](design/11-formula-summary.md)：结算公式索引，方便实现时查阅各公式和规则来源。
- [12-checkin-integration-copy.md](design/12-checkin-integration-copy.md)：签到插件联动引导文案。
- [13-blessing-and-jinx.md](design/13-blessing-and-jinx.md)：祝福、毒奶、施法次数和公告模块规则。
- [14-random-events.md](design/14-random-events.md)：白天随机事件、触发规则、数值边界和事件池。
- [CHANGELOG.md](CHANGELOG.md)：规则更新日志，方便实现方追踪新增和修改内容。

## 当前核心决策

- 每天 `17:50` 统一结算。
- `17:50` 后当天远征关闭，不允许提前报名下一天。
- 玩家每天主要做一次选择：策略 + 投入积分。
- 策略只有三档：`稳健`、`冒险`、`疯狂`。
- 报名或修改报名时，积分投入最小 `10`，最大为当前积分的 `80%`。
- `梭哈` 等于投入当前积分的 `80%`，向下取整。
- 每天 `17:40` 自动发布一次 `加码开放提醒`。
- `17:40 - 17:49` 已报名玩家可以使用一次 `加码`，追加投入，提高倍率并降低生还率。
- `加码` 属于开奖前追加投入，可以让当天总投入超过报名时的 `80%` 上限。
- 群友可以在结算前对已报名玩家使用 `祝福` 或 `毒奶`，影响目标当天生还率。
- `10:00 - 17:30` 可随机发布公会传闻事件，增加白天参与感；事件不需要玩家响应。
- 死亡后投入积分归零，本轮层数和遗物清空。
- 装备系统简化为遗物系统，不设槽位，不自动替换，不比较战力。
- 世界 Boss 不直接战斗，玩家通过远征贡献裂隙净化值。
- 第一版只保留当前层数榜，指令为 `远征排行`，死亡后层数归零，活着才算数。
- 系统提示由冒险家公会前台猫娘「咪露」负责，风格可爱、调皮、坏心眼但不恶毒。

## 文档状态

第一版游戏设定已经收口，可以交给程序员作为实现参考。

本文档描述游戏逻辑、结算规则、指令行为、文案和内容库，不约束具体代码结构、数据库设计或机器人框架。

## 编程 Agent 阅读顺序

建议编程 agent 按以下顺序读取：

```text
1. GAME_DESIGN.md：了解全局目录和核心决策
2. design/08-implementation-spec.md：了解定时任务、结算顺序、随机取整和指令解析
3. design/11-formula-summary.md：了解最终公式骨架和各修正项来源
4. 具体模块主文档：按实现任务读取对应规则细节
```

模块主文档是规则细节的唯一主定义来源。

例如：

- 积分、梭哈、加码：见 [03-points-and-entry.md](design/03-points-and-entry.md)
- 遗物：见 [05-relics.md](design/05-relics.md)
- 祝福与毒奶：见 [13-blessing-and-jinx.md](design/13-blessing-and-jinx.md)
- 随机事件：见 [14-random-events.md](design/14-random-events.md)
