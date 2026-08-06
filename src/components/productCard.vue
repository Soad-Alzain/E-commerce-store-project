<template>
  <div class="card h-100 shadow-sm border-0 product-card">

    <div class="card-img-wrapper">
      <img :src="img" class="card-img-top product-img" :alt="name" />
    </div>

    <div class="card-body d-flex flex-column justify-content-between p-3 text-start">
      <div>
        <h5 class="card-title fw-bold text-truncate mb-2" :title="name">{{ name }}</h5>
        <p class="card-text text-muted small product-desc mb-3">{{ descr }}</p>
      </div>

      <div>
        <div class="d-flex justify-content-between align-items-center mb-3">
          <span class="price-tag fw-bold fs-4">${{ price }}</span>
        </div>

        <button 
          class="btn btn-buy w-100 py-2 fw-semibold rounded-3 d-flex align-items-center justify-content-center gap-2" 
          @click="addToCart"
        >
          <i class="bi bi-cart-plus"></i> Buy Now
        </button>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ProductCard',
  props: {
    name: { type: String, required: true },
    price: { type: [Number, String], required: true },
    descr: { type: String, default: '' },
    img: { type: String, required: true }
  },
  methods: {
    addToCart() {
      const inputQty = prompt("Enter the quantity:", "1");
      const qty = parseFloat(inputQty);

      if (!inputQty || isNaN(qty) || qty <= 0) return;

      const cart = this.$store.state.cart;
      const existingProduct = cart.find(item => item.name === this.name);

      if (existingProduct) {
        existingProduct.qty += qty;
      } else {
        cart.push({
          name: this.name,
          price: parseFloat(this.price),
          img: this.img,
          qty: qty
        });
      }
    }
  }
}
</script>

<style scoped>
.product-card {
  transition: transform 0.25s ease, box-shadow 0.25s ease;
  border-radius: 12px;
  overflow: hidden;
}

.product-card:hover {
  transform: translateY(-5px);
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.1) !important;
}

.card-img-wrapper {
  width: 100%;
  height: 200px;
  overflow: hidden;
  background-color: #f8f9fa;
}

.product-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform 0.3s ease;
}

.product-card:hover .product-img {
  transform: scale(1.05);
}

.product-desc {
  display: -webkit-box;
  -webkit-line-clamp: 2;
  -webkit-box-orient: vertical;
  overflow: hidden;
  min-height: 40px;
}

.price-tag {
  color: #ff725e;
}

.btn-buy {
  background-color: #ffffff;
  border: 1.5px solid #ff725e;
  color: #ff725e;
  transition: all 0.2s ease;
}

.btn-buy:hover {
  background-color: #ff725e;
  color: #ffffff;
}
</style>