# Base 记录写入命令参考

> 完整规范见 `lark-base` skill: `references/lark-base-record-batch-create.md`, `references/lark-base-cell-value.md`

## 批量创建记录

```bash
lark-cli base +record-batch-create \
  --base-token BHHSbrExta6RMXsaliKckWE3nxb \
  --table-id tbldeB3tu0JSuW4v \
  --json '{"fields":["名称","重要性","分类","学科","开始时间","截止时间"],"rows":[["复习高数","紧急",["学习"],"高数","2026/05/14","2026/05/18 23:59:00"]]}'
```

- `fields` 数组：要写入的字段名列表
- `rows` 数组：每行是一个数组，按 fields 顺序填值，空值用 `null`
- 单次最多 200 行
- 必须 `--as user`

## 更新记录（补充父任务关联）

```bash
lark-cli base +record-upsert \
  --base-token BHHSbrExta6RMXsaliKckWE3nxb \
  --table-id tbldeB3tu0JSuW4v \
  --record-id <record_id> \
  --json '{"父任务":[{"id":"<parent_record_id>"}]}'
```

## CellValue 速查

| 类型 | 写法 |
|------|------|
| text | `"字符串"` |
| select 单选 | `"选项名"` |
| select 多选 | `["选项1","选项2"]` |
| datetime | `"yyyy/MM/dd HH:mm:ss"` |
| link | `[{"id":"record_id"}]` |
| 空值 | `null` |
