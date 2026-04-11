<template>
  <div class="product-container container">
    <!-- 顶部搜索和筛选区域 -->
    <div class="search-filter-section">
      <div class="search-bar">
        <a-input-search 
          v-model:value="searchText" 
          placeholder="搜索商品名称" 
          enter-button="搜索" 
          size="large"
          @search="handleSearch" />
      </div>
      <!-- 筛选 -->
      <div class="filter-bar">
        <span class="filter-label">筛选：</span>
        <a-radio-group v-model:value="sortType"  @change="handleSortChange">
          <a-radio-button value="default">默认</a-radio-button>
          <a-radio-button value="priceDesc">价格从高到低</a-radio-button>
          <a-radio-button value="priceAsc">价格从低到高</a-radio-button>
        </a-radio-group>
      </div>
    </div>

    <!-- 商品列表 -->
    <div class="product-list">
      <a-spin :spinning="loading" tip="Loading..." size="large">
        <div class="product-grid">
          <div v-for="product in filteredProducts" :key="product.productId" class="product-card"
            @click="handleProductClick(product)"
            >
            <div class="product-image">
              <img :src="product.img" :alt="product.productName">
              <div class="favorite-btn" @click.stop="toggleFavorite(product)">
                <!-- <HeartOutlined :class="{ 'is-favorite': product.isFavorite }" /> -->
                <HeartOutlined v-if="!product.isFavorite" />
                <HeartFilled v-else class="is-favorite" />
              </div>
            </div>
            <div class="product-info">
              <div class="product-name">{{ product.productName }}</div>
              <div class="product-price">￥{{ product.price }}</div>
            </div>
          </div>
        </div>

        <div v-if="!loading && filteredProducts.length === 0" class="empty-state">
          <a-empty description="暂无商品数据" />
        </div>
      </a-spin>
    </div>

    <!-- 分页 -->
    <div class="pagination-container">
      <a-pagination 
        v-model:current="currentPage" 
        v-model:page-size="pageSize" 
        :total="total" 
        :show-size-changer="true"
        :show-total="total => `共 ${total} 条`" 
        @change="handlePageChange" />
    </div>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';
import { useRouter } from 'vue-router';
import { HeartOutlined ,HeartFilled } from '@ant-design/icons-vue';
import { message } from 'ant-design-vue';
import request from '@/utils/request.js';

const router = useRouter();
const searchText = ref('');
const sortType = ref('default');
const loading = ref(false);
const currentPage = ref(1);
const pageSize = ref(12);
const total = ref(0);
const products = ref([]);

// 模拟数据
const mockProducts = [
  {
    productId: 1,
    productName: '故宫文创 瑞鹤图 镇纸故宫文创 瑞鹤图 镇纸故宫文创 瑞鹤图 镇纸故宫文创 瑞鹤图 镇纸',
    price: 128.00,
    img: 'https://images.unsplash.com/photo-1549490349-8643362247b5?w=400&h=400&fit=crop',
    isFavorite: false
  },
  {
    productId: 2,
    productName: '国家博物馆 青花瓷茶具套装',
    price: 368.00,
    img: 'https://images.unsplash.com/photo-1578749556568-bc2c40e68b61?w=400&h=400&fit=crop',
    isFavorite: false
  },
  {
    productId: 3,
    productName: '故宫博物院 金镶玉书签',
    price: 88.00,
    img: 'https://images.unsplash.com/photo-1581783342308-f792ca439043?w=400&h=400&fit=crop',
    isFavorite: false
  },
  {
    productId: 4,
    productName: '上海博物馆 青铜器摆件',
    price: 598.00,
    img: 'https://images.unsplash.com/photo-1608376630927-5e9d7b1d5f7f?w=400&h=400&fit=crop',
    isFavorite: false
  },
  {
    productId: 5,
    productName: '南京博物院 云锦丝巾',
    price: 198.00,
    img: 'https://images.unsplash.com/photo-1596462502278-27bfdd403348?w=400&h=400&fit=crop',
    isFavorite: false
  },
  {
    productId: 6,
    productName: '陕西历史博物馆 唐三彩马摆件',
    price: 458.00,
    img: 'https://images.unsplash.com/photo-1629196911514-cfd8d63f609e?w=400&h=400&fit=crop',
    isFavorite: false
  },
  {
    productId: 7,
    productName: '湖南省博物馆 辛追夫人书签套装',
    price: 68.00,
    img: 'https://images.unsplash.com/photo-1596462502278-27bfdd403348?w=400&h=400&fit=crop',
    isFavorite: false
  },
  {
    productId: 8,
    productName: '浙江省博物馆 良渚玉琰摆件',
    price: 328.00,
    img: 'https://images.unsplash.com/photo-1608376630927-5e9d7b1d5f7f?w=400&h=400&fit=crop',
    isFavorite: false
  },
  {
    productId: 9,
    productName: '故宫博物院 宫廷折扇',
    price: 158.00,
    img: 'https://images.unsplash.com/photo-1549490349-8643362247b5?w=400&h=400&fit=crop',
    isFavorite: false
  },
  {
    productId: 10,
    productName: '国家博物馆 珐琅彩笔筒',
    price: 268.00,
    img: 'https://images.unsplash.com/photo-1578749556568-bc2c40e68b61?w=400&h=400&fit=crop',
    isFavorite: false
  },
  {
    productId: 11,
    productName: '上海博物馆 青铜器纹样笔记本',
    price: 58.00,
    img: 'https://images.unsplash.com/photo-1581783342308-f792ca439043?w=400&h=400&fit=crop',
    isFavorite: false
  },
  {
    productId: 12,
    productName: '南京博物院 金陵十二钗书签',
    price: 78.00,
    img: 'https://images.unsplash.com/photo-1596462502278-27bfdd403348?w=400&h=400&fit=crop',
    isFavorite: false
  }
];

