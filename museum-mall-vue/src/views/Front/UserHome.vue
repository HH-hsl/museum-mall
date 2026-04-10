<template>
  <div class="home-container">
    <!-- 轮播图 -->
    <Banner />
    <CardItem 
           title="热销文创产品" 
        description="精选最受欢迎的文创产品"
        :products="productList"
        @more="handleMore"
    />
        <CardItem 
           title="热销文创产品" 
        description="精选最受欢迎的文创产品"
        :products="productList"
        @more="handleMore"
    />
  </div>
</template>


<script setup>
import { reactive } from "vue";
import request from "@/utils/request.js";
import {ElMessage} from "element-plus";
import Banner from "@/components/banner-item.vue";
import CardItem from "@/components/card-item.vue";

import { ref } from 'vue';

const productList = ref([
    {
        name: '产品名称1',
        price: 90.99,
        image: '图片URL1'
    },
    // 更多产品...
]);

const handleMore = () => {
    // 处理查询更多逻辑
    console.log('查询更多');
};

</script>

<style scoped lang="scss">

</style>
