<script setup>
import { ref } from 'vue';

const num = ref('');
const result = ref('');

function factorize() {
  const n = Number(num.value);

  if (num.value === '') {
    result.value = 'Ошибка: введите число';
    return;
  }

  if (!Number.isInteger(n)) {
    result.value = 'Ошибка: нужно целое число';
    return;
  }

  if (n <= 0) {
    result.value = 'Ошибка: число должно быть больше 0';
    return;
  }

  let x = n;
  let factors = [];

  for (let i = 2; i <= x; i++) {
    while (x % i === 0) {
      factors.push(i);
      x = x / i;
    }
  }

  result.value = n + ' = ' + factors.join(' × ');
}
</script>

<template>
  <div class="card">
    <h2>Разложение на множители</h2>

    <label>Число:</label>
    <input type="text" v-model="num" />

    <button @click="factorize">Разложить</button>

    <div class="result">{{ result }}</div>
  </div>
</template>