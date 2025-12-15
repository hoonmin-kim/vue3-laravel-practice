<script setup lang="ts">
  const testText = '테스트';
  const arrayTest = ['1', 'ddd'];
</script>

<template>
  <div class="about">
    <h1>This is an about page</h1>
  </div>
  <div>
    <p>{{ testText }}</p>
    <br />
    <p v-for="item in arrayTest" :key="item" class="array">{{ item }}</p>
  </div>
</template>

<style>
  @media (min-width: 1024px) {
    .about {
      min-height: 100vh;
      display: flex;
      align-items: center;
    }
  }
  .array {
    border: 1px solid;
    margin-right: 4px;
  }
</style>
