<template>
  <div class="message-layout">
    <div class="msg-header">
      <div class="header-actions">
        <a-tooltip title="全部已读">
          <a-button 
            type="text" 
            @click="markAllAsRead"
            class="read-all-btn"
          >
            <template #icon>
              <DeleteOutlined />
            </template>
          </a-button>
        </a-tooltip>
      </div>
      <a-tabs v-model:activeKey="activeKey" type="card">
        <a-tab-pane key="1" tab="全部消息">
          <MessageAll ref="messageAllRef" />
        </a-tab-pane>
      </a-tabs>
    </div>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { message } from 'ant-design-vue'
import { DeleteOutlined } from '@ant-design/icons-vue'
import MessageAll from '@/views/Front/UserInfo/components/message-all.vue'

const activeKey = ref('1')
const messageAllRef = ref(null)

// 全部已读
const markAllAsRead = () => {
  if (messageAllRef.value) {
    messageAllRef.value.markAllAsRead()
    message.success('已将所有消息标记为已读')
  }
}
</script>

<style lang="scss" scoped>
.message-layout {
  width: 100%;
  box-sizing: border-box;
  
  .msg-header {
    background-color: #fff;
    border-radius: 18px;
    overflow: hidden;
    position: relative;
    
    .header-actions {
      position: absolute;
      top: 5px;
      right: 40px;
      z-index: 10;
      
      .read-all-btn {
        display: flex;
        align-items: center;
        justify-content: center;
        width: 36px;
        height: 36px;
        border-radius: 50%;
        color: #1d1d1f;
        transition: all 0.3s ease;
        
        &:hover {
          background-color: #f5f5f7;
        }
      }
    }
    
    :deep(.ant-tabs) {
      .ant-tabs-nav {
        margin-bottom: 0;
        // padding: 20px 30px 0;
        
        .ant-tabs-tab {
          padding: 12px 16px;
          margin-right: 8px;
          border-radius: 8px 8px 0 0;
          font-size: 15px;
          color: #1d1d1f;
          
          &.ant-tabs-tab-active {
            background-color: #fff;
            color: #c82a14;
            font-weight: 500;
          }
        }
        
        .ant-tabs-ink-bar {
          background-color: #c82a14;
        }
      }
      
      .ant-tabs-content-holder {
        background-color: #fff;
        padding: 20px 30px;
        min-height: 400px;
      }
    }
  }
}
</style>
