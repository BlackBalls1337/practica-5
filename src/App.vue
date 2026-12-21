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
