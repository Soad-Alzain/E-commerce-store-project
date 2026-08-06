<template>
  <transition name="fade">
    <div 
      class="custom-alert p-4 shadow-sm rounded-4 text-center my-3" 
      v-show="$store.state.shownItem === 'alert'"
      role="alert"
    >
      <div class="d-flex align-items-center justify-content-center gap-2 mb-1">
        <i class="bi bi-check-circle-fill alert-icon"></i>
        <h5 class="mb-0 fw-bold">Thank you for contacting us!</h5>
      </div>
      <p class="text-muted small mb-0">We have received your message and will respond shortly.</p>
    </div>
  </transition>
</template>

<script>
export default {
  name: 'ContactAlert'
}
</script>

<style scoped>
.custom-alert {
  max-width: 600px;
  width: 100%;
  margin: 0 auto;
  background-color: #ffffff;
  color: #2c3e50;
  border: 1.5px solid rgba(255, 114, 94, 0.3);
}

.alert-icon {
  font-size: 1.8rem;
  color: #FF725E;
}

.custom-alert h5 {
  color: #FF725E;
}

.fade-enter-active, .fade-leave-active {
  transition: opacity 0.4s ease, transform 0.4s ease;
}

.fade-enter-from, .fade-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}
</style>