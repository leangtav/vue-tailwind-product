<template>
  <div class="grid grid-cols-2 sm:grid-cols-2 md:grid-cols-3 lg:grid-cols-5 gap-5">

    <div
      v-for="pro in Products"
      :key="pro.id"
      class="bg-white shadow-lg border rounded-lg p-3 hover:scale-105 duration-300"
    >
      <!-- Image -->
      <img
        :src="pro.image"
        :alt="pro.name"
        class="w-full h-48 object-cover rounded-md"
      />

      <!-- Name -->
      <h2 class="text-lg font-bold mt-3">
        {{ pro.name }}
      </h2>

      <!-- Description -->
      <p class="text-sm text-gray-500 mt-1">
        {{ pro.description }}
      </p>

      <!-- Price -->
      <p class="text-blue-600 font-bold mt-2">
        ${{ pro.price }}
      </p>

      <!-- Button -->
      <button
        class="bg-blue-500 hover:bg-blue-600 text-white w-full py-2 rounded-lg mt-3"
      >
        BUY
      </button>
    </div>

  </div>
</template>

<script setup>
import { ref } from "vue";

const Products = ref([
  {
    id: 1,
    name: "iPhone 15 Pro Max",
    price: 1390,
    description: "Powerful Apple flagship smartphone.",
    image: "https://i.pinimg.com/736x/5e/4c/c5/5e4cc5e5b746e84abdb36093d90fb224.jpg",
  },
  {
    id: 2,
    name: "Samsung S24 Ultra",
    price: 1299,
    description: "Premium Android phone with amazing camera.",
    image: "https://i.pinimg.com/736x/a1/eb/cb/a1ebcba274983d26ff10b9867db086de.jpg",
  },
  {
    id: 3,
    name: "Xiaomi 14",
    price: 899,
    description: "Fast performance and beautiful display.",
    image: "https://i.pinimg.com/1200x/5d/d7/2a/5dd72a5695c77afdd551c2b12067322a.jpg",
  },
  {
    id: 4,
    name: "Google Pixel 9",
    price: 999,
    description: "Best Android experience from Google.",
    image: "https://i.pinimg.com/736x/c8/62/90/c862905b96903eeb34bc728af584b20d.jpg",
  },
  {
    id: 5,
    name: "OnePlus 12",
    price: 850,
    description: "Smooth and fast gaming smartphone.",
    image: "https://i.pinimg.com/736x/dc/ba/74/dcba7494fc095603525e59508ead75fa.jpg",
  },
  {
    id: 6,
    name: "Huawei P60 Pro",
    price: 1050,
    description: "Excellent camera and premium design.",
    image: "https://i.pinimg.com/736x/fd/61/78/fd6178e5550877906d6d51eebed529a3.jpg",
  },
  {
    id: 7,
    name: "Oppo Find X7",
    price: 950,
    description: "Stylish smartphone with strong battery.",
    image: "https://i.pinimg.com/1200x/e1/20/8c/e1208cb36add77ca73853236f2f26a70.jpg",
  },
  {
    id: 8,
    name: "Realme GT 6",
    price: 699,
    description: "Affordable flagship killer phone.",
    image: "",
  },
  {
    id: 9,
    name: "Sony Xperia 1 V",
    price: 1199,
    description: "Professional camera phone experience.",
    image: "https://picsum.photos/300?9",
  },
  {
    id: 10,
    name: "Asus ROG Phone 8",
    price: 1499,
    description: "Ultimate gaming smartphone.",
    image: "https://picsum.photos/300?10",
  },
]);
</script>

<style scoped>
</style>
