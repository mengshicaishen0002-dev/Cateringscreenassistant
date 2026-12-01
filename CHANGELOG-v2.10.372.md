# CateringScreenAssistant v2.10.372 (versionCode 398)

## 依据
v371 实测 Accept：读完验证 → 快照建好 = 9ms，读尾收尾 numeric→ruleReady = 12ms，首个事件→点击 61ms。

## 改动
1. 首见时间/Accept锚点记录移出点击前路径：recordNumericFirstSeen / noteAcceptAnchor 仅用于日志计时和后续扫描的事件突发等待，
   二者都要拿 FIRST_SEEN_AT 锁，而事件线程同时在抢这把锁。现在交给后台清理线程执行，时间戳原样传入，日志口径不变。
2. 新增诊断 BUILD proof/witness/snapshot/handoff（READ_TAIL 末尾）：把那 9ms 拆开，下一份日志可直接定位剩余耗时。

## 不变
规则判定、核验、首击只发一次、10ms 按压、Reject 100ms 补击门槛、v371 的渲染期截屏降载。
