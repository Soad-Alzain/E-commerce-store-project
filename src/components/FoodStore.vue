<template>
  <div class="row g-3 my-2">
    
    <div 
      v-for="(product, index) in filteredProducts" 
      :key="product.id || index"
      class="col-12 col-sm-6 col-md-6 col-lg-4 col-xl-3"
    >
      <food-cart 
        :name="product.name" 
        :price="product.price" 
        :descr="product.descr" 
        :img="product.img" 
      />
    </div>

    <div v-if="filteredProducts.length === 0" class="col-12 text-center py-5 text-muted">
      <i class="bi bi-inbox fs-1 d-block mb-2"></i>
      No products found in this category.
    </div>

  </div>
</template>

<script>
import FoodCart from './FoodCart.vue'

export default {
  name: 'FoodStore',
  components: {
    FoodCart
  },
  computed: {
    filteredProducts() {
      return this.$store.getters.filteredProducts || [];
    }
  }
}
</script>

<style scoped>
:deep(.card) {
  height: 100%;
}
</style>