<template>
  <div class="cart-container container">
    <!-- 购物车头部 -->
    <div class="cart-header">
      <div class="cart-title">
        <ShoppingCartOutlined class="cart-icon" />
        <span>我的购物车</span>
        <span class="cart-count">({{ totalQuantity }})</span>
      </div>
      <div class="cart-actions">
        <a-button v-if="!editMode" type="primary" danger @click="toggleEditMode" class="manage-cart-btn">
          <template #icon>
            <EditOutlined />
          </template>
          编辑
        </a-button>
        <a-button v-else type="primary" @click="toggleEditMode" class="manage-cart-btn">
          <template #icon>
            <CloseOutlined />
          </template>
          完成
        </a-button>
      </div>
    </div>

    <!-- 购物车内容 -->
    <div class="cart-content">
      <!-- 购物车列表 -->
      <div class="cart-list">
        <a-spin :spinning="loading" tip="加载中...">
          <a-table
            :row-selection="rowSelection"
            :columns="columns"
            :data-source="data.cartData"
            :pagination="false"
            :row-key="record => record.cartId"
            class="cart-table"
          >
            <template #bodyCell="{ column, record }">
              <template v-if="column.key === 'product'">
                <div class="product-info">
                  <img :src="record.imgUrl" :alt="record.productName" class="product-image" />
                  <div class="product-details">
                    <div class="product-name">{{ record.productName }}</div>
                    <div class="product-spec" v-if="record.spec">{{ record.spec }}</div>
                    <div class="product-tags" v-if="record.tags && record.tags.length > 0">
                      <a-tag v-for="(tag, index) in record.tags" :key="index" color="red">{{ tag }}</a-tag>
                    </div>
                  </div>
                </div>
              </template>
              <template v-else-if="column.key === 'price'">
                <div class="product-price">
                  <div class="price-current">¥{{ record.price }}</div>
                  <div class="price-original" v-if="record.originalPrice">¥{{ record.originalPrice }}</div>
                </div>
              </template>
              <template v-else-if="column.key === 'quantity'">
                <a-input-number
                  v-model:value="record.quantity"
                  :min="1"
                  :max="record.stock"
                  @change="(value) => updateQuantity(record.cartId, value)"
                  class="quantity-input"
                />
                <div class="stock-info" v-if="record.stock <= 5">仅剩{{ record.stock }}件</div>
              </template>
              <template v-else-if="column.key === 'total'">
                <div class="product-total">¥{{ (record.price * record.quantity).toFixed(2) }}</div>
              </template>
              <template v-else-if="column.key === 'action'">
                <div class="product-actions">
                  <a-button type="link" @click="moveToFavorites(record.cartId)">移入收藏夹</a-button>
                  <a-button type="link" danger @click="del(record.cartId)">删除</a-button>
                </div>
              </template>
            </template>
          </a-table>
          
          <!-- 空购物车状态 -->
          <a-empty v-if="!loading && data.cartData.length === 0" description="购物车是空的">
            <a-button type="primary" @click="$router.push('/front/home')">去逛逛</a-button>
          </a-empty>
        </a-spin>
        
        <!-- 批量操作栏 -->
        <div class="batch-actions" v-if="editMode && selectedCount > 0">
          <div class="batch-info">已选 {{ selectedCount }} 件商品</div>
          <div class="batch-buttons">
            <a-button type="link" @click="handleBatchMoveToFavorites">
              <template #icon>
                <HeartOutlined />
              </template>
              移入收藏夹
            </a-button>
            <a-button type="link" danger @click="handleBatchDelete">
              <template #icon>
                <DeleteOutlined />
              </template>
              删除
            </a-button>
          </div>
        </div>
      </div>

      <!-- 购物车底部结算栏 -->
      <div class="cart-footer" v-if="!editMode">
        <div class="footer-left">
          <a-checkbox
            v-model:checked="selectAll"
            :indeterminate="indeterminate"
            @change="handleSelectAll"
          >
            全选
          </a-checkbox>
          <span class="selected-count">已选 {{ selectedCount }} 件商品</span>
        </div>
        <div class="footer-right">
          <div class="total-price">
            <span class="price-label">合计：</span>
            <span class="price-value">¥{{ selectedTotalPrice }}</span>
          </div>
          <a-button type="primary" size="large" @click="showCheckoutModal = true" :disabled="selectedCount === 0">
            去结算
          </a-button>
        </div>
      </div>
    </div>

    <!-- 结算模态框 -->
    <a-modal
      v-model:open="showCheckoutModal"
      title="确认订单"
      width="700px"
      @ok="selectAccount"
      ok-text="提交订单"
      cancel-text="取消"
      class="checkout-modal-wrapper"
    >
      <div class="checkout-modal">
        <div class="checkout-section">
          <div class="section-title">
            <span class="title-icon">📍</span>
            <span>收货地址</span>
          </div>
          <a-select
            v-model:value="data.form.addressId"
            placeholder="请选择收货地址"
            style="width: 100%"
            size="large"
            class="address-select"
          >
            <a-select-option
              v-for="item in data.addressData"
              :key="item.addressId"
              :value="item.addressId"
            >
              <div class="address-option">
                <div class="address-info">
                  <span class="address-name">{{ item.name }}</span>
                  <span class="address-phone">{{ item.phone }}</span>
                </div>
                <div class="address-detail">{{ item.address }}</div>
              </div>
            </a-select-option>
          </a-select>
          <a-button type="link" @click="$router.push('/front/userInfo/address')" class="manage-address-btn">
            管理收货地址
          </a-button>
        </div>
        
        <div class="checkout-section">
          <div class="section-title">
            <span class="title-icon">📦</span>
            <span>订单商品</span>
          </div>
          <div class="order-products">
            <div v-for="item in selectedItems" :key="item.cartId" class="order-product">
              <div class="product-image-wrapper">
                <img :src="item.imgUrl" :alt="item.productName" class="order-product-image" />
              </div>
              <div class="order-product-info">
                <div class="order-product-name">{{ item.productName }}</div>
                <div class="order-product-spec" v-if="item.spec">{{ item.spec }}</div>
                <div class="order-product-price-quantity">
                  <span class="price">¥{{ item.price }}</span>
                  <span class="quantity">x {{ item.quantity }}</span>
                </div>
              </div>
              <div class="order-product-total">
                <div class="total-label">小计</div>
                <div class="total-value">¥{{ (item.price * item.quantity).toFixed(2) }}</div>
              </div>
            </div>
          </div>
        </div>
        
        <div class="checkout-section">
          <div class="section-title">
            <span class="title-icon">💰</span>
            <span>订单金额</span>
          </div>
          <div class="order-summary">
            <div class="summary-row">
              <span class="summary-label">商品总额</span>
              <span class="summary-value">¥{{ selectedTotalPrice }}</span>
            </div>
            <div class="summary-row">
              <span class="summary-label">运费</span>
              <span class="summary-value">¥0.00</span>
            </div>
            <div class="summary-row total">
              <span class="summary-label">应付总额</span>
              <span class="summary-value total-price">¥{{ selectedTotalPrice }}</span>
            </div>
          </div>
        </div>
      </div>
    </a-modal>
  </div>
