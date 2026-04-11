<template>
  <div class="home-container">
    <!-- 轮播图 -->
    <Banner />
    <CardItem 
      title="热销文创产品" 
      description="精选最受欢迎的文创产品"
      :products="productList"
      @more="handleMore"
      @card-click="handleCardClick"
    />
    <CardItem 
      title="新品文创产品" 
      description="精选最新出的文创产品"
      :products="productList"
      @more="handleMore"
      @card-click="handleCardClick"
    />
    <MuseumCard 
      v-for="(museum, index) in museums" 
        :key="museum.id" 
        :index="index"
        />

    <FooterItem />
  </div>
</template>


<script setup>
import { reactive } from "vue";
import request from "@/utils/request.js";
import {ElMessage} from "element-plus";
import Banner from "@/components/banner-item.vue";
import CardItem from "@/components/card-item.vue";
import MuseumCard from "@/components/museum-card.vue";
import FooterItem from "@/components/footer-item.vue";

import { ref } from 'vue';
import img1 from '@/assets/imgs/00.jpg';

const productList = ref([
  {
    productId: 1,
    productName: '产品名称1000120260411',
    price: 90.99,
    img: img1
  },
  {
    productId: 2,
    productName: '产品名称200220260411',
    price: 120.50,
    img: img1
  },
  {
    productId: 3,
    productName: '产品名称3000320260411',
    price: 80.00,
    img: img1
  },
  {
    productId: 4,
    productName: '产品名称400420260411',
    price: 150.00,
    img: img1
  },
  {
    productId: 5,
    productName: '产品名称500520260411',
    price: 100.00,
    img: img1
  },

    // 更多产品...
]);

const museums = ref([
  { id: 1, name: '博物馆1' },
  { id: 2, name: '博物馆2' },
  // 更多博物馆...
]);

const handleMore = () => {
    // 处理查询更多逻辑
    console.log('查询更多');
};

const handleCardClick = (product) => {
  // 处理产品卡片点击逻辑
  console.log('点击产品:', product);
  // 可以跳转到产品详情页
  // router.push(`/front/productDetail?productId=${product.productId}`);
};
</script>

<style scoped lang="scss">

</style>
