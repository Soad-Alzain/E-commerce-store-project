<template>
  <div class="forum-page container py-4">
    
    <div class="forum-header text-center mb-5">
      <h2 class="fw-bold display-6 mb-2">Community Forum</h2>
      <p class="text-muted">Share your thoughts, ask questions, and engage with the community.</p>
      <div class="header-divider mx-auto"></div>
    </div>

    <div class="row g-4 align-items-start">
      
      <div class="col-12 col-lg-5 col-xl-4">
        <div class="sticky-lg-top" style="top: 90px; z-index: 10;">
          <add-blog />
        </div>
      </div>

      <div class="col-12 col-lg-7 col-xl-8">
        <blog-grid />
      </div>

    </div>
  </div>
</template>

<script>
import addBlog from "@/components/addBlog.vue";
import blogGrid from "@/components/blogGrid.vue";

export default {
  name: "ForumPage",
  components: {
    addBlog,
    blogGrid
  }
};
</script>

<style scoped>
.forum-page {
  min-height: 85vh;
}

.forum-header h2 {
  color: #2c3e50;
}

.header-divider {
  width: 60px;
  height: 4px;
  background-color: #ff725e;
  border-radius: 2px;
}
</style>