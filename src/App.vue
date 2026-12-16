<script setup>
import { ref, computed } from 'vue'
import TodoHeader from './components/TodoHeader.vue'
import TodoInput from './components/TodoInput.vue'
import TodoList from './components/TodoList.vue'
import TodoFooter from './components/TodoFooter.vue'

const todos = ref([
  { id: 1, text: '阅读 Vue 3 组合式 API 文档', tag: '学习', time: '09:30', done: true },
  { id: 2, text: '拆分 TodoList 页面组件', tag: '开发', time: '10:15', done: true },
  { id: 3, text: '整理组件之间的 props 约定', tag: '开发', time: '11:00', done: false },
  { id: 4, text: '补充移动端断点样式', tag: '样式', time: '14:20', done: false },
  { id: 5, text: '和设计同步空状态文案', tag: '协作', time: '16:00', done: false }
])

const doneCount = computed(() => todos.value.filter((todo) => todo.done).length)
const remainingCount = computed(() => todos.value.length - doneCount.value)

const filters = [
  { label: '全部', value: 'all' },
  { label: '进行中', value: 'active' },
  { label: '已完成', value: 'done' }
]

const deleteTodo = (id) => {
  todos.value = todos.value.filter((todo) => todo.id !== id)
}
</script>

<template>
  <main class="todo-card">
    <TodoHeader
      title="我的待办"
      subtitle="12 月 16 日 · 星期三"
      :total="todos.length"
      :done="doneCount"
    />
    <TodoInput />
    <TodoList :todos="todos" :delete-todo="deleteTodo" />
    <TodoFooter
      :remaining="remainingCount"
      :filters="filters"
      active-filter="all"
    />
  </main>
</template>

<style scoped>
.todo-card {
  width: 100%;
  max-width: 560px;
  background: var(--card);
  border: 1px solid var(--border);
  border-radius: 18px;
  box-shadow: var(--shadow);
  overflow: hidden;
}
</style>