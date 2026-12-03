# v2.10.413 / versionCode 439
基线：v2.10.412，SHA256 d75418757c61a3606a6afe3777255ec106d893ba0779e75986a7a7bd57d2d3fb。

## 本版已修改
1. 非空Jobs列表页（截图 Jobs 1 / Offers / View Delivery）：现有事件和idle presence读取均可识别该标记；不新增Binder查询，不依赖蓝色像素。实际导航仍要求Deliveries入口、可见Jobs/Offers同一导航行、目标位置正确。新增非空列表的回退分支必须有当前可见的View Delivery位于导航行下方，且无Offers选中、Ignored选中、Accept/Reject动作或配送详情证据。支持Jobs 1这种带数字徽标的标签。保留人工暂停、dry run、在途事务及前台检查。只返回Offers，不点击View Delivery。旧的空Jobs和成功后独立返回路径保留。未在真实手机验证。
2. 删除Accept结果UNKNOWN后的0/2500/8000ms三次纯诊断PAGE_DUMP调用。保留终态验证、失效提示归属核验、迟到结果观察、BURST_TRACE及原有日志。减少不必要的页面树读取与输出；未证明它是318ms手势回调的原因。
3. DISPATCH_CLAIM_PHASE ruleToEntry采用上一实际发送时间的下界；丢弃早于上一发送或晚于当前入口的规则时间戳，避免把旧事务同金额里程的规则时间误算为本次1514ms。无法归属时输出-1ms，不把修正计时当成性能提升。
4. 版本号、源码测试及配套GitHub Actions更新至413/439。规则金额/里程/城市、首击及补击策略、扫描频率、多卡安全核验保持不变。

## 未修复 / 继续观察（不要误认为完成）
P0：Root实际Binder读取、Root预取时机和等待策略、四路查询算法、跨读取池统一调度。这些核心路径本版未改变。412源码仍有在INDEX_ROOT_LOCK内清理旧查询的路径、且Root receipt在四路预取启动后才发布；可能有额外等待，但重排会涉及查询重复启动及所有权、需单独测试，不贸然修改。
P1：NO_ACCEPT重复读取策略；Action节点筛选与Accept字段/快照尾段；首击前耗时；同卡失效后第二事务的语义（可能是重新发布，也可能是残留卡）；318ms Android手势回调；CPU/GC波动；Reject UI重新核验（普通场景）；Reject后台复核预算。均未修改。
待验证：412的偶发56ms排队修复、410的ROI复制优化及CPU保温策略。41ms exactReject为用户亲眼确认多卡同屏/顶单切换的特殊场景，保留必要核验，不作为普通单性能BUG。Jobs非空页已改代码，仍需实机验证。
19:57 Porto's第一次Accept Android发送确认后134ms首见spinner、1423ms出现失效，第二事务回调318ms且未见spinner；不能断定服务器失效原因，也不能断定重复发送为BUG。未修改现有事务和手势策略。

## 耗时估计（依据412日志，不是413实测，不作上限承诺）
结构唤醒/扫描排队：常见0–2ms；412本批前轮重叠0ms，异常长尾尚未排除。
Root Binder：常见10–35ms，样本范围4–43ms；Root剩余等待常见1–20ms，样本最高22ms。
四路查询阶段：常见7–24ms（早期样本可更慢）。Root与预取查询可能有重叠。
Reject Action额外处理：3–18ms；Accept action整体包含查询等，19:57两次33/37ms，不能重复累加。
数值解析：1–4ms；规则0–1ms；Accept快照及交接相关尾段，第一次数字至清理13ms、规则至Android确认17ms。
Reject普通卡本轮处理至提交约35–65ms；多卡额外核验样本82ms不强行压缩。
Accept读取开始至Android发送确认估计65–100ms（19:57两次76/82ms）；首次结构事件到确认100ms，第二事务591ms包含此前事件历史，不能当本轮纯读取耗时。
手势回调通常可能在10–25ms，样本15/318ms，不能保证上限；首次spinner样本134ms，未证明能缩短。服务端终态耗时不可预测。
本版不声称核心延迟下降；去除诊断读取只减少额外竞争的可能性。未编译APK、未实机测试，不承诺接单结果。

## 验证
完整run-regression-tests.sh退出码0；其中PageGuard增加64种组合测试，真实生产方法提取的导航测试15例，Reject traversal/index/lifecycle 76例。完整日志见TEST_REPORT-v2.10.413.txt。该测试为本地Java/源码回归及模拟页面，不等于Android实际编译或实机验证。
