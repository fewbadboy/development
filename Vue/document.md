# Vue

## 响应式

Vue 会在 `next tick`更新周期中缓冲所有的状态量修改，不管你进行了多少次更改，每个组件都只会被更新一次

`v-model` 不会在使用 **IME**的语言(中文等)输入还在拼字阶段触发更新，想在拼写阶段触发时重写自己的 `input` 事件和绑定

## 侦听器

```js
const obj = reactive({ count: 0 })

/**
 * 追踪明确侦听的数据源
 * 不用 getter的话 obj.count 得到的参数是一个 number, 是错误的
 * 或直接监听 obj，所有嵌套的变更时都会被触发
 *  */ 
watch(() => obj.count, (count) => {
  console.log(`Count is: ${count}`)
  
}, { 
  deep: 2,        // 最大遍历深度 2
  immediate: true // 回调立即执行
})

// 追踪依赖
watchEffect(async() => {
  const controller = new AbortController()
  await fetch(obj, { signal: controller.signal })
  onWatcherCleanup(() => {
    controller.abort()
  })
})

watchPostEffect(() => {
  /* 在 Vue 更新后执行 */
  /**
   * 1. 增加聊天信息后，滚动到最底部
   * 2. 动态聚焦到输入框
   */
})
```

## 组件

### 元素位置限制

在原生 HTML 元素上时，is 的值必须加上前缀 `vue:` 才可以被解析为一个 Vue 组件

```html
<ul>
  <li is="vue:component-name">1</li>
</ul>
```

### Props

```vue
<script setup lang="ts">
interface Props {
  title?: string
  likes?: number
}
// 由 defineProps 解构的变量时，Vue 编译器会自动在前面添加 props.
const { title = 'hello', likes = 0 } = defineProps<Props>()

// 需要传递解构的 prop 到外部函数中并保持响应性时，这是推荐做法
useComposable(() => likes)
</script>
```

### v-model

```vue
<script setup lang="ts">
// 父组件 v-model:title.capitalize="bookTitle"
const [model, modifiers] = defineModel('title', { 
  required: true,
  set(value) {
    if (modifiers.capitalize) {
      return value.charAt(0).toUpperCase() + value.slice(1)
    }
    return value
  }
})
console.log(modifiers) // { capitalize: true }
</script>
```

### 插槽

条件插槽

```vue
<template>
  <div class="card">
    <div v-if="slots.default" class="card-content">
      <slot />
    </div>

    <div v-if="slots.footer" class="card-footer">
      <slot name="footer" />
    </div>
  </div>
</template>
<script>
const slots = useSlots()
</script>
```

## 响应式工具函数

- toValue(maybeRefOrGetter)
- shallowRef(value) 只有对 `.value` ```进行响应式处理，深层嵌套的对象不会被响应式处理

```js
const state = shallowRef({ count: 1 })
// 不会触发更改
state.value.count = 2
// 会触发更改
state.value = { count: 2 }
```

- triggerRef()
- toRaw() 将一个代理对象转换为原始对象
- markRaw() 标记一个对象为原始对象，不可被转为代理对象
- provide(key, value) 提供一个响应式依赖，可以在子组件中使用 inject() 接收
