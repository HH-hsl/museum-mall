<template>
<div class="form-section">
    <div class="section-title">安全设置</div>
    <div class="security-item">
        <div class="security-info">
            <div class="security-title">手机绑定</div>
            <div class="security-desc">已绑定手机号：138****8888</div>
        </div>
        <button class="btn-modify">修改</button>
    </div>
    
    <div class="security-item">
        <div class="security-info">
            <div class="security-title">邮箱绑定</div>
            <div class="security-desc">已绑定邮箱：zhang***@example.com</div>
        </div>
        <button class="btn-modify">修改</button>
    </div>
    
    <div class="security-item">
        <div class="security-info">
            <div class="security-title">登录保护</div>
            <div class="security-desc">开启后，登录时需要验证码</div>
        </div>
        <div class="switch-container">
            <label class="switch">
                <input type="checkbox" v-model="securitySettings.loginProtection" />
                <span class="slider"></span>
            </label>
        </div>
    </div>
</div>

</template>

<script setup>
import { reactive } from 'vue';

    
// 安全设置数据
const securitySettings = reactive({
    loginProtection: true
})

</script>

<style lang="scss" scoped>

.form-section {
    margin-bottom: 40px;
    padding: 15px 30px;

    .section-title {
        font-size: 17px;
        font-weight: 600;
        color: #1d1d1f;
        margin-bottom: 20px;
    }

    .security-item {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 20px;
    border-radius: 12px;
    background-color: #f5f5f7;
    margin-bottom: 16px;
    
    &:last-child {
        margin-bottom: 0;
    }
    
    .security-info {
        .security-title {
            font-size: 15px;
            font-weight: 500;
            color: #1d1d1f;
            margin-bottom: 6px;
        }
        
        .security-desc {
            font-size: 13px;
            color: #86868b;
        }
    }
    
    .btn-modify {
        padding: 8px 16px;
        background-color: #f5f5f7;
        border: none;
        border-radius: 980px;
        cursor: pointer;
        font-size: 13px;
        color: #0071e3;
        transition: all 0.3s ease;
        
        &:hover {
            background-color: #e8e8ed;
        }
    }
    
    .switch-container {
        .switch {
            position: relative;
            display: inline-block;
            width: 50px;
            height: 28px;
            
            input {
                opacity: 0;
                width: 0;
                height: 0;
            }
            
            .slider {
                position: absolute;
                cursor: pointer;
                top: 0;
                left: 0;
                right: 0;
                bottom: 0;
                background-color: #d2d2d7;
                transition: .4s;
                border-radius: 34px;
                
                &:before {
                    position: absolute;
                    content: "";
                    height: 22px;
                    width: 22px;
                    left: 3px;
                    bottom: 3px;
                    background-color: white;
                    transition: .4s;
                    border-radius: 50%;
                }
            }
            
            input:checked + .slider {
                background-color: #34c759;
            }
            
            input:checked + .slider:before {
                transform: translateX(22px);
            }
        }
    }
}
}
</style>