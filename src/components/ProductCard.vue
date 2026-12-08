<template>
  <article class="product-card" :class="{ 'product-card--unavailable': !product.isAvailable }">
    <img v-if="product.image" class="product-card__image" :src="product.image" :alt="product.title" />
    <div class="product-card__body">
      <h3 class="product-card__title">{{ product.title }}</h3>
      <p class="product-card__description">{{ product.description }}</p>
      <p class="product-card__price">{{ formatPrice(product.price) }}</p>
      <p class="product-card__meta">Категория: {{ getCategoryTitle(product.category) }}</p>
      <p class="product-card__meta">Рейтинг: {{ product.rating }}</p>
      <p class="product-card__status">{{ product.isAvailable ? 'В наличии' : 'Нет в наличии' }}</p>
      <button class="product-card__button" type="button" :disabled="!product.isAvailable" @click="$emit('add-to-cart', product)">
        {{ product.isAvailable ? 'Добавить' : 'Недоступно' }}
      </button>
    </div>
  </article>
</template>

<script setup>
defineProps({
  product: { type: Object, required: true }
})
defineEmits(['add-to-cart'])

function formatPrice(price) { return `${price.toLocaleString('ru-RU')} руб.` }
function getCategoryTitle(category) {
  const categoryMap = { kitchen: 'Кухня', home: 'Дом', electronics: 'Электроника' }
  return categoryMap[category] || category
}
</script>

<style scoped>
.product-card { display: flex; flex-direction: column; overflow: hidden; background-color: #ffffff; border: 1px solid #d1d5db; border-radius: 12px; }
.product-card--unavailable { opacity: 0.75; }
.product-card__image { width: 100%; aspect-ratio: 4 / 3; object-fit: cover; background-color: #e5e7eb; }
.product-card__body { display: flex; flex-direction: column; gap: 8px; padding: 16px; }
.product-card__title { margin: 0; font-size: 20px; }
.product-card__description, .product-card__meta, .product-card__status { margin: 0; }
.product-card__price { margin: 0; font-weight: 700; }
.product-card__button { margin-top: auto; padding: 10px 12px; font: inherit; color: #ffffff; background-color: #2563eb; border: none; border-radius: 8px; cursor: pointer; }
.product-card__button:disabled { color: #6b7280; background-color: #e5e7eb; cursor: not-allowed; }
</style>
