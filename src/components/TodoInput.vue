<script setup>
defineProps({
  placeholder: { type: String, default: '添加一个新任务…' }
})
</script>

<template>
  <div class="todo-input">
    <input class="field" type="text" :placeholder="placeholder" disabled />
    <button class="submit" type="button" disabled>添加</button>
  </div>
</template>

<style scoped>
.todo-input {
  display: flex;
  gap: 10px;
  padding: 20px 28px;
  border-bottom: 1px solid var(--border);
}

.field {
  flex: 1;
  min-width: 0;
  height: 42px;
  padding: 0 14px;
  border: 1px solid var(--border);
  border-radius: 10px;
  background: #fbfaff;
  outline: none;
}

.field::placeholder {
  color: var(--muted);
}

.field:disabled,
.submit:disabled {
  cursor: default;
}

.submit {
  height: 42px;
  padding: 0 20px;
  border: none;
  border-radius: 10px;
  color: #fff;
  background: var(--accent);
  opacity: 0.55;
}
</style>
