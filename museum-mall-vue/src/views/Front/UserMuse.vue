<template>
  <div class="museum-shop-container container">
    <!-- 搜索区域 -->
    <div class="search-header">
      <div class="search-box">
        <a-input
          v-model:value="data.museumName"
          placeholder="搜索博物馆名称"
          size="large"
          allow-clear
          @pressEnter="handleSearch"
          @clear="handleSearch"
        >
          <template #prefix>
            <SearchOutlined />
          </template>
        </a-input>
        <a-button type="primary" size="large" @click="handleSearch">搜索</a-button>
      </div>
      
      <div class="hot-search">
        <span class="label">热门搜索：</span>
        <a-tag 
          v-for="(tag, index) in hotSearchTags" 
          :key="index"
          :color="index < 3 ? 'red' : 'default'"
          @click="handleHotSearch(tag)"
        >
          {{ tag }}
        </a-tag>
      </div>
    </div>

    <!-- 主体内容 -->
    <div class="content-wrapper">
      <!-- 筛选侧边栏 -->
      <div class="filter-sidebar">
        <div class="filter-section">
          <div class="filter-title">地区筛选</div>
          <a-radio-group v-model:value="data.selectedRegion" @change="handleFilterChange">
            <a-radio value="">全部地区</a-radio>
            <a-radio value="北京">北京</a-radio>
            <a-radio value="上海">上海</a-radio>
            <a-radio value="南京">南京</a-radio>
            <a-radio value="西安">西安</a-radio>
            <a-radio value="长沙">长沙</a-radio>
            <a-radio value="杭州">杭州</a-radio>
            <a-radio value="武汉">武汉</a-radio>
          </a-radio-group>
        </div>
      </div>

      <!-- 博物馆列表 -->
      <div class="museum-list-container">
        <div class="list-header">
          <div class="section-title">热门博物馆</div>
        </div>

        <a-spin :spinning="data.loading" tip="加载中...">
        <a-row :gutter="[16, 16]">
          <a-col
            v-for="item in data.museumData"
            :key="item.museumId"
            :xs="24"
            :sm="12"
            :md="8"
            :lg="6"
          >
            <a-card
              hoverable
              class="museum-card"
              @click="navTo('/front/museumDetail?museumId=' + item.museumId)"
            >
              <template #cover>
                <img :src="item.logo" :alt="item.museumName" />
              </template>
              <a-card-meta :title="item.museumName" />
              <div class="card-info">
                <div class="info-item">
                  <PhoneOutlined />
                  <span>{{ item.phone }}</span>
                </div>
                <div class="info-item">
                  <EnvironmentOutlined />
                  <span>{{ item.address }}</span>
                </div>
              </div>
            </a-card>
          </a-col>
        </a-row>
        </a-spin>

        <!-- 分页 -->
        <div class="pagination-section ">
          <a-pagination
            v-model:current="data.pageNumber"
            v-model:page-size="data.pageSize"
            :total="data.total"
            :show-total="total => `共 ${total} 家博物馆`"
            show-size-changer
            @change="handlePageChange"
          />
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { reactive } from 'vue';
import { SearchOutlined, PhoneOutlined, EnvironmentOutlined } from '@ant-design/icons-vue';

// 热门搜索标签
const hotSearchTags = ['故宫博物院', '国家博物馆', '上海博物馆', '兵马俑', '湖南省博物馆'];

// 静态数据
const staticMuseumData = [
  {
    museumId: 1,
    museumName: '故宫博物院',
    logo: 'https://via.placeholder.com/300x220',
    phone: '010-85007421',
    address: '北京市东城区景山前街4号',
    region: '北京'
  },
  {
    museumId: 2,
    museumName: '中国国家博物馆',
    logo: 'https://via.placeholder.com/300x220',
    phone: '010-65116400',
    address: '北京市东城区东长安街16号',
    region: '北京'
  },
  {
    museumId: 3,
    museumName: '上海博物馆',
    logo: 'https://via.placeholder.com/300x220',
    phone: '021-63723500',
    address: '上海市黄浦区人民大道201号',
    region: '上海'
  },
  {
    museumId: 4,
    museumName: '南京博物院',
    logo: 'https://via.placeholder.com/300x220',
    phone: '025-84802119',
    address: '江苏省南京市玄武区中山东路321号',
    region: '南京'
  },
  {
    museumId: 5,
    museumName: '陕西历史博物馆',
    logo: 'https://via.placeholder.com/300x220',
    phone: '029-85253806',
    address: '陕西省西安市雁塔区小寨东路91号',
    region: '西安'
  },
  {
    museumId: 6,
    museumName: '湖南省博物馆',
    logo: 'https://via.placeholder.com/300x220',
    phone: '0731-84535566',
    address: '湖南省长沙市开福区东风路50号',
    region: '长沙'
  },
  {
    museumId: 7,
    museumName: '浙江省博物馆',
    logo: 'https://via.placeholder.com/300x220',
    phone: '0571-87980281',
    address: '浙江省杭州市西湖区孤山路25号',
    region: '杭州'
  },
  {
    museumId: 8,
    museumName: '湖北省博物馆',
    logo: 'https://via.placeholder.com/300x220',
    phone: '027-86794127',
    address: '湖北省武汉市武昌区东湖路160号',
    region: '武汉'
  }
];

