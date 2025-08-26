<template>
  <div class="container mx-auto p-4 md:max-w-3/4">
    <!-- 卡片列表（Tailwind 布局） -->
    <div class="grid grid-cols-2 gap-4 sm:grid-cols-3 lg:grid-cols-4">
      <div
        v-for="dimmer in dimmers"
        :key="dimmer.id"
        class="dimmer-card cursor-pointer rounded-xl bg-gray-200 p-6 text-center transition hover:bg-purple-500 hover:text-white"
        @click="openDialog(dimmer)"
      >
        <h3 class="text-lg font-semibold">{{ dimmer.name }}</h3>
        <p class="text-sm">亮度: {{ dimmer.level }}%</p>
      </div>
    </div>

    <!-- 设置对话框（Element Plus） -->
    <el-dialog v-model="dialogVisible" title="调光器设置" width="80%">
      <el-form label-width="80px">
        <el-form-item label="亮度">
          <el-slider v-model="selectedDimmer.level" :min="0" :max="100" />
        </el-form-item>
      </el-form>
      <template #footer>
        <el-button @click="dialogVisible = false">取消</el-button>
        <el-button type="primary" @click="saveDimmer">保存</el-button>
      </template>
    </el-dialog>
  </div>
</template>

<script setup>
import { ref } from "vue";

const dimmers = ref([
  { id: 1, name: "跑道灯1", level: 50 },
  { id: 2, name: "跑道灯2", level: 70 },
  { id: 3, name: "跑道灯3", level: 30 },
]);

const dialogVisible = ref(false);
const selectedDimmer = ref(null);

const openDialog = (dimmer) => {
  selectedDimmer.value = { ...dimmer };
  dialogVisible.value = true;
};

const saveDimmer = () => {
  // 保存逻辑，比如发 WebSocket 消息
  console.log("保存:", selectedDimmer.value);
  dialogVisible.value = false;
  const index = dimmers.value.findIndex(
    (d) => d.id === selectedDimmer.value.id,
  );
  if (index !== -1) {
    dimmers.value[index].level = selectedDimmer.value.level;
  }
};
</script>
