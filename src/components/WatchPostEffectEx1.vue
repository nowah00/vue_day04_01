<script setup>
import { ref, watch, watchEffect, watchPostEffect } from 'vue';

const message = ref('');
const messageP = ref(null);

// 아래 3개는 언제 실행되는지만 다르다.
// watch : 업데이트 이전에 실행
// message.value 바뀜 → watch 실행됨 → DOM(p 태그) 아직 안 바뀐 상태일 수 있음
watch(message, () => {
  if (message.value) {
    console.log(`watch: ${messageP.value.innerText}`);
  }
});

// watchEffect : 내부에서 사용한 반응형 값들을 “자동 추적”하여 실행하기에 감시대상이 필요없음
// DOM 업데이트보다 조금 먼저 실행되는 게 기본
// 하지만 { flush: 'post' }를 주면 DOM 완전히 업데이트된 후 실행됨
watchEffect(
  () => {
    if (message.value) {
      console.log(`watchEffect: ${messageP.value.innerText}`);
    }
  },
  { flush: 'post' }
);

// watchPostEffect : watchEffect + flush: 'post' 한 것과 동일
watchPostEffect(() => {
  if (message.value) {
    console.log(`watchPostEffect: ${messageP.value.innerText}`);
  }
});
</script>

<template>
  <div>
    <input v-model="message" placeholder="메세지를 입력하세요" type="text" />
    <p ref="messageP">{{ message }}</p>
  </div>
</template>
