<script setup>
// 자식컴포넌트에서는 부모컴포넌트에서 전달한 이벤트를 defineEmits() 받는다
import { defineEmits } from 'vue';

// emits 등록
const emits = defineEmits(['count-increment', 'state-count-increment']);

const increment = () => {
  emits('count-increment', 10, 20, 30);
};
</script>

<template>
  <button @click="increment">count증가</button>
  <button @click="emits('state-count-increment', [50])">state.count증가</button>
</template>
