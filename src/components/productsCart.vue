<template>
  <div>
    <button 
      class="btn text-white w-100 my-1 d-flex align-items-center justify-content-center gap-2 btn-cart shadow-sm" 
      data-bs-toggle="modal" 
      data-bs-target="#cartModal"
    >
      <i class="bi bi-cart fs-5"></i>
      <span>My Cart</span>
      <span class="badge bg-white text-dark rounded-pill">{{ $store.state.cart.length }}</span>
    </button>

    <div id="cartModal" class="modal fade" tabindex="-1" aria-hidden="true">
      <div class="modal-dialog modal-lg modal-dialog-centered modal-fullscreen-sm-down">
        <div class="modal-content border-0 shadow">
          
          <div class="modal-header custom-modal-header text-white">
            <h5 class="modal-title fw-bold">My Cart</h5>
            <button type="button" class="btn-close btn-close-white" data-bs-dismiss="modal" aria-label="Close"></button>
          </div>

          <div class="modal-body p-2 p-md-3">
            
            <div v-if="$store.state.cart.length === 0" class="text-center py-4 text-muted">
              Your cart is empty!
            </div>

            <div v-else class="table-responsive">
              <table class="table table-hover align-middle text-center mb-0">
                <thead class="table-light">
                  <tr>
                    <th>#</th>
                    <th>Product</th>
                    <th>Name</th>
                    <th>Price</th>
                    <th style="min-width: 120px;">Quantity</th>
                    <th>Subtotal</th>
                    <th>Action</th>
                  </tr>
                </thead>
                <tbody>
                  <tr v-for="(productc, index) in $store.state.cart" :key="index">
                    <td>{{ index + 1 }}</td>
                    <td>
                      <img :src="productc.img" alt="Product Image" class="rounded cart-img" />
                    </td>
                    <td class="fw-semibold">{{ productc.name }}</td>
                    <td>${{ productc.price }}</td>
                    <td>
                      <div class="input-group input-group-sm flex-nowrap mx-auto" style="max-width: 110px;">
                        <button 
                          class="btn btn-outline-secondary" 
                          type="button" 
                          @click="productc.qty > 1 ? productc.qty-- : null"
                        >
                          -
                        </button>
                        <input 
                          type="number" 
                          class="form-control text-center px-1" 
                          v-model.number="productc.qty" 
                          min="1" 
                        />
                        <button 
                          class="btn btn-outline-secondary" 
                          type="button" 
                          @click="productc.qty++"
                        >
                          +
                        </button>
                      </div>
                    </td>
                    <td class="fw-bold text-success">${{ productc.qty * productc.price }}</td>
                    <td>
                      <button 
                        class="btn btn-sm btn-outline-danger border-0" 
                        @click="$store.state.cart.splice(index, 1)"
                        title="Remove item"
                      >
                        <i class="bi bi-trash"></i> ✕
                      </button>
                    </td>
                  </tr>
                </tbody>
              </table>
            </div>

            <div v-if="$store.state.cart.length > 0" class="card mt-3 bg-light border-0">
              <div class="card-body d-flex justify-content-between align-items-center">
                <span class="fs-5 fw-bold text-secondary">Total Bill:</span>
                <span class="fs-4 fw-bold text-danger">${{ $store.getters.totalBill }}</span>
              </div>
            </div>

          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  name: 'ProductsCart'
}
</script>

<style scoped>
.btn-cart {
  background-color: #ff725e;
  border: 1px solid #ff725e;
  transition: background-color 0.2s ease;
}

.btn-cart:hover {
  background-color: #e05d4a;
}

.custom-modal-header {
  background-color: #ff725e;
  border-bottom: 1px solid #e05d4a;
}

.cart-img {
  width: 60px;
  height: 45px;
  object-fit: cover;
}

input[type=number]::-webkit-inner-spin-button, 
input[type=number]::-webkit-outer-spin-button { 
  -webkit-appearance: none;
  margin: 0;
}
</style>