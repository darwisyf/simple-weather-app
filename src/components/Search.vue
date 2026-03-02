<template>
  <div class="max-w-md mx-auto items-center pt-10">
    <input
      v-model="searchLocation"
      @input="handleInput"
      type="text"
      class="w-full py-1 px-3 border-white border-2 transition shadow-lg text-white placeholder:text-gray-400 bg-cyan-800 hover:bg-cyan-700 rounded-xl"
      placeholder="Search for a city"
    />
  </div>
</template>
<script setup>
import { ref } from "vue";

const emit = defineEmits(["search"]);

const searchLocation = ref("");
const searchTimeout = ref(null);

const handleInput = () => {
  clearTimeout(searchTimeout.value);

  searchTimeout.value = setTimeout(() => {
    if (searchLocation.value !== "") {
      emit("search", searchLocation.value);
    }
  }, 1000);
};
</script>
