<script setup>
// 객체 자료형에 속성 count에 (0)을 할당하여 반응형데이터로 만들어 주세요
import { ref, reactive, watch } from 'vue';

const state = reactive({ count: 0 });

// 반응형 데이터를 콜백함수 형태로 사용한 인자로 watch()에게 넘겨주기
// state를 인자로 넘길땐 객체를 감지하여서 이전과 이후값이 모두 객체를 가리켜 동일값이 출력됌
// () => state.count를 인자로 넘기면 객체 state가 아닌 원시값인 state.count를 인자로 받기 떄문에 변경을 감지하고 이전과 이후값도 원시값을 가리키기에 전값과 후값 모두 볼 수 있다.
watch(
  () => state.count,
  (currentValue, preValue) => {
    console.log(currentValue, preValue);
  }
);
</script>

<template>
  <h3>ref : {{ state.count }}</h3>
  <button @click="state.count++">reactive 증가</button>
</template>
