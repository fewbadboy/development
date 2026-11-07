# dependency

## SQLAlchemy

数据库约束
数据库持久化

## Pydantic

数据校验与 API 接口序列化

[JSON Schema 类型](https://pydantic.dev/docs/validation/latest/concepts/json_schema/#json-schema-types)

- model_dump(mode="python", include=None, exclude=None) 将模型实例转换为 dict
  - mode="python" 表示将模型实例转换为 Python dict
  - include=None 表示包含所有字段
  - exclude=None 表示不包含任何字段
  - exclude_unset=True 表示排除未设置的字段
  - exclude_none=True 表示排除 None 值
- model_dump_json() 将模型实例转换为 JSON 字符式的 str

## SQLModel

基于 SQLAlchemy 和 Pydantic 的 ORM 框架

- add
- flush 存中的修改发送给数据库执行 SQL
- refresh 重新从数据库查询数据，更新 Python 对象的属性
- commit

|Python类型|PostgreSQL/MySQL|SQLite|
|:--:|:--:|:--:|
|bool|True/False|1/0|
|str|VARCHAR|TEXT|
|datetime||DATETIME|

## pwdlib

pwdlib 是密码哈希库
Argon2 是具体的哈希算法(防止数据库泄密后直接获取用户原始密码)
