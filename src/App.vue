<template>
  <div>
    <mainLayout />
    <div class="p-4 sm:ml-64">
      <RouterView />
    </div>
  </div>
</template>

<script setup>
import { RouterView } from 'vue-router'
import mainLayout from './components/layouts-components/main-layout.vue';
</script>