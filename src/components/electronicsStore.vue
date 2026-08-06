<template>
  <div class="row g-3 my-2">
    
    <div 
      v-for="(product, index) in electronics" 
      :key="product.id || index"
      class="col-12 col-sm-6 col-md-6 col-lg-4 col-xl-3"
    >
      <ProductCard 
        :name="product.name" 
        :price="product.price" 
        :descr="product.descr" 
        :img="product.img" 
      />
    </div>

    <div v-if="electronics.length === 0" class="col-12 text-center py-5 text-muted">
      <i class="bi bi-cpu fs-1 d-block mb-2"></i>
      No electronics found.
    </div>

  </div>
</template>

<script>
import ProductCard from './productCard.vue';

export default {
  name: 'ElectronicsGrid',
  components: { 
    ProductCard 
  },
  computed: {
    electronics() {
      return this.$store.getters.filterdElectronics || [];
    }
  }
}
</script>

<style scoped>
:deep(.card) {
  height: 100%;
}
</style>