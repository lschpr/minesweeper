<template>
  <div class="app">
    <Minesweeper />
  </div>  
</template>

<script setup>
import Minesweeper from './components/Minesweeper.vue'
</script>

<style scoped>
.app {
  height: 100dvh;
  width: 100vw;
  display: grid;
  place-items: center;
  background: #0b1220;
  color: #e5e7eb;
}
</style>