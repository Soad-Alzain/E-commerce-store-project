<template>
  <div class="row align-items-center min-vh-75 my-4">
    <div class="col-12 col-lg-5 text-center text-lg-start mb-4 mb-lg-0">
      <h1 class="hero-title fw-bold text-white mb-3">
        Online<br class="d-none d-lg-block"> Shopping
      </h1>
      
      <p class="hero-description lead mb-4">
        Lorem, ipsum dolor sit amet consectetur adipisicing elit. Saepe similique sunt deleniti magnam distinctio non repudiandae inventore, facilis praesentium in.
      </p>

      <router-link to="/store" class="btn btn-main rounded-pill px-5 py-3 fs-5 shadow-sm">
        Learn More
      </router-link>
    </div>

    <div class="col-12 col-lg-7">
      <img 
        src="Niche service marketplace-amico.png" 
        alt="Online Shopping Illustration"
        class="img-fluid d-block mx-auto ms-lg-auto me-lg-0 hero-img"
      />
    </div>
  </div>
</template>

<script>
export default {
  name: 'HeroSection'
}
</script>

<style scoped>
.hero-title {
  font-family: 'Cooper Black', 'Segoe UI', Tahoma, sans-serif;
  font-size: clamp(2.5rem, 5vw, 4.5rem); 
  text-shadow: 0 0 10px #b35042;
}

.hero-description {
  color: #263238;
  max-width: 500px;
}

.btn-main {
  background-color: #FF725E;
  color: white;
  border: none;
  transition: transform 0.2s ease, background-color 0.2s ease;
  display: inline-block;
}

.btn-main:hover {
  background-color: #e05d4a;
  color: white;
  transform: translateY(-2px);
}

.hero-img {
  max-width: 85%;
  height: auto;
}

@media (max-width: 991px) {
  .hero-description {
    margin-left: auto;
    margin-right: auto;
  }
}
</style>