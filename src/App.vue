<template>
  <div id="app">
    <EmployeeCarousel />
  </div>
</template>

<script setup lang="ts">
import EmployeeCarousel from './components/EmployeeCarousel.vue'
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html, body {
  width: 100%;
  height: 100%;
  overflow: hidden;
}

#app {
  width: 100vw;
  height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  font-family: 'Arial', sans-serif;
  overflow: hidden;
}
</style>
