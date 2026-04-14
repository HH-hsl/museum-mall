<template>
  <div class="setting-layout">
    <div class="setting-container">
      <div class="setting-header">
        <div class="header-title">系统设置</div>
      </div>
      
      <div class="setting-content">
        <div class="setting-section">
          <div class="section-title">外观设置</div>
          <div class="setting-item">
            <div class="item-label">系统主题</div>
            <div class="item-action">
              <a-radio-group v-model:value="theme" button-style="solid" @change="handleThemeChange">
                <a-radio-button value="light">浅色</a-radio-button>
                <a-radio-button value="dark">深色</a-radio-button>
                <a-radio-button value="auto">跟随系统</a-radio-button>
              </a-radio-group>
            </div>
          </div>
        </div>
        
        <div class="setting-section">
          <div class="section-title">通知设置</div>
          <div class="setting-item">
            <div class="item-label">订单通知</div>
            <div class="item-action">
              <a-switch v-model:checked="settings.orderNotification" />
            </div>
          </div>
          <div class="setting-item">
            <div class="item-label">促销活动通知</div>
            <div class="item-action">
              <a-switch v-model:checked="settings.promotionNotification" />
            </div>
          </div>
          <div class="setting-item">
            <div class="item-label">系统消息通知</div>
            <div class="item-action">
              <a-switch v-model:checked="settings.systemNotification" />
            </div>
          </div>
        </div>
        
        <div class="setting-section">
          <div class="section-title">隐私设置</div>
          <div class="setting-item">
            <div class="item-label">公开个人信息</div>
            <div class="item-action">
              <a-switch v-model:checked="settings.publicProfile" />
            </div>
          </div>
          <div class="setting-item">
            <div class="item-label">允许搜索</div>
            <div class="item-action">
              <a-switch v-model:checked="settings.allowSearch" />
            </div>
          </div>
        </div>
        
        <div class="setting-section">
          <div class="section-title">其他设置</div>
          <div class="setting-item">
            <div class="item-label">清除缓存</div>
            <div class="item-value">128MB</div>
            <div class="item-action">
              <a-button type="text" @click="handleClearCache">清除</a-button>
            </div>
          </div>
          <div class="setting-item">
            <div class="item-label">关于我们</div>
            <div class="item-action">
              <a-button type="text" @click="handleAboutUs">查看</a-button>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted } from 'vue'
import { message } from 'ant-design-vue'

// 系统主题
const theme = ref('light')

// 设置项
const settings = reactive({
  orderNotification: true,
  promotionNotification: false,
  systemNotification: true,
  publicProfile: false,
  allowSearch: true
})

// 初始化主题
onMounted(() => {
  // 从本地存储获取主题设置
  const savedTheme = localStorage.getItem('theme')
  if (savedTheme) {
    theme.value = savedTheme
    applyTheme(savedTheme)
  }
})

// 应用主题
const applyTheme = (themeValue) => {
  const htmlElement = document.documentElement
  
  if (themeValue === 'dark') {
    htmlElement.setAttribute('data-theme', 'dark')
  } else if (themeValue === 'light') {
    htmlElement.setAttribute('data-theme', 'light')
  } else {
    // 跟随系统
    const prefersDark = window.matchMedia('(prefers-color-scheme: dark)').matches
    htmlElement.setAttribute('data-theme', prefersDark ? 'dark' : 'light')
  }
}

// 处理主题变化
const handleThemeChange = (e) => {
  const newTheme = e.target.value
  theme.value = newTheme
  localStorage.setItem('theme', newTheme)
  applyTheme(newTheme)
  message.success(`已切换到${newTheme === 'light' ? '浅色' : newTheme === 'dark' ? '深色' : '跟随系统'}主题`)
}

// 清除缓存
const handleClearCache = () => {
  message.success('缓存清除成功')
}

// 关于我们
const handleAboutUs = () => {
  message.info('跳转到关于我们页面')
}
</script>

<style lang="scss" scoped>
.setting-layout {
  width: 100%;
  padding: 15px 30px ;
  box-sizing: border-box;
  
  .setting-container {
    background-color: #fff;
    border-radius: 18px;
    overflow: hidden;
    
    .setting-header {
      border-bottom: 1px solid #e8e8ed;
      padding-bottom: 10px;
      padding-left: 10px;
      
      .header-title {
        font-size:18px;
        font-weight: 600;
        color: #1d1d1f;
      }
    }
    
    .setting-content {
        padding: 20px;
      
      .setting-section {
        margin-bottom:20px;
        
        &:last-child {
          margin-bottom: 0;
        }
        
        .section-title {
          font-size: 17px;
          font-weight: 600;
          color: #1d1d1f;
          margin-bottom: 10px;
        }
        
        .setting-item {
          display: flex;
          align-items: center;
          justify-content: space-between;
          padding: 15px 0;
          border-bottom: 1px solid #f5f5f7;
          
          &:last-child {
            border-bottom: none;
          }
          
          .item-label {
            font-size: 15px;
            color: #1d1d1f;
          }
          
          .item-value {
            font-size: 14px;
            color: #86868b;
            margin-right: 10px;
          }
          
          .item-action {
            :deep(.ant-btn) {
              padding: 0;
              height: auto;
              color: #c82a14;
              font-size: 14px;
              
              &:hover {
                color: #c82a14;
              }
            }
            
            :deep(.ant-switch) {
              &.ant-switch-checked {
                background-color: #c82a14;
              }
            }
            
            :deep(.ant-radio-group) {
              .ant-radio-button-wrapper {
                border-radius: 8px;
                border: 1px solid #d2d2d7;
                margin-right: 8px;
                
                &:first-child {
                  border-radius: 8px 0 0 8px;
                }
                
                &:last-child {
                  border-radius: 0 8px 8px 0;
                  margin-right: 0;
                }
                
                &.ant-radio-button-wrapper-checked {
                  background-color: #c82a14;
                  border-color: #c82a14;
                  color: #fff;
                }
              }
            }
          }
        }
      }
    }
  }
}
</style>
