<template>
  <div class="course-card" :class="{ 'sold-out-card': !course.available }">
    <div v-if="!course.available" class="sold-out-badge">Sold Out</div>
    
    <div class="course-content">
      <span class="level-tag" :class="course.level.toLowerCase()">{{ course.level }}</span>
      <h3>{{ course.title }}</h3>
      <p class="chef-name">Hosted by <strong>{{ course.chef }}</strong></p>
      
      <div class="card-footer">
        <span class="price">{{ formatPrice(course.price) }}</span>
        
        <button 
          v-if="course.available" 
          @click="$emit('toggle-wishlist', course.id)" 
          class="wishlist-btn"
          :class="{ 'is-saved': isSaved }"
        >
          {{ isSaved ? 'Saved' : ' Save' }}
        </button>
        <button v-else disabled class="disabled-btn">Unavailable</button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'CourseCard',
  props: {
    course: { type: Object, required: true },
    isSaved: { type: Boolean, default: false }
  },
  methods: {
    formatPrice(value) {
      return new Intl.NumberFormat('en-ZA', { style: 'currency', currency: 'ZAR' }).format(value);
    }
  }
}
</script>

<style scoped>
.course-card {
  background: white;
  border-radius: var(--border-radius);
  box-shadow: var(--shadow);
  overflow: hidden;
  position: relative;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
  display: flex;
  flex-direction: column;
}
.course-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 15px -3px rgba(0, 0, 0, 0.1);
}
.sold-out-card { opacity: 0.75; }
.sold-out-badge {
  position: absolute;
  top: 15px;
  right: -30px;
  background-color: var(--danger);
  color: white;
  padding: 4px 30px;
  transform: rotate(45deg);
  font-size: 0.75rem;
  font-weight: bold;
  text-transform: uppercase;
}
.course-content { padding: 20px; display: flex; flex-direction: column; flex-grow: 1; }
.level-tag {
  align-self: flex-start;
  font-size: 0.75rem;
  padding: 2px 8px;
  border-radius: 12px;
  font-weight: bold;
  text-transform: uppercase;
  margin-bottom: 10px;
}
.level-tag.beginner { background-color: #d1fae5; color: #065f46; }
.level-tag.intermediate { background-color: #fef3c7; color: #92400e; }
.level-tag.advanced { background-color: #fee2e2; color: #991b1b; }
.chef-name { color: var(--gray); font-size: 0.9rem; margin: 8px 0 20px 0; }
.card-footer { margin-top: auto; display: flex; justify-content: space-between; align-items: center; }
.price { font-size: 1.25rem; font-weight: 700; color: var(--dark); }
.wishlist-btn, .disabled-btn { padding: 8px 16px; border-radius: 8px; border: none; font-weight: 600; cursor: pointer; }
.wishlist-btn { background-color: #f3f4f6; color: var(--dark); }
.wishlist-btn.is-saved { background-color: #ffe4e6; color: var(--danger); }
.disabled-btn { background-color: #e5e7eb; color: var(--gray); cursor: not-allowed; }
</style>