</template>

<script setup>
import { reactive, computed, ref, onMounted } from 'vue';
import { useRouter } from 'vue-router';
import { message, Modal } from 'ant-design-vue';
import {
  ShoppingCartOutlined,
  EditOutlined,
  CloseOutlined,
  DeleteOutlined,
  HeartOutlined
} from '@ant-design/icons-vue';
import img from '@/assets/imgs/00.jpg';

const router = useRouter();
const loading = ref(false);
const showCheckoutModal = ref(false);
const editMode = ref(false);

// 静态购物车数据
const staticCartData = [
  {
    cartId: 1,
    productId: 1,
    productName: '故宫文创 - 瑞鹤图丝巾',
    spec: '红色 / 180cm×50cm',
    price: 168.00,
    originalPrice: 198.00,
    quantity: 1,
    stock: 10,
    imgUrl: img,
    tags: ['热销', '新品']
  },
    {
    cartId: 2,
    productId: 2,
    productName: '故宫文创 - 瑞鹤图丝巾',
    spec: '红色 / 180cm×50cm',
    price: 168.00,
    originalPrice: 198.00,
    quantity: 1,
    stock: 10,
    imgUrl: img,
    tags: ['热销']
  }
];

// 静态地址数据
const staticAddressData = [
  {
    addressId: 1,
    name: '张三',
    phone: '13800138000',
    address: '北京市东城区景山前街4号'
  }
];

