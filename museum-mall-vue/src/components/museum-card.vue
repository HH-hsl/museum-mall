<template>
    <div class="card-layout container fff-5" :class="{ 'reverse-layout': isEven }">
        <div class="card-header">
            <div class="card-header-name">
                <a-button type="link">
                    <h2>xxxx博物馆</h2>
                </a-button>
            </div>
            <div class="card-header-more">
                <p >
                    <a-button type="link">查询更多</a-button>
                    <RightOutlined style="color: #999;font-size: 16px;"/>
                </p>
            </div>
        </div>

        <div class="card-content">
            <div class="content-left">
                <img src="../assets/imgs/bg6.jpg" alt="">
            </div>

            <div class="content-right">
                <a-card hoverable style="width: 180px" v-for="i in 8" :key="i">
                    <template #cover>
                        <img alt="图片出错" src="../assets/imgs/00.jpg" />
                    </template>
                    <a-card-meta title="这是很长很长的产品平常">
                        <template #description>￥ 90.99</template>
                    </a-card-meta>
                </a-card>
            </div>

        </div>
        
    </div>
</template>

<script setup >
import {RightOutlined} from '@ant-design/icons-vue';
import { computed } from 'vue';

const props = defineProps({
    index: {
        type: Number,
        default: 0
    }
});

// 判断是否为偶数项
const isEven = computed(() => {
    return props.index % 2 === 1;
});
</script>

<style lang="scss" scoped>
.card-layout {
    height: 620px;
    margin-top: 20px;
    padding: 15px ;

        // 偶数项样式，左右互换
    &.reverse-layout {
        .card-content {
            flex-direction: row-reverse;

            .content-left {
                margin-right: 0;
                margin-left: 15px;
            }
        }
    }

    .card-header{
        height: 50px;
        border-bottom: 1px solid #e0e0e0;
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 15px;

        .card-header-name{
            padding-left: 10px;
            height: 100%;
            h2{
                font-weight: 700;
                color: transparent;
                background: linear-gradient(to right, #ffd34f, #d73927);
                -webkit-background-clip: text;
                background-clip: text;
            }
            :deep(.ant-btn-link:not(:disabled):hover){
                color: transparent;
                background: linear-gradient(to right, #ff4f4f 60%, #eab224);
                -webkit-background-clip: text;
                background-clip: text;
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
        align-items: center;
        // gap:20px;
        height: 100%;
        height: calc(100% - 65px);

        .content-left{
            flex: 2;
            height: 100%;
            overflow: hidden;
            position: relative;
            margin-right: 15px;

            img {
                width: 100%;
                height: 100%;
                object-fit: cover;
                display: block;
            }
        }

        .content-right{
            display: flex;
            justify-content: space-between;
            flex: 4;
            flex-wrap: wrap;
            gap: 15px;
            // padding:0 2px;
            
            
            :deep(.ant-card-meta-description){
                    color: rgb(255 0 0);
                    font-size: 16px;
                    font-weight: 600;
            }

            :deep(.ant-card-body){
                padding: 10px;
            }
        }
    }


}
</style>