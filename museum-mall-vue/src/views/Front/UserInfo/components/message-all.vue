<template>
  <div class="message-all">
    <div class="message-list">
      <div 
        class="message-item" 
        v-for="item in messageList" 
        :key="item.id"
        @click="handleMessageClick(item)"
      >
        <div class="message-icon">
          <component :is="item.icon" />
        </div>
        <div class="message-content">
          <div class="message-header">
            <div class="message-title">{{ item.title }}</div>
            <div class="message-time">{{ item.time }}</div>
          </div>
          <div class="message-preview">{{ item.preview }}</div>
        </div>
        <div class="message-status" v-if="!item.read"></div>
      </div>
    </div>
    
    <!-- 消息详情模态框 -->
    <a-modal
      v-model:open="modalVisible"
      :title="selectedMessage.title"
      :footer="null"
      width="600px"
      centered
    >
      <div class="message-detail">
        <div class="detail-time">{{ selectedMessage.time }}</div>
        <div class="detail-content">{{ selectedMessage.content }}</div>
      </div>
    </a-modal>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { BellOutlined, ShoppingCartOutlined, EnvironmentOutlined } from '@ant-design/icons-vue'

const emit = defineEmits(['update-unread'])

const modalVisible = ref(false)
const selectedMessage = ref({})

const messageList = ref([
  {
    id: 1,
    title: '订单发货通知',
    preview: '您的订单已发货，请注意查收',
    content: '您的订单已发货，预计3-5天送达。物流公司：顺丰快递，运单号：SF1234567890。如有疑问，请联系客服。',
    time: '2023-10-15 14:30',
    read: false,
    icon: ShoppingCartOutlined
  },
  {
    id: 2,
    title: '系统维护通知',
    preview: '系统将于今晚进行维护，请提前做好准备',
    content: '尊敬的用户，我们将于今晚23:00-24:00进行系统维护，期间部分功能可能无法使用。请您提前保存好数据，给您带来的不便敬请谅解。',
    time: '2023-10-14 10:00',
    read: true,
    icon: BellOutlined
  },
  {
    id: 3,
    title: '包裹已签收',
    preview: '您的包裹已签收，请确认商品完好',
    content: '您的包裹已签收，签收人：本人。请您尽快检查商品是否完好，如有问题请在7天内联系客服处理。',
    time: '2023-10-10 09:15',
    read: false,
    icon: EnvironmentOutlined
  }
])

// 计算未读数量
const unreadCount = computed(() => {
  return messageList.value.filter(item => !item.read).length
})

// 更新未读数量
const updateUnreadCount = () => {
  emit('update-unread', unreadCount.value)
}

// 处理消息点击
const handleMessageClick = (item) => {
  selectedMessage.value = item
  modalVisible.value = true
  
  // 标记为已读
  if (!item.read) {
    item.read = true
    updateUnreadCount()
  }
}

// 全部已读
const markAllAsRead = () => {
  messageList.value.forEach(item => {
    item.read = true
  })
  updateUnreadCount()
}

// 组件挂载时更新未读数量
onMounted(() => {
  updateUnreadCount()
})

// 暴露方法给父组件
defineExpose({
  markAllAsRead
})
</script>

<style lang="scss" scoped>
.message-all {
  .message-list {
    .message-item {
      display: flex;
      align-items: center;
      padding: 16px;
      border-radius: 12px;
      background-color: #f5f5f7;
      margin-bottom: 12px;
      cursor: pointer;
      transition: all 0.3s ease;
      position: relative;
      
      &:hover {
        background-color: #e8e8ed;
      }
      
      .message-icon {
        width: 40px;
        height: 40px;
        border-radius: 50%;
        background-color: #fff;
        display: flex;
        align-items: center;
        justify-content: center;
        margin-right: 16px;
        font-size: 18px;
        color: #c82a14;
      }
      
      .message-content {
        flex: 1;
        
        .message-header {
          display: flex;
          justify-content: space-between;
          align-items: center;
          margin-bottom: 6px;
          
          .message-title {
            font-size: 15px;
            font-weight: 500;
            color: #1d1d1f;
          }
          
          .message-time {
            font-size: 12px;
            color: #86868b;
          }
        }
        
        .message-preview {
          font-size: 13px;
          color: #86868b;
          overflow: hidden;
          text-overflow: ellipsis;
          white-space: nowrap;
        }
      }
      
      .message-status {
        width: 8px;
        height: 8px;
        border-radius: 50%;
        background-color: #c82a14;
      }
    }
  }
  
  .message-detail {
    .detail-time {
      font-size: 12px;
      color: #86868b;
      margin-bottom: 16px;
    }
    
    .detail-content {
      font-size: 14px;
      color: #1d1d1f;
      line-height: 1.6;
    }
  }
}
</style>
