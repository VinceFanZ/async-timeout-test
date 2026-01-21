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
        <div class="status-item">
          <span class="label">轮询标识：</span>
          <span class="poll-id">{{ currentPollId }}</span>
        </div>
      </div>

      <div class="api-config">
        <div class="config-item full-width">
          <label for="apiUrl">API 地址：</label>
          <input
            id="apiUrl"
            v-model="apiUrl"
            type="text"
            placeholder="请输入 API 地址"
            class="input-field"
          />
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
import { useTimeoutFn } from '@vueuse/core'

// API 响应数据类型（兼容多种 API 响应格式）
type ApiResponse = Record<string, unknown>

const pollCount = ref(0)
const interval = ref(3000) // 默认 3 秒
const lastResponse = ref<ApiResponse | null>(null)
const responseHistory = ref<Array<{ time: string; data: ApiResponse }>>([])
const apiUrl = ref('https://jsonplaceholder.typicode.com/posts/1') // 默认测试 API
const currentPollId = ref(0) // 当前轮询标识

// 当前的定时器控制器
let pollTimer: (() => void) | null = null
let currentPollIdForRequest = 0 // 当前请求使用的标识（用于同一轮询会话内）

// 构建查询字符串（只包含轮询标识）
const buildQueryString = (pollId: number): string => {
  const searchParams = new URLSearchParams()
  // 添加轮询标识参数
  searchParams.append('pollId', String(pollId))
  return `?${searchParams.toString()}`
}

