# v2.10.356
- 仅诊断，不改变任何抢单行为：接单阶段计时新增
  - `STRUCT_FIRST→dispatch`：本轮界面变化的第一个事件到派发的耗时；
  - `VISUAL_FIRST→dispatch`：截屏里第一次看到蓝色 Accept 到派发的耗时；
  - `VISUAL_LEAD_OVER_ANCHOR`：截屏比无障碍读到 Accept 早多少 ms（正数=截屏更早）；
  - `STRUCT_TO_ANCHOR`：第一个界面事件到无障碍读到 Accept 的耗时。
- 用途：拆开“订单出现到可读”约 90ms 里，无障碍发布延迟与 DeliverThat 渲染各占多少。
