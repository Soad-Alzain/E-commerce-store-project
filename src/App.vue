<template>
  <nav class="navbar navbar-expand-lg navbar-light bg-light sticky-top shadow-sm px-3">
    <div class="container-fluid">
      <a href="#" class="navbar-brand fw-bold me-auto" style="color: #ff725e">Mega Store</a>

      <button 
        class="navbar-toggler ms-2" 
        type="button" 
        data-bs-toggle="collapse" 
        data-bs-target="#myNavbar"
        aria-controls="myNavbar"
        aria-expanded="false"
        aria-label="Toggle navigation"
      >
        <span class="navbar-toggler-icon"></span>
      </button>

      <div class="collapse navbar-collapse" id="myNavbar">
        <ul class="navbar-nav mx-auto mb-2 mb-lg-0 text-center">
          <li class="nav-item">
            <router-link to="/" class="nav-link">Home</router-link>
          </li>
          <li class="nav-item">
            <router-link to="/store" class="nav-link">Store</router-link>
          </li>
          <li class="nav-item">
            <router-link to="/forum" class="nav-link">Forum</router-link>
          </li>
          <li class="nav-item">
            <router-link to="/contact" class="nav-link">Contact</router-link>
          </li>
        </ul>

        <div class="d-flex justify-content-center my-2 my-lg-0">
          <button class="btn btn-primary-custom rounded-pill px-4 py-2 fw-semibold">
            Get Started
          </button>
        </div>
      </div>
    </div>
  </nav>

  <main class="container my-4 text-start">
    <router-view></router-view>
  </main>
</template>

<style scoped>
#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  color: #2c3e50;
}

.nav-link {
  font-weight: bold;
  color: #2c3e50;
  transition: color 0.3s ease;
}

.nav-link:hover,
.router-link-exact-active {
  color: #ff725e !important;
}

.btn-primary-custom {
  background-color: #ff725e;
  border: 1px solid #ff725e;
  color: #ffffff;
  transition: all 0.3s ease;
}

.btn-primary-custom:hover {
  background-color: #e05d4a;
  border-color: #e05d4a;
  color: #ffffff;
}
</style>