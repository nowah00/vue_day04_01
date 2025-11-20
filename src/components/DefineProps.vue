<script setup>
import { defineProps } from 'vue';

//DefineProps 컴포넌트에서는 부모에서 전달한 반응형 데이터 DefineProps를 통해 count와 state를 받아서 출력할 수 있다.

const props = defineProps({
  count: Number, // count 값의 자료형은 Number
  state: [Object, Array], // state 값의 자료형은 객체일 수도 있고 Array
});
</script>

<template>
  <h3>props.count : {{ props.count }}</h3>
  <h3>props.state.count : {{ props.state.count }}</h3>
</template>
