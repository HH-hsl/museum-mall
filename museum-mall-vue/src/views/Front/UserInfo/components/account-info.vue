<template>
    <div class="safe-layout">
        <div class="account-container">
            <div class="account-content">
                <!-- 头像区域 -->
                <div class="avatar-section">
                    <div class="avatar-img">
                        <img :src="userInfo.avatar" alt="用户头像">
                    </div>
                    <div class="avatar-info">
                        <div class="username">{{ userInfo.username }}</div>
                        <div class="avatar-tip">支持jpg、png格式，大小不超过5M</div>
                    </div>
                    <button class="btn-upload" @click="handleUploadAvatar">上传头像</button>
                </div>
                
                <!-- 账号信息表单 -->
                <div class="info-form">
                    <div class="form-item">
                        <div class="item-label">用户名</div>
                        <div class="item-input">
                            <input type="text" v-model="formData.username" />
                        </div>
                    </div>
                    
                    <div class="form-item">
                        <div class="item-label">手机号</div>
                        <div class="item-input">
                            <input type="text" v-model="formData.phone" />
                        </div>
                    </div>
                    
                    <div class="form-item">
                        <div class="item-label">邮箱</div>
                        <div class="item-input">
                            <input type="text" v-model="formData.email" />
                        </div>
                    </div>
                    
                    <div class="form-item">
                        <div class="item-label">性别</div>
                        <div class="item-input">
                            <select v-model="formData.gender">
                                <option value="男">男</option>
                                <option value="女">女</option>
                                <option value="保密">保密</option>
                            </select>
                        </div>
                    </div>
                    
                    <div class="form-item">
                        <div class="item-label">生日</div>
                        <div class="item-input">
                            <input type="date" v-model="formData.birthday" />
                        </div>
                    </div>
                    
                    
                    <div class="form-actions">
                        <button class="btn-save" @click="handleSave">保存修改</button>
                        <button class="btn-cancel" @click="handleCancel">取消</button>
                    </div>
                </div>
            </div>
        </div>
    </div>
</template>

<script setup>
import { ref, reactive } from 'vue'
import img from '@/assets/imgs/00.jpg'

// 原始用户数据
const userInfo = ref({
    avatar: img,
    username: '用户昵称',
    phone: '138****8888',
    email: 'zhang***@example.com',
    gender: '男',
    birthday: '1990-01-01',
})

// 表单数据
const formData = reactive({
    username: userInfo.value.username,
    realName: userInfo.value.realName,
    phone: userInfo.value.phone,
    email: userInfo.value.email,
    gender: userInfo.value.gender,
    birthday: userInfo.value.birthday,
    location: userInfo.value.location
})

// 上传头像
const handleUploadAvatar = () => {
    // 这里实现上传头像的逻辑
    console.log('上传头像')
}

// 保存修改
const handleSave = () => {
    // 更新用户信息
    Object.assign(userInfo.value, formData)
    // 这里可以添加保存到后端的逻辑
    console.log('保存修改', formData)
}

// 取消修改
const handleCancel = () => {
    // 重置表单数据为原始数据
    Object.assign(formData, {
        username: userInfo.value.username,
        realName: userInfo.value.realName,
        phone: userInfo.value.phone,
        email: userInfo.value.email,
        gender: userInfo.value.gender,
        birthday: userInfo.value.birthday,
        location: userInfo.value.location
    })
}
</script>

<style lang="scss" scoped>
.safe-layout {
    width: 100%;
    // padding: 40px;
    box-sizing: border-box;

}

.account-container {
    background-color: #fff;
    border-radius: 18px;
    overflow: hidden;
    
    .account-content {
        .avatar-section {
            display: flex;
            align-items: center;
            padding: 15px 30px;
            border-bottom: 1px solid #e8e8ed;
            
            .avatar-img {
                width: 80px;
                height: 80px;
                border-radius: 50%;
                overflow: hidden;
                margin-right: 20px;
                
                img {
                    width: 100%;
                    height: 100%;
                    object-fit: cover;
                }
            }
            
            .avatar-info {
                flex: 1;
                
                .username {
                    font-size: 17px;
                    font-weight: 500;
                    margin-bottom: 6px;
                    color: #1d1d1f;
                }
                
                .avatar-tip {
                    font-size: 13px;
                    color: #86868b;
                }
            }
            
            .btn-upload {
                padding: 8px 16px;
                background-color: #f5f5f7;
                border: none;
                border-radius: 980px;
                cursor: pointer;
                font-size: 13px;
                color: #1d1d1f;
                transition: all 0.3s ease;
                
                &:hover {
                    background-color: #e8e8ed;
                }
            }
        }
        
        .info-form {
            padding: 30px;
            
            .form-item {
                width: 100%;
                display: flex;
                justify-content: center;
                align-items: center;
                margin-bottom: 24px;
                
                .item-label {
                    width: 80px;
                    color: #1d1d1f;
                    font-size: 14px;
                    text-align: right;
                    margin-right: 20px;
                }
                
                .item-input {
                    flex: 1;
                    max-width: 400px;
                    
                    input, select {
                        width: 100%;
                        padding: 10px 14px;
                        border: 1px solid #d2d2d7;
                        border-radius: 8px;
                        font-size: 14px;
                        color: #1d1d1f;
                        background-color: #fff;
                        transition: all 0.3s ease;
                        
                        &:focus {
                            border-color: #c82a14;
                            box-shadow: 0 0 0 4px #c829140b;
                            outline: none;
                        }
                    }
                }
            }
            
            .form-actions {
                margin-top: 30px;
                display: flex;
                justify-content: center;

                button {
                    padding: 10px 22px;
                    border-radius: 980px;
                    cursor: pointer;
                    font-size: 14px;
                    margin-right: 15px;
                    transition: all 0.3s ease;
                }
                
                .btn-save {
                    background-color:#c82a14;
                    color: #fff;
                    border: none;
                    
                    &:hover {
                        background-color: rgb(252, 80, 57);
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
}
</style>
