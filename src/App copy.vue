<template>
  <div class="container">
    <!-- 调光器部分 -->
    <section class="dimmer-section">
      <h2>调光器控制</h2>
      <div class="dimmer-cards">
        <div v-for="dimmer in dimmers" :key="dimmer.id" class="dimmer-card"
          :class="{ active: selectedDimmer === dimmer.id }" @click="selectDimmer(dimmer.id)">
          <div>{{ dimmer.name }}</div>
          <div class="level">
            {{ dimmer.level !== null ? dimmer.level : "-" }}
          </div>
        </div>
      </div>

      <!-- 光级按钮 -->
      <div class="level-buttons">
        <button v-for="level in levels" :key="level" :disabled="selectedDimmer === null" @click="sendLevel(level)">
          {{ level }}
        </button>
      </div>
    </section>

    <!-- SIU 和 LMS -->
    <section class="grid-section">
      <!-- SIU -->
      <div class="card">
        <h3>SIU</h3>
        <div v-for="opt in siuOptions" :key="opt.key" class="option">
          <input type="checkbox" v-model="opt.checked" />
          <label>{{ opt.key }}</label>
        </div>
        <button @click="sendSIU">发送</button>
      </div>

      <!-- LMS -->
      <div class="card">
        <h3>LMS</h3>
        <div v-for="opt in lmsOptions" :key="opt.key" class="option">
          <input type="checkbox" v-model="opt.checked" />
          <label>{{ opt.key }}</label>
        </div>
        <button @click="sendLMS">发送</button>
      </div>
    </section>
  </div>
</template>

<script setup>
import { ref, reactive } from "vue";

/* ------------------ 调光器 ------------------ */
const dimmers = reactive([
  { id: 0, name: "停止排", level: null },
  { id: 1, name: "滑中", level: null },
]);
const levels = [0, 1, 2, 3, 4, 5];
const selectedDimmer = ref(null);

function selectDimmer(id) {
  selectedDimmer.value = id;
}

function sendLevel(level) {
  if (selectedDimmer.value === null) return;
  const payload = { type: "Dimmer", id: selectedDimmer.value, level };
  console.log("发送给PC:", payload);
  dimmers[selectedDimmer.value].level = level;
  selectedDimmer.value = null;
}

/* ------------------ SIU ------------------ */
const siuOptions = reactive([
  { key: "1#", checked: false },
  { key: "2#", checked: false },
]);
function sendSIU() {
  const selected = siuOptions.filter((o) => o.checked).map((o) => o.key);
  const payload = { type: "SIU", data: selected };
  console.log("发送给PC:", payload);
}

/* ------------------ LMS ------------------ */
const lmsOptions = reactive([
  { key: "SB", checked: false },
  { key: "TW1", checked: false },
  { key: "TW2", checked: false },
]);
function sendLMS() {
  const selected = lmsOptions.filter((o) => o.checked).map((o) => o.key);
  const payload = { type: "LMS", data: selected };
  console.log("发送给PC:", payload);
}
</script>

<style scoped>
/* 容器 */
.container {
  max-width: 900px;
  margin: auto;
  padding: 16px;
}

/* 调光器部分 */
.dimmer-section h2 {
  margin-bottom: 8px;
}

.dimmer-cards {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
}

.dimmer-card {
  flex: 1 1 120px;
  min-width: 100px;
  padding: 16px;
  background: #e5e5e5;
  border-radius: 8px;
  text-align: center;
  cursor: pointer;
  transition: 0.2s;
}

.dimmer-card.active {
  background: #7e57c2;
  color: white;
}

.dimmer-card .level {
  font-size: 20px;
  font-weight: bold;
  margin-top: 8px;
}

/* 光级按钮 */
.level-buttons {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 12px;
}

.level-buttons button {
  flex: 1 1 60px;
  padding: 8px 0;
  border: none;
  border-radius: 6px;
  background: #d1d1d1;
  cursor: pointer;
  transition: 0.2s;
}

.level-buttons button:hover:enabled {
  background: #7e57c2;
  color: white;
}

.level-buttons button:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

/* SIU / LMS */
.grid-section {
  display: grid;
  grid-template-columns: 1fr;
  gap: 16px;
  margin-top: 20px;
}

@media (min-width: 640px) {
  .grid-section {
    grid-template-columns: 1fr 1fr;
  }
}

.card {
  padding: 16px;
  border: 1px solid #ddd;
  border-radius: 8px;
  background: white;
  box-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.card h3 {
  margin-bottom: 8px;
}

.option {
  display: flex;
  align-items: center;
  margin: 4px 0;
}

.card button {
  margin-top: 12px;
  width: 100%;
  padding: 8px;
  border: none;
  border-radius: 6px;
  background: #d1d1d1;
  cursor: pointer;
  transition: 0.2s;
}

.card button:hover {
  background: #7e57c2;
  color: white;
}
</style>
