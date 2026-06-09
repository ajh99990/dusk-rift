## 2026-05-13：新增远征指令菜单

- 新增指令：`远征指令`。
- 玩家发送 `远征指令` 时，机器人回复当前版本支持的全部游戏指令和一句简单介绍。
- `远征指令` 是纯查询指令，不消耗积分，不要求已报名，不改变任何游戏状态。
- `远征指令` 必须优先于 `远征 ...` 报名格式解析，避免被误判为格式错误。
- 报名成功和默认报名成功文案增加提示：`发送「远征指令」可以查看完整菜单。`
- 修改文档：
  - `design/02-core-loop-and-commands.md`
  - `design/08-implementation-spec.md`
  - `design/09-message-copy.md`
  - `design/copy/README.md`
  - `design/copy/02-expedition-copy.md`
  - `design/copy/05-query-copy.md`