const data = reactive({
  user: JSON.parse(sessionStorage.getItem('code_user') || '{}'),
  addressData: [],
  cartData: [],
  form: {
    addressId: null,
  },
  selectedRowKeys: [],
});

// 表格列定义
const columns = [
  {
    title: '商品信息',
    key: 'product',
    width: '40%',
  },
  {
    title: '单价',
    key: 'price',
    width: '15%',
  },
  {
    title: '数量',
    key: 'quantity',
    width: '20%',
  },
  {
    title: '小计',
    key: 'total',
    width: '15%',
  },
  {
    title: '操作',
    key: 'action',
    width: '10%',
  },
];

// 行选择配置
const rowSelection = computed(() => ({
  selectedRowKeys: data.selectedRowKeys,
  onChange: (selectedRowKeys, selectedRows) => {
    data.selectedRowKeys = selectedRowKeys;
  },
}));

// 全选状态
const selectAll = computed({
  get: () => data.selectedRowKeys.length === data.cartData.length && data.cartData.length > 0,
  set: (value) => {
    if (value) {
      data.selectedRowKeys = data.cartData.map(item => item.cartId);
    } else {
      data.selectedRowKeys = [];
    }
  }
});

// 半选状态
const indeterminate = computed(() => {
  return data.selectedRowKeys.length > 0 && data.selectedRowKeys.length < data.cartData.length;
});

// 选中商品数量
const selectedCount = computed(() => {
  return data.selectedRowKeys.length;
});

// 选中商品列表
const selectedItems = computed(() => {
  return data.cartData.filter(item => data.selectedRowKeys.includes(item.cartId));
});

// 购物车商品总数量
const totalQuantity = computed(() => {
  return data.cartData.reduce((sum, item) => sum + (item.quantity || 0), 0);
});

// 选中商品总金额
const selectedTotalPrice = computed(() => {
  return selectedItems.value
    .reduce((sum, item) => sum + (item.price * item.quantity), 0)
    .toFixed(2);
});

// 加载购物车数据
const loadCart = () => {
  loading.value = true;
  // 模拟网络延迟
  setTimeout(() => {
    data.cartData = staticCartData;
    loading.value = false;
  }, 500);
};

// 加载地址数据
const loadAddress = () => {
  // 模拟网络延迟
  setTimeout(() => {
    data.addressData = staticAddressData;
    // 如果有地址数据，默认选择第一个
    if (data.addressData.length > 0 && !data.form.addressId) {
      data.form.addressId = data.addressData[0].addressId;
    }
  }, 300);
};

// 全选/取消全选
const handleSelectAll = (e) => {
  if (e.target.checked) {
    data.selectedRowKeys = data.cartData.map(item => item.cartId);
  } else {
    data.selectedRowKeys = [];
  }
};

// 更新商品数量
const updateQuantity = (cartId, quantity) => {
  // 模拟更新数量
  const item = data.cartData.find(item => item.cartId === cartId);
  if (item) {
    item.quantity = quantity;
    message.success('修改成功');
  }
};

// 删除购物车商品
const del = (cartId) => {
  Modal.confirm({
    title: '删除确认',
    content: '确定要删除该商品吗？',
    okText: '确定',
    cancelText: '取消',
    onOk: () => {
      // 模拟删除操作
      const index = data.cartData.findIndex(item => item.cartId === cartId);
      if (index > -1) {
        data.cartData.splice(index, 1);
        // 从选中列表中移除
        const selectedIndex = data.selectedRowKeys.indexOf(cartId);
        if (selectedIndex > -1) {
          data.selectedRowKeys.splice(selectedIndex, 1);
        }
        message.success('删除成功');
      }
    }
  });
};

// 切换编辑模式
const toggleEditMode = () => {
  editMode.value = !editMode.value;
  // 退出编辑模式时，清空选中项
  if (!editMode.value) {
    data.selectedRowKeys = [];
  }
};

// 批量删除
const handleBatchDelete = () => {
  if (data.selectedRowKeys.length === 0) {
    message.warning('请先选择要删除的商品');
    return;
  }
  
  Modal.confirm({
    title: '批量删除确认',
    content: `确定要删除选中的 ${data.selectedRowKeys.length} 件商品吗？`,
    okText: '确定',
    cancelText: '取消',
    onOk: () => {
      // 模拟批量删除操作
      data.cartData = data.cartData.filter(item => !data.selectedRowKeys.includes(item.cartId));
      message.success('批量删除成功');
      data.selectedRowKeys = [];
      editMode.value = false;
    }
  });
};

