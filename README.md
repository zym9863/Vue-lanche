[中文 | English](./README_EN.md)

# Vue-lanche 雪崩动画

一个基于 Vue 3 + TypeScript + Vite 的动态雪崩动画组件演示项目。你可以通过滑块和按钮实时调整雪花数量、尺寸、速度等参数，体验酷炫的雪崩视觉效果。

## 主要特性
- 雪花数量、尺寸、速度可调节
- 动画流畅，支持自定义参数
- 组件化设计，易于集成到其他 Vue 项目
- 响应式布局，适配不同屏幕

## 安装与运行

1. 安装依赖：
```bash
npm install
```
2. 启动开发服务器：
```bash
npm run dev
```
3. 构建生产包：
```bash
npm run build
```

## 组件参数说明（Avalanche.vue）
| 参数名           | 类型    | 默认值 | 说明             |
|------------------|---------|--------|------------------|
| snowflakeCount   | number  | 100    | 雪花数量         |
| minSize          | number  | 5      | 雪花最小尺寸(px) |
| maxSize          | number  | 15     | 雪花最大尺寸(px) |
| minSpeed         | number  | 2      | 雪花最小速度     |
| maxSpeed         | number  | 8      | 雪花最大速度     |
| autoStart        | boolean | true   | 是否自动开始动画 |

## 使用方法

在 `App.vue` 中引入并使用 Avalanche 组件：
```vue
<Avalanche 
  :snowflake-count="100" 
  :min-size="5" 
  :max-size="15" 
  :min-speed="2" 
  :max-speed="8" 
  :auto-start="true" 
/>
```

可通过 ref 调用 `start()` 和 `stop()` 方法手动控制动画：
```js
const avalancheRef = ref();
avalancheRef.value?.start(); // 开始
avalancheRef.value?.stop();  // 停止
```

## 演示效果

![雪崩动画演示](./src/assets/snowflake.svg)

## 目录结构
```
├── src
│   ├── App.vue              # 主页面，包含参数调节与动画展示
│   ├── components
│   │   └── Avalanche.vue    # 雪崩动画核心组件
│   └── assets               # 静态资源（雪花、设置图标等）
```

## License
MIT
