# 开发设计规范

## 后端

### offset 分页

几十万到百万真实数据测试，再决定优化

### 游标分页

- 递增的主键 id，推荐上一页最后一条记录的 id 作为下一页的游标

### 接口属性

- 驼峰

**注意**  

> 接口字段返回驼峰，但排序字段要求 snake_case，本质是后端把数据库实现细节泄露给了前端
> 前端自己转时，转换规则未必 100% 正确。 如：userID  -> user_i_d ❌

### 枚举值

```json
{
  "value": 1,
  "label": "启用"
}
```

### 数据库表字段

Java `long` 范围 -2^63 ~ 2^63-1, 而前端 `Number.MAX_SAFE_INTEGER` 为 2^53 - 1
很多后端框架在 JSON 里将 `long` 转为 `string`,就是因为精度问题

主键不再使用自增 ID，而是用 UUID 或 Snowflake ID(分布式唯一 ID 生成算法)

### 文件下载

浏览器只允许前端访问少数几个简单响应头：

- Cache-Control
- Content-Language
- Content-Type
- Expires
- Last-Modified
- Pragma

`Content-Disposition`、`Content-Length` 等就需要后端显示暴露

```js
/**
 * axios interceptors.response
 * ArrayBuffer byteLength
 * Blob size
 *  */ 
const {
  headers,
  config,
  status,
  data: { code },
} = response
if (data instanceof Blob) {
  // 1. RFC 5987（优先）
  return Promise.resolve({
    data,
    disposition: decodeURIComponent(headers['content-disposition'].match(/filename=UTF-8''(.+?)(;|$)/)?.[1]),
  })
}
```

## PATCH 请求

适合状态切换，开关

## HTTPS

加密传输过程(网络上旁观者无法直接读取密码内容)
