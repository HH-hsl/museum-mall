<template>
  <div class="profile-layout">
    <a-tabs v-model:activeKey="activeKey" type="card">
      <a-tab-pane key="1" tab="账号信息">
        <AccountInfo />
      </a-tab-pane>
      <a-tab-pane key="2" tab="账号安全">
        <AccountSafe />
      </a-tab-pane>
      <a-tab-pane key="3" tab="安全设置">
        <AccountSet />
      </a-tab-pane>
    </a-tabs>
  </div>
</template>

<script setup>
import { ref } from 'vue';
import AccountInfo from './components/account-info.vue';
import AccountSafe from './components/account-safe.vue';
import AccountSet from './components/account-set.vue';

const activeKey = ref('1');
</script>

<style lang="scss" scoped>
.profile-layout {
  width: 100%;
}
</style>