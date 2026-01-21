<template>
  <main>
    <h1>Test Page</h1>
    <div class="polling-container">
      <div class="status-bar">
        <div class="status-item">
          <span class="label">状态：</span>
          <span :class="['status', pollTimer !== null ? 'polling' : 'stopped']">
            {{ pollTimer !== null ? '轮询中' : '已停止' }}
          </span>
        </div>
        <div class="status-item">
          <span class="label">轮询次数：</span>
          <span class="count">{{ pollCount }}</span>
        </div>
        <div class="status-item">
          <span class="label">间隔：</span>
          <span class="interval">{{ interval }}ms</span>
        </div>
      </div>

      <div class="controls">
        <button @click="startPolling" class="btn btn-start">开始轮询</button>
        <button @click="stopPolling" class="btn btn-stop">停止轮询</button>
        <button @click="resetData" class="btn btn-reset">重置数据</button>
      </div>

      <div class="result-container">
        <h3>最新响应数据：</h3>
        <div v-if="lastResponse" class="response-box">
          <pre>{{ JSON.stringify(lastResponse, null, 2) }}</pre>
        </div>
        <div v-else class="no-data">暂无数据</div>
      </div>

      <div class="history-container">
        <h3>轮询历史（最近 5 次）：</h3>
        <ul class="history-list">
          <li v-for="(item, index) in responseHistory" :key="index" class="history-item">
            <span class="time">{{ item.time }}</span>
            <span class="data">{{ JSON.stringify(item.data) }}</span>
          </li>
          <li v-if="responseHistory.length === 0" class="no-data">暂无历史记录</li>
        </ul>
      </div>
    </div>
  </main>
</template>

<script setup lang="ts">
import { ref, onUnmounted } from 'vue'

// 模拟接口响应数据
interface ApiResponse {
  code: number
  message: string
  data: {
    timestamp: number
    random: number
    status: string
  }
}

const pollCount = ref(0)
const interval = ref(3000) // 默认 3 秒
const lastResponse = ref<ApiResponse | null>(null)
const responseHistory = ref<Array<{ time: string; data: ApiResponse }>>([])

let pollTimer: number | null = null

// 模拟 API 接口
const mockApi = async (): Promise<ApiResponse> => {
  // 模拟网络延迟
  await new Promise((resolve) => setTimeout(resolve, Math.random() * 500 + 200))

  // 模拟成功和失败的情况（90% 成功率）
  const isSuccess = Math.random() > 0.1

  return {
    code: isSuccess ? 200 : 500,
    message: isSuccess ? '请求成功' : '请求失败',
    data: {
      timestamp: Date.now(),
      random: Math.floor(Math.random() * 1000),
      status: isSuccess ? 'success' : 'error',
    },
  }
}

const updateResponse = (response: ApiResponse) => {
  // 保存到历史记录（最多保存 5 条）
  const now = new Date()
  const timeStr = `${now.getHours().toString().padStart(2, '0')}:${now
    .getMinutes()
    .toString()
    .padStart(2, '0')}:${now.getSeconds().toString().padStart(2, '0')}`

  responseHistory.value.unshift({ time: timeStr, data: response })
  if (responseHistory.value.length > 5) {
    responseHistory.value.pop()
  }
}

let version = 0

// 开始轮询
const startPolling = async () => {
  const currentVersion = ++version
  console.log('开始 version', currentVersion)

  if (pollTimer !== null) {
    clearTimeout(pollTimer)
    pollTimer = null
    console.log('开始 clearTimeout version', version)
  }
  // 立即执行一次
  try {
    console.log('执行 currentVersion', currentVersion)
    const response = await mockApi()
    console.log('执行 mockApi currentVersion', currentVersion)
    lastResponse.value = response
    pollCount.value++
    updateResponse(response)
    if (currentVersion !== version) {
      console.log('版本不一致，', currentVersion, version)
    }
  } catch (error) {
    if (currentVersion !== version) {
      console.log('版本不一致，error', currentVersion, version)
    }
    console.log('执行 error currentVersion', currentVersion)
    console.error('轮询请求失败:', error)
    lastResponse.value = {
      code: 500,
      message: '网络错误',
      data: {
        timestamp: Date.now(),
        random: 0,
        status: 'error',
      },
    }
  }
  console.log('执行接口后 executePoll version', version)
  // 设置定时器
  pollTimer = globalThis.setTimeout(() => {
    startPolling()
    console.log('执行下一个 setTimeout version', version)
  }, interval.value)
}

