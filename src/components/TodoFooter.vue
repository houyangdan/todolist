<script setup>
defineProps({
  remaining: { type: Number, default: 0 },
  filters: { type: Array, required: true },
  activeFilter: { type: String, default: 'all' }
})
</script>

<template>
  <footer class="todo-footer">
    <span class="remaining">还剩 {{ remaining }} 项</span>

    <div class="filters">
      <span
        v-for="filter in filters"
        :key="filter.value"
        class="filter"
        :class="{ active: filter.value === activeFilter }"
      >
        {{ filter.label }}
      </span>
    </div>

    <button class="clear" type="button" disabled>清除已完成</button>
  </footer>
</template>

<style scoped>
.todo-footer {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  padding: 16px 28px;
  font-size: 13px;
  color: var(--muted);
}

.filters {
  display: flex;
  gap: 4px;
}

.filter {
  padding: 4px 10px;
  border-radius: 8px;
}

.filter.active {
  color: var(--accent);
  background: var(--accent-soft);
  font-weight: 600;
}

.clear {
  border: none;
  background: none;
  color: var(--muted);
}

.clear:disabled {
  cursor: default;
}

@media (max-width: 600px) {
  .todo-footer {
    flex-wrap: wrap;
    padding: 14px 20px;
  }
}
</style>
