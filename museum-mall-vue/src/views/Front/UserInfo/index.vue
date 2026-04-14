<template>
    <div class="userinfo-layout container  ">
        <div class="aside-nav fff-5">
            
                <div class="info-avator">
                    <img src="../../../assets//imgs//00.jpg" alt="头像">
                </div>
            
            <UserAside ></UserAside>
        </div>

        <div class="userinfo-content ">
            <div class="breakcrumb">
                <a-breadcrumb>
                    <a-breadcrumb-item href="">
                        <HomeOutlined />
                    </a-breadcrumb-item>
                    <a-breadcrumb-item href="">
                        <UserOutlined />
                        <span>个人中心</span>
                    </a-breadcrumb-item>
                    <a-breadcrumb-item>{{ currentBreadcrumb }}</a-breadcrumb-item>
                </a-breadcrumb>
            </div>
            <div class="box fff-5">
                <router-view></router-view>
            </div>
        </div>
    </div>
</template>

<script setup>
import { computed } from 'vue';
import { useRoute } from 'vue-router';
import { HomeOutlined ,UserOutlined} from '@ant-design/icons-vue';
import UserAside from '@/components/user-aside.vue';


const route = useRoute();

// 根据当前路由动态设置面包屑
const currentBreadcrumb = computed(() => {
  const breadcrumbMap = {
    'profile': '个人资料',
    'address': '收货地址',
    'orders': '我的订单',
    'favorites': '收藏夹',
    'messages': '消息中心',
    'settings': '系统设置',
    'ai-assistant': 'AI客服'
  };
  return breadcrumbMap[route.path.split('/').pop()] || '个人资料';
});
</script>

<style lang="scss" scoped>
.userinfo-layout {
    margin-top: 20px;
    display: flex;
    gap: 20px;
    flex-shrink: none;
    padding: 0;
    border-radius: 10px;
    overflow: hidden;
     position: relative;

    .aside-nav {
        flex: 2;
        // width: 200px;
        height:700px;
        position: sticky;
        // top: 20px;
        height: fit-content;
        
            .info-avator{
                width: 100%;
                height: 80px;
                margin-top: 10px;
                display: flex;
                justify-content: center;
                align-items: center;
                // border-bottom: 1px solid #dbdbdb;
                
                img{
                    width: 80px;
                    height: 80px;
                    border-radius: 50%;
                }
            }

           
    }

    .userinfo-content {
        flex: 7;
        display: flex;
        flex-direction: column;

        .breakcrumb {
            padding: 10px;
        }

        .box {
            flex: 1;
            padding: 10px;
        }
    }


}

</style>