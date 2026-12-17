<script setup>
import { ref } from 'vue';

const a = ref('');
const b = ref('');
const c = ref('');
const result = ref('');

function solve() {
  console.log('solve', a.value, b.value, c.value);

  if (a.value === '' || b.value === '' || c.value === '') {
    result.value = 'Ошибка: введите a, b и c';
    return;
  }

  if (a.value === 0) {
    result.value = 'x = 0';
    console.log('результат', result.value);
    return;
  }

  const D = b.value * b.value - 4 * a.value * c.value;

  if (D < 0) {
    result.value = 'D = ' + D + ', корней нет';
    console.log('результат', result.value);
    return;
  }

  if (D === 0) {
    result.value = 'D = 0, x = ' + (-b.value / (2 * a.value));
    console.log('результат', result.value);
    return;
  }

  const x1 = (-b.value + Math.sqrt(D)) / (2 * a.value);
  const x2 = (-b.value - Math.sqrt(D)) / (2 * a.value);
  result.value = 'D = ' + D + ', x1 = ' + x1 + ', x2 = ' + x2;
  console.log('результат', result.value);
}
</script>

<template>
  <div class="card">
    <h2>Квадратное уравнение ax² + bx + c = 0</h2>

    <label>a:</label>
    <input type="text" v-model.number="a" />

    <label>b:</label>
    <input type="text" v-model.number="b" />

    <label>c:</label>
    <input type="text" v-model.number="c" />

    <button @click="solve">Решить</button>

    <div class="result">{{ result }}</div>
  </div>
</template>