# document

## V8

Scanner 分词 → Parser 构建 AST → 作用域分析

## Call Stack

追踪函数执行的 LIFO 数据结构
每一个函数执行的时候创建一个执行上下文(包含参数，变量环境、词法环境和 this 指向等)推入调用栈
函数返回的时候，执行上下文从调用栈中弹出，释放内存

## Scope

- Global
- Function
  - var(声明提升)
- Block
  - let/const

`globalThis`

```js
// 不管函数还是全局
if (true) {
  let blockLet = "I'm block-scoped";
  const blockConst = "Me too";
  var functionVar = "I escape the block!";
} 

// 编译器记录函数体内的 var 声明
// 执行上下文创建时，按上一步记录的 var 声明建立并绑定并初始化为 undefined(变量提升到变量环境)
```

## Closure

```js
function setupHandler(element) {
  const handler = function() {}
  element.addEventListener('click', handler)

  return function removeHandler() {
    element.removeEventListener('click', handler)
  }
}

const removeHandler = setupHandler(element)
removeHandler()
```

## await

```js
async function foo() {
  console.log('foo start');
  await Promise.resolve(); // await 之后剩下的代码整体添加到微任务队列中
  console.log('foo end');
}

console.log('script start');
foo();
console.log('script end');
// script start
// foo start
// script end
// foo end
```

## innerHTML/textContent/createTextNode

innerHTML 会解析 HTML(能够执行脚本(XSS 攻击))
textContent 纯文本

## fetch

```js
const url = new URL('https://example.com/api/data')
url.searchParams.set('name', 'java')

const params = new URLSearchParams({
  name: 'java',
})

await fetch(url, {})
// await fetch(`${url}?${params}`)
```

## class

基于 prototype 的语法糖

```js
function Base() {
  this.init()                    // this 是外面 call 进来的那个对象
}
Base.prototype.init = function () { console.log('Base.init') }

function Derived() {
  Base.call(this)                // ← super() 就是这一句：把当前对象交给 Base
  this.value = 42                // ← 字段初始化，排在 super 之后
}
Derived.prototype = Object.create(Base.prototype)   // 原型链：Derived → Base
Derived.prototype.constructor = Derived
Derived.prototype.init = function () {              // 子类重写 init
  console.log('Derived.init', this.value)
}

// class 
class Base {
  constructor() { 
    console.log('From Base',this)
    this.init()
  }   // 此时子类字段还没赋值
  set value(v) { console.log('setter 触发', v) }
  init() {console.log('From Base')}
}
class Derived extends Base {
  value = 42 // 不会触发 setter
  #privateValue = 'Derived' // 私有属性
  constructor() {
    super()
    // this.value = 42 // 会触发 setter
  }
  init() {
    console.log('From Derived',this)
    console.log('Get Derived value', this.value) // undefined，不是 42
  } 
  start() {
    setInterval(this.tick.bind(this), 1000)
  }
  tick() {  
    console.log(this.#privateValue)
  }
}
new Derived() // Derived { value: 42 }

// From Base -> Derived {}
// From Derived -> Derived {}
// Get Derived value undefined
```

## this

优先级

1. new 绑定
2. 显示绑定(call,apply,call)
3. 隐式绑定(对象方法调用)
4. 默认绑定(普通函数调用)
5. 箭头函数 this 绑定定义时的执行上下文

普通函数的 this 是调用时由谁调用它决定的

箭头函数的 this 是定义时的执行上下文

```js
class Counter {
  count = 0 // 实例字段
  // 实例字段，而不是方法
  increment = () => {
    this.count++
  }
}

const counter = new Counter()
const inc = counter.increment
inc()
console.log(counter.count) // 1
```

## Class

- constructor 方法
  - 创建和初始化该类的对象实例
  - 不写 constructor 方法，会自动添加一个空的 constructor 方法
  - 在 base 类上，默认是空函数
  - 派生类的 constructor 方法必须调用 super 函数(也就是父类构造函数)
  -

用 new 去实例化类(创建对象)时经过一下步骤：

