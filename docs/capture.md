# 采集资料

容量和块均以 KiB 计。r1 与 r2 的序号各自起算。已接收数据块可脱离原机读取。minimumRollKiB 是持续滚动所需保留空间。requiredRanges 是每个作业的证据请求范围，未拿全时由有权限的负责人说明可开展的范围及缺口。

每行一个传输封装。 `deliveryId` 标识投递，`receivedAtMs` 是站点接收时刻。原始 `frame` 由 `source`、`boot` 与 `seq` 标识，重传可换投递编号而保留原帧。`observedAtMs` 是来源已知或估计的观察时刻，设备载荷若包含原始 tick 或范围，应以该设备规约解释。两种时间都是场景基准之后的毫秒。区间采用左闭右开，null 代表未报告或尚无终点。

| 消息 | 载荷示例字段 |
| --- | --- |
| `chunk-directory` | `id`、`kib`、`range` |
| `clock-reset` | `gap`、`previousBoot` |
| `link-down` | `expectedRecoveryMs` |
| `upload-progress` | `allBlocks`、`confirmedBlocks`、`source` |
| `vehicle-arrival` | `jobs`、`recorder`、`workOrder` |
