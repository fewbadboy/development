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

### 单向数据流

- `const counter = ref(props.initialCounter)` 仅作为初始值
- `const normalizedSize = computed(() => props.size.trim().toLowerCase())` 转换

### 事件

```vue
<script setup lang="ts">
interface SubmitPayload {
  email: string
  password: string
}
const emit = defineEmits({
  submit: [payload: SubmitPayload]
})
// emit('submit', { email, password })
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

### 透传 Attributes

```vue
<script setup lang="ts">
defineOptions({
  inheritAttrs: false // 单节点关闭自动透传 attribute
})

// 访问一个组件的所有透传 attribute
const attrs = useAttrs()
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

### 异步组件

```vue
<script setup lang="ts">
import { useTemplateRef, defineAsyncComponent, ComponentPublicInstance } from 'vue'

// 组件的具体类型无法获得 可以使用 ComponentPublicInstance 
const compRef = useTemplateRef<ComponentPublicInstance>('compRef')

const AsyncComp = defineAsyncComponent(() =>
  // 加载函数
  loader: () => import('./Foo.vue'),
  // 加载异步组件时使用的组件
  loadingComponent: LoadingComponent,
  // 展示加载组件前的延迟时间，默认为 200ms
  delay: 200,
  // 加载失败后展示的组件
  errorComponent: ErrorComponent,
  // 如果提供了一个 timeout 时间限制，并超时了
  // 也会显示这里配置的报错组件，默认值是：Infinity
  timeout: 3000
)
</script>
<template>
  <Suspense>
    <component :is="AsyncComp" ref="compRef"></component>
    <template #fallback>
      正在加载...
    </template>
  </Suspense>
</template>
```

##

- toValue(maybeRefOrGetter)
