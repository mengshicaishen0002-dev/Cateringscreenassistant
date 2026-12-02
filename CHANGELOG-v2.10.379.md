# v2.10.379

依据 v2.10.378 的 Accept 日志:`BUILD witness=2.8ms(remember=2.7ms)`,即登记 Accept 控件观察节点(复制节点)的 2.7ms 完全花在点击前。

## 提速
- 该登记挪到 control-watch 线程的队首执行(postAtFrontOfQueue),不再占点击前的 2.7ms。
  - 观察 watch 本身要在点击完成之后才启动(日志里相隔 30ms 以上),所以登记会先于它完成。
  - witness 对该节点持有 300ms,复制失败已在 rememberAcceptControl 内部捕获,最坏只丢失诊断用的控件观察,不影响点击与判定。
  - 线程不可用时退回原先的同步登记。

## 日志里同时确认的事实(无代码改动)
- 本次 Accept:事件到手势发出 86ms(V 45ms、数值读完 60ms);点击后 App 进入处理中,约 2.6s 后服务器返回"已不可用"。
- snapshot 构造 3.1–5.8ms、dispatchGesture 调用 3–11ms 为随机抖动,不是稳定可压项。

## 验证方式
Accept 记录里 `BUILD ... witness=X(remember=Y)` 的 remember 应接近 0。
