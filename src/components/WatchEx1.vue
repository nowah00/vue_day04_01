<script setup>
// 기본 자료형에 해당하는 값(0)을 반응형데이터로 만들어 주세요
import { ref, watch } from 'vue';

// 원시타입의 값 자체가 바뀌기 때문에 변화를 감지할 수 있음
const count = ref(0);

watch(count, (currentValue, preValue) => {
  console.log(currentValue, preValue);
});
</script>

<template>
  <h3>ref : {{ count }}</h3>
  <button @click="count++">ref 증가</button>
</template>
