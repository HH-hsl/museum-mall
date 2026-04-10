<template>
  <div class="front-layout">
    <MallNav />
    
    <router-view></router-view>

  </div>
  
</template>

<script setup>
import MallNav from '@/components/mall-nav.vue';


</script>

<style lang="scss" scoped>
  .front-layout{
    width: 100%;
    height: 100%;
    // background-color: #f5f5f5;
  }
</style>