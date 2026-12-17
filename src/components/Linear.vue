<script setup>
import { ref } from 'vue';

const a = ref('');
const b = ref('');
const result = ref('');

function solve() {
  console.log('solve', a.value, b.value);

  if (a.value === '' || b.value === '') {
    result.value = 'Ошибка: введите a и b';
    return;
  }

  if (a.value === 0) {
    result.value = 'x = 0';
    console.log('результат', result.value);
    return;
  }

  result.value = 'x = ' + (-b.value / a.value);
  console.log('результат', result.value);
}
</script>

<template>
  <div class="card">
    <h2>Линейное уравнение ax + b = 0</h2>

    <label>a:</label>
    <input type="text" v-model.number="a" />

    <label>b:</label>
    <input type="text" v-model.number="b" />

    <button @click="solve">Решить</button>

    <div class="result">{{ result }}</div>
  </div>
</template>