// 批量移入收藏
const handleBatchMoveToFavorites = () => {
  if (data.selectedRowKeys.length === 0) {
    message.warning('请先选择要移入收藏的商品');
    return;
  }
  
  Modal.confirm({
    title: '批量移入收藏确认',
    content: `确定要将选中的 ${data.selectedRowKeys.length} 件商品移入收藏夹吗？`,
    okText: '确定',
    cancelText: '取消',
    onOk: () => {
      // 模拟批量移入收藏操作
      data.cartData = data.cartData.filter(item => !data.selectedRowKeys.includes(item.cartId));
      message.success('批量移入收藏成功');
      data.selectedRowKeys = [];
      editMode.value = false;
    }
  });
};

// 单个移入收藏
const moveToFavorites = (cartId) => {
  Modal.confirm({
    title: '移入收藏确认',
    content: '确定要将该商品移入收藏夹吗？',
    okText: '确定',
    cancelText: '取消',
    onOk: () => {
      // 模拟移入收藏操作
      const index = data.cartData.findIndex(item => item.cartId === cartId);
      if (index > -1) {
        data.cartData.splice(index, 1);
        // 从选中列表中移除
        const selectedIndex = data.selectedRowKeys.indexOf(cartId);
        if (selectedIndex > -1) {
          data.selectedRowKeys.splice(selectedIndex, 1);
        }
        message.success('移入收藏成功');
      }
    }
  });
};

// 结算
const selectAccount = () => {
  // 检查是否选择了商品
  if (data.selectedRowKeys.length === 0) {
    message.warning('请先选择要结算的商品');
    return;
  }
  // 检查是否选择了收货地址
  if (!data.form.addressId) {
    message.warning('请选择收货地址');
    return;
  }
  
  // 模拟提交订单
  message.success('结算成功');
  showCheckoutModal.value = false;
  // 清空选中商品和收货地址
  data.selectedRowKeys = [];
  data.form.addressId = data.addressData.length > 0 ? data.addressData[0].addressId : null;
  // 清空购物车
  data.cartData = [];
};

// 页面加载完成后，加载数据
onMounted(() => {
  if (data.user.role === 'GUEST') {
    message.warning('请先登录后再使用购物车功能');
    router.push('/login');
    return;
  }
  loadCart();
  loadAddress();
});
</script>

