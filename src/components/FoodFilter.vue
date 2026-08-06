<template>
  <div class="filter-container">
    <div class="accordion shadow-sm rounded-3" id="filterAccordion">
      
    
      <div class="accordion-item border-0 mb-2 rounded-3 overflow-hidden">
        <h2 class="accordion-header" id="headingPrice">
          <button 
            class="accordion-button custom-accordion-btn fw-bold" 
            type="button" 
            data-bs-toggle="collapse" 
            data-bs-target="#collapsePrice" 
            aria-expanded="true" 
            aria-controls="collapsePrice"
          >
            Prices
          </button>
        </h2>
        <div id="collapsePrice" class="accordion-collapse collapse show" data-bs-parent="#filterAccordion">
          <div class="accordion-body p-0">
            <div class="list-group list-group-flush text-start">
              <a 
                href="#" 
                class="list-group-item list-group-item-action filter-item" 
                :class="{ active: isPriceSelected(0, 9999999) }" 
                @click.prevent="setPriceFilter(0, 9999999)"
              >
                All
              </a>
              <a 
                href="#" 
                class="list-group-item list-group-item-action filter-item" 
                :class="{ active: isPriceSelected(0, 1000) }" 
                @click.prevent="setPriceFilter(0, 1000)"
              >
                0 - 1000
              </a>
              <a 
                href="#" 
                class="list-group-item list-group-item-action filter-item" 
                :class="{ active: isPriceSelected(1000, 3000) }" 
                @click.prevent="setPriceFilter(1000, 3000)"
              >
                1000 - 3000
              </a>
              <a 
                href="#" 
                class="list-group-item list-group-item-action filter-item" 
                :class="{ active: isPriceSelected(3000, 6000) }" 
                @click.prevent="setPriceFilter(3000, 6000)"
              >
                3000 - 6000
              </a>
              <a 
                href="#" 
                class="list-group-item list-group-item-action filter-item" 
                :class="{ active: isPriceSelected(6000, 9999999) }" 
                @click.prevent="setPriceFilter(6000, 9999999)"
              >
                Above 6000
              </a>
            </div>
          </div>
        </div>
      </div>

      <div class="accordion-item border-0 rounded-3 overflow-hidden">
        <h2 class="accordion-header" id="headingMenu">
          <button 
            class="accordion-button custom-accordion-btn fw-bold collapsed" 
            type="button" 
            data-bs-toggle="collapse" 
            data-bs-target="#collapseMenu" 
            aria-expanded="false" 
            aria-controls="collapseMenu"
          >
            Menu
          </button>
        </h2>
        <div id="collapseMenu" class="accordion-collapse collapse" data-bs-parent="#filterAccordion">
          <div class="accordion-body p-0">
            <div class="list-group list-group-flush text-start">
              <a 
                href="#" 
                class="list-group-item list-group-item-action filter-item" 
                :class="{ active: selectedMenu === '' }" 
                @click.prevent="setMenu('')"
              >
                All
              </a>
              <a 
                href="#" 
                class="list-group-item list-group-item-action filter-item" 
                :class="{ active: selectedMenu === 'Dishes' }" 
                @click.prevent="setMenu('Dishes')"
              >
                Dishes
              </a>
              <a 
                href="#" 
                class="list-group-item list-group-item-action filter-item" 
                :class="{ active: selectedMenu === 'Desserts' }" 
                @click.prevent="setMenu('Desserts')"
              >
                Desserts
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
  name: 'FoodFilter',
  computed: {
    selectedMenu() {
      return this.$store.state.selectedMenu;
    }
  },
  methods: {
    setPriceFilter(min, max) {
      this.$store.state.minf = min;
      this.$store.state.maxf = max;
    },
    isPriceSelected(min, max) {
      return this.$store.state.minf === min && this.$store.state.maxf === max;
    },
    setMenu(menu) {
      this.$store.state.selectedMenu = menu;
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
  border-color: rgba(255, 114, 94, 0.5);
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