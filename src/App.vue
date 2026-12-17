<script setup>
import { ref } from 'vue';
import Linear from './components/Linear.vue';
import Quadrat from './components/Quadrat.vue';
import Factors from './components/Factors.vue';
import Convert from './components/Convert.vue';

const part = ref(0);
</script>

<template>
  <div class="app">
    <div class="menu">
      <button @click="part = 1">1. Линейное</button>
      <button @click="part = 2">2. Квадратное</button>
      <button @click="part = 3">3. Множители</button>
      <button @click="part = 4">4. Системы счисления</button>
    </div>

    <div class="content">
      <Linear v-if="part === 1" />
      <Quadrat v-if="part === 2" />
      <Factors v-if="part === 3" />
      <Convert v-if="part === 4" />
    </div>
  </div>
</template>

<style>
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background: #f4f4f4;
}

.app {
  max-width: 600px;
  margin: 30px auto;
  padding: 0 20px;
}

.menu {
  text-align: center;
  margin-bottom: 20px;
}

.menu button {
  background: #6a4c93;
  color: white;
  border: none;
  padding: 10px;
  margin: 5px;
  cursor: pointer;
}

.card {
  background: white;
  padding: 20px;
  border: 1px solid #cccccc;
}

.card h2 {
  margin-top: 0;
  color: #6a4c93;
}

.card label {
  display: block;
  margin-top: 10px;
}

.card input,
.card select {
  width: 100%;
  padding: 8px;
  margin-top: 4px;
  box-sizing: border-box;
}

.card button {
  background: #6a4c93;
  color: white;
  border: none;
  padding: 10px 16px;
  cursor: pointer;
  margin-top: 15px;
}

.result {
  margin-top: 15px;
  font-weight: bold;
}
</style>