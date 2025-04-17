<script setup lang="ts">
import { ref } from 'vue';
import Avalanche from './components/Avalanche.vue';

const avalancheRef = ref();
const isRunning = ref(false);

// 可调整的参数
const snowflakeCount = ref(100);
const minSize = ref(5);
const maxSize = ref(15);
const minSpeed = ref(2);
const maxSpeed = ref(8);

// 控制雪崩动画
const startAvalanche = () => {
  avalancheRef.value?.start();
  isRunning.value = true;
};

const stopAvalanche = () => {
  avalancheRef.value?.stop();
  isRunning.value = false;
};
</script>

<template>
  <div class="app">
    <div class="controls">
      <div class="header-with-icon">
        <img src="./assets/snowflake.svg" alt="雪花图标" class="icon-snowflake" />
        <h1>Vue-lanche 雪崩动画</h1>
        <img src="./assets/settings.svg" alt="设置图标" class="icon-settings" />
      </div>
      <div class="buttons">
        <button @click="startAvalanche" :disabled="isRunning">
          <span class="btn-icon">❄️</span> 开始雪崩
        </button>
        <button @click="stopAvalanche" :disabled="!isRunning">
          <span class="btn-icon">🛑</span> 停止雪崩
        </button>
      </div>
      <div class="settings">
        <div class="setting">
          <label>雪花数量: {{ snowflakeCount }}</label>
          <input type="range" v-model="snowflakeCount" min="20" max="200" step="10" />
        </div>
        <div class="setting">
          <label>最小尺寸: {{ minSize }}px</label>
          <input type="range" v-model="minSize" min="2" max="10" step="1" />
        </div>
        <div class="setting">
          <label>最大尺寸: {{ maxSize }}px</label>
          <input type="range" v-model="maxSize" min="10" max="30" step="1" />
        </div>
        <div class="setting">
          <label>最小速度: {{ minSpeed }}</label>
          <input type="range" v-model="minSpeed" min="1" max="5" step="0.5" />
        </div>
        <div class="setting">
          <label>最大速度: {{ maxSpeed }}</label>
          <input type="range" v-model="maxSpeed" min="5" max="15" step="0.5" />
        </div>
      </div>
    </div>
    <div class="avalanche-wrapper">
      <Avalanche 
        ref="avalancheRef"
        :snowflake-count="Number(snowflakeCount)" 
        :min-size="Number(minSize)" 
        :max-size="Number(maxSize)" 
        :min-speed="Number(minSpeed)" 
        :max-speed="Number(maxSpeed)" 
        :auto-start="false"
      />
    </div>
  </div>
</template>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Segoe UI', 'Arial', sans-serif;
  background: linear-gradient(135deg, #1e3c72 0%, #2a5298 60%, #6dd5ed 100%);
  color: #f4f8fb;
}

.app {
  display: flex;
  flex-direction: column;
  height: 100vh;
  padding: 20px;
  background: transparent;
}

.header-with-icon {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 16px;
  margin-bottom: 18px;
}
.icon-snowflake {
  width: 38px;
  height: 38px;
  filter: drop-shadow(0 2px 8px #4FC3F7);
}
.icon-settings {
  width: 32px;
  height: 32px;
  filter: drop-shadow(0 2px 8px #90A4AE);
}

h1 {
  text-align: center;
  font-size: 2.2rem;
  font-weight: 700;
  color: #fff;
  text-shadow: 0 2px 8px rgba(76,195,247,0.25);
}

.controls {
  background: rgba(34, 40, 49, 0.7);
  border-radius: 16px;
  padding: 28px 24px 18px 24px;
  margin-bottom: 24px;
  box-shadow: 0 4px 24px 0 rgba(30,60,114,0.12);
  z-index: 100;
}

.buttons {
  display: flex;
  justify-content: center;
  gap: 24px;
  margin-bottom: 18px;
}

button {
  display: flex;
  align-items: center;
  gap: 8px;
  padding: 12px 28px;
  font-size: 1.1rem;
  font-weight: 600;
  background: linear-gradient(90deg, #4FC3F7 0%, #1976D2 100%);
  color: #fff;
  border: none;
  border-radius: 8px;
  cursor: pointer;
  box-shadow: 0 2px 8px rgba(76,195,247,0.18);
  transition: background 0.3s, transform 0.2s;
}
button:disabled {
  background: #b0bec5;
  color: #eceff1;
  cursor: not-allowed;
}
button:hover:not(:disabled) {
  background: linear-gradient(90deg, #1976D2 0%, #4FC3F7 100%);
  transform: translateY(-2px) scale(1.04);
}
.btn-icon {
  font-size: 1.3em;
}

.settings {
  display: flex;
  flex-wrap: wrap;
  gap: 18px;
  margin-top: 10px;
  justify-content: center;
}
.setting {
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  background: rgba(255,255,255,0.07);
  border-radius: 8px;
  padding: 10px 16px;
  min-width: 160px;
  box-shadow: 0 1px 4px rgba(30,60,114,0.08);
}
.setting label {
  margin-bottom: 6px;
  font-size: 1rem;
  color: #e3f2fd;
}
input[type="range"] {
  width: 120px;
  accent-color: #4FC3F7;
  background: transparent;
  margin-top: 2px;
}

.avalanche-wrapper {
  flex: 1;
  min-height: 300px;
  border-radius: 18px;
  overflow: hidden;
  box-shadow: 0 4px 24px 0 rgba(30,60,114,0.10);
  background: rgba(255,255,255,0.04);
}
</style>