// 计算属性：过滤和排序后的商品列表
const filteredProducts = computed(() => {
  let result = [...products.value];

  // 搜索过滤
  if (searchText.value) {
    result = result.filter(product =>
      product.productName.toLowerCase().includes(searchText.value.toLowerCase())
    );
  }

  // 排序
  if (sortType.value === 'priceDesc') {
    result.sort((a, b) => b.price - a.price);
  } else if (sortType.value === 'priceAsc') {
    result.sort((a, b) => a.price - b.price);
  }

  return result;
});

// 加载商品数据
const loadProducts = () => {
  loading.value = true;

  // 使用模拟数据
  setTimeout(() => {
    products.value = mockProducts;
    total.value = mockProducts.length;
    loading.value = false;
  }, 500);

  // 实际项目中应该使用以下代码从后端获取数据
  /*
  request.get('/product/selectPage', {
    params: {
      pageNum: currentPage.value,
      pageSize: pageSize.value
    }
  }).then(res => {
    if (res.code === '200') {
      products.value = res.data.list.map(item => ({
        ...item,
        isFavorite: false
      }));
      total.value = res.data.total;
    } else {
      message.error(res.msg || '加载商品失败');
    }
  }).catch(error => {
    console.error('加载商品失败:', error);
    message.error('加载商品失败');
  }).finally(() => {
    loading.value = false;
  });
  */
};

// 搜索处理
const handleSearch = () => {
  currentPage.value = 1;
};

// 排序改变处理
const handleSortChange = () => {
  currentPage.value = 1;
};

// 页码改变处理
const handlePageChange = () => {
  loadProducts();
};

// 商品点击处理
const handleProductClick = (product) => {
  router.push(`/front/productDetail?productId=${product.productId}`);
};

// 收藏切换处理
const toggleFavorite = (product) => {
  product.isFavorite = !product.isFavorite;
  if (product.isFavorite) {
    message.success('已添加到收藏');
    // 这里可以调用添加收藏的API
  } else {
    message.info('已取消收藏');
    // 这里可以调用取消收藏的API
  }
};

// 组件挂载时加载数据
onMounted(() => {
  loadProducts();
});
</script>


<style scoped lang="scss">
.product-container {
  margin: 10px auto;
  padding: 15px 0;
}

.search-filter-section {
  background-color: #fff;
  padding: 20px;
  border-radius: 4px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
  margin-bottom: 20px;


  .search-bar {
    margin-bottom: 20px;
    
    :deep(.ant-input-search) {
      .ant-input {
        height: 40px;
        padding-left: 10px;
        border: none;
        border-bottom: 1px solid #c82a14;
        border-radius: 0;
        
        &:focus {
          box-shadow: none;
          border-bottom-color: #ff898b;
        }
      }
      
      .ant-input-search-button {
        height: 40px;
        background-color: #c82a14;
        border-color: #c82a14;
        border-bottom: 2px solid #c82a14;
        
        &:hover {
          background-color: #ff7875;
          border-color: #ff7875;
          border-bottom-color: #ff7875;
        }
      }
    }
  }

  .filter-bar {
    display: flex;
    align-items: center;

    .filter-label {
      margin-right: 10px;
      font-weight: 500;
    }

    :deep(.ant-radio-group) {
      .ant-radio-button-wrapper {
        border-color: #c82a14;
        &:not(:first-child)::before {
          background-color: #c82a14;
        }
        &:hover {
          color: #c82a14;
          border-color: #ff898b;
        }
        
      }
      
      .ant-radio-button-wrapper-checked {
        border-color: #c82a14;
        color: #c82a14;
        
        &:hover {
          background-color: #ff898b;
          border-color: #ff898b;
          color: #fff;
        }
        
        &:not(:first-child)::before {
          background-color: #c82a14;
        }
        
      }
    }
  }
}

.product-list {
  min-height: 400px;
}

.product-grid {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 20px;
  margin-bottom: 20px;
}

.product-card {
  background-color: #fff;
  border-radius: 4px;
  overflow: hidden;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
  transition: all 0.3s;
  cursor: pointer;

  &:hover {
    transform: translateY(-5px);
    box-shadow: 0 4px 12px rgba(0, 0, 0, 0.1);
  }

  .product-image {
    position: relative;
    width: 100%;
    height: 220px;
    overflow: hidden;

    img {
      width: 100%;
      height: 100%;
      object-fit: cover;
    }

    .favorite-btn {
      position: absolute;
      top: 10px;
      right: 10px;
      width: 32px;
      height: 32px;
      background-color: rgba(255, 255, 255, 0.8);
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      transition: all 0.3s;

      &:hover {
        background-color: rgba(255, 255, 255, 1);
      }

      .anticon {
        font-size: 18px;
        color: #999;
        transition: all 0.3s;

        &.is-favorite {
          color: #ff4d4f;
        }
      }
    }
  }

  .product-info {
    padding: 12px;

    .product-name {
      font-size: 14px;
      color: #333;
      margin-bottom: 8px;
      overflow: hidden;
      text-overflow: ellipsis;
      display: -webkit-box;
      -webkit-line-clamp: 2;
      -webkit-box-orient: vertical;
      height: 40px;
      line-height: 20px;
    }

    .product-price {
      font-size: 16px;
      color: #ff4d4f;
      font-weight: 600;
    }
  }
}

.empty-state {
  display: flex;
  justify-content: center;
  align-items: center;
  height: 400px;
}

.pagination-container {
  display: flex;
  justify-content: center;
  margin-top: 20px;
  :deep(.ant-pagination) {
    .ant-pagination-item-active{
      border-color:#c82a14;
      a{
        color: #c82a14;
      }
    }
  }
}
</style>
