<script setup>
// 객체 자료형에 속성 count에 (0)을 할당하여 반응형데이터로 만들어 주세요
import { reactive, watch } from 'vue';

const state = reactive({ count: 0 });

// 전과 마찬가지로 이전값과 이후값이 동일한 객체를 향하기에 값이 동일
watch(state, (currentValue, preValue) => {
  console.log(currentValue, preValue);
});
</script>

<template>
  <h3>ref : {{ state.count }}</h3>
  <button @click="state.count++">reactive 증가</button>
</template>
