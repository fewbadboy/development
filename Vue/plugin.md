# Plugins

## [unplugin-auto-import](https://github.com/unplugin/unplugin-auto-import#configuration)

```js
AutoImport({
  imports: ['vue'],
  dirs: [
    './composables/**',
    './directives/**'
  ],
  vueTemplate: true,
  vueDirectives: {
    isDirective(normalizeImportFrom, _importEntry) {
      return normalizeImportFrom.includes('/directives/')
    },
  },
  viteOptimizeDeps: true
})
```

## [unplugin-vue-components](https://github.com/unplugin/unplugin-vue-components#configuration)
