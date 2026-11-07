# Plugins

## [unplugin-auto-import](https://www.npmjs.com/package/unplugin-auto-import)

```js
import IconsResolver from 'unplugin-icons/resolver'
import Components from 'unplugin-vue-components/vite'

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
})
Components({
  resolve: [
    IconsResolver({
      prefix:'icon-',
      enabledCollections:['ep'],
      customCollections:['app'],
    })
  ]
})
```

## [unplugin-vue-components](https://www.npmjs.com/package/unplugin-vue-components)

## [unplugin-icons](https://www.npmjs.com/package/unplugin-icons)

```js
import { defineConfig } from 'vite'
import { FileSystemIconLoader } from 'unplugin-icons/loaders'
import Icons from 'unplugin-icons/vite'
export default defineConfig({
  plugins: [
    Icons({
      defaultClass: '',
      autoInstall: true,
      customCollections:{
        'app':FileSystemIconLoader(
          './assets/icons', 
          svg => svg.replace(/^<svg /, '<svg fill="currentColor" ')
        ),
      }
    }),
  ],
})
```

## [crypto-es](https://github.com/entronad/crypto-es)

## [vite-plugin-vue-devtools](https://www.npmjs.com/package/vite-plugin-vue-devtools)

## [@microsoft/fetch-event-source](https://www.npmjs.com/package/@microsoft/fetch-event-source)

- openWhenHidden: true 禁掉标签页“隐藏自动切断”机制

## [socket.io](https://socket.io/)

## OXC

## vite

```sh
pnpm create vite project-name --template vue-ts
```

### vite-plus

```sh
vp create vite -- vp-puppy --template vue-ts
```