// 真实 API 接口请求（仅支持 GET）
const fetchApi = async (pollId: number): Promise<ApiResponse> => {
  if (!apiUrl.value.trim()) {
    throw new Error('API 地址不能为空')
  }

  // 构建完整的 URL（包含查询参数）
  let fullUrl = apiUrl.value.trim()
  const queryString = buildQueryString(pollId)
  if (queryString) {
    // 如果 URL 中已经有查询参数，使用 & 连接，否则使用 ?
    fullUrl += fullUrl.includes('?') ? `&${queryString.slice(1)}` : queryString
  }

  const options: RequestInit = {
    method: 'GET',
    headers: {
      'Content-Type': 'application/json',
    },
  }

  const response = await fetch(fullUrl, options)

  // 检查响应状态
  if (!response.ok) {
    throw new Error(`HTTP 错误! 状态: ${response.status} ${response.statusText}`)
  }

  // 解析响应数据
  const data = await response.json()

  // 返回统一格式的响应数据
  return {
    status: response.status,
    statusText: response.statusText,
    data,
    timestamp: Date.now(),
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

// 执行一次轮询请求（内部函数，使用传入的 pollId）
const executePoll = async (pollId: number, currentVersion: number) => {
  try {
    console.log('执行请求，标识:', pollId, 'currentVersion:', currentVersion)
    const response = await fetchApi(pollId)
    console.log('请求成功，标识:', pollId, 'currentVersion:', currentVersion)
    lastResponse.value = response
    pollCount.value++
    updateResponse(response)
    // if (currentVersion !== version) {
    //   console.log('版本不一致，', currentVersion, version)
    //   return false // 版本不一致，不继续轮询
    // }
    return true
  } catch (error) {
    // if (currentVersion !== version) {
    //   console.log('版本不一致，error', currentVersion, version)
    //   return false // 版本不一致，不继续轮询
    // }
    console.log('请求失败，标识:', pollId, 'currentVersion:', currentVersion)
    console.error('轮询请求失败:', error)
    const errorMessage = error instanceof Error ? error.message : '未知错误'
    lastResponse.value = {
      status: 500,
      statusText: '请求失败',
      error: errorMessage,
      timestamp: Date.now(),
    }
    pollCount.value++
    updateResponse(lastResponse.value)
    return true
  }
}

// 继续轮询（使用相同的 pollId）
const continuePolling = async (pollId: number, currentVersion: number) => {
  // 如果版本已变化，不继续轮询
  // if (currentVersion !== version) {
  //   console.log('版本已变化，停止轮询', currentVersion, version)
  //   return
  // }

  // 执行一次请求
  const shouldContinue = await executePoll(pollId, currentVersion)

  // 如果版本已变化，不继续轮询
  // if (currentVersion !== version) {
  //   console.log('版本已变化，停止轮询', currentVersion, version)
  //   return
  // }

  // 如果不应继续，停止轮询
  if (!shouldContinue) {
    return
  }

  // 继续设置下一个定时器
  console.log('设置下一个定时器，标识:', pollId, 'version:', currentVersion)
  const { stop } = useTimeoutFn(
    () => {
      continuePolling(pollId, currentVersion)
      console.log('执行下一个定时器，标识:', pollId, 'version:', currentVersion)
    },
    interval.value,
    { immediate: true },
  )
  pollTimer = stop
}

// 开始轮询（点击按钮时调用）
const startPolling = async () => {
  // 如果已经有定时器在运行，先停止它
  if (pollTimer) {
    pollTimer()
    pollTimer = null
    console.log('清除之前的定时器')
  }

  // 每次点击开始轮询按钮时，递增标识
  currentPollId.value++
  currentPollIdForRequest = currentPollId.value

  const currentVersion = ++version
  console.log('开始轮询，标识:', currentPollIdForRequest, 'version:', currentVersion)

  // 立即执行一次
  const shouldContinue = await executePoll(currentPollIdForRequest, currentVersion)

  // 继续设置下一个定时器
  console.log('设置下一个定时器，标识:', currentPollIdForRequest, 'version:', currentVersion)
  const { stop } = useTimeoutFn(
    () => {
      continuePolling(currentPollIdForRequest, currentVersion)
      console.log('执行下一个定时器，标识:', currentPollIdForRequest, 'version:', currentVersion)
    },
    interval.value,
    { immediate: true },
  )
  pollTimer = stop

  // // 如果版本已变化，不继续轮询
  // if (currentVersion !== version) {
  //   console.log('版本已变化，停止轮询', currentVersion, version)
  //   return
  // }

  // // 如果执行失败或不应继续，停止轮询
  // if (!shouldContinue) {
  //   return
  // }

  // // 检查标识是否变化（如果用户再次点击了开始轮询）
  // if (currentPollIdForRequest !== currentPollId.value) {
  //   console.log('标识已变化，停止轮询', currentPollIdForRequest, currentPollId.value)
  //   return
  // }

  // // 开始继续轮询（使用相同的 pollId）
  // continuePolling(currentPollIdForRequest, currentVersion)
}

// 停止轮询
const stopPolling = () => {
  if (pollTimer) {
    pollTimer()
    pollTimer = null
  }
}

// 重置数据
const resetData = () => {
  stopPolling()
  pollCount.value = 0
  lastResponse.value = null
  responseHistory.value = []
  currentPollId.value = 0
  currentPollIdForRequest = 0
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
.interval,
.poll-id {
  font-weight: 600;
  color: var(--color-heading);
}

.api-config {
  padding: 1.5rem;
  background: var(--color-background-soft);
  border-radius: 8px;
  display: flex;
  gap: 1.5rem;
  flex-wrap: wrap;
  align-items: flex-end;
}

.config-item {
  display: flex;
  flex-direction: column;
  gap: 0.5rem;
  flex: 1;
  min-width: 200px;
}

.config-item.full-width {
  flex: 1 1 100%;
}

.config-item label {
  font-weight: 500;
  color: var(--color-text);
  font-size: 0.9rem;
}

.input-field,
.select-field {
  padding: 0.75rem;
  border: 1px solid var(--color-border);
  border-radius: 6px;
  background: var(--color-background);
  color: var(--color-text);
  font-size: 1rem;
  transition: border-color 0.3s ease;
}

.input-field:focus,
.select-field:focus {
  outline: none;
  border-color: var(--color-heading);
}

.select-field {
  cursor: pointer;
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
