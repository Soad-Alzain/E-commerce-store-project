<template>
  <section class="container bg-light py-4 text-center" id="app">
    <ul class="nav nav-tabs nav-justified mb-3 flex-column flex-sm-row">
      <li class="nav-item">
        <a 
          href="#" 
          class="nav-link custom-tab" 
          :class="{ active: selectedTab === 'elect' }" 
          @click.prevent="setTab('elect')"
        >
          Electronics
        </a>
      </li>
      <li class="nav-item">
        <a 
          href="#" 
          class="nav-link custom-tab" 
          :class="{ active: selectedTab === 'cloth' }" 
          @click.prevent="setTab('cloth')"
        >
          Clothes
        </a>
      </li>
      <li class="nav-item">
        <a 
          href="#" 
          class="nav-link custom-tab" 
          :class="{ active: selectedTab === 'food' }" 
          @click.prevent="setTab('food')"
        >
          Food
        </a>
      </li>
    </ul>

    <div class="row mb-3">
      <div class="col-12 col-md-4 col-lg-3 text-start">
        <products-cart></products-cart>
      </div>
    </div>

    <div v-show="selectedTab === 'elect'">
      <div class="row g-3">
        <div class="col-12 col-md-4 col-lg-3">
          <electronics-filter></electronics-filter>
        </div>
        <div class="col-12 col-md-8 col-lg-9">
          <electronics-store></electronics-store>
        </div>
      </div>
    </div>

    
    <div v-show="selectedTab === 'cloth'">
      <div class="row g-3">
        <div class="col-12 col-md-4 col-lg-3">
          <clothes-filter></clothes-filter>
        </div>
        <div class="col-12 col-md-8 col-lg-9">
          <clotes-store></clotes-store>
        </div>
      </div>
    </div>

    <div v-show="selectedTab === 'food'">
      <div class="row g-3">
        <div class="col-12 col-md-4 col-lg-3">
          <food-filter></food-filter>
        </div>
        <div class="col-12 col-md-8 col-lg-9">
          <food-store></food-store>
        </div>
      </div>
    </div>
  </section>
</template>

<script>
import electronicsStore from '@/components/electronicsStore';
import electronicsFilter from '@/components/electronicsFilter';
import productsCart from '@/components/productsCart';
import FoodFilter from '@/components/FoodFilter';
import FoodStore from '@/components/FoodStore';
import ClothesFilter from '@/components/ClothesFilter';
import ClotesStore from '@/components/ClotesStore';

export default {
  name: 'StoreView',
  components: {
    electronicsStore,
    electronicsFilter,
    productsCart,
    FoodFilter,
    FoodStore,
    ClothesFilter,
    ClotesStore,
  },
  computed: {
    selectedTab() {
      return this.$store.state.selectedTab;
    }
  },
  methods: {
    setTab(tabName) {
      this.$store.state.selectedTab = tabName;
    }
  }
}
</script>

<style scoped>
.custom-tab {
  color: #ff725e !important;
  background-color: #ffffff !important;
  border: 1px solid #dee2e6 !important;
  font-weight: bold;
  transition: all 0.3s ease;
}

.custom-tab:hover,
.custom-tab.active {
  background-color: #ff725e !important;
  color: #ffffff !important;
  border-color: #ff725e !important;
}

@media (max-width: 767.98px) {
  .custom-tab {
    margin-bottom: 5px;
  }
}
</style>