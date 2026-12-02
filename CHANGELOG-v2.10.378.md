# v2.10.378

承接 v2.10.377 日志的收尾提速。不改任何判定、规则、点击逻辑。

## 提速
- 手势构建预热:PRE_DISPATCH 日志里 gestureBuild 为 1.0–2.9ms(每次新建 Path/StrokeDescription/Builder,类与 JIT 冷)。
  监控启动时在低优先级后台线程构建并丢弃 200 个测试手势,不 dispatch、不复用任何坐标。
  (与 v2.10.377 的 CardText.warmUp 同一后台线程。)

## 诊断
- BUILD 日志把 witness 拆成 `witness=Xms(remember=Yms)`:remember 是登记 Accept 控件观察节点,
  其余是发布 witness。下一份 Accept 日志据此判断那约 2ms 是否值得挪出点击前。

## 没做并说明
- witness 登记挪到点击后:清理线程是单线程且低优先级,拥堵时登记可能晚于点击后的 Accept 控件观察启动,
  会让 ACCEPT_NODE 观察缺失。2ms 的收益不值得换这个风险,先看拆分数据再定。
- 动作队列 2ms:是 Accept 点击线程的一次唤醒,线程已是最高优先级,不再动。

## 点击时长
- 设置页里把「Accept点击时长」改成 8 即可,代码不需要变。
