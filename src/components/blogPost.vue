<template>
  <div class="card border-0 shadow-sm rounded-4 mb-3 overflow-hidden user-post-card">
    <div class="card-body p-3 p-md-4">
      <div class="row g-3 align-items-center">
        
        <div class="col-12 col-sm-4 col-md-3 text-center border-end-sm pe-sm-3">
          <div class="avatar-wrapper mx-auto mb-2">
            <img 
              :src="avatar || defaultAvatar" 
              class="avatar-img rounded-circle" 
              :alt="name"
            />
          </div>
          <h6 class="fw-bold mb-1 text-dark text-truncate" :title="name">{{ name }}</h6>
          <span v-if="age" class="badge bg-light text-secondary rounded-pill px-3 py-1 border">
            {{ age }} yrs
          </span>
        </div>

        <div class="col-12 col-sm-8 col-md-9 ps-sm-3">
          <div class="d-flex flex-column h-100 justify-content-between">
            <div>
              <h5 class="fw-bold text-dark mb-2">{{ title }}</h5>
              <p class="text-muted small mb-3 post-body">{{ body }}</p>
            </div>

            <div class="d-flex align-items-center justify-content-between pt-2 border-top">
              <button class="btn btn-custom px-4 py-2 rounded-3 fw-semibold">
                Details
              </button>
              
              <span class="badge badge-custom rounded-pill px-3 py-2">
                {{ badgeCount }}
              </span>
            </div>
          </div>
        </div>

      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'UserPostCard',
  props: {
    name: { type: String, required: true },
    age: { type: [Number, String], default: '' },
    title: { type: String, required: true },
    body: { type: String, default: '' },
    avatar: { type: String, default: '' },
    badgeCount: { type: [Number, String], default: 0 }
  },
  data() {
    return {
      defaultAvatar: 'https://cdn-icons-png.flaticon.com/512/149/149071.png'
    };
  }
}
</script>

<style scoped>
.user-post-card {
  transition: transform 0.2s ease, box-shadow 0.2s ease;
  background-color: #ffffff;
}

.user-post-card:hover {
  transform: translateY(-2px);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.08) !important;
}

.avatar-wrapper {
  width: 75px;
  height: 75px;
  overflow: hidden;
  border: 2px solid #FF725E;
  padding: 2px;
  border-radius: 50%;
}

.avatar-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.post-body {
  line-height: 1.6;
  color: #556269;
}

.btn-custom {
  background-color: #FF725E;
  color: #ffffff;
  border: none;
  box-shadow: 0 4px 10px rgba(255, 114, 94, 0.3);
  transition: background-color 0.2s ease, transform 0.1s ease;
}

.btn-custom:hover {
  background-color: #e6604c;
  color: #ffffff;
}

.btn-custom:active {
  transform: scale(0.97);
}

.badge-custom {
  background-color: #FF725E;
  color: #ffffff;
  font-size: 0.85rem;
  box-shadow: 0 2px 6px rgba(255, 114, 94, 0.25);
}

@media (min-width: 576px) {
  .border-end-sm {
    border-right: 1px solid #dee2e6;
  }
}
</style>