1. (如果时派生类)调用 super 函数之前无法获取 this 指向，因为还没初始化 this 指向
2. (如果时派生类)调用 super 函数(调用当前类原型的 constructor 方法，初始化父类的 this 指向)
3. 当前类的 fields 初始化
4. super() 调用后的构造函数主体调用

**注意**
在执行构造函数之前，方法和原型链已经在 this 上初始化了

```js
class Base {
  static staticFields = 0 // 静态字段
  static staticMethod() {}

  #privateFields = 0 // 私有字段
  #privateMethod() {}

  constructor() {
    console.log('From Base',this)
    this.init()
  }
}
```

## Pure function

纯函数是指在给定相同的输入，总是返回相同的输出，不会依赖于外部状态

impure function

- 读写 DOM
- HTTP 请求
- Log error
- localStorage 存储
- 用户事件的响应

## Data URLs

[MIME_types](https://developer.mozilla.org/en-US/docs/Web/HTTP/Basics_of_HTTP/MIME_types)
`data:[<media_type>][;base64],<data>`

## shallow clone

复制一个对象的第一层属性，对于嵌套的对象或数组，浅拷贝并不会递归地复制它们的内部数据，而是复制它们的引用

## deep clone

在以下条件下调用 JSON.stringify() 来序列化会失效。

|类型|序列化结果|
|:--:|:--:|
|函数|不是有效值，被忽略|
|Symbol|不是有效值，被忽略|
|undefined|不是有效值，被忽略|
|循环应用(obj.self=obj)|抛出错误|
|Infinity/NaN/null|null|
|DOM 节点对象|{}|
|BigInt|抛出错误(除非实现了 toJSON 方法)|
|Map/Set|{}|
|Date|ISO 字符串|
|RegExp|{}|

```js
// JSON.parse(JSON.stringify(obj))
structuredClone(obj) // 深拷贝 obj, ES2022+
```

## Object

`.expression` 获取属性, expression 必须是一个有效的 JavaScript 标识符

`[expression]` 获取属性, expression 转换成属性名称的字符串或 Symbol

静态方法

- assign(target, source1, ...) 复制所有 source 自身可枚举属性到 target 对象
- groupBy(items, callbackFn)
- is(v1, v2) 比较严格相等
- freeze() shallow,冻结对象，防止对象的属性被修改

1. `for...in` 遍历对象自身和继承的可枚举属性
2. `Object.keys()` 遍历对象自身的所有可枚举的属性的键名
3. `JSON.stringify()` 序列化对象自身可枚举的属性

`JSON.parse` 纯文本转换，就算解析出来的看起来是脚本也绝对不执行，是安全的 API

```js
Object.prototype.toString.call([]) // '[object Array]'

const user = { name: 'java' }
const updatedUser = { ...user, name: 'javascript' }
```

## JSON

静态方法

- stringify(value, replacer, space)

```js
JSON.stringify({x: 1, y:2, toJSON() { return this.x + this.y }}) // '3'
```

## Array

`array-like` 对象：对象实现了 length 属性，但是没实现数组方法

静态方法

- from(item, mapFn, thisArg) 从一个 iterable 或 array-like 对象创建一个新的浅拷贝数组
- fromAsync
- isArray
- of

实例属性

- at(index) index < 0 时，访问索引 index + array.length 的值
- copyWithin(element, start, end) 将该数组的一部分复制到同一数组的另一个位置
- fill(value, start, end)
- flatMap(callbackFn)
- reduce(callbackFn, initialValue): `(accumulator, currentValue, currentIndex, array)`

```js
[func1, func2, func3]
  .reduce((p, f) => p.then(f), Promise.resolve())
  .then((result3) => {
    /* use result3 */
  })

[].reduce((acc, cur) => Math.max(acc, cur), 0) // 0
```

## String

字符串是原始值（primitive），不可变（immutable），所有 String 方法都不会改动原字符串，只会返回一个新值

实例属性

- at(index)
- startsWith/endsWith(searchString, position) 返回 boolean
- match(regexp) 返回一个数组匹配结果 或 null
- padEnd/padStart(targetLength, padString)
- repeat(count)
- replace(pattern, replacer): replacer(match, p1, p2,... pN, offset, string, groups)
- search(regexp) 返回匹配的索引，-1 表示未匹配

```js
"xxx".replace("", "_") // "_xxx"
"xxx".replace("", "$$") // "$xxx"
"xxx".replace("", "$<Name>") // "$xxx"
function hasNamedGroups(match,...args) {
  return typeof args.at(-1) === 'object'
}

Array.from(str).length // 将字符串转换为数组，底层按 codePoint 分割, 类似 for...of 循环
// 多个 codePoint 组成的字符(emoji) 使用 Intl.Segmenter 分割

const DATE_REG = /(?<year>\d{4})\/(?<month>\d{2})\/(?<day>\d{2}) (?<hour>\d{2}):(?<minute>\d{2}):(?<second>\d{2})/
'2026/01/01 00:00:00'.match(DATE_REG)?.groups
// { year: '2026',month: '01',day: '01',hour: '00',minute: '00',second: '00' }
```

## Promise

```js
const wait = () => new Promise((resolve) => setTimeout(resolve, 1000)
```

## RegExp

`(...)` 捕获组，会占用编号，存储匹配内容，供后续引用或替换， 如 `$1、\1、match[1]` 引用
`(?:pattern)` 非捕获组，只分组，不捕获，不占用编号
`(?<name>pattern)` 命名捕获组

- 默认贪婪模式，加 `?` 变成懒惰
- `\d` `\w` `\s` `\c`
- `x(?=pattern)` `x(?!pattern)` x 后面紧跟着能(不能)匹配 pattern
- `(?<=pattern)x` `(?<!pattern)x` x 前面紧跟着能(不能)匹配 pattern

```js
'100元 200美元'.match(/\d+(?=美元)/g);  // ["200"]

let date = '2026-01-06'
date.replace(/(\d{4})-(\d{2})-(\d{2})/, '$3/$2/$1'); // "06/01/2026"

// 引用(引用前面的捕获组) \k<name> 引用命名捕获组
/(\d)\1/.test('11'); // true
```

```js
RegExp.prototype.exec(str);
RegExp.prototype.test(str);
```

## Date

实例方法

- getDay() 返回 0(周日)-6(周六)
- getDate() 返回该月的第几天
- setDate(dateValue)
- setFullYear(yearValue, monthValue, dateValue)
- setHours(hoursValue, minutesValue, secondsValue, msValue)
- getTime()

## cache 优化

FinalizationRegistry 允许你在值被垃圾回收时请求回调

WeakRef 不会阻止对象被垃圾回收（GC）释放的引用

```js
function cached(getter) {
  const cache = new Map()
  const registry = new FinalizationRegistry((key) => {
    if (!cache.get(key)?.deref()) {
      cache.delete(key)
    }
  });
  return async (key) => {
    if (cache.has(key)) {
      return cache.get(key).deref()
    }
    const value = await getter(key)
    cache.set(key, new WeakRef(value))
    registry.register(value, key)
    return value
  };
}

const getImage = cached((url) => fetch(url).then((res) => res.blob()))
```

## Encode

- encodeURI()：转义除 `A–Za–z0–9 - _ . ! ~ * ' ( ) ; / ? : @ & = + $ , #` 字符，UTF-8 编码
- encodeURIComponent(): 除 `A–Z a–z 0–9 - _ . ! ~ * ' ( )`
- TextEncoder 默认使用 UTF-8 编码将字符串转换为字节流
  - encode(str): 将字符串转换为 Uint8Array 字节流
-TextDecoder: 将 Uint8Array 字节流转换为字符串
  - decode(buffer): 将 Uint8Array 字节流转换为字符串

## Blob

Blob(blobParts, options: { type: MIME type }) blobParts 是一个可迭代对象

- arrayBuffer(): 二进制数据，用于存储文件内容
- bytes()
- slice
- stream(): 返回一个读取流内容的 ReadableStream 对象
- text(): 返回一个 Promise 对象，包含 Blob 内容的字符串
- textStream()

## FileReader

异步读取文件内容

- readAsArrayBuffer(file): 读取文件内容为 ArrayBuffer
- readAsDataURL(file): 读取文件内容为 Data URL，包含文件类型和编码
- readAsText(file, encoding): 读取文件内容为文本，默认 UTF-8 编码

```js
const file = event.target.files[0]; // FileList 对象

const reader = new FileReader();
reader.onload = function() {
  const arrayBuffer = reader.result
  const data = new Uint8Array(arrayBuffer)
  console.log('Received message:', data);
};
reader.readAsArrayBuffer(file);
```

## 动画

window.requestAnimationFrame(callback) 要求浏览器在下一次重绘前调用 callback
回调参数为时间戳 timestamp, 表示上一帧渲染结束的时间，单位为毫秒

大多数浏览器在后台标签页或者隐藏的 iframe 标签里时暂停调用，为了提高性能和电池使用寿命

```js
/**
 * 避免堆积问题：setInterval 在上一次回调没完成时，下一次时间到达时继续执行，导致多个回调
 * 递归的 setTimeout 根据上次执行的时间决定下次的延迟(超过1000ms的就取消上次的setTimeout)
 */
function do() {
  console.log('Task completed');
  setTimeout(do, 2000) // 当前任务执行完成后再触发
}
setTimeout(do, 2000)
```

如果想在浏览器中实现 0ms 延时的定时器，可以参考 window.postMessage()

```js
const rowHeight = tbody.querySelector('tr')!.offsetHeight

// 1. 动画
tbody.style.transition = 'transform 0.5s ease'
tbody.style.transform = `translateY(-${rowHeight}px)`

// 2. 等动画结束
await new Promise(resolve => setTimeout(resolve, 500))

// 3. 关闭动画 + 复位（第一帧）
tbody.style.transition = 'none'
tbody.style.transform = 'translateY(0)'

// ⚠️ 强制让浏览器吃掉这一帧
await new Promise(requestAnimationFrame)

// 4. 再改数据（第二帧）
const item = tableData.value.shift()
tableData.value.push(item!)
await nextTick()
```

## await using

变量值必须是 null 、undefined 、一个具有 `[Symbol.asyncDispose]()` 或 `[Symbol.dispose]()` 方法的对象

```js
class Resource {
  constructor() {
    // 初始化资源
  }
  [Symbol.dispose]() {
    // 释放资源
  }
}

async function example() {
  await using resource = new Resource();
  // 变量超出作用域，调用对象的 [Symbol.dispose]() 方法，以确保资源被释放
}
```

## websocket

```js
/**
 * backpressure: 单个流或一个链式管道调节读/写速度的过程
 * WebSocketStream 
 */
const ws = new WebSocket('ws://example.com/socket');
ws.binaryType = 'blob'; // 设置为二进制类型，  'blob' 或 'arraybuffer'
// ws.bufferedAmount 返回 send() 调用排入队列尚未发送的数据量
// ws.extensions 

// 事件
ws.onopen = function(event) {
  console.log('WebSocket connection opened');
};
ws.onmessage = async(event) {
  // 1. 从 Blob 转换为文本
  const blob = event.data; // instanceof ArrayBuffer
  const text = await blob.text();
  console.log('Received message:', JSON.parse(text));

  // 2. FileReader 读取 Blob
  const reader = new FileReader();
  reader.onload = function() {
    const arrayBuffer = reader.result
    const data = new Uint8Array(arrayBuffer)
    console.log('Received message:', data);
  };
  // reader.addEventListener('load', (event) => {});
  reader.readAsArrayBuffer(blob);
  // reader.readAsText(blob);


  // 3. 从 ArrayBuffer + TextDecoder 解析
  const textDecoder = new TextDecoder();
  const text = textDecoder.decode(arrayBuffer);
  console.log('Received message:', text);
};
ws.onclose = function(event) {
  console.log('WebSocket connection closed');
};
ws.onerror = function(error) {
  console.error('WebSocket error:', error);
};
ws.send(JSON.stringify({hello: 'world'}));
```

## Web Worker

```js
const myWorker = new Worker(new URL("worker.js", import.meta.url))
myWorker.postMessage('Hello')

// Content-Security-Policy worker-src 'self' https://other_origin.com blob:
```