const data = reactive({
  user: JSON.parse(sessionStorage.getItem('code_user') || '{}'),
  museumName: '',
  museumData: [],
  pageNumber: 1,
  pageSize: 8,
  total: 0,
  selectedRegion: '',
   loading: false  
});

// 初始化加载数据
const loadData = () => {
   data.loading = true;
  // 模拟分页
  // const start = (data.pageNumber - 1) * data.pageSize;
  // const end = start + data.pageSize;
  // data.museumData = staticMuseumData.slice(start, end);
  // data.total = staticMuseumData.length;
    setTimeout(() => {
    // 模拟分页
    const start = (data.pageNumber - 1) * data.pageSize;
    const end = start + data.pageSize;
    data.museumData = staticMuseumData.slice(start, end);
    data.total = staticMuseumData.length;
    data.loading = false;  // 加载完成
  }, 500);
};

// 热门搜索
const handleHotSearch = (tag) => {
  data.museumName = tag;
  handleSearch();
};

// 搜索
const handleSearch = () => {
  data.loading = true; 
  data.pageNumber = 1;
  if (data.museumName) {
    data.museumData = staticMuseumData.filter(item =>
      item.museumName.includes(data.museumName)
    );
    data.total = data.museumData.length;
  } else {
    loadData();
  }
};

// 重置
const handleReset = () => {
  data.museumName = '';
  data.pageNumber = 1;
  loadData();
};

// 筛选变化
const handleFilterChange = () => {
  data.loading = true;
  let filteredData = [...staticMuseumData];
  
  // 地区筛选
  if (data.selectedRegion) {
    filteredData = filteredData.filter(item => item.region === data.selectedRegion);
  }
  
  data.museumData = filteredData;
  data.total = filteredData.length;
};

// 分页变化
const handlePageChange = () => {
  loadData();
};

// 跳转
const navTo = (url) => {
  window.location.href = url;
};

// 初始化
loadData();
</script>

<style lang="scss" scoped>
.museum-shop-container {
    margin: 10px auto;
    padding: 15px 0;

  // 搜索头部
  .search-header {
    background: #fff;
    padding: 20px;
    border-radius: 8px;
    box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
    margin-bottom: 20px;

    .search-box {
      display: flex;
      gap: 10px;
      margin-bottom: 15px;

      :deep(.ant-btn-primary){
      background-color: #c82a14;
      }

      :deep(.ant-input-affix-wrapper-focused){
        border-color: #c82a14;
        box-shadow: 0 0 0 2px rgba(200, 42, 20, 0.1);
      }
      :deep(.ant-input-affix-wrapper:hover){
        border-color: #c82a14;
        box-shadow: 0 0 0 2px rgba(200, 42, 20, 0.1);
      }



      .ant-input {
        flex: 1;
        max-width: 600px;
      }
    }

    .hot-search {
      .label {
        margin-right: 10px;
        color: #666;
      }

      .ant-tag {
        margin-bottom: 8px;
        cursor: pointer;
        transition: all 0.3s;

        &:hover {
          transform: translateY(-2px);
          box-shadow: 0 2px 5px rgba(0, 0, 0, 0.1);
        }
      }
    }
  }

  // 内容包装器
  .content-wrapper {
    display: flex;
    gap: 20px;

    // 筛选侧边栏
    .filter-sidebar {
      width: 200px;
      flex-shrink: 0; // 确保筛选侧边栏不会缩小
      background: #fff;
      padding: 20px;
      border-radius: 5px;
      box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
      height: fit-content;

      .filter-section {
        .filter-title {
          font-size: 16px;
          font-weight: 500;
          margin-bottom: 12px;
          color: #333;
        }

        .ant-radio-group {
          display: flex;
          flex-direction: column;
          gap: 8px;

          .ant-radio-wrapper {
            margin: 0;
          }

          // :deep(.ant-radio-inner ){
          //   border-color: #c82a14;
          //   background-color: #c82a14;
          // }
          :deep(.ant-radio-wrapper .ant-radio-checked .ant-radio-inner) {
            border-color: #c82a14;
            background-color: #c82a14;
          }

        }
      }
    }

    // 博物馆列表容器
    .museum-list-container {
      flex: 1;
      min-width: 0;

      .list-header {
        margin-bottom: 20px;

        .section-title {
          font-size: 20px;
          font-weight: 500;
          border-left: 5px solid #ff4d4f;
          padding-left: 10px;
        }
      }

      .museum-card {
        height: 100%;
        cursor: pointer;
        transition: all 0.3s;

        &:hover {
          transform: translateY(-5px);
          box-shadow: 0 8px 16px rgba(0, 0, 0, 0.12);
        }

        :deep(.ant-card-cover) {
          height: 200px;
          overflow: hidden;

          img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.3s;

            &:hover {
              transform: scale(1.05);
            }
          }
        }

        .card-info {
          margin-top: 10px;

          .info-item {
            display: flex;
            align-items: center;
            margin-bottom: 8px;
            font-size: 14px;
            color: #666;
            overflow: hidden;
            text-overflow: ellipsis;
            white-space: nowrap;

            &:last-child {
              margin-bottom: 0;
            }

            .anticon {
              margin-right: 5px;
              flex-shrink: 0;
            }
          }
        }
      }

      .pagination-section {
        margin-top: 20px;
        text-align: center;
        padding: 20px 0;
        :deep(.ant-pagination) {
          .ant-pagination-item-active{
            border-color:#c82a14;
            a{
              color: #c82a14;
            }
          }
        }
      }
    }
  }
}
</style>
