<script setup>
import { ref } from 'vue';

const num = ref('');
const result = ref('');

function factorize() {
  console.log('factorize', num.value);

  if (num.value === '') {
    result.value = 'Ошибка: введите число';
    return;
  }

  if (num.value <= 0) {
    result.value = 'Ошибка: число должно быть больше 0';
    return;
  }

  if (num.value % 1 !== 0) {
    result.value = 'Ошибка: нужно целое число';
    return;
  }

  let x = num.value;
  let factors = [];

  for (let i = 2; i <= x; i++) {
    while (x % i === 0) {
      factors.push(i);
      x = x / i;
    }
  }

  result.value = num.value + ' = ' + factors.join(' × ');
  console.log('результат', result.value);
}
</script>

<template>
  <div class="card">
    <h2>Разложение на множители</h2>

    <label>Число:</label>
    <input type="text" v-model.number="num" />

    <button @click="factorize">Разложить</button>

    <div class="result">{{ result }}</div>
  </div>
</template>