<template>
  <div class="order-layout">
    <div class="order-container">

      
      <div class="order-content">
        <div class="order-tabs">
          <div 
            class="tab-item" 
            v-for="tab in tabs" 
            :key="tab.key"
            :class="{ active: activeTab === tab.key }"
            @click="activeTab = tab.key"
          >
            {{ tab.label }}
          </div>
        </div>
        
        <div class="order-list">
          <div class="empty-state" v-if="orderList.length === 0">
            <a-empty description="暂无订单" />
          </div>
          
          <div class="order-item" v-for="order in orderList" :key="order.id">
            <div class="order-header">
              <div class="order-number">订单号：{{ order.orderNumber }}</div>
              <div class="order-status" :class="`status-${order.status}`">{{ order.statusText }}</div>
            </div>
            
            <div class="order-products">
              <div class="product-item" v-for="product in order.products" :key="product.id">
                <div class="product-image">
                  <img :src="product.image" alt="商品图片" />
                </div>
                <div class="product-info">
                  <div class="product-name">{{ product.name }}</div>
                  <div class="product-spec">{{ product.spec }}</div>
                  <div class="product-price">
                    <span class="currency">￥</span>
                    <span class="price">{{ product.price }}</span>
                    <span class="quantity">x{{ product.quantity }}</span>
                  </div>
                </div>
              </div>
            </div>
            
            <div class="order-footer">
              <div class="order-time">{{ order.time }}</div>
              <div class="order-total">
                共{{ order.totalQuantity }}件商品，合计：
                <span class="total-price">
                  <span class="currency">￥</span>
                  <span class="price">{{ order.totalPrice }}</span>
                </span>
              </div>
              <div class="order-actions">
                <a-button 
                  v-if="order.status === 'pending'" 
                  type="text" 
                  @click="handleCancelOrder(order)"
                  class="action-btn"
                >
                  取消订单
                </a-button>
                <a-button 
                  v-if="order.status === 'pending'" 
                  type="primary" 
                  @click="handlePayOrder(order)"
                  class="action-btn"
                >
                  立即支付
                </a-button>
                <a-button 
                  v-if="order.status === 'shipped'" 
                  type="primary" 
                  @click="handleConfirmReceipt(order)"
                  class="action-btn"
                >
                  确认收货
                </a-button>
                <a-button 
                  v-if="order.status === 'completed'" 
                  type="text" 
                  @click="handleDeleteOrder(order)"
                  class="action-btn"
                >
                  删除订单
                </a-button>
              </div>
            </div>
          </div>
        </div>
        
        <!-- 分页 -->
        <div class="pagination" v-if="orderList.length > 0">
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
</template>

<script setup>
import { ref, computed } from 'vue'
import { message } from 'ant-design-vue'

// 当前激活的标签
const activeTab = ref('all')

// 标签列表
const tabs = [
  { key: 'all', label: '全部订单' },
  { key: 'pending', label: '待付款' },
  { key: 'paid', label: '待发货' },
  { key: 'shipped', label: '待收货' },
  { key: 'completed', label: '已完成' }
]

// 当前页码
const currentPage = ref(1)
// 每页数量
const pageSize = ref(10)
// 总数量
const total = ref(2)

// 订单列表
const orderList = ref([
  {
    id: 1,
    orderNumber: '202310151234567890',
    status: 'shipped',
    statusText: '待收货',
    time: '2023-10-15 14:30',
    products: [
      {
        id: 1,
        name: '故宫博物院文创产品 - 瑞兽系列书签',
        spec: '青铜色 / 单件装',
        price: 68.00,
        quantity: 1,
        image: 'https://picsum.photos/seed/product1/100/100.jpg'
      }
    ],
    totalQuantity: 1,
    totalPrice: 68.00
  },
  {
    id: 2,
    orderNumber: '202310101234567890',
    status: 'completed',
    statusText: '已完成',
    time: '2023-10-10 09:15',
    products: [
      {
        id: 2,
        name: '国家博物馆文创产品 - 青铜器系列茶具套装',
        spec: '六件套 / 礼盒装',
        price: 299.00,
        quantity: 1,
        image: 'https://picsum.photos/seed/product2/100/100.jpg'
      },
      {
        id: 3,
        name: '故宫博物院文创产品 - 瑞兽系列书签',
        spec: '青铜色 / 单件装',
        price: 68.00,
        quantity: 2,
        image: 'https://picsum.photos/seed/product1/100/100.jpg'
      }
    ],
    totalQuantity: 3,
    totalPrice: 435.00
  }
])

