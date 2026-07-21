<script setup>
import { ref, computed } from "vue";

const title = "Product Inventory System";

const product = ref({
  name: "Gaming Mouse",
  category: "Computer Accessories",
  price: "₱1,299",
  code: "GM-101",
});

const count = ref(0);

function addStock() {
  count.value++;
}

function removeStock() {
  if (count.value > 0) {
    count.value--;
  }
}

const image =
  "https://cdn-useast1.kapwing.com/static/templates/crying-cat-meme-template-regular-096fc808.webp";

const products = ref([
  "Gaming Mouse",
  "Mechanical Keyboard",
  "Monitor",
  "Headset",
  "Webcam",
]);

const availability = ref(true);

const stockStatus = computed(() => {
  return products.value.length >= 5
    ? "Sufficient Stock"
    : "Low Stock";
});
</script>

<template>
  <div class="container">
    <h1>{{ title }}</h1>

    <div class="section">
      <h2>Product Information</h2>

      <p><strong>Product Name:</strong> {{ product.name }}</p>
      <p><strong>Category:</strong> {{ product.category }}</p>
      <p><strong>Price:</strong> {{ product.price }}</p>
      <p><strong>Product Code:</strong> {{ product.code }}</p>
    </div>

    <div class="section">
      <h2>Stock Quantity</h2>

      <p>Current Stock: {{ count }}</p>

      <button @click="addStock">Add Stock</button>
      <button @click="removeStock">Remove Stock</button>
    </div>

    <div class="section">
      <h2>Inventory Image</h2>

      <img :src="image" alt="Inventory" width="200" />
    </div>

    <div class="section">
      <h2>Product List</h2>

      <ul>
        <li v-for="product in products" :key="product">
          {{ product }}
        </li>
      </ul>
    </div>

    <div class="section">
      <h2>Availability</h2>

      <p>{{ availability ? "In Stock" : "Out of Stock" }}</p>
    </div>

    <div class="section">
      <h2>Classification</h2>

      <p>{{ stockStatus }}</p>
    </div>
  </div>
</template>

<style scoped>
.container {
  max-width: 700px;
  margin: auto;
  padding: 20px;
  font-family: Arial, sans-serif;
}

.section {
  margin-bottom: 25px;
}

button {
  margin-right: 10px;
  padding: 8px 15px;
  cursor: pointer;
}

img {
  margin-top: 10px;
}
</style>