<script setup>
import WelcomeBlock from './components/WelcomeBlock.vue'

const gallery = [
  '/images/1.jpg',
  '/images/2.jpg',
  '/images/3.jpg',
]
</script>

<template>
  <div class="page">
    <main>
      <WelcomeBlock :gallery="gallery" />
    </main>
  </div>
</template>
<style>

* {
  font-family: 'Roboto', sans-serif;
}

</style>