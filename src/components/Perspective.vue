<script setup>
import { ref, computed } from 'vue';

const perspective = ref(100);
const rotateX = ref(0);
const rotateY = ref(0);
const rotateZ = ref(0);

const box = computed(() => {
  return {
    transform: `perspective(${perspective.value}px)
                rotateX(${rotateX.value}deg)
                rotateY(${rotateY.value}deg)
                rotateZ(${rotateZ.value}deg)`,
  };
});

const reset = () => {
  perspective.value = 100;
  rotateX.value = 0;
  rotateY.value = 0;
  rotateZ.value = 0;
};

const copy = async () => {
  let text = `transform: ${box.value.transform};`
  await navigator.clipboard.writeText(text);

  alert('CSS copied to ClipBoard!');
};
</script>

<template>
  <div class="perspective-playground">
    <h1 class="title">CSS3 Perspective Playground</h1>
    <div class="control-panel">
      <div class="control-group">
        <label>Perspective: {{ perspective }}px</label>
        <input type="range" min="0" max="999" step="1" v-model="perspective" />
        <label>Rotate X: {{ rotateX }} deg</label>
        <input type="range" min="-180" max="180" step="1" v-model="rotateX" />

        <label>Rotate Y: {{ rotateY }} deg</label>
        <input type="range" min="-180" max="180" step="1" v-model="rotateY" />

        <label>Rotate Z: {{ rotateZ }} deg</label>
        <input type="range" min="-180" max="180" step="1" v-model="rotateZ" />
      </div>
      <div class="display-box">
        <div class="box" :style="box"></div>
      </div>
    </div>
    <div class="button-group">
      <button class="btn reset" @click.prevent="reset">Reset</button>
      <button class="btn copy" @click.prevent="copy">Copy</button>
    </div>
  </div>
</template>

<style scoped>
.perspective-playground {
  background: linear-gradient(135deg, #2a2a3d, #1e1e2f);
  color: #e0e0e0;
  min-height: 100vh;
  width: 100vw;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 20px;
  position: relative;
  overflow: hidden;
}

.title {
  font-size: 2em;
  margin-bottom: 20px;
  text-shadow: 0 0 10px rgba(138, 74, 243, 0.5);
}

.control-panel {
  background: rgba(255, 255, 255, 0.1);
  padding: 20px;
  border-radius: 10px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3);
  display: flex;
  gap: 30px;
}

.control-group {
  display: flex;
  flex-direction: column;
  gap: 15px;
}

.control-group label {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 1.1em;
}

.control-group input {
  width: 250px;
  accent-color: #8a4af3;
}

.display-box {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 150px;
  height: 250px;
  background: rgba(255, 255, 255, 0.05);
  border-radius: 10px;
}

.box {
  width: 100px;
  height: 100px;
  background: #8a4af3;
  border-radius: 5px;
  transition: transform 0.2s ease;
}

.button-group {
  margin-top: 20px;
  display: flex;
  gap: 15px;
}

.btn {
  padding: 12px 25px;
  background: #6b48f7;
  color: white;
  border: none;
  border-radius: 5px;
  cursor: pointer;
  font-size: 1em;
  transition: background 0.3s;
}

.btn:hover {
  background: #5a3de6;
}

.btn.reset {
  background: #f44336;
}

.btn.reset:hover {
  background: #d32f2f;
}

.btn.copy {
  background: #4caf50;
}

.btn.copy:hover {
  background: #43a047;
}
</style>







