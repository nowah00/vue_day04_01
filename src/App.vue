<script setup>
import WatchEx1 from './components/WatchEx1.vue';
import WatchEx1Practice from './components/WatchEx1Practice.vue';
import WatchEx2 from './components/WatchEx2.vue';
import WatchEx3 from './components/WatchEx3.vue';
import WatchEx4 from './components/WatchEx4.vue';
import WatchEffectEx1 from './components/WatchEffectEx1.vue';
import WatchPostEffectEx1 from './components/WatchPostEffectEx1.vue';
import DefineProps from './components/DefineProps.vue';
import DefineEmits from './components/DefineEmits.vue';

import { ref, reactive } from 'vue';

const count = ref(0);
const state = reactive({
  count: 0,
});

const countIncrement = (num1, num2, num3) => {
  count.value = num1 + num2 + num3;
};
const stateCountIncrement = (arr) => {
  state.count = arr[0];
};
</script>

<template>
  <!-- ===== WATCH ===== -->
  <!-- <h2>[WatchEx1]</h2>
  <WatchEx1 />
  <hr /> -->

  <!-- <h2>[WatchEx1 Practice]</h2>
  <WatchEx1Practice />
  <hr /> -->

  <!-- <h2>[WatchEx2]</h2>
  <WatchEx2 />
  <hr /> -->

  <!-- <h2>[WatchEx3]</h2>
  <WatchEx3 />
  <hr /> -->

  <!-- <h2>[WatchEx4]</h2>
  <WatchEx4 />
  <hr /> -->

  <!-- <h2>[WatchEffectEx1]</h2>
  <WatchEffectEx1 />
  <hr /> -->

  <!-- <h2>[WatchPostEffectEx1]</h2>
  <WatchPostEffectEx1 />
  <hr /> -->

  <!-- ==================================================================================== -->
  <!-- ===== PROPS ===== -->
  <!-- <h2>DefineProps</h2>
  <DefineProps :count="count" :state="state" />
  <hr /> -->

  <!-- ==================================================================================== -->
  <!-- ===== EMITS ===== -->
  <h1>DefineEmits</h1>
  <h3>count : {{ count }}</h3>
  <h3>state.count : {{ state.count }}</h3>
  <!-- 이벤트는 케밥으로 "xxx-xxx") -->
  <DefineEmits
    @count-increment="countIncrement"
    @state-count-increment="
      (arr) => {
        stateCountIncrement(arr);
      }
    "
  />
  <hr />
</template>
