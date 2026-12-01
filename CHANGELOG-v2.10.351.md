# v2.10.351
- 空闲自动下拉刷新增加诊断：被拦截时记录 `AUTO_REFRESH_BLOCKED reason=…`，发出时记录 `AUTO_REFRESH_SENT dispatched=…`（此前只写系统日志，诊断里看不到）。
- 不改变任何抢单逻辑。
