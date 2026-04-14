<template>
  <div class="favorites-container">
    <div class="favorites-header">
      <div class="header-title">我的收藏</div>
      <div class="header-actions">
        <a-button 
          type="text" 
          @click="toggleEditMode" 
          class="manage-btn"
        >
          <template #icon>
            <EditOutlined v-if="!isEditMode" />
            <CloseOutlined v-else />
          </template>
          {{ isEditMode ? '完成' : '管理' }}
        </a-button>
      </div>
    </div>
    
    <div class="favorites-content">
      <div v-if="favoritesList.length === 0" class="empty-state">
        <Empty description="暂无收藏商品" />
      </div>
      
      <div v-else class="product-list">
        <div 
          class="product-item" 
          v-for="item in favoritesList" 
          :key="item.id"
        >
          <div class="product-checkbox" v-if="isEditMode">
            <a-checkbox 
              v-model:checked="selectedProducts[item.id]"
              @change="handleProductSelect(item.id)"
            />
          </div>
          
          <div 
            class="product-card" 
            @click="!isEditMode && handleProductClick(item)"
          >
            <div class="product-image">
              <img :src="item.image" alt="商品图片" />
            </div>
            
            <div class="product-info">
              <div class="product-name">{{ item.name }}</div>
              <div class="product-price">
                <span class="currency">￥</span>
                <span class="price">{{ item.price }}</span>
              </div>
              
              <div class="product-actions" v-if="!isEditMode">
                <a-button 
                  type="text" 
                  size="small" 
                  @click.stop="handleRemoveFavorite(item)"
                  class="collect-btn"
                >
                  <template #icon>
                    <StarFilled />
                  </template>
                  已收藏
                </a-button>
              </div>
            </div>
          </div>
        </div>
      </div>
      
      <!-- 批量操作栏 -->
      <div class="batch-actions" v-if="isEditMode && selectedCount > 0">
        <div class="selected-info">已选择 {{ selectedCount }} 件商品</div>
        <a-button 
          type="primary" 
          danger 
          @click="handleBatchDelete"
          class="delete-btn"
        >
          删除选中
        </a-button>
      </div>
      
      <!-- 分页 -->
      <div class="pagination" v-if="total > 0">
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
</template>

<script setup>
import { ref, computed } from 'vue'
import { message, Empty } from 'ant-design-vue'
import { EditOutlined, CloseOutlined, StarFilled } from '@ant-design/icons-vue'

// 是否处于编辑模式
const isEditMode = ref(false)
// 选中的商品
const selectedProducts = ref({})
// 当前页码
const currentPage = ref(1)
// 每页数量
const pageSize = ref(8)
// 总数量
const total = ref(2)

// 静态收藏数据
const favoritesList = ref([
  {
    id: 1,
    name: '故宫博物院文创产品 - 瑞兽系列书签',
    price: 68.00,
    image: 'https://picsum.photos/seed/product1/300/300.jpg'
  },
  {
    id: 2,
    name: '国家博物馆文创产品 - 青铜器系列茶具套装',
    price: 299.00,
    image: 'https://picsum.photos/seed/product2/300/300.jpg'
  }
])

// 计算选中的商品数量
const selectedCount = computed(() => {
  return Object.values(selectedProducts.value).filter(Boolean).length
})

// 切换编辑模式
const toggleEditMode = () => {
  isEditMode.value = !isEditMode.value
  if (!isEditMode.value) {
    // 退出编辑模式时，清空选中状态
    selectedProducts.value = {}
  }
}

// 处理商品选择
const handleProductSelect = (productId) => {
  // 这里可以添加额外的逻辑，比如限制最多选择多少个商品
}

// 处理商品点击
const handleProductClick = (item) => {
  // 跳转到商品详情页
  console.log('跳转到商品详情页', item.id)
  // 实际项目中可以使用路由跳转
  // router.push(`/product/detail/${item.id}`)
}

// 处理取消收藏
const handleRemoveFavorite = (item) => {
  message.success('取消收藏成功')
  // 从列表中移除商品
  const index = favoritesList.value.findIndex(product => product.id === item.id)
  if (index !== -1) {
    favoritesList.value.splice(index, 1)
    total.value = favoritesList.value.length
  }
}

