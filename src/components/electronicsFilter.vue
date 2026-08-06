<template>
  <div class="electronics-filter">
    <div class="accordion shadow-sm rounded-3" id="electronicsFilter">
      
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
        <div id="collapsePrices" class="accordion-collapse collapse show" data-bs-parent="#electronicsFilter">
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
                :class="{ active: isPriceActive(0, 10000) }" 
                @click.prevent="setPrice(0, 10000)"
              >
                0 - 10,000
              </a>
              <a 
                href="#" 
                class="list-group-item list-group-item-action filter-item" 
                :class="{ active: isPriceActive(10000, 20000) }" 
                @click.prevent="setPrice(10000, 20000)"
              >
                10,000 - 20,000
              </a>
              <a 
                href="#" 
                class="list-group-item list-group-item-action filter-item" 
                :class="{ active: isPriceActive(20000, 99999) }" 
                @click.prevent="setPrice(20000, 99999)"
              >
                Above 20,000
              </a>
            </div>
          </div>
        </div>
      </div>

      <div class="accordion-item border-0 rounded-3 overflow-hidden">
        <h2 class="accordion-header" id="headingType">
          <button 
            class="accordion-button custom-accordion-btn fw-bold collapsed" 
            type="button" 
            data-bs-toggle="collapse" 
            data-bs-target="#collapseType" 
            aria-expanded="false" 
            aria-controls="collapseType"
          >
            Type
          </button>
        </h2>
        <div id="collapseType" class="accordion-collapse collapse" data-bs-parent="#electronicsFilter">
          <div class="accordion-body p-0">
            <div class="list-group list-group-flush text-start">
              <a 
                href="#" 
                class="list-group-item list-group-item-action filter-item" 
                :class="{ active: selectedType === '' }" 
                @click.prevent="setType('')"
              >
                All
              </a>
              <a 
                href="#" 
                class="list-group-item list-group-item-action filter-item" 
                :class="{ active: selectedType === 'laptop' }" 
                @click.prevent="setType('laptop')"
              >
                Laptop
              </a>
              <a 
                href="#" 
                class="list-group-item list-group-item-action filter-item" 
                :class="{ active: selectedType === 'phone' }" 
                @click.prevent="setType('phone')"
              >
                Smart Phone
              </a>
              <a 
                href="#" 
                class="list-group-item list-group-item-action filter-item" 
                :class="{ active: selectedType === 'accessories' }" 
                @click.prevent="setType('accessories')"
              >
                Accessories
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
  name: 'ElectronicsFilter',
  computed: {
    selectedType() {
      return this.$store.state.selectedType;
    }
  },
  methods: {
    setPrice(min, max) {
      this.$store.state.min = min;
      this.$store.state.max = max;
    },
    isPriceActive(min, max) {
      return this.$store.state.min === min && this.$store.state.max === max;
    },
    setType(type) {
      this.$store.state.selectedType = type;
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