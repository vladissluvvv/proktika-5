<script setup>
import { ref } from 'vue';

const a = ref('');
const b = ref('');
const result = ref('');

function solve() {
  const A = Number(a.value);
  const B = Number(b.value);

  if (a.value === '' || b.value === '') {
    result.value = 'Ошибка: введите a и b';
    return;
  }

  if (isNaN(A) || isNaN(B)) {
    result.value = 'Ошибка: a и b должны быть числами';
    return;
  }

  if (A === 0) {
    result.value = 'Ошибка: a не может быть 0';
    return;
  }

  result.value = 'x = ' + (-B / A);
}
</script>

<template>
  <div class="card">
    <h2>Линейное уравнение ax + b = 0</h2>

    <label>a:</label>
    <input type="text" v-model="a" />

    <label>b:</label>
    <input type="text" v-model="b" />

    <button @click="solve">Решить</button>

    <div class="result">{{ result }}</div>
  </div>
</template>