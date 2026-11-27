# Glossary

## Bun

基于 Apple 的 JavaScriptCore 构建

## 引擎

- JavaScript 引擎(解析并执行 JavaScript 程序)
  - V8
  - SpiderMonkey
  - JavaScriptCore
- 渲染引擎
  - Blink
  - WebKit
  - Gecko

## Long Task

需要超过 50ms 完成的任务

## 无损压缩

gzip，WebP, PNG, Zstandard

## Random

- `crypto.getRandomValues(typedArray)` 提供密码学安全的数字
- `crypto.randomUUID()` 生成 UUID v4

```js
// 生成一个随机数
const arr = new Uint32Array(1)
crypto.getRandomValues(arr)
console.log(arr[0])
```

## Document

- createElement() 创建HTMLUnkonwnElement 元素

## DOM

- Element
  - attributes 所有注册到指定节点的属性节点的集合
  - classList
  - contains(node) event.target 判断 node 是都在元素内
  - clientTop/Left/Width/Height 不包括外边距和内边距  
  - scrollTop/Left/Width/Height
- Event
  - input
- Node

## HTML DOM API

- Element
  - clientWidth/Height 元素的宽度/高度，不包括滚动条、边框和外边距
  - scrollWidth/Height 元素内容的宽度/高度，包括滚动条
- HTMLElement
  - dataset
  - offsetTop/Left 当前元素相对其 offsetParent 元素的顶部内边距的偏移量
  - offsetWidth/Height 元素 CSS 宽度的像素测量值，包括任何边框、内边距和垂直滚动条（如果已渲染）
- HTMLCanvasElement
  - getContext() 获取渲染上下文 [CanvasRenderingContext2D](https://developer.mozilla.org/zh-CN/docs/Web/API/CanvasRenderingContext2D)
  - toDataURL() 将画布内容转换为数据 URL
  - toBlob() 将画布内容转换为 Blob 对象

## [HTMLMediaElement](https://developer.mozilla.org/en-US/docs/Web/API/HTMLMediaElement)

- srcObject: MediaStream/MediaSource/Blob/File

## HTMLVideoElement

## Intl

- Intl.NumberFormat
- Intl.DateTimeFormat
- Intl.DurationFormat
- Intl.RelativeTimeFormat

```js
const numberFormatter = new Intl.NumberFormat(navigator.languages);
console.log(numberFormatter.format(1234567.89));
new Intl.DateTimeFormat("zh-CN", {
  dateStyle: "full",
  timeStyle: "long",
  timeZone: 'Asia/Shanghai'
}).format(date) // 2020年12月20日星期日 GMT+8 11:23:16
```

## UI Event

- MouseEvent
  - screenX/Y 鼠标在屏幕上的坐标
  - clientX/Y(x/y) 鼠标在元素上的坐标
  - pageX/Y 鼠标在页面上的坐标(包含滚动距离)
  - offsetX/Y 事件对象与目标节点的内部填充的偏移量

## IntersectionObserver

实时监测“一个元素是不是出现在屏幕里了，以及露出了多少”

异步的，观察逻辑运行在浏览器的主线程之外，只有在交叉状态发生变化时才触发回调，性能极佳

- delay
- trackVisibility
- root
- rootMargin
- threshold

```js
const observer = new IntersectionObserver((entries, self) => {
  entries.forEach((entry) => {
    // entry.isIntersecting 表示元素是否进入视口
    if (entry.isIntersecting) {
      console.log('元素出现在视野中了！', entry.target)
      // 可以在这里加载图片，或者播放动画
      // 如果只需要触发一次，可以取消观察：
      // self.unobserve(entry.target)
    }
  })
}, {
  threshold: 0.5 // 元素露出 50% 时触发回调
})

const targets = document.querySelectorAll('[data-src]')
targets.forEach((target) => {
  observer.observe(target)
})
```

## MutationObserver

监听对 DOM 树的修改

## Worker

- postMessage(message, transfer)
  - transfer 可选，声明"这个对象不要复制，直接把所有权交给 worker 线程"。供给目的地端，并且它们在发送端不再可用。(供大数据量传输)
  - terminate() 终止 worker 线程，释放资源

## HTTP

### 响应状态码

- 201: Created
- 202: Accepted 请求已收到但是尚未采取行动。如批处理 后台需要缓慢执行的
- 204: No Content DELETE 成功不返回 body
- 206: Partial Content 请求部分时响应范围请求
- 400: Bad Request 请求格式错误
- 401: Unauthorized 未认证
- 403: Forbidden 已登录但没权限
- 405: Method Not Allowed
- 409: Conflict 数据冲突
- 411: Length Required
- 415: Unsupported Media Type
- 422: Unprocessable Entity 业务校验失败
- 429: Too Many Requests
- 500: Internal Server Error
- 501: Not Implemented
- 502: Bad Gateway 服务挂了
- 503: Service Unavailable 服务维护

### 文件下载

需要 Content-Length 浏览器现实进度条用

### 点播

MP4点播: 保证服务器支持
206 Partial Content
Accept-Ranges
Content-Range: bytes 0-1048575/1073741824
Content-Length: 1048576

[HLS](https://developer.apple.com/streaming/): 切换多码率
Chrome 需要 [hls.js](https://github.com/video-dev/hls.js/)
直播缺点：延迟高，6s 一个 ts，播放器通常缓存 3个 segment 那么延迟 18s。现实 10-30s 很常见
