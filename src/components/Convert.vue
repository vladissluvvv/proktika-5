<script setup>
import { ref } from 'vue';

const num = ref('');
const from = ref('');
const to = ref('');
const result = ref('');

const digits = '0123456789ABCDEF';

function convert() {
  console.log('convert', num.value, from.value, to.value);

  if (num.value === '') {
    result.value = 'Ошибка: введите число';
    return;
  }

  if (from.value === '' || to.value === '') {
    result.value = 'Ошибка: выберите системы';
    return;
  }

  const F = from.value;
  const T = to.value;

  let s = num.value;
  let minus = false;

  if (s[0] === '-') {
    minus = true;
    s = s.slice(1);
  }

  if (s === '') {
    result.value = 'Ошибка: введите число';
    return;
  }

  let value = 0;

  for (let i = 0; i < s.length; i++) {
    const ch = s[i].toUpperCase();
    const d = digits.indexOf(ch);

    if (d < 0 || d >= F) {
      result.value = 'Ошибка: неверная цифра для системы ' + F;
      return;
    }

    value = value * F + d;
  }

  if (value === 0) {
    result.value = '0';
    return;
  }

  let out = '';

  while (value > 0) {
    out = digits[value % T] + out;
    value = Math.floor(value / T);
  }

  if (minus) {
    out = '-' + out;
  }

  result.value = out;
  console.log('результат', result.value);
}
</script>

<template>
  <div class="card">
    <h2>Перевод систем счисления</h2>

    <label>Число:</label>
    <input type="text" v-model="num" />

    <label>Из системы:</label>
    <select v-model.number="from">
      <option value="" disabled>Выберите</option>
      <option value="2">2</option>
      <option value="3">3</option>
      <option value="4">4</option>
      <option value="5">5</option>
      <option value="6">6</option>
      <option value="7">7</option>
      <option value="8">8</option>
      <option value="9">9</option>
      <option value="10">10</option>
      <option value="11">11</option>
      <option value="12">12</option>
      <option value="13">13</option>
      <option value="14">14</option>
      <option value="15">15</option>
      <option value="16">16</option>
    </select>

    <label>В систему:</label>
    <select v-model.number="to">
      <option value="" disabled>Выберите</option>
      <option value="2">2</option>
      <option value="3">3</option>
      <option value="4">4</option>
      <option value="5">5</option>
      <option value="6">6</option>
      <option value="7">7</option>
      <option value="8">8</option>
      <option value="9">9</option>
      <option value="10">10</option>
      <option value="11">11</option>
      <option value="12">12</option>
      <option value="13">13</option>
      <option value="14">14</option>
      <option value="15">15</option>
      <option value="16">16</option>
    </select>

    <button @click="convert">Перевести</button>

    <div class="result">{{ result }}</div>
  </div>
</template>