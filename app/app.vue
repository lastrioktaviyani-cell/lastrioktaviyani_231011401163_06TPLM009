<template>
  <div>
    <table border="1">
      <thead>
        <tr>
          <td>Nama</td>
          <td>Harga</td>
          <td>Stok</td>
          <td>Kategori</td>
        </tr>
      </thead>
      <tbody v-for="category in data" :key="category.id">
        <tr v-for="product in category.products" :key="product.id">
          <td>{{ product.name }}</td>
          <td>{{ product.price }}</td>
          <td>{{ product.stock }}</td>
          <td>{{ category.name }}</td>
        </tr>
      </tbody>
    </table>
  </div>
</template>

<script setup>
const { data } = await useFetch("http://localhost:8080/categories");
</script>
