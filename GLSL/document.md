# GL Shader Language

## ThreeJS Shader

ThreeJS [生成 prefixVertex 及 prefixFragment 代码](https://github.com/mrdoob/three.js/blob/dev/src/renderers/webgl/WebGLProgram.js#L441)

1. 拼接 precision
2. 注入 defines
3. 注入 attributes
4. 注入 uniforms
5. 注入 varying
6. 展开 #include
7. 根据材质功能增加代码

编译 shader 前会自动注入以下大类

| 类型 | 来源 |
| --- | --- |
| attribute | geometry |
| uniform | render/camera/material |
| varying | chunk 系统 |
| define | renderer 功能开关 |
| precision | WebGL 默认精度 |
| function | ShaderChunk |
| struct | lights/fog/shadow |

## Aspect Ratio 屏幕比例

1:1 变成 16：9, `st.x *= u_resolution.x/u_resolution.y;`

## ShaderToy
