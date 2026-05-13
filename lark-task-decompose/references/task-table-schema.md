# 默认任务表格字段结构

Base Token: `BHHSbrExta6RMXsaliKckWE3nxb`
Table ID: `tbldeB3tu0JSuW4v`
Table Name: `任务`

## 字段列表（写入时必须精确匹配字段名和选项名）

| 字段名 | 字段ID | 类型 | 多选 | 可选值 |
|--------|--------|------|------|--------|
| 名称 | fldOduAbWo | text | - | 任意文本（必填） |
| 完成情况 | fldpKYWck5 | select | 否 | 否, 是, 废弃 |
| 重要性 | flducOdvkH | select | 否 | 紧急, 不紧急+重要, 不紧急+不重要 |
| 分类 | fldOQM5IZi | select | 是 | 学习, 生活, 项目 |
| 学科 | fldqk6wSak | select | 否 | 高数, 概率论, 专业课, 英语, 物理, c++, 大学生心理, 其他, harmony |
| 开始时间 | fldsqJS2KT | datetime | - | yyyy/MM/dd |
| 截止时间 | fldqjMnO9W | datetime | - | yyyy/MM/dd HH:mm |
| 提醒时间 | fld1PZaKNf | datetime | - | yyyy/MM/dd HH:mm |
| 备注 | fldV9Ffo1e | text | - | 任意文本 |
| 父任务 | fldZr8Fcwj | link | - | 关联到同表记录，格式 `[{"id": "record_id"}]` |

## 写入注意事项

- 名称必填，其他字段可选
- 完成情况新建时默认不写（留空），或填"否"
- select 字段值必须精确匹配已有选项名
- 日期用 `yyyy/MM/dd` 或 `yyyy/MM/dd HH:mm` 格式字符串
- 分类是多选，传数组如 `["学习", "项目"]`
- 父任务需要先创建子任务拿到 record_id 后才能关联
- 只写存储字段，不要写创建时间/修改时间等系统字段
