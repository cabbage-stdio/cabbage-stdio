# 上午没签到，下午的座位还在吗？

假设我早上 9 点在图书馆约了一个靠窗的座位，一口气选了两个时段。上午临时有课没去，下午还能坐原来的位置吗？

**下午的预约仍然有效。** 一次下单只生成一张预约单，但每个时段单独签到、单独释放。

| 时段 | 签到截止 | 上午的超时任务执行后 |
| --- | --- | --- |
| 10:00 – 14:00 | 10:20 | 已超时，座位重新开放 |
| 14:00 – 18:00 | 14:20 | 待签到，座位仍为我保留 |

## 为什么分三张表

[创建预约](https://github.com/cabbage-stdio/campus-platform-server/blob/77fe57f1b21d474243539ce29fbe598e07342246/ruoyi-campus/src/main/java/com/ruoyi/campus/service/impl/SeatBookingServiceImpl.java#L164-L253)时，后端把这次选择写成一张主单、两条时段明细和两条占用记录。

- `seat_booking` 记下谁在哪天预约了哪个座位。
- `seat_booking_item` 保存各时段的起止时间、签到截止时间和使用状态。即使座位已经释放，明细仍能告诉我发生过什么。
- `seat_slot_occupancy` 只记录当前占用。释放一个时段，就删掉那一条占用记录。

这里最容易写错的是删除条件。整单取消可以按预约单号删除，单个时段超时还得带上**时段明细 ID**。两条[删除语句](https://github.com/cabbage-stdio/campus-platform-server/blob/77fe57f1b21d474243539ce29fbe598e07342246/ruoyi-campus/src/main/resources/mapper/campus/SeatSlotOccupancyMapper.xml#L104-L112)只差一个条件，影响的却是下午还能不能坐在原位。

## 恰好在 10:20 签到呢？

10:20:00 仍然可以签到。只要时段还没结束，[签到更新](https://github.com/cabbage-stdio/campus-platform-server/blob/77fe57f1b21d474243539ce29fbe598e07342246/ruoyi-campus/src/main/resources/mapper/campus/SeatBookingItemMapper.xml#L145-L157)允许当前时间等于截止时间，[超时更新](https://github.com/cabbage-stdio/campus-platform-server/blob/77fe57f1b21d474243539ce29fbe598e07342246/ruoyi-campus/src/main/resources/mapper/campus/SeatBookingItemMapper.xml#L120-L133)要等到超过截止时间才生效。

[定时任务](https://github.com/cabbage-stdio/campus-platform-server/blob/77fe57f1b21d474243539ce29fbe598e07342246/ruoyi-campus/src/main/java/com/ruoyi/campus/service/impl/SeatBookingExpireService.java#L22-L42)先尝试更新时段状态。只有更新成功，它才会释放那一段的座位。如果查询和更新之间有人成功签到了，更新条件就不再成立，任务也就不会把正在用的座位放出去。

[前端测试](https://github.com/cabbage-stdio/campus-platform-web/blob/11d5c7c1d614f360cf1749c3ce00d876664889d0/src/utils/seatBooking.test.js#L10-L18)覆盖了开始前、开始时、截止时和截止后的按钮状态。[另一条用例](https://github.com/cabbage-stdio/campus-platform-web/blob/11d5c7c1d614f360cf1749c3ce00d876664889d0/src/utils/seatBooking.test.js#L42-L47)则检查同一张单里能否同时显示「已超时」和「待签到」。

![我的预约页面，展示分时段签到，使用演示数据](https://raw.githubusercontent.com/cabbage-stdio/campus-platform-web/11d5c7c1d614f360cf1749c3ce00d876664889d0/docs/screenshots/my-booking.png)

[返回主页](https://github.com/cabbage-stdio) · [预约接口](https://github.com/cabbage-stdio/campus-platform-server/blob/springboot3/docs/API.md#座位预约) · [页面截图说明](https://github.com/cabbage-stdio/campus-platform-web/blob/master/docs/screenshots/README.md)
