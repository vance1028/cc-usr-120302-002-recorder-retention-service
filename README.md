# 车队记录器保全与维修开工

售后案件的时间范围、已出现的车端目录、不同开工作业，以及共享存储约束。区间为左闭右开，片段标识在记录器及启动段内有效。

本地资料使用 Node.js 22 或更新版本，无第三方依赖。

- `npm run check` 检视默认采集文件的消息类型与数量，可传入另一个 NDJSON 文件。
- `npm test` 运行输入资料测试。

`fixtures/profiles.json` 保存合成档案和规则，`fixtures/capture.ndjson` 记录采集原件。字段约定见 [采集资料](docs/capture.md)。
