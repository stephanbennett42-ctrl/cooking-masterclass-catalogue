<template>
  <header class="app-header">
    <div class="container header-content">
      <div class="logo">
        <h1>Cooking Masterclass</h1>
      </div>
      <div class="wishlist-badge" :class="{ 'bump': isAnimated }">
        <span class="heart">❤️</span> Wishlist: <strong>{{ wishlistCount }}</strong>
      </div>
    </div>
  </header>
</template>

<script>
export default {
  name: 'AppHeader',
  props: {
    wishlistCount: { type: Number, required: true }
  },
  data() { return { isAnimated: false }; },
  watch: {
    wishlistCount() {
      this.isAnimated = true;
      setTimeout(() => { this.isAnimated = false; }, 300);
    }
  }
}
</script>

<style scoped>
.app-header {
  background-color: white;
  box-shadow: var(--shadow);
  position: sticky;
  top: 0;
  z-index: 100;
  padding: 15px 0;
}
.header-content {
  display: flex;
  justify-content: space-between;
  align-items: center;
}
.logo h1 { font-size: 1.5rem; color: var(--dark); }
.wishlist-badge {
  background-color: #ffe4e6;
  color: var(--danger);
  padding: 8px 16px;
  border-radius: 20px;
  font-weight: 600;
  transition: transform 0.1s ease-in-out;
}
.wishlist-badge.bump { transform: scale(1.15); }
</style>