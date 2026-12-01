<script setup lang="ts">
import { ref } from 'vue';
import axios from 'axios';

const message = ref('尚未检查');

async function checkHealth() {
  message.value = '正在检查...';
  try {
    const response = await axios.get<{status: string}>('/api/health');

    if (response.data.status === 'ok') {
      message.value = '后端连接成功';
    } else {
      message.value = '后端返回了意外的状态';
    }
  } catch {
    message.value = '请求失败，请检查 Flask 是否正在运行';
  }
}
</script>

<template>
  <main>
    <h1>课程资料问答与任务管理系统</h1>
    <button @click="checkHealth">检查后端连接</button>
    <p aria-live="polite">{{ message }}</p>
  </main>
</template>
