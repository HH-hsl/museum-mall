<template>
    <div class="footer-layout">
        <div class="footer-content">
            <div class="footer-section">
                <h3>关于我们</h3>
                <ul>
                    <li><a href="#">公司简介</a></li>
                    <li><a href="#">发展历程</a></li>
                    <li><a href="#">企业文化</a></li>
                </ul>
            </div>
            
            <div class="footer-section">
                <h3>帮助中心</h3>
                <ul>
                    <li><a href="#">购物指南</a></li>
                    <li><a href="#">支付方式</a></li>
                    <li><a href="#">配送方式</a></li>
                </ul>
            </div>
            
            <div class="footer-section">
                <h3>联系我们</h3>
                <ul>
                    <li><a href="#">在线客服</a></li>
                    <li><a href="#">意见反馈</a></li>
                    <li><a href="#">合作洽谈</a></li>
                </ul>
            </div>
            
            <div class="footer-section">
                <h3>关注我们</h3>
                <div class="social-links">
                    <a href="#" class="social-link" title="微信">
                        <WechatOutlined />
                    </a>
                    <a href="#" class="social-link" title="微博">
                        <WeiboOutlined />
                    </a>
                    <a href="#" class="social-link" title="抖音">
                        <VideoCameraOutlined />
                    </a>
                </div>
            </div>
        </div>
        
        <div class="footer-bottom">
            <p>&copy; 2024 MuseumMall. All rights reserved.</p>
        </div>
    </div>
</template>

<script setup>
    import { WechatOutlined, WeiboOutlined, VideoCameraOutlined } from '@ant-design/icons-vue';
</script>

<style lang="scss" scoped>
.footer-layout {
    background-color: #f8f8f8;
    padding: 40px 0 20px;
    margin-top: 40px;
    
    .footer-content {
        max-width: 1200px;
        margin: 0 auto;
        display: flex;
        justify-content: space-between;
        flex-wrap: wrap;
        padding: 0 20px;
        
        .footer-section {
            flex: 1;
            min-width: 200px;
            margin-bottom: 30px;
            
            h3 {
                font-size: 16px;
                font-weight: 600;
                margin-bottom: 20px;
                color: #333;
            }
            
            ul {
                list-style: none;
                padding: 0;
                margin: 0;
                
                li {
                    margin-bottom: 12px;
                    
                    a {
                        color: #666;
                        text-decoration: none;
                        font-size: 14px;
                        transition: color 0.3s;
                        
                        &:hover {
                            color: #d73927;
                        }
                    }
                }
            }
            
            .social-links {
                display: flex;
                gap: 15px;
                
                .social-link {
                    display: inline-block;
                    width: 36px;
                    height: 36px;
                    line-height: 36px;
                    text-align: center;
                    background-color: #e8e8e8;
                    border-radius: 50%;
                    color: #666;
                    transition: all 0.3s;
                    
                    &:hover {
                        background-color: #d73927;
                        color: #fff;
                    }
                }
            }
        }
    }
    
    .footer-bottom {
        text-align: center;
        padding-top: 20px;
        border-top: 1px solid #e8e8e8;
        
        p {
            margin: 0;
            color: #999;
            font-size: 14px;
        }
    }
}
</style>
