<script setup>
const props = defineProps({
  title: { type: String, required: true },
  subtitle: { type: String, default: '' },
  total: { type: Number, default: 0 },
  done: { type: Number, default: 0 }
})

const percent = props.total === 0 ? 0 : Math.round((props.done / props.total) * 100)
</script>

<template>
  <header class="todo-header">
    <div class="heading">
      <h1>{{ title }}</h1>
      <p class="subtitle">{{ subtitle }}</p>
    </div>

    <div class="progress">
      <div class="progress-text">
        <span>已完成 {{ done }} / {{ total }}</span>
        <span class="percent">{{ percent }}%</span>
      </div>
      <div class="track">
        <div class="bar" :style="{ width: percent + '%' }"></div>
      </div>
    </div>
  </header>
</template>

<style scoped>
.todo-header {
  padding: 28px 28px 20px;
  border-bottom: 1px solid var(--border);
}

.heading {
  display: flex;
  align-items: baseline;
  justify-content: space-between;
  gap: 12px;
  margin-bottom: 20px;
}

h1 {
  font-size: 26px;
  font-weight: 600;
  color: var(--text-h);
  letter-spacing: -0.4px;
}

.subtitle {
  font-size: 13px;
  color: var(--muted);
  white-space: nowrap;
}

.progress-text {
  display: flex;
  justify-content: space-between;
  font-size: 13px;
  color: var(--muted);
  margin-bottom: 8px;
}

.percent {
  color: var(--accent);
  font-weight: 600;
}

.track {
  height: 6px;
  border-radius: 999px;
  background: var(--accent-soft);
  overflow: hidden;
}

.bar {
  height: 100%;
  border-radius: 999px;
  background: linear-gradient(90deg, #c084fc, var(--accent));
}
</style>
