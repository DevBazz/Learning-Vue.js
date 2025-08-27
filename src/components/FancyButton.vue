<script setup>
import { ref } from 'vue';
const hover = ref(false)
</script>

<template>
<div class="div">
    <button @mouseenter="hover = true" @mouseleave="hover =false">
        <slot name="icon" :hover="hover">❌</slot>
        <slot></slot>
    </button>
    {{ hover }}
  </div>
</template>

<style scoped>
 .div{
    display: flex;
    justify-content: center;
    align-items: center;
    margin-top: 50px;
    
 }

 button{
    padding: 20px 40px;
    background-color: blueviolet;
    margin-left: 5px;
 }
</style>