<style lang="scss" scoped>
.cart-container {
  margin: 20px auto;
  background: #fff;
  border-radius: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.08);
  padding: 20px;

  // 购物车头部
  .cart-header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding-bottom: 20px;
    border-bottom: 1px solid #f0f0f0;
    margin-bottom: 20px;

    .cart-title {
      font-size: 20px;
      font-weight: 500;
      display: flex;
      align-items: center;

      .cart-icon {
        margin-right: 10px;
        font-size: 24px;
        color: #ff4d4f;
      }

      .cart-count {
        margin-left: 10px;
        font-size: 16px;
        color: #666;
      }
    }

    .manage-cart-btn {
      font-size: 14px;
      height: 32px;
      padding: 0 16px;
      border-radius: 4px;
      font-weight: 500;
      
      &:hover {
        opacity: 0.9;
      }
    }
  }

  // 购物车内容
  .cart-content {
    .cart-list {
      .cart-table {
        :deep(.ant-table) {
          .ant-table-thead > tr > th {
            background-color: #fafafa;
            font-weight: 500;
            color: #333;
          }

          .ant-table-tbody > tr > td {
            padding: 16px;
          }
        }

        .product-info {
          display: flex;
          align-items: center;

          .product-image {
            width: 80px;
            height: 80px;
            object-fit: cover;
            border-radius: 4px;
            margin-right: 16px;
          }

          .product-details {
            flex: 1;

            .product-name {
              font-size: 14px;
              color: #333;
              margin-bottom: 8px;
              line-height: 1.4;
            }

            .product-spec {
              font-size: 12px;
              color: #999;
              margin-bottom: 8px;
            }

            .product-tags {
              margin-top: 8px;
              
              .ant-tag {
                margin-right: 4px;
                margin-bottom: 4px;
                font-size: 12px;
                padding: 0 4px;
                height: 20px;
                line-height: 20px;
              }
            }
          }
        }

        .product-price {
          .price-current {
            font-size: 16px;
            color: #ff4d4f;
            font-weight: 500;
          }
          
          .price-original {
            font-size: 12px;
            color: #999;
            text-decoration: line-through;
            margin-top: 4px;
          }
        }

        .quantity-input {
          width: 100px;
        }

        .stock-info {
          font-size: 12px;
          color: #ff4d4f;
          margin-top: 4px;
        }

        .product-total {
          font-size: 16px;
          color: #ff4d4f;
          font-weight: 500;
        }

        .product-actions {
          display: flex;
          flex-direction: column;
          gap: 4px;
          
          .ant-btn-link {
            padding: 0;
            height: auto;
            font-size: 12px;
            
            &.ant-btn-dangerous {
              color: #ff4d4f;
              
              &:hover {
                color: #ff7875;
              }
            }
          }
        }
      }

      .batch-actions {
        position: fixed;
        bottom: 0;
        left: 0;
        right: 0;
        background: #fff;
        box-shadow: 0 -2px 8px rgba(0, 0, 0, 0.1);
        padding: 12px 20px;
        display: flex;
        justify-content: space-between;
        align-items: center;
        z-index: 100;
        
        .batch-info {
          font-size: 14px;
          color: #666;
        }
        
        .batch-buttons {
          display: flex;
          gap: 16px;
          
          .ant-btn-link {
            padding: 0;
            height: auto;
            font-size: 14px;
            
            &.ant-btn-dangerous {
              color: #ff4d4f;
              
              &:hover {
                color: #ff7875;
              }
            }
          }
        }
      }
    }

    // 购物车底部结算栏
    .cart-footer {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 20px 0;
      border-top: 1px solid #f0f0f0;
      margin-top: 20px;

      .footer-left {
        display: flex;
        align-items: center;

        .selected-count {
          margin-left: 16px;
          color: #666;
        }
      }

      .footer-right {
        display: flex;
        align-items: center;

        .total-price {
          margin-right: 20px;
          display: flex;
          align-items: baseline;

          .price-label {
            font-size: 14px;
            color: #666;
          }

          .price-value {
            font-size: 24px;
            color: #ff4d4f;
            font-weight: 500;
          }
        }
      }
    }
  }

  // 结算模态框
  .checkout-modal {
    .checkout-section {
      margin-bottom: 24px;

      .section-title {
        font-size: 16px;
        font-weight: 500;
        margin-bottom: 12px;
        color: #333;
      }

      .address-option {
        .address-name {
          font-size: 14px;
          font-weight: 500;
          color: #333;
        }

        .address-detail {
          font-size: 12px;
          color: #666;
          margin-top: 4px;
        }

        .address-phone {
          font-size: 12px;
          color: #999;
          margin-top: 4px;
        }
      }

      .order-products {
        max-height: 300px;
        overflow-y: auto;

        .order-product {
          display: flex;
          align-items: center;
          padding: 12px 0;
          border-bottom: 1px solid #f0f0f0;

          &:last-child {
            border-bottom: none;
          }

          .order-product-image {
            width: 60px;
            height: 60px;
            object-fit: cover;
            border-radius: 4px;
            margin-right: 12px;
          }

          .order-product-info {
            flex: 1;

            .order-product-name {
              font-size: 14px;
              color: #333;
              margin-bottom: 4px;
            }

            .order-product-spec {
              font-size: 12px;
              color: #999;
              margin-bottom: 4px;
            }

            .order-product-price {
              font-size: 12px;
              color: #666;
            }
          }

          .order-product-total {
            font-size: 16px;
            color: #ff4d4f;
            font-weight: 500;
          }
        }
      }

      .order-summary {
        .summary-row {
          display: flex;
          justify-content: space-between;
          padding: 8px 0;
          color: #666;

          &.total {
            font-size: 16px;
            font-weight: 500;
            color: #333;
            margin-top: 8px;
            padding-top: 8px;
            border-top: 1px solid #f0f0f0;

            .total-price {
              color: #ff4d4f;
              font-size: 20px;
            }
          }
        }
      }
    }
  }
}

