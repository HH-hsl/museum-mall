<template>
  <div class="safe-layout">
    <div class="address-container">
      <div class="address-content">
        <!-- 地址表单 -->
        <AddressForm 
          v-model="addressForm" 
          :is-edit="isEdit"
          @save="handleSaveAddress"
          @cancel="handleCancelAddress"
        />
        
        <!-- 地址列表 -->
        <div class="address-list-section">
          <div class="section-title">我的地址</div>
          <div class="address-list">
            <AddressItem 
              v-for="item in sortedAddressList" 
              :key="item.id" 
              :address="item"
              @edit="handleEditAddress"
              @delete="handleDeleteAddress"
              @setDefault="handleSetDefaultAddress"
            />
          </div>
          
          <!-- 分页 -->
          <div class="pagination">
            <div class="pagination-info">共 {{ total }} 条地址</div>
            <a-pagination
              v-model:current="currentPage"
              v-model:page-size="pageSize"
              :total="total"
              :show-total="false"
              :show-size-changer="false"
              @change="handlePageChange"
            />
          </div>
        </div>
      </div>
    </div>
  </div>
</template>


<script setup>
import { ref, computed, reactive } from 'vue'
import { message, Modal } from 'ant-design-vue'
import AddressForm from '@/views/Front/UserInfo/components/address-form.vue'
import AddressItem from '@/views/Front/UserInfo/components/address-item.vue'

// 地址表单数据
const addressForm = reactive({
  name: '',
  phone: '',
  address: '',
  isDefault: false
})

// 是否为编辑模式
const isEdit = ref(false)

// 地址列表数据
const addressList = ref([
  {
    id: 1,
    name: '张三',
    phone: '138****8888',
    address: '北京市朝阳区建国路88号',
    isDefault: true
  },
  {
    id: 2,
    name: '李四',
    phone: '139****9999',
    address: '上海市浦东新区陆家嘴环路1000号',
    isDefault: false
  },
  {
    id: 3,
    name: '王五',
    phone: '137****7777',
    address: '广州市天河区珠江新城华夏路10号',
    isDefault: false
  }
])

// 分页数据
const currentPage = ref(1)
const pageSize = ref(5)
const total = computed(() => addressList.value.length)

// 排序后的地址列表，默认地址排在第一位
const sortedAddressList = computed(() => {
  const list = [...addressList.value]
  return list.sort((a, b) => {
    if (a.isDefault && !b.isDefault) return -1
    if (!a.isDefault && b.isDefault) return 1
    return 0
  })
})

// 保存地址
const handleSaveAddress = (formData) => {
  // 验证表单
  if (!formData.name) {
    message.warning('请输入收货人姓名')
    return
  }
  
  if (!formData.phone) {
    message.warning('请输入联系方式')
    return
  }
  
  if (!formData.address) {
    message.warning('请输入详细地址')
    return
  }
  
  if (isEdit.value) {
    // 编辑模式：更新地址
    const index = addressList.value.findIndex(address => address.id === addressForm.id)
    if (index !== -1) {
      // 如果设置为默认地址，先将其他地址的isDefault设为false
      if (formData.isDefault) {
        addressList.value.forEach(address => {
          address.isDefault = false
        })
      }
      
      // 更新地址
      addressList.value[index] = {
        ...addressList.value[index],
        ...formData
      }
      
      message.success('地址更新成功')
    }
  } else {
    // 新增模式：添加地址
    const newAddress = {
      id: Date.now(),
      name: formData.name,
      phone: formData.phone,
      address: formData.address,
      isDefault: formData.isDefault
    }
    
    // 如果设置为默认地址，先将其他地址的isDefault设为false
    if (formData.isDefault) {
      addressList.value.forEach(address => {
        address.isDefault = false
      })
    }
    
    // 添加到地址列表
    addressList.value.unshift(newAddress)
    
    message.success('地址添加成功')
  }
  
  // 重置表单和编辑状态
  handleCancelAddress()
}

// 清空表单
const handleCancelAddress = () => {
  addressForm.name = ''
  addressForm.phone = ''
  addressForm.address = ''
  addressForm.isDefault = false
  isEdit.value = false
}

// 编辑地址
const handleEditAddress = (item) => {
  // 设置表单数据
  addressForm.id = item.id
  addressForm.name = item.name
  addressForm.phone = item.phone
  addressForm.address = item.address
  addressForm.isDefault = item.isDefault
  
  // 设置为编辑模式
  isEdit.value = true
  
  // 滚动到表单区域
  document.querySelector('.address-form-section').scrollIntoView({ behavior: 'smooth' })
}

// 删除地址
const handleDeleteAddress = (item) => {
  Modal.confirm({
    title: '删除确认',
    content: '确定要删除这个地址吗？',
    okText: '确定',
    cancelText: '取消',
    okType: 'danger',
    onOk() {
      // 从列表中删除
      const index = addressList.value.findIndex(address => address.id === item.id)
      if (index !== -1) {
        addressList.value.splice(index, 1)
        
        // 如果删除的是默认地址，清空表单
        if (item.isDefault) {
          handleCancelAddress()
        }
        
        message.success('地址删除成功')
      }
    }
  })
}

// 设置默认地址
const handleSetDefaultAddress = (item) => {
  // 将所有地址的isDefault设为false
  addressList.value.forEach(address => {
    address.isDefault = false
  })
  
  // 将选中的地址设为默认
  const index = addressList.value.findIndex(address => address.id === item.id)
  if (index !== -1) {
    addressList.value[index].isDefault = true
    message.success('已设置为默认地址')
  }
}

// 页码变化
const handlePageChange = (page) => {
  currentPage.value = page
  // 这里可以添加加载对应页码数据的逻辑
  console.log('切换到第', page, '页')
}
</script>

<style lang="scss" scoped>
.safe-layout {
  width: 100%;
  box-sizing: border-box;
}

.address-container {
  background-color: #fff;
  border-radius: 18px;
  overflow: hidden;
  
  .address-content {
    .address-list-section {
      padding: 30px;
      
      .section-title {
        font-size: 17px;
        font-weight: 600;
        color: #1d1d1f;
        margin-bottom: 20px;
      }
      
      .address-list {
        margin-bottom: 20px;
      }
      
      .pagination {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-top: 30px;
        
        .pagination-info {
          font-size: 14px;
          color: #86868b;
        }
        
        :deep(.ant-pagination) {
          .ant-pagination-item {
            border-radius: 50%;
            
            &.ant-pagination-item-active {
              background-color: #0071e3;
              border-color: #0071e3;
              
              a {
                color: #fff;
              }
            }
          }
          
          .ant-pagination-prev, .ant-pagination-next {
            .ant-pagination-item-link {
              border-radius: 50%;
            }
          }
        }
      }
    }
  }
}
</style>
