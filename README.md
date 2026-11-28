# 退役风机拆件的分批交割

## 本地资料服务

资料使用模拟编号、组织和时点，供合作方在本机联调。它们记录各方分别报告的事实。准备 Node.js 22.23.4 与 npm 后，可直接运行：

```sh
npm ci --offline
npm test
npm run sources
```

默认在本机 8040 端口读取演练资料，环境变量 `PORT` 可更改监听端口。
`GET /feeds` 返回资料名称清单，`GET /feeds/资料名` 返回对应原始记录的 JSON 数组。所有资料也可直接从 `samples` 读取。
测试检查资料与读取接口、来源记录之间的关联和原始记录内容。

## 资料约定

处置清单的 unit 是 piece 或 kg。所有金额为整数分，合车重量和净重用整数千克。scale_slips 的 measured 仅覆盖同一趟车辆承装的 cargo 行。inspection 的 scope 是被检测的实物编号或材料批编号，report_rev 在同一 scope 内递增。permit 的 from 和 until 是日期，起日包含、末日不包含。入库确认单只说明占有人。材料实际去向依据 disposal 凭据，tank 字段为处理企业的作业单元编号。title_events 的 accepted 为买方实物暂收，conveyed 为成交双方确认的受让。记录 physical_ref 对应拆解场子件。root_units 标记整机出场的拆解来源。
原始资料的空值以 JSON null 表示，编号按各表的来源解释。除另有说明外，带时区的时间戳按实际时点比较。

- `auction` 包含 `id`、`buyer`、`security_cents`。
- `parts` 包含 `id`、`auction`、`source`、`type`、`mass_kg`、`unit`、`rate_cents`。
- `permits` 包含 `id`、`party`、`use`、`from`、`until`。
- `inspection` 包含 `id`、`scope`、`report_rev`、`use`、`issued_at`。
- `cargo` 包含 `id`、`load`、`part`、`receiver`、`loaded_kg`、`arrival_at`。
- `scale_slips` 包含 `id`、`load`、`receiver`、`measured`、`part`。
- `disposal` 包含 `id`、`load`、`part`、`party`、`tank`、`confirmed_kg`。
- `root_units` 包含 `id`、`auction`、`name`。
- `title_events` 包含 `id`、`physical_ref`、`party`、`kind`、`fact_at`。
