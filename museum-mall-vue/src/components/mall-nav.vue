<template>
    <div class="nav-layout">
        <div class="nav-name">
            <img src="../assets/imgs/博物馆文创产品黑底发.png" alt="">
            <span class="nav-name-title">MuseumMall</span>
        </div>

        <div class="nav-box">
            <a-menu v-model:selectedKeys="current" mode="horizontal" :items="items" 
            @click="handleMenuClick"/>
        </div>

        <div class="nav-notice">
            <div v-if="true" class="nav-user">
                <a-dropdown>
                    <div class="user-info">
                        <a-avatar size="32" :src="avatarImage" />
                        <span class="user-name">username</span>
                    </div>
                    <template #overlay>
                        <a-menu @click="handleUserMenuClick">
                            <a-menu-item key="profile">个人资料</a-menu-item>
                            <a-menu-item key="orders">我的订单</a-menu-item>
                            <a-menu-item key="favorites">我的收藏</a-menu-item>
                            <a-menu-divider />
                            <a-menu-item key="logout">退出登录</a-menu-item>
                        </a-menu>
                    </template>
                </a-dropdown>
            </div>

            <div v-else class="nav-login">
                <a-button @click="handleLogin">登录</a-button>
            </div>

            <div class="nav-set">
                <a-button type="text" @click="handleSettings">
                    <template #icon>
                        <SettingOutlined />
                    </template>
                </a-button>
            </div>
        </div>
    </div>
</template>

<script setup>
import { h, ref,watch} from 'vue';
import { useRouter } from 'vue-router';
import { HomeOutlined, ShoppingOutlined, BankOutlined, UserOutlined, ShoppingCartOutlined, SettingOutlined } from '@ant-design/icons-vue';
import avatarImage from '@/assets/imgs/头像.png';


const router = useRouter();
const current = ref(['home']);

// 定义菜单项
const items = [
    {
        key: 'home',
        label: '首页',
        title: '首页',
        icon: () => h(HomeOutlined)
    },
    {
        key: 'products',
        label: '商品',
        icon: () => h(ShoppingOutlined)
    },
    {
        key: 'museums',
        label: '博物馆',
        icon: () => h(BankOutlined)
    },
    {
        key: 'cart',
        label: '购物车',
        icon: () => h(ShoppingCartOutlined)
    },
    {
        key: 'user',
        label: '个人中心',
        icon: () => h(UserOutlined)
    }
];
const handleUserMenuClick = ({ key }) => {
    // 根据菜单项进行路由跳转
    const routeMap = {
        profile: '/front/userInfo/profile',
        orders: '/front/userInfo/orders',
        favorites: '/front/userInfo/favorites',
        logout: '/front/login'
    };
    
    if (routeMap[key]) {
        if (key === 'logout') {
            // 处理退出登录逻辑
            console.log('退出登录');
            // 这里可以添加清除用户信息的逻辑
            // localStorage.removeItem('userInfo');
            // 然后跳转到登录页
            router.push(routeMap[key]);
        } else {
            router.push(routeMap[key]);
        }
    }
};

// 处理设置按钮点击
const handleSettings = () => {
    router.push('/front/userInfo/settings');
};


// 菜单点击事件处理
const handleMenuClick = ({ key }) => {
    current.value = [key];
    
    // 根据菜单项进行路由跳转
    const routeMap = {
        home: '/front/userHome',
        products: '/front/userProduct',
        museums: '/front/userMuse',
        cart: '/front/userCart',
        user: '/front/userInfo'
    };
    
    if (routeMap[key]) {
        router.push(routeMap[key]);
    }
};

// 监听路由变化，更新当前选中的菜单项
watch(() => router.currentRoute.value.path, (newPath) => {
    const pathToKeyMap = {
        '/front/userHome': 'home',
        '/front/userProduct': 'products',
        '/front/userMuse': 'museums',
        '/front/userCart': 'cart',
        '/front/userCenter': 'user'
    };
    
    if (pathToKeyMap[newPath]) {
        current.value = [pathToKeyMap[newPath]];
    }
}, { immediate: true });

</script>

<style scoped lang="scss">
.nav-layout {
    height: 64px;
    background-color: #fff;
    box-shadow: 0 2px 8px rgba(141, 141, 141, 0.1);
    position: sticky;
    top: 0;
    z-index: 100;
    padding: 0 20px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    


    .nav-name {
        height: 35px;
        display: flex;
        align-items: center;

        img {
            background-color: #fff;
            height: 100%;
            margin-right: 10px;
        }

        .nav-name-title {
            text-align: center;
            font-weight: 600;
            font-size: 18px;
            line-height: 1;
            background: linear-gradient(to right, #d4af37, #b22222);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }
    }

    .nav-box {
        display: flex;
        justify-content: center;
        align-items: center;
        flex: 1;

        :deep(.ant-menu-horizontal) {
            border-bottom: none;
            line-height: 64px;
        }
    }

    .nav-notice {
        display: flex;
        align-items: center;
        gap: 16px;

        .nav-user {
            .user-info {
                display: flex;
                align-items: center;
                cursor: pointer;
                padding: 4px 8px;
                border-radius: 4px;
                transition: background-color 0.3s;

                &:hover {
                    background-color: rgba(0, 0, 0, 0.025);
                }

                .user-name {
                    margin-left: 8px;
                    font-size: 14px;
                }
            }
        }

    }

    .nav-login {
        .ant-btn {
            height: 32px;
            padding: 0 20px;
            font-size: 14px;
            border-radius: 4px;

             &:hover {
                color: #ff9797;
                border-color: #ff9797;
            }
        }
    }

    .nav-set {
        .ant-btn {
            width: 32px;
            height: 32px;
            padding: 0;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 50%;
            transition: all 0.3s;

            &:hover {
                background-color: rgba(0, 0, 0, 0.025);
            }

        }

    }
}
</style>