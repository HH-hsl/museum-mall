<template>
  <div class="user-aside">
    <a-menu
      v-model:selectedKeys="selectedKeys"
      mode="inline"
      class="aside-menu"
      @click="handleMenuClick"
    >
      <a-menu-item key="profile">
        <template #icon>
          <UserOutlined />
        </template>
        账号信息
      </a-menu-item>
      <a-menu-item key="address">
        <template #icon>
          <EnvironmentOutlined />
        </template>
        收货地址
      </a-menu-item>
      <a-menu-item key="orders">
        <template #icon>
          <ShoppingCartOutlined />
        </template>
        我的订单
      </a-menu-item>
      <a-menu-item key="favorites">
        <template #icon>
          <HeartOutlined />
        </template>
        收藏夹
      </a-menu-item>
      <a-menu-item key="messages">
        <template #icon>
          <MessageOutlined />
        </template>
        消息中心
      </a-menu-item>
      <a-menu-item key="settings">
        <template #icon>
          <SettingOutlined />
        </template>
        系统设置
      </a-menu-item>
      <a-menu-item key="ai-assistant">
        <template #icon>
          <RobotOutlined />
        </template>
        AI客服
      </a-menu-item>
    </a-menu>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import { useRouter } from 'vue-router';
import {
  UserOutlined,
  EnvironmentOutlined,
  ShoppingCartOutlined,
  HeartOutlined,
  MessageOutlined,
  SettingOutlined,
  RobotOutlined
} from '@ant-design/icons-vue';

const router = useRouter();
const selectedKeys = ref(['profile']);

const handleMenuClick = ({ key }) => {
  selectedKeys.value = [key];
  router.push(`/front/userInfo/${key}`);
};
</script>

<style lang="scss" scoped>
.user-aside {
//   height: 100%;
  background: #fff;
  border-radius: 4px;
        padding: 10px;

  
  .aside-menu {
    border-right: none;
    
    :deep(.ant-menu-item) {
      margin: 4px 8px;
      border-radius: 4px;
      height: 44px;
      line-height: 44px;
      
      &:hover {
        background-color: #f5f5f5;
      }
      
      &.ant-menu-item-selected {
        background-color: #c82a14;
        color: #fff;
      }
    }
  }
}


</style>
