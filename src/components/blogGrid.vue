<template>
  <div class="blog-posts-container my-4">
    
    <div 
      class="list-group shadow-sm rounded-4 overflow-hidden border-0" 
      id="blog-list" 
      v-if="posts && posts.length > 0"
    >
      <BlogPost 
        v-for="(post, index) in posts" 
        :key="post.id || index"
        :name="post.name" 
        :age="post.age" 
        :title="post.title" 
        :body="post.body"
        :avatar="post.avatar"
        :badge-count="post.badgeCount"
      />
    </div>

    <div v-else class="card border-0 shadow-sm rounded-4 text-center py-5 px-3 bg-white">
      <div class="card-body">
        <i class="bi bi-journal-x text-secondary display-4 mb-3 d-block"></i>
        <h5 class="fw-bold text-dark">No posts available</h5>
        <p class="text-muted small mb-0">There are no posts to display right now.</p>
      </div>
    </div>

  </div>
</template>

<script>
import BlogPost from '@/components/blogPost.vue';

export default {
  name: 'BlogPostList',
  components: {
    BlogPost
  },
  computed: {
    posts() {
      return this.$store.state.posts || [];
    }
  }
}
</script>

<style scoped>
.blog-posts-container {
  max-width: 850px;
  width: 100%;
  margin-left: auto;
  margin-right: auto;
}
</style>