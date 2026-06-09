# 系统文案目录

本目录承接原 `design/09-message-copy.md` 中的系统回复文案。

`design/09-message-copy.md` 保留为总入口，具体文案按主题拆分到本目录。

## 文件说明

- [01-style-guide.md](01-style-guide.md)：NPC 人设、语气原则、变量规范和通用触发优先级。
- [02-expedition-copy.md](02-expedition-copy.md)：远征报名、修改、取消、积分异常和 17:50 后提示。
- [03-risk-copy.md](03-risk-copy.md)：加码、加码开放提醒、远征锁定相关提示。
- [04-blessing-jinx-copy.md](04-blessing-jinx-copy.md)：祝福、毒奶、施法修改和我的施法。
- [05-query-copy.md](05-query-copy.md)：战报、遗物、排行、指令菜单和结算状态查询。
- [06-boss-copy.md](06-boss-copy.md)：Boss 净化完成等 Boss 相关提示。

## 触发场景索引

| 场景 | 触发条件 | 使用文案 | 文件 |
| --- | --- | --- | --- |
| 默认报名成功 | 玩家当天未报名，只发送 `远征`，按默认规则报名成功且积分扣除成功 | `默认报名成功` | [02-expedition-copy.md](02-expedition-copy.md) |
| 报名成功 | 玩家当天未报名，发送带策略或投入参数的有效远征指令，积分扣除成功 | `报名成功` | [02-expedition-copy.md](02-expedition-copy.md) |
| 修改报名成功 | 玩家当天已报名，在 `17:49` 前发送新的有效远征指令，旧投入已返还，新投入已扣除 | `修改报名成功` | [02-expedition-copy.md](02-expedition-copy.md) |
| 报名未变化 | 玩家重复发送完全相同的远征计划 | `报名未变化` | [02-expedition-copy.md](02-expedition-copy.md) |
| 取消报名成功 | 玩家当天已报名，在 `17:49` 前发送 `取消远征` | `取消报名成功` | [02-expedition-copy.md](02-expedition-copy.md) |
| 未报名取消 | 玩家当天没有有效报名，发送 `取消远征` | `未报名取消` | [02-expedition-copy.md](02-expedition-copy.md) |
| 积分不足 | 玩家积分低于最小投入，或扣除投入时积分不足 | `积分不足` | [02-expedition-copy.md](02-expedition-copy.md) |
| 投入太少 | 玩家指定的投入积分低于 `10` | `投入太少` | [02-expedition-copy.md](02-expedition-copy.md) |
| 投入过高 | 玩家报名或修改报名时，指定投入超过当前积分的 `80%` | `投入过高` | [02-expedition-copy.md](02-expedition-copy.md) |
| 格式错误 | 玩家发送远征相关指令，但格式不符合支持的指令格式 | `格式错误` | [02-expedition-copy.md](02-expedition-copy.md) |
| 17:50 后报名 | 玩家在 `17:50` 后发送远征相关指令 | `17:50 后报名` | [02-expedition-copy.md](02-expedition-copy.md) |
| 远征已锁定无法修改 | 玩家加码后再次发送远征指令尝试修改报名 | `远征已锁定无法修改` | [03-risk-copy.md](03-risk-copy.md) |
| 远征已锁定无法取消 | 玩家在 `17:50` 后，或加码后发送 `取消远征` | `远征已锁定无法取消` | [03-risk-copy.md](03-risk-copy.md) |
| 加码成功 | 已报名玩家在 `17:40 - 17:49` 首次发送 `加码`，且剩余积分足够 | `加码成功` | [03-risk-copy.md](03-risk-copy.md) |
| 加码余额不足 | 玩家发送 `加码`，但当前剩余积分低于 `10` | `加码余额不足` | [03-risk-copy.md](03-risk-copy.md) |
| 已经加码 | 玩家当天已经成功加码后，再次发送 `加码` | `已经加码` | [03-risk-copy.md](03-risk-copy.md) |
| 未报名加码 | 玩家当天没有有效报名，发送 `加码` | `未报名加码` | [03-risk-copy.md](03-risk-copy.md) |
| 非加码时间 | 玩家在 `17:40 - 17:49` 以外发送 `加码` | `非加码时间` | [03-risk-copy.md](03-risk-copy.md) |
| 加码开放提醒 | 每天 `17:40`，系统自动在群里发布一次加码提醒 | `加码开放提醒` | [03-risk-copy.md](03-risk-copy.md) |
| 祝福成功 | 玩家发送 `祝福 @玩家`，目标已报名且施法记录写入成功 | `祝福成功` | [04-blessing-jinx-copy.md](04-blessing-jinx-copy.md) |
| 毒奶成功 | 玩家发送 `毒奶 @玩家`，目标已报名且施法记录写入成功 | `毒奶成功` | [04-blessing-jinx-copy.md](04-blessing-jinx-copy.md) |
| 施法修改 | 玩家对同一目标重复祝福或毒奶，系统保留最后一次选择 | `施法修改` | [04-blessing-jinx-copy.md](04-blessing-jinx-copy.md) |
| 施法目标未报名 | 玩家祝福或毒奶一个当天没有报名的目标 | `施法目标未报名` | [04-blessing-jinx-copy.md](04-blessing-jinx-copy.md) |
| 不能对自己施法 | 玩家对自己发送 `祝福` 或 `毒奶` | `不能对自己施法` | [04-blessing-jinx-copy.md](04-blessing-jinx-copy.md) |
| 施法次数用完 | 玩家当天已经拥有 3 条有效施法记录后，对新目标施法 | `施法次数用完` | [04-blessing-jinx-copy.md](04-blessing-jinx-copy.md) |
| 非施法时间 | 玩家在 `17:50` 后发送 `祝福` 或 `毒奶` | `非施法时间` | [04-blessing-jinx-copy.md](04-blessing-jinx-copy.md) |
| 我的施法 | 玩家发送 `我的施法`，且当天有有效施法记录 | `我的施法` | [04-blessing-jinx-copy.md](04-blessing-jinx-copy.md) |
| 我的施法为空 | 玩家发送 `我的施法`，但当天没有有效施法记录 | `我的施法为空` | [04-blessing-jinx-copy.md](04-blessing-jinx-copy.md) |
| 未报名查战报 | 玩家发送 `我的战报`，但当天没有远征记录 | `未报名查战报` | [05-query-copy.md](05-query-copy.md) |
| 今日尚未结算查战报 | 玩家已报名，但当天远征尚未结算时发送 `我的战报` | `今日尚未结算查战报` | [05-query-copy.md](05-query-copy.md) |
| 结算进行中 | 玩家在当日结算进行中查询战报或排行 | `结算进行中` | [05-query-copy.md](05-query-copy.md) |
| 没有遗物 | 玩家发送 `我的遗物`，但当前本轮没有遗物 | `没有遗物` | [05-query-copy.md](05-query-copy.md) |
| 远征排行为空 | 玩家发送 `远征排行`，但当前没有任何层数大于 `0` 的玩家 | `远征排行为空` | [05-query-copy.md](05-query-copy.md) |
| 远征指令 | 玩家发送 `远征指令` 查看完整游戏指令菜单 | `远征指令` | [05-query-copy.md](05-query-copy.md) |
| Boss 净化完成 | 当日结算后 Boss 剩余污染归零 | `Boss 净化完成` | [06-boss-copy.md](06-boss-copy.md) |
