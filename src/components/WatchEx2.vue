<script setup>
// 객체 자료형에 속성 count에 (0)을 할당하여 반응형데이터로 만들어 주세요
import { ref, watch } from 'vue';

const state = ref({ count: 0 });

// 원시타입의 값 자체가 바뀌기지 않고 객체의 내부 속성이 바뀌기 떄문에 변화를 감지할 수 없음
// 이전과 이후가 같은 객체를 향하기에 동일 할 수 밖에 없다.
watch(
  state,
  (currentValue, preValue) => {
    console.log(currentValue, preValue);
  },
  // ref는 deep을 통해 객체 내부 변화를 감지할 수 있다.
  { deep: true }
);
</script>

<template>
  <h3>ref : {{ state.count }}</h3>
  <button @click="state.count++">ref 증가</button>
</template>
