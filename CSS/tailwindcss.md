# tailwindcss

## 使用 Lightning CSS 去处理嵌套 CSS

```css
@import "tailwindcss";

.typography {

  .danger-text {

  }
}
```

## 共享上下文

```vue
<style scoped>
  @reference '../app.css';

  .btn {
    @apply bg-blue-500;
  }
</style>
```

或 使用全局定义变量

```vue
<style scoped>
  .btn {
    background-color: var(--color-blue-500);
  }
</style>
```

## 自定义类

[theme-variable-namespaces](https://tailwindcss.com/docs/theme#theme-variable-namespaces)

[default-theme-variable-reference](https://tailwindcss.com/docs/theme#default-theme-variable-reference)

```css
/** 可以直接映射到工具类 */
@theme {
  --color-cyan-1000: #2ff;
  --spacing: 0.25rem;

  --tab-size-github: 2; /** tab-github */

  --tab-height: 48px; /** 自定义变量 h-(--tab-height) */
}

/** 生成所有 css 变量 */
@theme static {
  --color-primary: var(--color-red-500);
  --color-secondary: var(--color-blue-500);
}

@layer components {
  .btn-primary {
    padding-inline: --spacing(5);
  }
}
```

## 样式基于父类状态

父类有 `group` 类， 目标元素使用 `group-*`

`in-*` 工作原理类似于 group，但不需要在父元素中添加 group

- `group-[...]` `&:is(:where(.group)... *)`
- `in-[...]` `:where(...) *)`

```html
<a href="#" class="group ...">
  <div>
    <h3 class="text-gray-900 group-hover:text-white">New project</h3>
  </div>
</a>
```

## 属性选择器

- data-*
- inner `&:is([inert], [inert] *)`
- `*` `:is(& > *)`
- md `@media (width >= 48rem)`
- max-md `@media (width < 48rem)`

```html
<div data-active class="border border-gray-300 data-active:border-purple-500">

<fieldset inert class="inert:opacity-50"></fieldset>

<ul class="*:rounded-full *:border">
  <li>Sales</li>
</ul>
```
