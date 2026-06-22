<template>
  <section class="catalog-section container">
    <div class="filter-bar">
      <h2>Explore Workshops</h2>
      <div class="filters">
        <button :class="{ active: currentFilter === 'all' }" @click="currentFilter = 'all'">All Classes</button>
        <button :class="{ active: currentFilter === 'available' }" @click="currentFilter = 'available'">Available Only</button>
      </div>
    </div>

    <div class="course-grid">
      <CourseCard 
        v-for="item in filteredCourses" 
        :key="item.id" 
        :course="item"
        :isSaved="wishlist.includes(item.id)"
        @toggle-wishlist="$emit('toggle-wishlist', item.id)"
      />
    </div>
  </section>
</template>

<script>
import CourseCard from './CourseCard.vue';

export default {
  name: 'CourseList',
  components: { CourseCard },
  props: {
    courses: { type: Array, required: true },
    wishlist: { type: Array, required: true }
  },
  data() { return { currentFilter: 'all' }; },
  computed: {
    filteredCourses() {
      if (this.currentFilter === 'available') {
        return this.courses.filter(c => c.available);
      }
      return this.courses;
    }
  }
}
</script>

<style scoped>
.catalog-section { padding: 40px 20px; }

.filter-bar { 
  display: flex; 
  justify-content: space-between; 
  align-items: center; 
  margin-bottom: 25px; 
  flex-wrap: wrap; 
  gap: 15px; 
}

/* Forces heading to display in clean dark charcoal color */
.filter-bar h2 {
  color: var(--dark) !important;
  font-size: 1.75rem;
  font-weight: 700;
}

/*  Forces standard buttons to show high-contrast text */
.filters button { 
  padding: 8px 16px; 
  border: 1px solid #e5e7eb; 
  background: white; 
  color: var(--dark) !important; 
  margin-left: 8px; 
  border-radius: 20px; 
  cursor: pointer; 
  font-weight: 600; 
}

/* Forces active filter button to stand out in culinary amber */
.filters button.active { 
  background-color: var(--primary) !important; 
  color: white !important; 
  border-color: var(--primary) !important; 
}

.course-grid { 
  display: grid; 
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); 
  gap: 30px; 
}
</style>