# CateringScreenAssistant v2.10.375 (versionCode 401)

## 依据 (v374 日志，追读间隔=4 的 Reject 单)
BURST_TRACE=|0:E|1:S|21:F:ROOT_READ_PENDING|22:C|23:S|79:V|80:F:ACTION_INDEX_YIELD|81:S|...|110:F:NUMERIC_ALL_BRANCHES_REJECT
第二次读取 23ms 开始，在 DeliverThat 渲染后面排了 57ms；截屏在 79ms 看到按钮(V)，1ms 后这次读取被打断，
重新读又花 29ms，第一个事件到提交 141ms。v371 的 3 条日志有同样的 V→F:ACTION_INDEX_YIELD。
v370 只去掉了 visualOfferPublication 这一路，还有一路没去掉：
prefetchVisualOfferIndex() 会 UI_GENERATION+1，随后的结构唤醒把这个新代数写进 latestStructuralUiGeneration，
正在进行的读取就认为"有更新的界面"而让路。

## 改动
1. 截屏看到按钮 (V) 时，如果已有扫描在运行，不再调用 prefetchVisualOfferIndex()，保留进行中的读取（BURST_TRACE 记 K）。
   排队的唤醒仍会并行再读一次；若保留的那次读在按钮出现前执行而没读到，追读会立刻补读。扫描空闲时行为不变。
2. Reject 日志也带 CHASE_GAP=Xms，方便 4/12 对比。
3. 沿用 v374：queryNodes(a/e) 诊断（实测 3/13 个节点，读取量不是瓶颈，窄查询方案作废）、去掉 flagReportViewIds、
   v373 规则快照与追读开关、v372 BUILD 拆分。

## 不变
规则判定、核验、首击只发一次、10ms 按压、Reject 100ms 补击门槛。