// 根据当前标签筛选订单
const filteredOrders = computed(() => {
  if (activeTab.value === 'all') {
    return orderList.value
  }
  return orderList.value.filter(order => order.status === activeTab.value)
})

// 取消订单
const handleCancelOrder = (order) => {
  message.success('订单已取消')
}

// 支付订单
const handlePayOrder = (order) => {
  message.info('跳转到支付页面')
}

// 确认收货
const handleConfirmReceipt = (order) => {
  message.success('已确认收货')
  order.status = 'completed'
  order.statusText = '已完成'
}

// 删除订单
const handleDeleteOrder = (order) => {
  message.success('订单已删除')
  const index = orderList.value.findIndex(item => item.id === order.id)
  if (index !== -1) {
    orderList.value.splice(index, 1)
    total.value = orderList.value.length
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
.order-layout {
  width: 100%;

  box-sizing: border-box;
  
  .order-container {
    background-color: #fff;
    border-radius: 18px;
    overflow: hidden;

    
    .order-content {
      padding: 15px 30px;      
      .order-tabs {
        display: flex;
        margin-bottom: 30px;
        border-bottom: 1px solid #e8e8ed;
        
        .tab-item {
          padding: 12px 16px;
          margin-right: 8px;
          font-size: 15px;
          color: #1d1d1f;
          cursor: pointer;
          transition: all 0.3s ease;
          position: relative;
          
          &.active {
            color: #c82a14;
            font-weight: 500;
          }
          
          &.active::after {
            content: '';
            position: absolute;
            bottom: -1px;
            left: 0;
            right: 0;
            height: 2px;
            background-color: #c82a14;
          }
          
          &:hover {
            color: #c82a14;
          }
        }
      }
      
      .order-list {
        .empty-state {
          display: flex;
          justify-content: center;
          align-items: center;
          padding: 80px 0;
          
          :deep(.ant-empty-description) {
            color: #86868b;
          }
        }
        
        .order-item {
          border-radius: 12px;
          border: 1px solid #e8e8ed;
          margin-bottom: 20px;
          overflow: hidden;
          transition: all 0.3s ease;
          
          &:hover {
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.05);
          }
          
          .order-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 16px;
            background-color: #f9f9f9;
            border-bottom: 1px solid #e8e8ed;
            
            .order-number {
              font-size: 14px;
              color: #1d1d1f;
            }
            
            .order-status {
              font-size: 14px;
              font-weight: 500;
              
              &.status-pending {
                color: #f03a17;
              }
              
              &.status-paid {
                color: #0071e3;
              }
              
              &.status-shipped {
                color: #0071e3;
              }
              
              &.status-completed {
                color: #34c759;
              }
            }
          }
          
          .order-products {
            .product-item {
              display: flex;
              padding: 16px;
              border-bottom: 1px solid #f5f5f7;
              
              &:last-child {
                border-bottom: none;
              }
              
              .product-image {
                width: 80px;
                height: 80px;
                border-radius: 8px;
                overflow: hidden;
                margin-right: 16px;
                
                img {
                  width: 100%;
                  height: 100%;
                  object-fit: cover;
                }
              }
              
              .product-info {
                flex: 1;
                
                .product-name {
                  font-size: 14px;
                  color: #1d1d1f;
                  margin-bottom: 8px;
                  line-height: 1.4;
                }
                
                .product-spec {
                  font-size: 12px;
                  color: #86868b;
                  margin-bottom: 8px;
                }
                
                .product-price {
                  font-size: 14px;
                  color: #1d1d1f;
                  
                  .currency {
                    font-size: 12px;
                    margin-right: 2px;
                  }
                  
                  .price {
                    font-weight: 500;
                  }
                  
                  .quantity {
                    margin-left: 8px;
                    color: #86868b;
                  }
                }
              }
            }
          }
          
          .order-footer {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 16px;
            
            .order-time {
              font-size: 12px;
              color: #86868b;
            }
            
            .order-total {
              font-size: 14px;
              color: #1d1d1f;
              
              .total-price {
                color: #f03a17;
                font-weight: 600;
                margin-left: 4px;
                
                .currency {
                  font-size: 12px;
                  margin-right: 2px;
                }
              }
            }
            
            .order-actions {
              .action-btn {
                padding: 6px 16px;
                border-radius: 980px;
                font-size: 13px;
                margin-left: 10px;
                transition: all 0.3s ease;
                
                &:hover {
                  transform: translateY(-1px);
                }
              }
            }
          }
        }
      }
      
      .pagination {
        display: flex;
        justify-content: center;
        margin-top: 30px;
        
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
}
</style>
