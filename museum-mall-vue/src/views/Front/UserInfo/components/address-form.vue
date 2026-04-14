<template>
  <div class="address-form-section">
    <div class="section-title">{{ isEdit ? '编辑地址' : '添加新地址' }}</div>
    <div class="address-form">
      <div class="form-row">
        <div class="form-item">
          <div class="item-label">收货人</div>
          <div class="item-input">
            <a-input 
              v-model:value="formData.name" 
              placeholder="请输入收货人姓名"
              :bordered="false"
            />
          </div>
        </div>
        
        <div class="form-item">
          <div class="item-label">联系方式</div>
          <div class="item-input">
            <a-input 
              v-model:value="formData.phone" 
              placeholder="请输入联系方式"
              :bordered="false"
            />
          </div>
        </div>
      </div>
      
      <div class="form-item">
        <div class="item-label">详细地址</div>
        <div class="item-input">
          <a-textarea 
            v-model:value="formData.address" 
            placeholder="请输入详细地址" 
            :rows="3"
            :bordered="false"
          />
        </div>
      </div>
      
      <div class="form-item">
        <div class="item-label"></div>
        <div class="item-input">
          <a-checkbox v-model:checked="formData.isDefault">设为默认地址</a-checkbox>
        </div>
      </div>
      
      <div class="form-actions">
        <a-button type="primary" @click="handleSave" class="btn-save">保存地址</a-button>
        <a-button @click="handleCancel" class="btn-cancel">清空</a-button>
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive, watch } from 'vue'

const props = defineProps({
  modelValue: {
    type: Object,
    default: () => ({
      name: '',
      phone: '',
      address: '',
      isDefault: false
    })
  },
  isEdit: {
    type: Boolean,
    default: false
  }
})

const emit = defineEmits(['update:modelValue', 'save', 'cancel'])

const formData = reactive({
  name: '',
  phone: '',
  address: '',
  isDefault: false
})

// 监听props变化，更新formData
watch(() => props.modelValue, (newVal) => {
  if (newVal) {
    formData.name = newVal.name || ''
    formData.phone = newVal.phone || ''
    formData.address = newVal.address || ''
    formData.isDefault = newVal.isDefault || false
  }
}, { immediate: true, deep: true })

// 监听formData变化，通知父组件
watch(formData, (newVal) => {
  emit('update:modelValue', { ...newVal })
}, { deep: true })

const handleSave = () => {
  emit('save', { ...formData })
}

const handleCancel = () => {
  formData.name = ''
  formData.phone = ''
  formData.address = ''
  formData.isDefault = false
  emit('cancel')
}
</script>

<style lang="scss" scoped>
.address-form-section {
  padding: 10px 30px;
  border-bottom: 1px solid #e8e8ed;
  
  .section-title {
    font-size: 17px;
    font-weight: 600;
    color: #1d1d1f;
    margin-bottom: 15px;
  }
  
  .address-form {
    .form-row {
      display: flex;
      gap: 20px;
      
      .form-item {
        flex: 1;
      }
    }
    
    .form-item {
      display: flex;
      align-items: flex-start;
      margin-bottom: 20px;
      
      .item-label {
        width: 100px;
        color: #1d1d1f;
        font-size: 14px;
        text-align: right;
        margin-right: 20px;
        padding-top: 10px;
      }
      
      .item-input {
        flex: 1;
        
        :deep(.ant-input), :deep(.ant-input-textarea-show-count::after) {
          padding: 10px 14px;
          border: 1px solid #d2d2d7;
          border-radius: 8px;
          font-size: 14px;
          color: #1d1d1f;
          background-color: #fff;
          transition: all 0.3s ease;
          
          &:focus {
            border-color: #0071e3;
            box-shadow: 0 0 0 4px rgba(0, 113, 227, 0.15);
            outline: none;
          }
          
          &::placeholder {
            color: #86868b;
          }
        }
      }
    }
    
    .form-actions {
      margin: 10px 0;
      display: flex;
      justify-content: center;
      align-items: center;
      
      button {
        
        border-radius: 980px;
        cursor: pointer;
        font-size: 14px;
        margin-right: 15px;
        transition: all 0.3s ease;
        
      }
      
      .btn-save {
        background-color: #c82a14;
        color: #fff;
        border: none;
        
        &:hover {
          background-color: #0077ed;
        }
      }
      
      .btn-cancel {
        background-color: #f5f5f7;
        color: #1d1d1f;
        border: none;
        
        &:hover {
          background-color: #e8e8ed;
        }
      }
    }
  }
}
</style>
