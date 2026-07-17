# Sass

## 变量

```scss
//_base.scss
$primary-color: red !default;
$black: #000 !default;
$box-shadow: 0 0.5rem 1rem rgba($black, 0.15) !default;

code {
  box-shadow: $box-shadow;
}
```

## 文件

下划线开头的 `scss` 文件称为部分，不会生成 css 文件， 与 `@use` 规则一起使用

```scss
// styles.scss
@use 'base';
// 或起别名 @use 'base' as baseName;

.primary {
  color: base.$primary-color;
}
```

## 使用配置加载模块重写变量默认值

```scss
// styles.scss
// 每个模块只能使用一次，即该模块首次加载时
@use 'base' with (
  $black: #222,
);
```