// 结算模态框样式
:deep(.checkout-modal-wrapper) {
  .ant-modal-header {
    padding: 20px 24px;
    border-bottom: 1px solid #f0f0f0;
    
    .ant-modal-title {
      font-size: 18px;
      font-weight: 600;
      color: #333;
    }
  }
  
  .ant-modal-body {
    padding: 24px;
  }
  
  .ant-modal-footer {
    padding: 16px 24px;
    border-top: 1px solid #f0f0f0;
    
    .ant-btn {
      height: 40px;
      padding: 0 24px;
      font-size: 14px;
      border-radius: 4px;
      
      &.ant-btn-primary {
        background-color: #ff4d4f;
        border-color: #ff4d4f;
        
        &:hover {
          background-color: #ff7875;
          border-color: #ff7875;
        }
      }
    }
  }
}

.checkout-modal {
  .checkout-section {
    margin-bottom: 24px;
    
    &:last-child {
      margin-bottom: 0;
    }
    
    .section-title {
      font-size: 16px;
      font-weight: 600;
      margin-bottom: 16px;
      color: #333;
      display: flex;
      align-items: center;
      
      .title-icon {
        margin-right: 8px;
        font-size: 18px;
      }
    }
    
    // 地址选择样式
    .address-select {
      margin-bottom: 8px;
      
      :deep(.ant-select-selector) {
        border-radius: 4px;
      }
    }
    
    .address-option {
      .address-info {
        display: flex;
        align-items: center;
        margin-bottom: 4px;
        
        .address-name {
          font-size: 14px;
          font-weight: 500;
          color: #333;
          margin-right: 12px;
        }
        
        .address-phone {
          font-size: 14px;
          color: #666;
        }
      }
      
      .address-detail {
        font-size: 13px;
        color: #666;
        line-height: 1.5;
      }
    }
    
    .manage-address-btn {
      padding: 0;
      height: auto;
      font-size: 13px;
      color: #1890ff;
    }
    
    // 订单商品样式
    .order-products {
      border: 1px solid #f0f0f0;
      border-radius: 4px;
      overflow: hidden;
      
      .order-product {
        display: flex;
        padding: 16px;
        border-bottom: 1px solid #f0f0f0;
        
        &:last-child {
          border-bottom: none;
        }
        
        .product-image-wrapper {
          width: 80px;
          height: 80px;
          margin-right: 16px;
          flex-shrink: 0;
          
          .order-product-image {
            width: 100%;
            height: 100%;
            object-fit: cover;
            border-radius: 4px;
            border: 1px solid #f0f0f0;
          }
        }
        
        .order-product-info {
          flex: 1;
          min-width: 0;
          
          .order-product-name {
            font-size: 14px;
            font-weight: 500;
            color: #333;
            margin-bottom: 8px;
            line-height: 1.4;
            overflow: hidden;
            text-overflow: ellipsis;
            display: -webkit-box;
            -webkit-line-clamp: 2;
            -webkit-box-orient: vertical;
          }
          
          .order-product-spec {
            font-size: 12px;
            color: #999;
            margin-bottom: 8px;
            background-color: #f5f5f5;
            padding: 2px 6px;
            border-radius: 2px;
            display: inline-block;
          }
          
          .order-product-price-quantity {
            display: flex;
            align-items: center;
            
            .price {
              font-size: 14px;
              color: #ff4d4f;
              font-weight: 500;
              margin-right: 12px;
            }
            
            .quantity {
              font-size: 13px;
              color: #666;
            }
          }
        }
        
        .order-product-total {
          display: flex;
          flex-direction: column;
          align-items: flex-end;
          justify-content: center;
          min-width: 80px;
          
          .total-label {
            font-size: 12px;
            color: #999;
            margin-bottom: 4px;
          }
          
          .total-value {
            font-size: 16px;
            color: #ff4d4f;
            font-weight: 600;
          }
        }
      }
    }
    
    // 订单金额样式
    .order-summary {
      background-color: #fafafa;
      padding: 16px;
      border-radius: 4px;
      
      .summary-row {
        display: flex;
        justify-content: space-between;
        margin-bottom: 12px;
        
        &:last-child {
          margin-bottom: 0;
        }
        
        .summary-label {
          font-size: 14px;
          color: #666;
        }
        
        .summary-value {
          font-size: 14px;
          color: #333;
          font-weight: 500;
        }
        
        &.total {
          margin-top: 12px;
          padding-top: 12px;
          border-top: 1px solid #e8e8e8;
          
          .summary-label {
            font-size: 16px;
            color: #333;
            font-weight: 500;
          }
          
          .summary-value {
            font-size: 20px;
            color: #ff4d4f;
            font-weight: 600;
          }
        }
      }
    }
  }
}
</style>
