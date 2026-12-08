<template>
  <header class="site-header">
    <div class="site-header__inner">
      <h1>Vue Shop</h1>
      <nav class="site-nav">
        <RouterLink to="/">Главная</RouterLink>
        <RouterLink to="/catalog">Каталог</RouterLink>
        <RouterLink to="/order">Заявка</RouterLink>
        <RouterLink to="/cart">Корзина</RouterLink>
      </nav>
    </div>
  </header>
</template>

<style scoped>
.site-header { padding: 24px 16px; background-color: #111827; color: #ffffff; }
.site-header__inner { width: min(100% - 32px, 1100px); margin-inline: auto; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 16px; }
.site-header h1 { margin: 0; font-size: 24px; }
.site-nav { display: flex; gap: 16px; }
.site-nav a { color: #d1d5db; text-decoration: none; }
.site-nav a:hover { color: #ffffff; }
.site-nav a.router-link-active { color: #ffffff; font-weight: 700; }
</style>
