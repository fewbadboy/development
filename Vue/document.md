# Vue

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
  await fetch(obj)
})
```

## 组件

### Props

```vue
<script setup lang="ts">
interface Props {
  title?: string
  likes?: number
}
// 由 defineProps 解构的变量时，Vue 编译器会自动在前面添加 props.
const { title = 'hello' } = defineProps<Props>()

// 需要传递解构的 prop 到外部函数中并保持响应性时，这是推荐做法
useComposable(() => foo)
</script>
```

### 事件

```vue
<script setup lang="ts">
const emit = defineEmits({
  // 没有校验
  click: null,
  submit(payload: { email: string, password: string }) {
    // 通过返回值为 `true` 还是为 `false` 来判断
    // 验证是否通过
  }
})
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
    <div v-if="$slots.default" class="card-content">
      <slot />
    </div>

    <div v-if="$slots.footer" class="card-footer">
      <slot name="footer" />
    </div>
  </div>
</template>
```

### 异步组件

```vue
<script setup lang="ts">
import { defineAsyncComponent } from 'vue'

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
```
