<script setup>
import FancyButton from './components/FancyButton.vue';
</script>

<template>
  <FancyButton>
    <template #icon="{hover}">
      {{ hover ? '👋🏻' : '❌' }}
    </template>
    <strong>Submit Me</strong>
  </FancyButton>
</template>

<style scoped></style>
