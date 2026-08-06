<template>
  <div class="brand-price-filter">
    <div class="accordion shadow-sm rounded-3" id="brandPriceAccordion">
      
      <div class="accordion-item border-0 mb-2 rounded-3 overflow-hidden">
        <h2 class="accordion-header" id="headingPrices">
          <button 
            class="accordion-button custom-accordion-btn fw-bold" 
            type="button" 
            data-bs-toggle="collapse" 
            data-bs-target="#collapsePrices" 
            aria-expanded="true" 
            aria-controls="collapsePrices"
          >
            Prices
          </button>
        </h2>
        <div id="collapsePrices" class="accordion-collapse collapse show" data-bs-parent="#brandPriceAccordion">
          <div class="accordion-body p-0">
            <div class="list-group list-group-flush text-start">
              <a 
                href="#" 
                class="list-group-item list-group-item-action filter-item" 
                :class="{ active: isPriceActive(0, 99999) }" 
                @click.prevent="setPrice(0, 99999)"
              >
                All
              </a>
              <a 
                href="#" 
                class="list-group-item list-group-item-action filter-item" 
                :class="{ active: isPriceActive(0, 2000) }" 
                @click.prevent="setPrice(0, 2000)"
              >
                0 - 2,000
              </a>
              <a 
                href="#" 
                class="list-group-item list-group-item-action filter-item" 
                :class="{ active: isPriceActive(2000, 5000) }" 
                @click.prevent="setPrice(2000, 5000)"
              >
                2,000 - 5,000
              </a>
              <a 
                href="#" 
                class="list-group-item list-group-item-action filter-item" 
                :class="{ active: isPriceActive(5000, 99999) }" 
                @click.prevent="setPrice(5000, 99999)"
              >
                Above 5,000
              </a>
            </div>
          </div>
        </div>
      </div>

      <div class="accordion-item border-0 rounded-3 overflow-hidden">
        <h2 class="accordion-header" id="headingBrand">
          <button 
            class="accordion-button custom-accordion-btn fw-bold collapsed" 
            type="button" 
            data-bs-toggle="collapse" 
            data-bs-target="#collapseBrand" 
            aria-expanded="false" 
            aria-controls="collapseBrand"
          >
            Brand
          </button>
        </h2>
        <div id="collapseBrand" class="accordion-collapse collapse" data-bs-parent="#brandPriceAccordion">
          <div class="accordion-body p-0">
            <div class="list-group list-group-flush text-start">
              <a 
                href="#" 
                class="list-group-item list-group-item-action filter-item" 
                :class="{ active: selectedBrand === '' }" 
                @click.prevent="setBrand('')"
              >
                All
              </a>
              <a 
                href="#" 
                class="list-group-item list-group-item-action filter-item" 
                :class="{ active: selectedBrand === 'Luxury' }" 
                @click.prevent="setBrand('Luxury')"
              >
                Luxury
              </a>
              <a 
                href="#" 
                class="list-group-item list-group-item-action filter-item" 
                :class="{ active: selectedBrand === 'Max' }" 
                @click.prevent="setBrand('Max')"
              >
                Max
              </a>
              <a 
                href="#" 
                class="list-group-item list-group-item-action filter-item" 
                :class="{ active: selectedBrand === 'Part Antonto' }" 
                @click.prevent="setBrand('Part Antonto')"
              >
                Part Antonto
              </a>
            </div>
          </div>
        </div>
      </div>

    </div>
  </div>
</template>

<script>
export default {
  name: 'BrandPriceFilter',
  computed: {
    selectedBrand() {
      return this.$store.state.selectedBrand;
    }
  },
  methods: {
    setPrice(min, max) {
      this.$store.state.minc = min;
      this.$store.state.maxc = max;
    },
    isPriceActive(min, max) {
      return this.$store.state.minc === min && this.$store.state.maxc === max;
    },
    setBrand(brand) {
      this.$store.state.selectedBrand = brand;
    }
  }
}
</script>

<style scoped>
.custom-accordion-btn {
  background-color: #ffffff;
  color: #ff725e;
  border-bottom: 1px solid #f0f0f0;
  transition: all 0.3s ease;
}

.custom-accordion-btn:not(.collapsed) {
  background-color: #ff725e;
  color: #ffffff;
  box-shadow: none;
}

.custom-accordion-btn:focus {
  box-shadow: none;
  border-color: rgba(255, 114, 94, 0.4);
}

.filter-item {
  color: #2c3e50;
  font-weight: 500;
  border-left: 3px solid transparent;
  transition: all 0.2s ease;
}

.filter-item:hover {
  background-color: #fff1ef;
  color: #ff725e;
}

.filter-item.active {
  background-color: #ff725e !important;
  border-color: #ff725e !important;
  color: #ffffff !important;
  border-left: 4px solid #b33e2e;
}
</style>