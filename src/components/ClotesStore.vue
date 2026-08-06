<template>
  <div class="row g-3 my-2 bg-light bg-gradient rounded-3 p-2">
    
    <div 
      v-for="(product, index) in clothes" 
      :key="product.id || index"
      class="col-12 col-sm-6 col-md-6 col-lg-4 col-xl-3"
    >
      <ClothesCard 
        :name="product.name" 
        :price="product.price" 
        :descr="product.descr" 
        :img="product.img" 
      />
    </div>

    <div v-if="clothes.length === 0" class="col-12 text-center py-5 text-muted">
      <i class="bi bi-tag fs-1 d-block mb-2"></i>
      No clothing items found matching your filter.
    </div>

  </div>
</template>

<script>
import ClothesCard from './clothesCard.vue';

export default {
  name: 'ClothesGrid',
  components: { 
    ClothesCard 
  },
  computed: {
    clothes() {
      return this.$store.getters.filterclothes || [];
    }
  }
}
</script>

<style scoped>
:deep(.card) {
  height: 100%;
}
</style>