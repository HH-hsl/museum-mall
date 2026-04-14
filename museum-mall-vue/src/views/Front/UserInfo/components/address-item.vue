<template>
  <div class="address-item">
    <div class="address-info">
      <div class="address-header">
        <div class="receiver-name">{{ address.name }}</div>
        <div class="receiver-phone">{{ address.phone }}</div>
        <div class="default-tag" v-if="address.isDefault">默认</div>
      </div>
      <div class="address-detail">{{ address.address }}</div>
    </div>
    <div class="address-actions">
      <a-radio 
        v-model:checked="isDefault" 
        @change="handleSetDefault"
        class="default-radio"
      >
        设为默认
      </a-radio>
      <a-button type="text" @click="handleEdit" class="action-btn">
        <template #icon>
          <EditOutlined />
        </template>
        编辑
      </a-button>
      <a-button type="text" @click="handleDelete" class="action-btn">
        <template #icon>
          <DeleteOutlined />
        </template>
        删除
      </a-button>
    </div>
  </div>
</template>

<script setup>
import { ref, watch } from 'vue'
import { EditOutlined, DeleteOutlined } from '@ant-design/icons-vue'

const props = defineProps({
  address: {
    type: Object,
    required: true
  }
})

const emit = defineEmits(['edit', 'delete', 'setDefault'])

const isDefault = ref(props.address.isDefault)

// 监听props变化，更新isDefault
watch(() => props.address.isDefault, (newVal) => {
  isDefault.value = newVal
})

const handleEdit = () => {
  emit('edit', props.address)
}

const handleDelete = () => {
  emit('delete', props.address)
}

const handleSetDefault = () => {
  if (isDefault.value) {
    emit('setDefault', props.address)
  }
}
</script>

<style lang="scss" scoped>
.address-item {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  padding: 20px;
  border-radius: 12px;
  background-color: #f5f5f7;
  margin-bottom: 16px;
  transition: all 0.3s ease;
  
  &:hover {
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
  }
  
  .address-info {
    flex: 1;
    
    .address-header {
      display: flex;
      align-items: center;
      margin-bottom: 8px;
      
      .receiver-name {
        font-size: 15px;
        font-weight: 500;
        color: #1d1d1f;
        margin-right: 15px;
      }
      
      .receiver-phone {
        font-size: 14px;
        color: #86868b;
        margin-right: 15px;
      }
      
      .default-tag {
        padding: 2px 8px;
        background-color: #c82a14;
        color: #fff;
        font-size: 12px;
        border-radius: 4px;
      }
    }
    
    .address-detail {
      font-size: 14px;
      color: #1d1d1f;
      line-height: 1.5;
    }
  }
  
  .address-actions {
    display: flex;
    gap: 15px;
    align-items: center;
    
    .default-radio {
      color: #86868b;
      font-size: 14px;
      
      :deep(.ant-radio-checked .ant-radio-inner) {
        border-color: #c82a14;
        background-color: #c82a14;
      }
    }
    
    .action-btn {
      display: flex;
      align-items: center;
      gap: 5px;
      padding: 6px 12px;
      background-color: #fff;
      border-radius: 8px;
      cursor: pointer;
      font-size: 13px;
      color: #c82a14;
      transition: all 0.3s ease;
      
      &:hover {
        background-color: #e8e8ed;
      }
    }
  }
}
  :deep(.ant-pagination) {
    .ant-pagination-item {
      border-radius: 50%;
      
      &.ant-pagination-item-active {
        background-color: #c82a14;
        border-color: #c82a14;
        
        a {
          color: #fff;
        }
      }
    }

  }
</style>
