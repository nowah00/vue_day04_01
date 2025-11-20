<script setup>
import { ref, watch } from 'vue';

const num = ref(0);

watch(num, (currentValue, preValue) => {
  console.log(currentValue, preValue);
});
</script>

<template>
  <h3>number : {{ num }}</h3>
  <button @click="num++">increment</button>
</template>
