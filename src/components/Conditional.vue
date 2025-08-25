<script setup>
const isTrue = false;
const isFalse = false;
</script>

<template>
 <h1 v-if="isTrue">Hello World 1</h1>
 <h1 v-else-if="isFalse">Hello World 2</h1>
 <h1 v-else>Hello World 3</h1>
</template>

<style scoped>

</style>
