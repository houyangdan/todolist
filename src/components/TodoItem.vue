<script setup>
defineProps({
  todo: { type: Object, required: true },
  deleteTodo: { type: Function, required: true }
})
</script>

<template>
  <li class="todo-item" :class="{ done: todo.done }">
    <span class="check" aria-hidden="true">✓</span>

    <div class="content">
      <p class="text">{{ todo.text }}</p>
      <span class="tag">{{ todo.tag }}</span>
    </div>

    <span class="time">{{ todo.time }}</span>

    <button class="delete" type="button" aria-label="删除" @click="deleteTodo(todo.id)">×</button>
  </li>
</template>

<style scoped>
.todo-item {
  display: flex;
  align-items: center;
  gap: 14px;
  padding: 14px 28px;
  border-bottom: 1px solid var(--border);
}

.check {
  flex: none;
  width: 22px;
  height: 22px;
  border: 2px solid var(--border);
  border-radius: 50%;
  color: transparent;
  font-size: 13px;
  line-height: 19px;
  text-align: center;
}

.done .check {
  border-color: var(--done);
  background: var(--done);
  color: #fff;
}

.content {
  flex: 1;
  min-width: 0;
  display: flex;
  align-items: center;
  gap: 10px;
}

.text {
  color: var(--text-h);
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.done .text {
  color: var(--muted);
  text-decoration: line-through;
}

.tag {
  flex: none;
  font-size: 12px;
  padding: 2px 8px;
  border-radius: 999px;
  color: var(--accent);
  background: var(--accent-soft);
}

.time {
  flex: none;
  font-size: 12px;
  color: var(--muted);
}

.delete {
  flex: none;
  width: 22px;
  height: 22px;
  border: none;
  border-radius: 50%;
  background: none;
  color: var(--muted);
  font-size: 18px;
  line-height: 20px;
  cursor: pointer;
  opacity: 0;
  transition: opacity 0.15s ease, background 0.15s ease, color 0.15s ease;
}

.todo-item:hover .delete {
  opacity: 1;
}

.delete:hover {
  background: rgba(255, 92, 92, 0.12);
  color: #ff5c5c;
}
</style>