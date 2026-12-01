# CateringScreenAssistant v2.10.373 (versionCode 399)

## 改动
1. 新增 A/B 开关「渲染期追读间隔」(设置页，4-24ms，默认 4=与 v372 完全一致)。
   - 依据：每次读取对 DeliverThat 是 1 次读根 + 4 个文字查询，都由它的界面线程执行；
     v371 实测根节点等 18ms、查询 12ms，占第一个事件到核验通过 36ms 的大头。
   - 用法：同样的订单量下，先用 4 跑一段，再改 12 跑一段；每条 Accept/Reject 日志都带 CHASE_GAP=Xms，
     对比 BURST_TRACE 中 S→OK 的时间和 STRUCT_FIRST→dispatch。数据说话，不凭推测。
2. 判定阈值改为内存快照 (RuleSnapshot)：点击链路上约 10 次 SharedPreferences 读取（与决策日志的 apply() 共用一把锁）
   改为一次不可变副本读取，数值与默认值不变，设置一改立刻刷新。
   Accept 的「读完→规则放行」(v371 实测约 3ms) 和 Reject 的拒绝原因拼装都受益。
3. 删除无效实验：空闲自动下拉刷新（设置项、代码、旧设置值一并移除）。
4. 沿用 v372：首见时间/锚点记录移出点击前路径；BUILD 拆分计时。

## 不变
规则判定、核验、首击只发一次、10ms 按压、Reject 100ms 补击门槛、v371 渲染期截屏降载。
