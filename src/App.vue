<template>
  <div id="app">
    <AppHeader :wishlistCount="wishlist.length" />
    <main>
      <CourseList
        :courses="courses"
        :wishlist="wishlist"
        @toggle-wishlist="handleWishlistToggle"
      />
    </main>
  </div>
</template>

<script>
import AppHeader from "./components/AppHeader.vue";
import CourseList from "./components/CourseList.vue";

export default {
  name: "App",
  components: { AppHeader, CourseList },
  data() {
    return {
      wishlist: [],
      courses: [
        {
          id: 1,
          title: "Artisan Sourdough Baking",
          chef: "Marco Pierre",
          price: 650,
          level: "Intermediate",
          available: true,
        },
        {
          id: 2,
          title: "Mastering Italian Pasta",
          chef: "Julia Child",
          price: 450,
          level: "Beginner",
          available: true,
        },
        {
          id: 3,
          title: "Advanced French Pastry Techniques",
          chef: "Gordon Ramsay",
          price: 1200,
          level: "Advanced",
          available: false,
        },
        {
          id: 4,
          title: "Sushi Roll Perfection",
          chef: "Jiro Ono",
          price: 850,
          level: "Intermediate",
          available: true,
        },
        {
          id: 5,
          title: "Plant-Based Fine Dining",
          chef: "Alexis Gauthier",
          price: 550,
          level: "Beginner",
          available: true,
        },
        {
          id: 6,
          title: "The Ultimate Steakhouse Masterclass",
          chef: "Wolfgang Puck",
          price: 950,
          level: "Advanced",
          available: false,
        },
      ],
    };
  },
  methods: {
    handleWishlistToggle(courseId) {
      const index = this.wishlist.indexOf(courseId);
      if (index > -1) {
        this.wishlist.splice(index, 1);
      } else {
        this.wishlist.push(courseId);
      }
    },
  },
};
</script>
<style>
@import './assets/main.css';
main { min-height: calc(100vh - 80px); padding-bottom: 40px; }
</style>