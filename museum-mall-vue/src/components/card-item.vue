<template>
    <div class="card-layout container">
        <div class="card-header">
            <div class="card-header-seac">
                <h2>{{ title }}</h2>
                <span class="card-header-desc">{{ description }}</span>
            </div>
            <div class="card-header-more">
                <span @click="handleMore">
                    查询更多
                    <RightOutlined />
                </span>
            </div>
        </div>

        <div class="card-content">
            <a-card hoverable style="width: 220px" v-for="i in 5" :key="i">
                <template #cover>
                    <img alt="example" src="../assets/imgs/00.jpg" />
                </template>
                <a-card-meta title="这是很长很长的产品平常">
                    <template #description>￥ 90.99</template>
                </a-card-meta>
            </a-card>
        </div>
    </div>
</template>


<script setup>
import { defineProps, defineEmits } from 'vue';
import {RightOutlined} from '@ant-design/icons-vue';

const props = defineProps({
    title: {
        type: String,
        default: '标题'
    },
    description: {
        type: String,
        default: '这是简要描述'
    },
    products: {
        type: Array,
        default: () => []
    }
});

const emit = defineEmits(['more']);

const handleMore = () => {
    emit('more');
};
</script>


<style lang="scss" scoped>
.card-layout{
    width: 100%;
    height: 400px;
    background-color: #fff;
    border-radius: 5px;
    margin-top: 20px;
    padding: 20px;
    overflow: hidden;

    .card-header{
        display: flex;
        align-items: center;
        height:48px;
        .card-header-seac{
            flex: 1;
            display: flex;
            justify-content: start;
            align-items: center;
            text-align: center;
            gap: 20px;
            h2{
                font-weight: 700;
            }
            .card-header-desc{
                line-height: 48px;
                color: #999;
                text-align: center;
            }
          
        }
        .card-header-more{
            color: #666;
        }

    }

    .card-content{
        display: flex;
        justify-content: space-around;
        gap: 20px;
    }
    
}
</style>

