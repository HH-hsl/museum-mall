<template>
    <div class="card-layout container fff-5">
        <div class="card-header">
            <div class="card-header-seac">
                <h2>{{ title }}</h2>
                <span class="card-header-desc">{{ description }}</span>
            </div>
            <div class="card-header-more">
                <p >
                    <a-button type="link" @click="handleMore">查询更多</a-button>
                    <RightOutlined style="color: #999;font-size: 16px;"/>
                </p>
            </div>
        </div>

        <div class="card-content">
            <a-card hoverable  style="width: 220px" 
                v-for="(item, index) in products" 
                :key="item.id || index"
                @click="handleCardClick(item)"
            >
                <template #cover>
                    <img alt="图片出错 " :src="item.img"  />
                </template>
                <a-card-meta :title="item.productName">
                    <template #description>￥ {{ item.price }}</template>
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

const emit = defineEmits(['more','cardClick']);

const handleMore = () => {
    emit('more');
};

const handleCardClick = (item) => {
    emit('cardClick', item);
};
</script>


<style lang="scss" scoped>
.card-layout{
    width: 100%;
    height: 400px;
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
                color: transparent;
                background: linear-gradient(to right, #ffb84f, #d73927);
                -webkit-background-clip: text;
                background-clip: text;;
            }
            .card-header-desc{
                line-height: 48px;
                color: #999;
                text-align: center;
            }
          
        }
        .card-header-more{
            color: #666;
            text-align: center;
            display: flex;
            align-items: center;
            justify-content: center;

            :deep(.ant-btn){
                padding: 2px 5px ;

            }

            :deep(.ant-btn-link){
                color: #666;
            }

            :deep(.ant-btn-link:not(:disabled):hover){
                color: #999;
            }

            
        }

    }

    .card-content{
        display: flex;
        justify-content: space-around;
        gap: 20px;

        :deep(.ant-card-meta-description){
            color: rgb(255 0 0);
            font-size: 18px;
            font-weight: 600;
        }
    }
    
}
</style>

