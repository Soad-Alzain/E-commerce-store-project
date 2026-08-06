<template>
  <main class="container py-4 my-3">
    <div class="row justify-content-center text-center">
      <div class="col-12 col-md-10 col-lg-7">
        
        <div class="mb-3">
          <ContactAlert />
        </div>
      <h2 class="fw-bold display-6 mb-2">Contact Us</h2>
      <div class="header-divider mx-auto"></div>

        <div class="card shadow-sm border-0 rounded-3 p-3 p-md-4 bg-white">
          <ContactForm />
        </div>

      </div>
    </div>
  </main>
</template>

<script>
import ContactForm from '@/components/contactForm.vue';
import ContactAlert from '@/components/contactAlert.vue';

export default {
  name: 'ContactView',
  components: { 
    ContactForm, 
    ContactAlert 
  }
}
</script>

<style scoped>
.card {
  transition: box-shadow 0.3s ease;
}
</style>