<script setup>
import { ref, reactive, watchEffect } from 'vue';

const count = ref(0);

const state = reactive({ count: 0 });

watchEffect(() => {
  console.log(count.value);
  console.log(state.count);
});
</script>

<template>
  <h3>ref : {{ count }}</h3>
  <button @click="count++">ref 증가</button>
  <h3>ref : {{ state.count }}</h3>
  <button @click="state.count++">reactive 증가</button>
</template>
