# 11. 结算公式索引

本文件给程序员和编程 agent 快速查看“最终结算公式骨架”。

这里不再维护各模块的完整数值细节。模块数值以对应主文档为准；如果本文件与模块主文档冲突，以模块主文档为准。

## 模块主定义索引

| 模块 | 主定义文档 | 说明 |
| --- | --- | --- |
| 远征策略、层数、生死 | [04-resolution-and-progression.md](04-resolution-and-progression.md) | 策略、基础推进、基础生还率、层数惩罚、死亡后果 |
| 积分投入、梭哈、加码 | [03-points-and-entry.md](03-points-and-entry.md) | 投入限制、扣款、收益、加码倍率和生还率惩罚 |
| 遗物修正 | [05-relics.md](05-relics.md) | 遗物效果类型、品质、掉落、堆叠和上限 |
| 世界 Boss 与裂隙净化 | [06-world-boss.md](06-world-boss.md) | 净化值、污染值、高层特殊事件、Boss 归零 |
| 公告、战报、排行 | [07-announcements-and-ranking.md](07-announcements-and-ranking.md) | 展示字段、公告筛选、排行规则 |
| 结算流程、随机取整、指令解析 | [08-implementation-spec.md](08-implementation-spec.md) | 结算顺序、随机规则、取整规则、指令格式 |
| 祝福与毒奶 | [13-blessing-and-jinx.md](13-blessing-and-jinx.md) | 施法条件、次数限制、生还率修正和公告模块 |
| 随机事件 | [14-random-events.md](14-random-events.md) | 白天随机事件、触发规则、事件效果和数值上限 |

## 结算顺序

每日 `17:50` 的结算顺序以 [08-implementation-spec.md](08-implementation-spec.md) 为准。

本文件只描述各结算项的公式骨架。

## 层数推进

```text
今日推进层数 = random(策略推进下限, 策略推进上限)

目标层数 =
当前层数
+ 今日推进层数
+ 深潜遗物修正
+ 随机事件推进修正
```

来源：

- 策略推进范围：[04-resolution-and-progression.md](04-resolution-and-progression.md)
- 深潜遗物修正：[05-relics.md](05-relics.md)
- 随机事件推进修正：[14-random-events.md](14-random-events.md)

结算后：

```text
生还：当前层数 = 目标层数
死亡：当前层数 = 0
```

## 生还率

```text
原始生还率 =
策略基础生还率
- 目标层数 x 0.1%
+ 遗物生还率修正
+ 加码生还率修正
+ 祝福/毒奶修正
+ 随机事件生还率修正
```

```text
最终生还率 = clamp(原始生还率, 5%, 95%)
```

来源：

- 策略基础生还率、层数惩罚、上下限：[04-resolution-and-progression.md](04-resolution-and-progression.md)
- 遗物生还率修正：[05-relics.md](05-relics.md)
- 加码生还率修正：[03-points-and-entry.md](03-points-and-entry.md)
- 祝福/毒奶修正：[13-blessing-and-jinx.md](13-blessing-and-jinx.md)
- 随机事件生还率修正：[14-random-events.md](14-random-events.md)

生还判定使用统一概率判定规则：

```text
threshold = floor(最终生还率 x 100)
roll = random(1, 10000)
roll <= threshold 则生还
```

## 积分收益

积分收益只在生还时发放，死亡时不返还投入积分。

```text
策略随机倍率 = random(策略倍率下限 x 100, 策略倍率上限 x 100) / 100

最终倍率 =
策略随机倍率
+ 遗物倍率修正
+ 加码倍率修正
+ 随机事件倍率修正

获得积分 = floor(投入积分 x 最终倍率)
```

死亡时：

```text
获得积分 = 0
损失积分 = 投入积分
```

来源：

- 策略倍率范围：[04-resolution-and-progression.md](04-resolution-and-progression.md)
- 投入积分、扣款、收益：[03-points-and-entry.md](03-points-and-entry.md)
- 遗物倍率修正：[05-relics.md](05-relics.md)
- 加码倍率修正：[03-points-and-entry.md](03-points-and-entry.md)
- 随机事件倍率修正：[14-random-events.md](14-random-events.md)

公告中的 `今日暴富` 使用：

```text
净赚积分 = 获得积分 - 投入积分
```

## 遗物掉落

只有生还者可以判定遗物掉落。

```text
原始掉落率 =
策略基础掉落率
+ 目标层数 x 0.2%
+ 幸运遗物掉落率修正
+ 随机事件掉落率修正

最终掉落率 = min(原始掉落率, 90%)
```

掉落判定：

```text
threshold = floor(最终掉落率 x 100)
roll = random(1, 10000)
roll <= threshold 则获得遗物
```

来源：

- 策略基础掉落率：[05-relics.md](05-relics.md)
- 遗物掉落规则和上限：[05-relics.md](05-relics.md)
- 随机事件掉落率修正：[14-random-events.md](14-random-events.md)

## 遗物品质

```text
品质点 =
random(1, 1000)
+ 策略品质点修正
+ floor(目标层数 / 5)
+ 幸运遗物品质点修正
+ 随机事件品质点修正
```

来源：

- 品质区间、策略品质点修正、幸运修正：[05-relics.md](05-relics.md)
- 随机事件品质点修正：[14-random-events.md](14-random-events.md)

## 裂隙净化

```text
基础净化值 = 目标层数 x 策略净化倍率

最终净化值 =
floor(基础净化值 x (1 + 净化遗物修正 + 随机事件净化修正))
```

生还时：

```text
个人净化贡献 = 最终净化值
```

死亡时：

```text
个人净化贡献 = floor(最终净化值 x 0.3)
```

每日 Boss 污染扣除：

```text
今日总净化 = 所有玩家个人净化贡献之和 + 高层特殊事件额外净化
Boss 剩余污染 = Boss 剩余污染 - 今日总净化
Boss 剩余污染最低为 0
```

来源：

- 净化倍率、死亡净化、高层特殊事件、Boss 归零：[06-world-boss.md](06-world-boss.md)
- 净化遗物修正：[05-relics.md](05-relics.md)
- 随机事件净化修正：[14-random-events.md](14-random-events.md)

## 随机与取整

统一规则以 [08-implementation-spec.md](08-implementation-spec.md) 为准。

摘要：

- 所有 `random(a, b)` 都表示整数闭区间。
- 概率判定统一使用 `random(1, 10000)`。
- 百分比精确到 `0.01%`。
- 积分向下取整。
- 净化值向下取整。
- 品质点为整数。
- 展示倍率保留 `2` 位小数。

## 维护原则

新增机制时：

1. 在机制自己的主文档中定义完整规则。
2. 在 [08-implementation-spec.md](08-implementation-spec.md) 中接入结算流程。
3. 只有当机制新增了公式项时，才在本文件的公式骨架中增加一项。
4. 不要在本文件复制机制的完整数值表，避免多处口径不一致。
