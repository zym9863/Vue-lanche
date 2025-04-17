[中文 | English](./README.md)

# Vue-lanche Avalanche Animation

A dynamic avalanche animation component demo project based on Vue 3 + TypeScript + Vite. You can adjust the number, size, and speed of snowflakes in real time via sliders and buttons to experience a cool avalanche visual effect.

## Main Features
- Adjustable snowflake count, size, and speed
- Smooth animation with customizable parameters
- Component-based design, easy to integrate into other Vue projects
- Responsive layout for different screens

## Installation & Run

1. Install dependencies:
```bash
npm install
```
2. Start the development server:
```bash
npm run dev
```
3. Build for production:
```bash
npm run build
```

## Component Props (Avalanche.vue)
| Prop Name        | Type    | Default | Description                |
|------------------|---------|---------|----------------------------|
| snowflakeCount   | number  | 100     | Number of snowflakes       |
| minSize          | number  | 5       | Minimum snowflake size (px)|
| maxSize          | number  | 15      | Maximum snowflake size (px)|
| minSpeed         | number  | 2       | Minimum snowflake speed    |
| maxSpeed         | number  | 8       | Maximum snowflake speed    |
| autoStart        | boolean | true    | Whether to auto start anim |

## Usage

Import and use the Avalanche component in `App.vue`:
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

You can control the animation manually via ref by calling `start()` and `stop()` methods:
```js
const avalancheRef = ref();
avalancheRef.value?.start(); // Start
avalancheRef.value?.stop();  // Stop
```

## Demo Effect

![Avalanche Animation Demo](./src/assets/snowflake.svg)

## Directory Structure
```
├── src
│   ├── App.vue              # Main page with parameter controls and animation
│   ├── components
│   │   └── Avalanche.vue    # Core avalanche animation component
│   └── assets               # Static assets (snowflake, settings icons, etc.)
```

## License
MIT