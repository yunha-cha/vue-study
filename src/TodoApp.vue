<script setup lang="ts">
import { ref } from "vue";

type Task = {
  id: number;
  text: string;
};

const newTask = ref("");
const tasks = ref([]);
const nextId = 1;

const addTask = () => {
  if (newTask.value.trim()) {
    newTask.value = "";
  }
};
</script>

<template>
  <div class="todo-app">
    <h2>할 일 목록</h2>

    <div class=""></div>
  </div>
</template>

<style></style>
