<template>
  <div class="avalanche-container" ref="container">
    <div 
      v-for="(snowflake, index) in snowflakes" 
      :key="index" 
      class="snowflake"
      :style="{
        left: `${snowflake.x}px`,
        top: `${snowflake.y}px`,
        width: `${snowflake.size}px`,
        height: `${snowflake.size}px`,
        opacity: snowflake.opacity,
        animationDuration: `${snowflake.duration}s`,
        animationDelay: `${snowflake.delay}s`
      }"
    ></div>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted, onUnmounted} from 'vue';

interface Snowflake {
  x: number;
  y: number;
  size: number;
  opacity: number;
  speed: number;
  duration: number;
  delay: number;
}

interface Props {
  snowflakeCount?: number;
  minSize?: number;
  maxSize?: number;
  minSpeed?: number;
  maxSpeed?: number;
  autoStart?: boolean;
}

const props = withDefaults(defineProps<Props>(), {
  snowflakeCount: 100,
  minSize: 5,
  maxSize: 15,
  minSpeed: 2,
  maxSpeed: 8,
  autoStart: true
});

const container = ref<HTMLElement | null>(null);
const snowflakes = ref<Snowflake[]>([]);
let animationFrameId: number | null = null;
let isRunning = ref(false);

// 创建雪花
const createSnowflake = (containerWidth: number): Snowflake => {
  const size = Math.random() * (props.maxSize - props.minSize) + props.minSize;
  const speed = Math.random() * (props.maxSpeed - props.minSpeed) + props.minSpeed;
  
  return {
    x: Math.random() * containerWidth,
    y: -20, // 从容器顶部上方开始
    size,
    opacity: Math.random() * 0.5 + 0.5,
    speed,
    duration: 10 / speed * 2, // 下落持续时间与速度成反比
    delay: Math.random() * 5 // 随机延迟开始动画
  };
};

// 初始化雪花
const initSnowflakes = () => {
  if (!container.value) return;
  
  const containerWidth = container.value.clientWidth;
  snowflakes.value = [];
  
  for (let i = 0; i < props.snowflakeCount; i++) {
    snowflakes.value.push(createSnowflake(containerWidth));
  }
};

// 开始雪崩动画
const startAvalanche = () => {
  if (isRunning.value) return;
  isRunning.value = true;
  initSnowflakes();
};

// 停止雪崩动画
const stopAvalanche = () => {
  isRunning.value = false;
  snowflakes.value = [];
  if (animationFrameId) {
    cancelAnimationFrame(animationFrameId);
    animationFrameId = null;
  }
};

// 暴露方法给父组件
defineExpose({
  start: startAvalanche,
  stop: stopAvalanche
});

onMounted(() => {
  if (props.autoStart) {
    startAvalanche();
  }
  
  // 窗口大小变化时重新初始化
  window.addEventListener('resize', initSnowflakes);
});

onUnmounted(() => {
  stopAvalanche();
  window.removeEventListener('resize', initSnowflakes);
});
</script>

<style scoped>
.avalanche-container {
  position: relative;
  width: 100%;
  height: 100%;
  overflow: hidden;
  background: linear-gradient(135deg, #232526 0%, #414345 100%);
  border-radius: 18px;
  box-shadow: 0 4px 24px 0 rgba(30,60,114,0.10);
}

.snowflake {
  position: absolute;
  background: radial-gradient(circle at 60% 40%, #fff 70%, #b3e5fc 100%);
  border-radius: 50%;
  box-shadow: 0 0 12px 2px #b3e5fc, 0 0 24px 0 #4fc3f7;
  animation: fall linear forwards;
  z-index: 10;
  border: 1.5px solid #e1f5fe;
  filter: drop-shadow(0 2px 6px #4fc3f7aa);
}

@keyframes fall {
  0% {
    transform: translateY(0) rotate(0deg) scale(1);
    opacity: 0.7;
  }
  25% {
    transform: translateY(25vh) rotate(45deg) scale(1.1);
    opacity: 0.85;
  }
  50% {
    transform: translateY(50vh) rotate(90deg) scale(1.05);
    opacity: 1;
  }
  75% {
    transform: translateY(75vh) rotate(135deg) scale(1.08);
    opacity: 0.85;
  }
  100% {
    transform: translateY(100vh) rotate(180deg) scale(1);
    opacity: 0.7;
  }
}
</style>