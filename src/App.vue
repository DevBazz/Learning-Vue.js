<script setup>
 import GitHubCard from "./components/GitHubCard.vue"
</script>

<template>
  <!-- <FancyButton>
    <template #icon="{hover}">
      {{ hover ? '👋🏻' : '❌' }}
    </template>
    <strong>Submit Me</strong>
  </FancyButton> -->

 <div>
  <GitHubCard username="danielkellyio"></GitHubCard>
  <GitHubCard username="hootlex"></GitHubCard>
  <GitHubCard username="MooseSaeed"></GitHubCard>
 </div>
</template>

<style scoped>
  div{
    display:flex;
    flex-direction: column;
  }


</style>
