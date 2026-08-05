# tailwindcss

## Preflight

```css
/* 扩展默认样式 */
@layer base {
  * {
    box-sizing: border-box; /* 默认设置 */
  }
}
```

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

[default-theme-variable-reference](https://tailwindcss.com/docs/theme#default-theme-variable-reference)

```css
/** 可以直接映射到工具类 */
@theme {
  --color-cyan-1000: #2ff;

  --spacing: 0.25rem;

  --container-desktop: 75rem;

  --tab-size-github: 2; /** tab-github */

  --tab-height: 48px; /** 自定义变量 h-(--tab-height) */

  --animate-fade-in-scale: fade-in-scale 0.3s ease-out;
  @keyframes fade-in-scale {
    0% {
      opacity: 0;
      transform: scale(0.95);
    }
    100% {
      opacity: 1;
      transform: scale(1);
    }
  }
}

/** 生成所有 css 变量 */
@theme static {
  --color-primary: var(--color-red-500);
  --color-secondary: var(--color-blue-500);
}

/** 自定义 CSS .btn-primary */
@utility btn-primary {
    color: --alpha(var(--color-red-700) / 50%);
    padding-inline: --spacing(5);
}
```

## [工具类实现](https://tailwindcss.com/docs/hover-focus-and-other-states#quick-reference)