// 停止轮询
const stopPolling = () => {
  if (pollTimer !== null) {
    clearTimeout(pollTimer)
    pollTimer = null
  }
}

// 重置数据
const resetData = () => {
  stopPolling()
  pollCount.value = 0
  lastResponse.value = null
  responseHistory.value = []
}

// 组件卸载时清理定时器
onUnmounted(() => {
  stopPolling()
})
</script>

<style scoped>
main {
  padding: 2rem;
  max-width: 1200px;
  margin: 0 auto;
}

h1 {
  color: var(--color-heading);
  margin-bottom: 2rem;
  text-align: center;
}

h3 {
  color: var(--color-heading);
  margin-bottom: 1rem;
  font-size: 1.2rem;
}

.polling-container {
  display: flex;
  flex-direction: column;
  gap: 2rem;
}

.status-bar {
  display: flex;
  gap: 2rem;
  padding: 1rem;
  background: var(--color-background-soft);
  border-radius: 8px;
  flex-wrap: wrap;
}

.status-item {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.label {
  font-weight: 500;
  color: var(--color-text);
}

.status {
  padding: 0.25rem 0.75rem;
  border-radius: 4px;
  font-weight: 500;
}

.status.polling {
  background: #4caf50;
  color: white;
}

.status.stopped {
  background: #f44336;
  color: white;
}

.count,
.interval {
  font-weight: 600;
  color: var(--color-heading);
}

.controls {
  display: flex;
  gap: 1rem;
  justify-content: center;
}

.btn {
  padding: 0.75rem 1.5rem;
  border: none;
  border-radius: 6px;
  font-size: 1rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.3s ease;
}

.btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.btn-start {
  background: #4caf50;
  color: white;
}

.btn-start:hover:not(:disabled) {
  background: #45a049;
}

.btn-stop {
  background: #f44336;
  color: white;
}

.btn-stop:hover:not(:disabled) {
  background: #da190b;
}

.btn-reset {
  background: #ff9800;
  color: white;
}

.btn-reset:hover {
  background: #f57c00;
}

.result-container {
  padding: 1.5rem;
  background: var(--color-background-soft);
  border-radius: 8px;
}

.response-box {
  background: var(--color-background);
  border: 1px solid var(--color-border);
  border-radius: 6px;
  padding: 1rem;
  overflow-x: auto;
}

.response-box pre {
  margin: 0;
  font-family: 'Courier New', monospace;
  font-size: 0.9rem;
  color: var(--color-text);
  white-space: pre-wrap;
  word-wrap: break-word;
}

.history-container {
  padding: 1.5rem;
  background: var(--color-background-soft);
  border-radius: 8px;
}

.history-list {
  list-style: none;
  padding: 0;
  margin: 0;
}

.history-item {
  display: flex;
  gap: 1rem;
  padding: 0.75rem;
  margin-bottom: 0.5rem;
  background: var(--color-background);
  border: 1px solid var(--color-border);
  border-radius: 4px;
  font-size: 0.9rem;
}

.history-item .time {
  color: var(--color-heading);
  font-weight: 500;
  min-width: 80px;
}

.history-item .data {
  color: var(--color-text);
  flex: 1;
  word-break: break-all;
}

.no-data {
  text-align: center;
  color: var(--color-text);
  opacity: 0.6;
  padding: 1rem;
  font-style: italic;
}

@media (max-width: 768px) {
  .status-bar {
    flex-direction: column;
    gap: 1rem;
  }

  .controls {
    flex-direction: column;
  }

  .btn {
    width: 100%;
  }
}
</style>
