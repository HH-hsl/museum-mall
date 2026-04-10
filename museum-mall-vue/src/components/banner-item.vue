<template>
    <div class="banner-layout container">
        <a-carousel arrows>
            <template #prevArrow>
                <div class="custom-slick-arrow" style="left: 10px; z-index: 1">
                    <left-circle-outlined />
                </div>
            </template>
            <template #nextArrow>
                <div class="custom-slick-arrow" style="right: 10px">
                    <right-circle-outlined />
                </div>
            </template>
                <div class="item">
                    <h3>1</h3>
                </div>
                 <div class="item">
                    <h3>2</h3>
                </div>
                 <div class="item">
                    <h3>3</h3>
                </div>
                 <div class="item">
                    <h3>4</h3>
                </div>
         
        </a-carousel>
    </div>
</template>

<script setup>
import { LeftCircleOutlined, RightCircleOutlined } from '@ant-design/icons-vue';

</script>

<style lang="scss" scoped>
.banner-layout {
    width: 100%;
    .item{
        text-align: center;
        h3{
            color: #666;
        }
  
    }

}
    :deep(.slick-slide) {
        text-align: center;
        height: 500px;
        line-height: 500px;
        background: rgb(255, 224, 224);
        overflow: hidden;
    }
    :deep(.slick-arrow.custom-slick-arrow) {
        width: 25px;
        height: 25px;
        font-size: 25px;
        color: #fff;
        // background-color: rgba(31, 45, 61, 0.11);
        transition: ease all 0.3s;
        opacity: 0.3;
        z-index: 1;
    }

    :deep(.slick-arrow.custom-slick-arrow:before) {
        display: none;
    }

    :deep(.slick-arrow.custom-slick-arrow:hover) {
        color: #fff;
        opacity: 0.5;
    }

    :deep(.slick-slide h3) {
        color: #fff;
    }
</style>