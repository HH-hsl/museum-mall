<template>
    <div class="safe-layout">
        <div class="safe-container">
            <div class="safe-content">
                
                <div class="safe-form">
                    <div class="form-section">
                        <div class="section-title">修改密码</div>
                        <div class="form-item">
                            <div class="item-label">当前密码</div>
                            <div class="item-input">
                                <input type="password" v-model="passwordForm.currentPassword" placeholder="请输入当前密码" />
                            </div>
                        </div>
                        
                        <div class="form-item">
                            <div class="item-label">新密码</div>
                            <div class="item-input">
                                <input type="password" v-model="passwordForm.newPassword" placeholder="请输入新密码" />
                            </div>
                        </div>
                        
                        <div class="form-item">
                            <div class="item-label">确认密码</div>
                            <div class="item-input">
                                <input type="password" v-model="passwordForm.confirmPassword" placeholder="请再次输入新密码" />
                            </div>
                        </div>
                        
                        <div class="form-actions">
                            <button class="btn-save" @click="handleSavePassword">保存修改</button>
                            <button class="btn-cancel" @click="handleCancelPassword">取消</button>
                        </div>
                    </div>
                    

                </div>
            </div>
        </div>
    </div>
</template>

<script setup>
import { reactive } from 'vue'

// 密码表单数据
const passwordForm = reactive({
    currentPassword: '',
    newPassword: '',
    confirmPassword: ''
})

// 保存密码修改
const handleSavePassword = () => {
    // 验证密码
    if (!passwordForm.currentPassword) {
        alert('请输入当前密码')
        return
    }
    
    if (!passwordForm.newPassword) {
        alert('请输入新密码')
        return
    }
    
    if (passwordForm.newPassword !== passwordForm.confirmPassword) {
        alert('两次输入的密码不一致')
        return
    }
    
    // 这里可以添加保存到后端的逻辑
    console.log('保存密码修改', passwordForm)
    alert('密码修改成功')
    
    // 重置表单
    passwordForm.currentPassword = ''
    passwordForm.newPassword = ''
    passwordForm.confirmPassword = ''
}

// 取消密码修改
const handleCancelPassword = () => {
    // 重置表单
    passwordForm.currentPassword = ''
    passwordForm.newPassword = ''
    passwordForm.confirmPassword = ''
}
</script>

<style lang="scss" scoped>
.safe-layout {
    width: 100%;
    box-sizing: border-box;

}

.safe-container {
    background-color: #fff;
    border-radius: 18px;
    overflow: hidden;
    
    .safe-content {
        
        .safe-form {
            padding: 15px 30px;

            .form-section {
                margin-bottom: 40px;
                
                &:last-child {
                    margin-bottom: 0;
                }
                
                .section-title {
                    font-size: 17px;
                    font-weight: 600;
                    color: #1d1d1f;
                    margin-bottom: 20px;
                }
                
                .form-item {
                    display: flex;
                    align-items: center;
                    margin-bottom: 20px;
                    
                    .item-label {
                        width: 100px;
                        color: #1d1d1f;
                        font-size: 14px;
                        text-align: right;
                        margin-right: 20px;
                    }
                    
                    .item-input {
                        flex: 1;
                        max-width: 400px;
                        
                        input {
                            width: 100%;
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
                    margin-top: 30px;
                    margin-left: 120px;
                    
                    button {
                        padding: 10px 22px;
                        border-radius: 980px;
                        cursor: pointer;
                        font-size: 14px;
                        margin-right: 15px;
                        transition: all 0.3s ease;
                    }
                    
                    .btn-save {
                        background-color: #0071e3;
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
    }
}
</style>
