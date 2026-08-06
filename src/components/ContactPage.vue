<template>
  <main class="container py-5 my-3">
    <div class="row justify-content-center">
      <div class="col-12 col-md-10 col-lg-6">
        
        <ContactAlert class="mb-3" />

        <div class="card shadow-sm border-0 rounded-4 p-4 bg-white">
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

@media (max-width: 576px) {
  .card {
    padding: 1.5rem !important;
  }
}
</style>