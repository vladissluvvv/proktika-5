<script setup>
import { ref } from 'vue';

const a = ref('');
const b = ref('');
const c = ref('');
const result = ref('');

function solve() {
  const A = Number(a.value);
  const B = Number(b.value);
  const C = Number(c.value);

  if (a.value === '' || b.value === '' || c.value === '') {
    result.value = 'Ошибка: введите a, b и c';
    return;
  }

  if (isNaN(A) || isNaN(B) || isNaN(C)) {
    result.value = 'Ошибка: a, b и c должны быть числами';
    return;
  }

  if (A === 0) {
    result.value = 'Ошибка: a не может быть 0';
    return;
  }

  const D = B * B - 4 * A * C;

  if (D < 0) {
    result.value = 'D = ' + D + ', корней нет';
    return;
  }

  if (D === 0) {
    result.value = 'D = 0, x = ' + (-B / (2 * A));
    return;
  }

  const x1 = (-B + Math.sqrt(D)) / (2 * A);
  const x2 = (-B - Math.sqrt(D)) / (2 * A);
  result.value = 'D = ' + D + ', x1 = ' + x1 + ', x2 = ' + x2;
}
</script>

<template>
  <div class="card">
    <h2>Квадратное уравнение ax² + bx + c = 0</h2>

    <label>a:</label>
    <input type="text" v-model="a" />

    <label>b:</label>
    <input type="text" v-model="b" />

    <label>c:</label>
    <input type="text" v-model="c" />

    <button @click="solve">Решить</button>

    <div class="result">{{ result }}</div>
  </div>
</template>