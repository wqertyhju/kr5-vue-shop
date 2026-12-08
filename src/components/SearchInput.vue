<template>
  <input
    class="search-input"
    type="search"
    :value="model"
    @input="model = $event.target.value"
    placeholder="Введите название товара"
  />
</template>

<script setup>
const model = defineModel({ type: String, default: '' })
</script>

<style scoped>
.search-input {
  width: 100%;
  padding: 10px 12px;
  font: inherit;
  border: 1px solid #9ca3af;
  border-radius: 8px;
}
</style>