// 批量删除收藏
const handleBatchDelete = () => {
  const selectedIds = Object.keys(selectedProducts.value).filter(id => selectedProducts.value[id])
  
  if (selectedIds.length === 0) {
    message.warning('请选择要删除的商品')
    return
  }
  
  // 从列表中移除选中的商品
  favoritesList.value = favoritesList.value.filter(item => !selectedProducts.value[item.id])
  
  // 清空选中状态
  selectedProducts.value = {}
  
  // 更新总数
  total.value = favoritesList.value.length
  
  message.success('删除成功')
}

// 处理页码变化
const handlePageChange = (page) => {
  currentPage.value = page
  // 这里可以添加加载对应页码数据的逻辑
  console.log('切换到第', page, '页')
}
</script>

<style lang="scss" scoped>
.favorites-container {
  width: 100%;
  box-sizing: border-box;
  padding: 15px 30px;
  
  .favorites-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    margin-bottom: 15px;
      
    .header-title {
      font-size: 18px;
      font-weight: 600;
      color: #1d1d1f;
    }
    
    .header-actions {
      .manage-btn {
        display: flex;
        align-items: center;
        gap: 6px;
        padding: 8px 16px;
        border-radius: 980px;
        font-size: 14px;
        color: #c82a14;
        transition: all 0.3s ease;
        
        &:hover {
          background-color: rgba(200, 42, 20, 0.1);
        }
      }
    }
  }
  
  .favorites-content {
    border-radius: 18px;

    .empty-state {
      display: flex;
      justify-content: center;
      align-items: center;
      padding: 80px 0;
      
      :deep(.ant-empty-description) {
        color: #86868b;
      }
    }
    
    .product-list {
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      gap: 20px;
      margin-bottom: 15px;
      
      .product-item {
        position: relative;
        
        .product-checkbox {
          position: absolute;
          top: 10px;
          left: 10px;
          z-index: 2;
          
          :deep(.ant-checkbox-wrapper) {
            .ant-checkbox {
              .ant-checkbox-inner {
                width: 20px;
                height: 20px;
                border-radius: 50%;
                border-color: #d2d2d7;
                
                &::after {
                  width: 8px;
                  height: 8px;
                  border-radius: 50%;
                  background-color: #c82a14;
                  top: 50%;
                  left: 50%;
                  transform: translate(-50%, -50%);
                }
              }
              
              &.ant-checkbox-checked .ant-checkbox-inner {
                background-color: #c82a14;
                border-color: #c82a14;
              }
            }
          }
        }
        
        .product-card {
          border-radius: 12px;
          overflow: hidden;
          border: 1px solid #e8e8ed;
          transition: all 0.3s ease;
          cursor: pointer;
          
          &:hover {
            border-color: #d2d2d7;
          }
          
          .product-image {
            width: 100%;
            height: 150px;
            overflow: hidden;
            
            img {
              width: 100%;
              height: 100%;
              object-fit: cover;
              transition: transform 0.3s ease;
            }
          }
          
          .product-info {
            padding: 10px;
            
            .product-name {
              font-size: 14px;
              color: #1d1d1f;
              line-height: 1.4;
              height: 40px;
              overflow: hidden;
              display: -webkit-box;
              -webkit-line-clamp: 2;
              line-clamp: 2;
              -webkit-box-orient: vertical;
              margin-bottom: 10px;
            }
            
            .product-price {
              font-size: 18px;
              color: #c82a14;
              font-weight: 600;
              margin-bottom: 10px;
              
              .currency {
                font-size: 14px;
                margin-right: 2px;
              }
            }
            
            .product-actions {
              .collect-btn {
                width: 100%;
                display: flex;
                align-items: center;
                justify-content: center;
                gap: 4px;
                padding: 6px 0;
                border-radius: 6px;
                font-size: 12px;
                color: #86868b;
                transition: all 0.3s ease;
                
                &:hover {
                  color: #c82a14;
                  background-color: rgba(200, 42, 20, 0.05);
                }
              }
            }
          }
        }
      }
    }
    
    .batch-actions {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 16px;
      border-radius: 12px;
      background-color: #f5f5f7;
      margin-bottom: 15px;
      
      .selected-info {
        font-size: 14px;
        color: #1d1d1f;
      }
      
      .delete-btn {
        border-radius: 980px;
        font-size: 14px;
      }
    }
    
    .pagination {
      display: flex;
      justify-content: center;
      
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
        
        .ant-pagination-prev, .ant-pagination-next {
          .ant-pagination-item-link {
            border-radius: 50%;
          }
        }
      }
    }
  }
}
</style>
