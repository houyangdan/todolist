<script setup>
import TodoItem from './TodoItem.vue'

defineProps({
  todos: { type: Array, required: true }
})
</script>

<template>
  <ul class="todo-list">
    <TodoItem v-for="todo in todos" :key="todo.id" :todo="todo" />
    <li v-if="todos.length === 0" class="empty">暂时没有任务</li>
  </ul>
</template>

<style scoped>
.empty {
  padding: 40px 28px;
  text-align: center;
  font-size: 14px;
  color: var(--muted);
}
</style>
