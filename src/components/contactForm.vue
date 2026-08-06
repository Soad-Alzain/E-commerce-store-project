<template>
  <form 
    @submit.prevent="send" 
    class="contact-form p-4 shadow-sm rounded-4 bg-white" 
    v-show="$store.state.shownItem === 'form'"
  >
    <div class="mb-3 text-start">
      <label class="form-label custom-label">Name</label>
      <input 
        type="text" 
        class="form-control custom-input" 
        v-model.trim="name" 
        required 
      />
    </div>

    <div class="mb-3 text-start">
      <label class="form-label custom-label">Email</label>
      <input 
        type="email" 
        class="form-control custom-input" 
        v-model.trim="email" 
        required 
      />
    </div>

    <div class="mb-3 text-start">
      <label class="form-label custom-label">Subject</label>
      <input 
        type="text" 
        class="form-control custom-input" 
        v-model.trim="subject" 
        required 
      />
    </div>

    <div class="mb-4 text-start">
      <label class="form-label custom-label">Message</label>
      <textarea 
        class="form-control custom-input custom-textarea" 
        v-model.trim="message" 
        required
      ></textarea>
    </div>

    <button type="submit" class="btn btn-send text-white w-100 py-2 fw-bold rounded-3">
      Send Message
    </button>
  </form>
</template>

<script>
export default {
  name: 'ContactForm',
  data() {
    return {
      name: "",
      email: "",
      subject: "",
      message: ""
    };
  },
  methods: {
    send() {
      this.$store.state.shownItem = "alert";

      setTimeout(() => {
        this.$store.state.shownItem = "form";
        this.resetForm();
      }, 3000);
    },
    resetForm() {
      this.name = "";
      this.email = "";
      this.subject = "";
      this.message = "";
    }
  }
};
</script>

<style scoped>
.contact-form {
  max-width: 600px;
  width: 100%;
  margin: 0 auto;
  transition: all 0.3s ease;
}

.custom-label {
  font-family: 'Segoe UI Semibold', system-ui, -apple-system, sans-serif;
  font-size: 1.1rem;
  color: #556269;
}

.custom-input {
  border: 1px solid #dee2e6;
  border-radius: 8px;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

.custom-input:focus {
  border-color: #FF725E;
  box-shadow: 0 0 0 0.25rem rgba(255, 114, 94, 0.25);
}

.custom-textarea {
  height: 120px;
  resize: vertical;
}

.btn-send {
  background-color: #FF725E;
  border: none;
  box-shadow: 0 4px 10px rgba(255, 114, 94, 0.3);
  transition: background-color 0.2s ease, transform 0.1s ease;
}

.btn-send:hover {
  background-color: #e6604c;
}

.btn-send:active {
  transform: scale(0.98);
}
</style>