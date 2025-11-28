<script setup lang="ts">
import MajiangCounter from './components/MajiangCounter.vue'
</script>

<template>
  <div id="app">
    <MajiangCounter />
  </div>
</template>

<style>
#app {
  min-height: 100vh;
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  padding: 0;
  margin: 0;
}

* {
  box-sizing: border-box;
}
</style>
