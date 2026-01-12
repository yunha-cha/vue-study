<script setup lang="ts">
import { ref } from 'vue';
import TodoApp from './TodoApp.vue';

const count = ref(0);
// 객체일 경우 직접 속성에 접근하여 직접 수정 가능
// 리액트였으면 setUser({...user, age: 21});
const user = ref({ name: 'Yunha', age: 20 });
user.value.age = 26; // 직접 수정 가능

/** count 값을 1 증가시키는 함수 */
const increment = () => {
  count.value++;
}

const decrement = () => {
  count.value--;
}

const reset = () => {
  count.value=0;
}
</script>

<template>

  <div class="counter">
    <p>count: {{ count }}</p>
    <button @click="increment">+1</button>
    <button @click="decrement">-1</button>
    <button @click="reset">초기화</button>
  </div>

</template>

<style>
.counter{
  text-align: center;
  padding: 20px;
}

button {
  margin: 5px;
  padding: 10px;
  font-size: 16px;
  cursor: pointer;
}

</style>
