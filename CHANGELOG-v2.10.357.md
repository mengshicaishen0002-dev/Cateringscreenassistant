# v2.10.357
- 仅诊断，不改变任何抢单行为：接单阶段计时新增 `READ_TAIL numeric→cleanupDone / cleanupDone→scanResumed / scanResumed→ruleReady`。
- 用途：v353 接单日志里“读到金额里程（snapshot）”到“RULE_READY”之间有约 11ms 没有归属，这三段把它拆开，找出到底耗在读取收尾、线程交接还是判断前的准备上。
