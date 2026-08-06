<template>
  <div class="add-post-container my-5">
    <form 
      class="card border-0 shadow-sm rounded-4 p-4 p-md-5 bg-white" 
      @submit.prevent="handleSubmit"
    >
      <h4 class="fw-bold mb-4 text-center header-title">
        <i class="bi bi-pencil-square me-2"></i>Create New Post
      </h4>

      <!-- Name Input -->
      <div class="mb-3">
        <label for="post-name" class="form-label small fw-semibold text-secondary">Author Name</label>
        <input 
          type="text" 
          class="form-control custom-input" 
          id="post-name"
          placeholder="e.g. John Doe" 
          v-model.trim="name"
          required
        />
      </div>

      <!-- Age Input -->
      <div class="mb-3">
        <label for="post-age" class="form-label small fw-semibold text-secondary">Author Age</label>
        <input 
          type="number" 
          class="form-control custom-input" 
          id="post-age"
          placeholder="e.g. 25" 
          v-model.number="age"
          min="1"
          max="120"
        />
      </div>

      <!-- Title Input -->
      <div class="mb-3">
        <label for="post-title" class="form-label small fw-semibold text-secondary">Post Title</label>
        <input 
          type="text" 
          class="form-control custom-input" 
          id="post-title"
          placeholder="What's on your mind?" 
          v-model.trim="title"
          required
        />
      </div>

      <!-- Body Input -->
      <div class="mb-4">
        <label for="post-body" class="form-label small fw-semibold text-secondary">Post Content</label>
        <textarea 
          class="form-control custom-input" 
          id="post-body"
          rows="4"
          placeholder="Write your story here..." 
          v-model.trim="body"
          required
        ></textarea>
      </div>

      <!-- Submit Button -->
      <button 
        type="submit" 
        class="btn btn-submit w-100 py-2.5 rounded-3 fw-bold d-flex align-items-center justify-content-center gap-2"
        :disabled="isSubmitting"
      >
        <i class="bi bi-send-fill"></i> Add Post
      </button>
    </form>
  </div>
</template>

<script>
export default {
  name: 'AddPostForm',
  data() {
    return {
      name: '',
      age: '',
      title: '',
      body: '',
      isSubmitting: false
    };
  },
  methods: {
    handleSubmit() {
      if (!this.name || !this.title || !this.body) return;

      this.isSubmitting = true;

      const newPost = {
        id: Date.now(),
        name: this.name,
        age: this.age || 'N/A',
        title: this.title,
        body: this.body,
        badgeCount: 0
      };

      if (this.$store._mutations && this.$store._mutations['ADD_POST']) {
        this.$store.commit('ADD_POST', newPost);
      } else {
        this.$store.state.posts.unshift(newPost); 
      }

      this.resetForm();
      this.isSubmitting = false;
    },
    resetForm() {
      this.name = '';
      this.age = '';
      this.title = '';
      this.body = '';
    }
  }
}
</script>

<style scoped>
.add-post-container {
  max-width: 600px;
  width: 100%;
  margin-left: auto;
  margin-right: auto;
}

.header-title {
  color: #2c3e50;
}

.header-title i {
  color: #FF725E;
}

.custom-input {
  border: 1.5px solid #e2e8f0;
  border-radius: 8px;
  transition: all 0.2s ease;
}

.custom-input:focus {
  border-color: #FF725E;
  box-shadow: 0 0 0 0.25rem rgba(255, 114, 94, 0.25);
}

.btn-submit {
  background-color: #FF725E;
  color: #ffffff;
  border: none;
  box-shadow: 0 4px 12px rgba(255, 114, 94, 0.35);
  transition: all 0.2s ease;
}

.btn-submit:hover:not(:disabled) {
  background-color: #e6604c;
  transform: translateY(-1px);
  box-shadow: 0 6px 15px rgba(255, 114, 94, 0.45);
}

.btn-submit:disabled {
  opacity: 0.7;
  cursor: not-allowed;
}
</style>