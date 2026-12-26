# 一张工单修了两次，第一次的记录去哪了？

如果详情页只留最后一次维修结果，报修人就看不出设备之前修过几次。我把工单的**当前状态**和**处理过程**分开显示，点开时间线就能看见每轮维修和返修。

下面是[测试用例](https://github.com/cabbage-stdio/campus-platform-web/blob/11d5c7c1d614f360cf1749c3ce00d876664889d0/src/utils/repairOrderTimeline.test.js#L5-L19)里的一段记录。

| 时间 | 发生了什么 | 页面怎么显示 |
| --- | --- | --- |
| 12:30 | 维修人员检查并调试 | 第 1 次维修提交 |
| 13:30 | 报修人反馈故障再次出现 | 反馈未修好 |
| 14:30 | 维修人员更换部件并测试 | 第 2 次维修提交 |
| 15:00 | 报修人确认问题解决 | 确认修好 |

## 返修沿用原工单

报修人点「反馈未修好」时，[后端](https://github.com/cabbage-stdio/campus-platform-server/blob/77fe57f1b21d474243539ce29fbe598e07342246/ruoyi-campus/src/main/java/com/ruoyi/campus/service/impl/RepairOrderServiceImpl.java#L460-L505)会校验报修人和工单状态，再把工单从待确认改回处理中，并追加一条带原因的 `REOPEN` 日志。前一次维修的记录还在，下一次提交结果时会再添一条 `REPAIR` 日志。

## 先排顺序，再标次数

接口把最新日志放在最前面。直接从第一条开始计数，最近的维修就会被标成「第 1 次」。

[前端时间线](https://github.com/cabbage-stdio/campus-platform-web/blob/11d5c7c1d614f360cf1749c3ce00d876664889d0/src/utils/repairOrderTimeline.js#L16-L37)先按时间从早到晚排好，再逐条读取。遇到 `REPAIR` 才把次数加一，接单、改派和反馈都保留在时间线上。

同一秒内可能有好几条操作，时间相同时还要比较日志 ID。[这条测试](https://github.com/cabbage-stdio/campus-platform-web/blob/11d5c7c1d614f360cf1749c3ce00d876664889d0/src/utils/repairOrderTimeline.test.js#L21-L24)用三个超过 JavaScript 安全整数范围的 ID 来检查排序。把它们按字符串做数字顺序比较，就能避免转成 `Number` 时丢掉精度。

![报修详情里的多轮维修时间线，使用演示数据](https://raw.githubusercontent.com/cabbage-stdio/campus-platform-web/11d5c7c1d614f360cf1749c3ce00d876664889d0/docs/screenshots/repair-timeline.png)

[返回主页](https://github.com/cabbage-stdio) · [报修接口](https://github.com/cabbage-stdio/campus-platform-server/blob/springboot3/docs/API.md#报修与维修) · [页面截图说明](https://github.com/cabbage-stdio/campus-platform-web/blob/master/docs/screenshots/README.md)
