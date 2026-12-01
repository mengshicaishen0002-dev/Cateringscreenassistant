# CateringScreenAssistant v2.10.371 (versionCode 397)

## 改动
1. 渲染窗口截屏降载 (RENDER_ROI_DEFER)
   - 新卡第一个界面事件后、DeliverThat 渲染卡片的 160ms 内，跳过 25-29ms 的 ROI 整块复制和 OCR。
   - 原因：v369 日志 SCREEN_CAPTURE_SLOW stage=ROI_COPY 25-29ms，与 App 渲染抢同一颗 CPU。
   - Accept/Reject 判定仍由无障碍读取和直接截屏蓝按钮探测（不复制）负责；OCR 只是兜底，最多晚 160ms。
   - 从 burst 第一个事件起最多 400ms，持续事件不会让 OCR 永远饿死。
   - 结果确认 (terminal) 和视觉重试探测从不跳过。
   - BURST_TRACE 新增 R 标记 = 本帧复制被推迟。
2. 首击手势模式固定单击：三连击已移除，热路径不再读取设置。

## 不变
- 规则判定、核验、首击只发一次、10ms 按压、Reject 100ms 补击门槛均不变。
