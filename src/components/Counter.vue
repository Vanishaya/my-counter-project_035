<script setup>
import { ref } from 'vue'

const count = ref(0)
const step = ref(1)

function increment() {
  count.value += step.value
}
function decrement() {
  count.value -= step.value
}
function reset() {
  count.value = 0
}
</script>

<template>
  <div class="card">
    <h1>Counter App</h1>
    <p>Click buttons to change the number.</p>

    <div class="count">{{ count }}</div>

    <div class="row">
      <button class="btn inc" @click="increment">+ Increase</button>
      <button class="btn dec" @click="decrement">- Decrease</button>
    </div>

    <button class="btn reset" @click="reset">Reset</button>

    <div class="hint">
      <label>Step</label>
      <input type="number" min="1" v-model.number="step" />
    </div>
  </div>
</template>

<style scoped>
.card {
  width: 500px;
  background: #fff;
  border-radius: 14px;
  padding: 24px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.08);
  margin-bottom: 20px;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 14px;
}

h1 {
  margin: 0;
  font-size: 45px;
  font-weight: 700;
  color: #5bbf9a; /* เขียวอ่อนแบบในรูป */
}

p {
  margin: 0;
  font-size: 15px;
  color: #888;
}

.count {
  font-size: 48px;
  font-weight: 700;
  margin: 8px 0;
}

.row {
  width: 100%;
  display: flex;
  gap: 10px;
}

.btn {
  flex: 1;
  border: none;
  padding: 10px;
  border-radius: 10px;
  font-size: 13px;
  cursor: pointer;
}

.btn.inc {
  background: #e8f2ff;
}

.btn.dec {
  background: #ffecec;
}

.btn.reset {
  width: 100%;
  background: #f2f2f2;
}

.hint {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 4px;
  font-size: 11px;
  color: #888;
}

input {
  padding: 8px;
  border-radius: 8px;
  border: 1px solid #ddd;
}
</style>
