# CateringScreenAssistant v2.10.374 (versionCode 400)

## 改动
1. 无障碍服务去掉 flagReportViewIds：代码里没有任何地方读取 viewId（getViewIdResourceName / ByViewId 零引用），
   去掉后 DeliverThat 每个节点少填一项 id 字符串，读树时它的界面线程少做一点事。
2. 新增诊断 queryNodes(a/e)=N/N：单字母 "a"/"e" 查询各返回多少节点。
   这两个查询会命中所有含该字母的文本节点，数量多就意味着跨进程传输和 App 界面线程的开销大；
   它们同时承担"页面基线（是否有失效提示）"的职责，所以不能直接换成 "Accept"/"Reject"，先量化再设计。

## 保留
v373 的追读间隔开关(默认 4)、规则阈值快照、v372 BUILD 拆分与首见记录后移、v371 渲染期截屏降载。
