<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
<title>无碍之境 - 无障碍设施与AI辅助服务平台</title>
<style>
    /* ========== 全局样式 ========== */
    * {
        margin: 0;
        padding: 0;
        box-sizing: border-box;
        font-family: "Microsoft YaHei", "PingFang SC", "Helvetica Neue", Roboto, sans-serif;
    }

    :root {
        --primary-color: #2E7D32;
        --secondary-color: #8D6E63;
        --bg-light: #F5F5F0;
        --text-dark: #1e2a1e;
        --text-light: #4a5b4a;
        --white: #FFFFFF;
        --shadow: 0 8px 20px rgba(0,0,0,0.05), 0 2px 6px rgba(0,0,0,0.03);
        --radius: 20px;
    }

    body {
        background-color: var(--bg-light);
        color: var(--text-dark);
        line-height: 1.5;
    }

    /* 注册弹窗 */
    .modal {
        display: none;
        position: fixed;
        z-index: 10000;
        left: 0;
        top: 0;
        width: 100%;
        height: 100%;
        background: rgba(0,0,0,0.5);
        align-items: center;
        justify-content: center;
    }
    .modal-content {
        background: #fff;
        margin: auto;
        padding: 30px;
        width: 90%;
        max-width: 450px;
        border-radius: 28px;
        box-shadow: 0 20px 35px rgba(0,0,0,0.2);
        position: relative;
    }
    .close-modal {
        position: absolute;
        right: 22px;
        top: 18px;
        font-size: 28px;
        cursor: pointer;
        color: #7f8c7a;
    }
    .close-modal:hover { color: var(--primary-color); }

    /* 登录页面 */
    .login-page {
        width: 100vw;
        height: 100vh;
        display: flex;
        align-items: center;
        justify-content: center;
        background: linear-gradient(135deg, #e9f5e9 0%, #ddebd9 100%);
    }
    .login-left {
        width: 50%;
        background: linear-gradient(rgba(0,0,0,0.4), rgba(0,0,0,0.4)), url('https://picsum.photos/id/13/800/600') center/cover no-repeat;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        color: white;
        padding: 40px;
        text-align: center;
        text-shadow: 0 2px 4px rgba(0,0,0,0.5);
    }
    .login-left h2 { font-size: 2rem; margin-bottom: 1rem; }
    .login-container {
        width: 90%;
        max-width: 1200px;
        min-height: 500px;
        background: var(--white);
        border-radius: var(--radius);
        box-shadow: var(--shadow);
        display: flex;
        overflow: hidden;
    }
    .login-right {
        width: 50%;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        padding: 40px;
        background: white;
    }
    .login-right h2 { font-size: 28px; color: var(--primary-color); margin-bottom: 32px; }
    .form-group { width: 100%; margin-bottom: 24px; }
    .form-group label { display: block; margin-bottom: 8px; font-weight: 500; }
    .form-group input, .form-select, .form-textarea {
        width: 100%;
        padding: 12px 18px;
        border: 1px solid #d0dbce;
        border-radius: 40px;
        font-size: 16px;
        background: #fefef7;
    }
    .form-group input:focus {
        outline: none;
        border-color: var(--primary-color);
    }
    .btn {
        width: 100%;
        padding: 12px;
        border: none;
        border-radius: 40px;
        font-size: 16px;
        font-weight: 600;
        cursor: pointer;
        transition: 0.2s;
    }
    .btn-primary { background-color: var(--primary-color); color: white; }
    .btn-primary:hover { background-color: #1b5e20; }
    .btn-secondary { background: transparent; color: var(--primary-color); border: 1.5px solid var(--primary-color); margin-top: 12px; }
    .btn-secondary:hover { background: #e8f5e9; }
    .login-tip { margin-top: 24px; color: #6c7a6b; font-size: 14px; text-align: center; }

    /* 主页面 */
    .main-page {
        display: none;
        width: 100vw;
        height: 100vh;
        overflow: hidden;
    }
    .sidebar {
        width: 260px;
        background: var(--white);
        box-shadow: 2px 0 12px rgba(0,0,0,0.04);
        display: flex;
        flex-direction: column;
        padding: 28px 0 20px;
    }
    .sidebar-logo { padding: 0 24px 24px; border-bottom: 1px solid #ecf3e8; margin-bottom: 20px; }
    .sidebar-logo h2 { color: var(--primary-color); font-size: 24px; }
    .sidebar-menu { flex: 1; list-style: none; }
    .sidebar-menu li { margin-bottom: 8px; }
    .sidebar-menu a {
        display: block;
        padding: 12px 28px;
        color: #2c3e2b;
        text-decoration: none;
        font-weight: 500;
        transition: all 0.2s;
        border-left: 4px solid transparent;
        cursor: pointer;
    }
    .sidebar-menu a:hover, .sidebar-menu a.active {
        background-color: #edf7ea;
        color: var(--primary-color);
        border-left-color: var(--primary-color);
    }
    .sidebar-footer { padding: 20px; text-align: center; font-size: 12px; color: #9aaa97; border-top: 1px solid #ecf3e8; }
    .content-area {
        flex: 1;
        overflow-y: auto;
        background: var(--bg-light);
    }

    /* 首页 */
    .home-banner {
        width: 100%;
        background: linear-gradient(rgba(30,45,25,0.5), rgba(25,40,20,0.5)), url('https://picsum.photos/id/96/1600/900') center/cover no-repeat;
        min-height: 100vh;
        display: flex;
        flex-direction: column;
        align-items: center;
        justify-content: center;
        text-align: center;
        padding: 60px 24px;
    }
    .home-banner h1 { font-size: 52px; color: #FEF9E6; text-shadow: 0 4px 14px rgba(0,0,0,0.5); margin-bottom: 20px; }
    .home-banner h1 span { color: #FFE0A3; }
    .home-banner .subtitle { font-size: 22px; color: #FFF5E6; max-width: 800px; margin-bottom: 40px; }
    .home-banner .quote { background: rgba(0,0,0,0.55); backdrop-filter: blur(4px); padding: 20px 32px; border-radius: 60px; color: #FFF7E8; font-size: 20px; max-width: 800px; }
    .home-intro { max-width: 1280px; margin: 60px auto; display: grid; grid-template-columns: repeat(auto-fit, minmax(260px,1fr)); gap: 32px; padding: 0 32px; }
    .intro-card { background: rgba(255,255,255,0.92); padding: 32px 20px; border-radius: 36px; text-align: center; transition: 0.25s; }
    .intro-card:hover { transform: translateY(-6px); background: white; }
    .intro-card h3 { color: var(--primary-color); font-size: 24px; margin-bottom: 16px; }

    /* 模块通用 */
    .module-section { display: none; max-width: 1400px; margin: 0 auto; padding: 40px 32px; }
    .module-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 32px; flex-wrap: wrap; }
    .module-header h2 { font-size: 32px; color: var(--primary-color); }
    .filter-tags { display: flex; gap: 12px; flex-wrap: wrap; margin-bottom: 32px; }
    .filter-tag { padding: 8px 22px; background: white; border: 1px solid #d4e2cf; border-radius: 40px; cursor: pointer; font-size: 14px; transition: 0.2s; }
    .filter-tag.active, .filter-tag:hover { background: var(--primary-color); color: white; border-color: var(--primary-color); }
    .cards-container { display: grid; grid-template-columns: repeat(auto-fill, minmax(330px, 1fr)); gap: 28px; }
    .defect-card { background: white; border-radius: 28px; overflow: hidden; box-shadow: var(--shadow); transition: 0.25s; }
    .defect-card:hover { transform: translateY(-5px); }
    .card-img { width: 100%; height: 180px; display: flex; align-items: center; justify-content: center; font-size: 48px; background: #e2f0dc; }
    .card-content { padding: 20px; }
    .card-tag { display: inline-block; background: #eef5ea; color: #2e6b2f; border-radius: 40px; padding: 4px 14px; font-size: 12px; margin-bottom: 12px; }
    .card-content h3 { font-size: 20px; margin-bottom: 12px; }
    .card-content p { color: #4d6049; margin-bottom: 16px; }
    .card-detail { color: var(--primary-color); font-weight: 600; text-decoration: none; cursor: pointer; }
    
    /* 数据图表 */
    .data-overview { background: white; border-radius: 28px; padding: 24px; margin-bottom: 36px; }
    .data-chart { display: flex; align-items: flex-end; justify-content: space-around; gap: 20px; padding: 20px; flex-wrap: wrap; }
    .chart-item { flex: 1; min-width: 70px; text-align: center; }
    .chart-bar { width: 55px; background: linear-gradient(0deg, #2E7D32, #6fbf4c); border-radius: 12px 12px 6px 6px; margin: 0 auto 8px; position: relative; }
    .chart-bar .value { position: absolute; top: -28px; left: 50%; transform: translateX(-50%); font-weight: bold; color: #1b5e20; background: rgba(255,255,240,0.9); padding: 2px 8px; border-radius: 40px; font-size: 13px; }
    .chart-label { font-size: 14px; font-weight: 500; color: #2d4a2c; }
    .chart-desc { font-size: 12px; color: #7c9477; }

    /* AI助手 */
    .ai-assistant-container { display: flex; flex-direction: column; height: 65vh; background: white; border-radius: 36px; padding: 20px; }
    .ai-chat-history { flex: 1; overflow-y: auto; padding: 16px; background: #fafaf5; border-radius: 28px; margin-bottom: 20px; }
    .chat-message { display: flex; gap: 12px; margin-bottom: 24px; }
    .chat-message.user { flex-direction: row-reverse; }
    .chat-avatar { width: 42px; height: 42px; background: var(--primary-color); border-radius: 42px; display: flex; align-items: center; justify-content: center; color: white; font-weight: bold; }
    .chat-bubble { max-width: 75%; padding: 12px 20px; border-radius: 28px; font-size: 15px; }
    .chat-message.ai .chat-bubble { background: #eaf5e6; color: #1e331c; }
    .chat-message.user .chat-bubble { background: var(--primary-color); color: white; }
    .ai-input-area { display: flex; gap: 12px; }
    .ai-input-area input { flex: 1; padding: 14px 20px; border-radius: 48px; border: 1px solid #cbdcc6; font-size: 16px; }
    .ai-input-area button { padding: 12px 28px; background: var(--primary-color); border: none; border-radius: 48px; color: white; font-weight: 600; cursor: pointer; }

    /* 搜索框 */
    .search-box { display: flex; gap: 10px; }
    .search-box input { padding: 8px 16px; border-radius: 40px; border: 1px solid #d4e2cf; width: 220px; }
    .search-box button { padding: 8px 20px; background: var(--primary-color); color: white; border: none; border-radius: 40px; cursor: pointer; }

    /* 响应式 */
    @media (max-width: 860px) {
        .sidebar { width: 100%; flex-direction: row; overflow-x: auto; padding: 12px; }
        .sidebar-logo { display: none; }
        .sidebar-menu { display: flex; flex-direction: row; gap: 4px; }
        .sidebar-menu a { padding: 8px 18px; border-left: none; border-bottom: 3px solid transparent; }
        .main-page { flex-direction: column; }
        .home-banner h1 { font-size: 36px; }
        .login-container { flex-direction: column; }
        .login-left, .login-right { width: 100%; }
        .login-left { min-height: 200px; }
    }
</style>
</head>
<body>

<!-- 注册弹窗 -->
<div id="registerModal" class="modal">
    <div class="modal-content">
        <span class="close-modal">&times;</span>
        <h2 style="color:#2E7D32; margin-bottom:20px;">用户注册</h2>
        <div class="form-group"><label>用户名</label><input type="text" id="regUser" placeholder="请输入用户名"></div>
        <div class="form-group"><label>密码</label><input type="password" id="regPwd" placeholder="请输入密码"></div>
        <button class="btn btn-primary" id="doRegisterBtn">立即注册</button>
    </div>
</div>

<!-- 登录页面 -->
<div class="login-page" id="loginPage">
    <div class="login-container">
        <div class="login-left"><h2>无碍之境</h2><p>让每个人都能体面出行</p></div>
        <div class="login-right">
            <h2>用户登录</h2>
            <div class="form-group"><label>用户名</label><input type="text" id="username" placeholder="请输入用户名"></div>
            <div class="form-group"><label>密码</label><input type="password" id="password" placeholder="请输入密码"></div>
            <button class="btn btn-primary" id="loginBtn">登录</button>
            <button class="btn btn-secondary" id="registerBtn">注册账号</button>
            <p class="login-tip">首次使用请注册，登录后体验无障碍服务</p>
        </div>
    </div>
</div>

<!-- 主页面 -->
<div class="main-page" id="mainPage">
    <aside class="sidebar">
        <div class="sidebar-logo"><h2>无碍之境</h2></div>
        <ul class="sidebar-menu">
            <li><a class="nav-item active" data-page="home">🏠 首页</a></li>
            <li><a class="nav-item" data-page="defect">📋 设施缺陷展示</a></li>
            <li><a class="nav-item" data-page="feedback">💬 需求反馈</a></li>
            <li><a class="nav-item" data-page="ai">🤖 AI智能助手</a></li>
            <li><a class="nav-item" data-page="knowledge">📚 知识科普</a></li>
        </ul>
        <div class="sidebar-footer"><p>© 2026 无碍之境 | 民生之温</p></div>
    </aside>
    <main class="content-area">
        <!-- 首页 -->
        <div class="page-content" id="homePage">
            <div class="home-banner">
                <h1>无碍之境，民生之温<br><span>——无障碍环境建设现状与公众需求调研</span></h1>
                <p class="subtitle">以青年之眼，察民生之微；用脚步丈量城市温度，为全龄友好发声。</p>
                <div class="quote">“让每一位老人、残障朋友、推婴儿车的母亲，都能体面出行，尊严生活。”</div>
            </div>
            <div class="home-intro">
                <div class="intro-card"><h3>📊 设施现状展示</h3><p>七大场景高频缺陷，直观展示出行障碍。</p></div>
                <div class="intro-card"><h3>🗣️ 公众需求收集</h3><p>表达真实诉求，助力无障碍环境优化。</p></div>
                <div class="intro-card"><h3>🧠 AI智能辅助</h3><p>实时出行助手，解决出行难题。</p></div>
                <div class="intro-card"><h3>📖 无障碍知识科普</h3><p>普及标准与理念，共建包容社会。</p></div>
            </div>
        </div>

        <!-- 设施缺陷展示模块 -->
        <div class="module-section" id="defectPage">
            <div class="module-header">
                <h2>无障碍设施缺陷展示</h2>
                <div class="search-box">
                    <input type="text" id="defectSearchInput" placeholder="搜索场所/缺陷...">
                    <button id="defectSearchBtn">搜索</button>
                </div>
            </div>
            <div class="filter-tags" id="defectFilterTags">
                <span class="filter-tag active" data-scene="all">全部场景</span>
                <span class="filter-tag" data-scene="road">城市道路</span>
                <span class="filter-tag" data-scene="traffic">公共交通</span>
                <span class="filter-tag" data-scene="mall">商场超市</span>
                <span class="filter-tag" data-scene="hospital">医院</span>
                <span class="filter-tag" data-scene="park">公园景区</span>
                <span class="filter-tag" data-scene="toilet">公共卫生间</span>
                <span class="filter-tag" data-scene="community">住宅小区</span>
            </div>
            <div class="data-overview">
                <h3>📊 高频缺陷数据概览</h3>
                <div class="data-chart" id="defectChart"></div>
            </div>
            <div class="cards-container" id="defectCardsContainer"></div>
            <div id="noResultMsg" style="display:none; text-align:center; padding:40px;">🔍 没有找到相关缺陷信息</div>
        </div>

        <!-- 反馈模块 -->
        <div class="module-section" id="feedbackPage">
            <div class="module-header"><h2>公众需求与意见反馈</h2></div>
            <div class="module-content">
                <h3>📝 提交您的需求与建议</h3>
                <form class="feedback-form">
                    <div class="form-group"><label>您的身份</label><select class="form-select" id="feedbackIdentity"><option>视障人士</option><option>听障人士</option><option>行动不便者</option><option>老年人</option><option>普通公众</option></select></div>
                    <div class="form-group"><label>反馈类型</label><select class="form-select" id="feedbackType"><option>设施缺陷举报</option><option>需求建议</option><option>其他</option></select></div>
                    <div class="form-group"><label>具体描述</label><textarea class="form-textarea" id="feedbackDesc" rows="3" placeholder="请详细描述..."></textarea></div>
                    <div class="form-group"><label>所在城市</label><input type="text" class="form-select" id="feedbackCity" placeholder="城市"></div>
                    <button type="button" class="btn btn-primary" id="submitFeedbackBtn">提交反馈</button>
                </form>
                <h3 style="margin-top:48px">⭐ 优质需求公示</h3>
                <div class="cards-container">
                    <div class="defect-card"><div class="card-content"><span class="card-tag">高频需求</span><h3>盲道修复与常态化管理</h3><p>加强日常监管，严治占道，保障视障人士出行安全。</p></div></div>
                    <div class="defect-card"><div class="card-content"><span class="card-tag">迫切需求</span><h3>医院无障碍电梯全覆盖</h3><p>高低按钮+语音提示，方便轮椅使用者独立操作。</p></div></div>
                </div>
            </div>
        </div>

        <!-- AI助手模块 -->
        <div class="module-section" id="aiPage">
            <div class="module-header"><h2>🤖 AI智能辅助助手</h2></div>
            <div class="ai-assistant-container">
                <div class="ai-chat-history" id="chatHistory">
                    <div class="chat-message ai">
                        <div class="chat-avatar">AI</div>
                        <div class="chat-bubble">您好！我是无障碍出行AI助手，请描述您遇到的出行问题，我会提供实用建议～</div>
                    </div>
                </div>
                <div class="ai-input-area">
                    <input type="text" id="aiInput" placeholder="例如：商场盲道被占怎么办？">
                    <button id="sendAiBtn">发送</button>
                    <button id="voiceMockBtn" style="background:#66BB6A;">🎤 语音</button>
                </div>
            </div>
        </div>

        <!-- 知识科普模块 -->
        <div class="module-section" id="knowledgePage">
            <div class="module-header"><h2>无障碍知识科普</h2></div>
            <div class="module-content">
                <div class="filter-tags" id="knowledgeTags">
                    <span class="filter-tag active" data-tab="knowledge">📖 知识学习</span>
                    <span class="filter-tag" data-tab="help">🤝 帮扶指南</span>
                    <span class="filter-tag" data-tab="policy">📜 政策解读</span>
                    <span class="filter-tag" data-tab="mistake">⚠️ 常见误区</span>
                </div>
                <div class="tab-content">
                    <div class="tab-pane active" id="tab-knowledge">
                        <div class="cards-container">
                            <div class="defect-card"><div class="card-content"><h3>无障碍设施建设国家标准</h3><p>解读GB 50763-2012关键指标</p><a class="card-detail" onclick="openModal('无障碍国标','轮椅坡道1:12，盲道触感条清晰，无障碍电梯语音报层。')">查看详情 →</a></div></div>
                            <div class="defect-card"><div class="card-content"><h3>无障碍设施分类与用途</h3><p>通行、服务、信息三大类</p><a class="card-detail" onclick="openModal('分类与用途','盲道、坡道、无障碍卫生间、低位服务台等。')">查看详情 →</a></div></div>
                        </div>
                    </div>
                    <div class="tab-pane" id="tab-help">
                        <div class="cards-container">
                            <div class="defect-card"><div class="card-content"><h3>视障人士出行帮扶技巧</h3><a class="card-detail" onclick="openModal('视障帮扶','轻问需求，让扶肘部，提前告知障碍，离开时告知。')">查看详情 →</a></div></div>
                            <div class="defect-card"><div class="card-content"><h3>轮椅使用者帮扶指南</h3><a class="card-detail" onclick="openModal('轮椅帮扶','询问后推行，上下坡平稳，电梯内面向门。')">查看详情 →</a></div></div>
                        </div>
                    </div>
                    <div class="tab-pane" id="tab-policy">
                        <div class="cards-container">
                            <div class="defect-card"><div class="card-content"><h3>《无障碍环境建设法》核心条款</h3><a class="card-detail" onclick="openModal('无障碍环境建设法','2023年实施，禁止占用盲道，违者罚款。')">查看详情 →</a></div></div>
                        </div>
                    </div>
                    <div class="tab-pane" id="tab-mistake">
                        <div class="cards-container">
                            <div class="defect-card"><div class="card-content"><h3>无障碍常见误区纠正</h3><a class="card-detail" onclick="openModal('误区纠正','无障碍设施服务全龄人群，盲道是生命通道。')">查看详情 →</a></div></div>
                        </div>
                    </div>
                </div>
                <h3 style="margin-top: 40px;">📝 无障碍知识自测</h3>
                <div id="quiz-questions"></div>
                <button class="btn btn-primary" id="submit-quiz" style="max-width:220px; margin-top:20px;">提交答案</button>
                <div id="quiz-result" style="margin-top:20px;"></div>
            </div>
        </div>
    </main>
</div>

<!-- 弹窗遮罩 -->
<div class="modal-overlay" id="modalOverlay" style="display:none; position:fixed; top:0; left:0; width:100%; height:100%; background:rgba(0,0,0,0.6); align-items:center; justify-content:center; z-index:10001;">
    <div style="background:white; max-width:620px; width:90%; border-radius:40px; overflow:hidden;">
        <div style="background:#2E7D32; padding:18px 24px; color:white; display:flex; justify-content:space-between;">
            <h3 id="modalTitle"></h3><span style="font-size:28px; cursor:pointer;" onclick="closeModal()">&times;</span>
        </div>
        <div style="padding:28px; line-height:1.7;" id="modalBody"></div>
        <div style="padding:16px 24px; text-align:right; border-top:1px solid #e2ecd9;"><button class="btn btn-primary" onclick="closeModal()" style="width:auto; padding:8px 24px;">确定</button></div>
    </div>
</div>

<script>
// ========== 全局变量 ==========
let currentQuiz = [];

// ========== 弹窗函数 ==========
window.openModal = function(title, content) {
    document.getElementById('modalTitle').innerText = title;
    document.getElementById('modalBody').innerHTML = content;
    document.getElementById('modalOverlay').style.display = 'flex';
};
window.closeModal = function() {
    document.getElementById('modalOverlay').style.display = 'none';
};

// ========== 登录注册逻辑 ==========
function initAuth() {
    const loginPage = document.getElementById('loginPage');
    const mainPage = document.getElementById('mainPage');
    const loginBtn = document.getElementById('loginBtn');
    const registerBtn = document.getElementById('registerBtn');
    const registerModal = document.getElementById('registerModal');
    const closeModalBtn = document.querySelector('.close-modal');
    const doRegister = document.getElementById('doRegisterBtn');

    registerBtn.onclick = () => registerModal.style.display = 'flex';
    if(closeModalBtn) closeModalBtn.onclick = () => registerModal.style.display = 'none';
    window.onclick = e => { if(e.target === registerModal) registerModal.style.display = 'none'; };
    
    doRegister.onclick = () => {
        let u = document.getElementById('regUser').value.trim();
        let p = document.getElementById('regPwd').value.trim();
        if(u && p) {
            localStorage.setItem('user', u);
            localStorage.setItem('pwd', p);
            alert('注册成功！');
            registerModal.style.display = 'none';
        } else alert('请填写完整信息');
    };
    
    loginBtn.onclick = () => {
        let u = document.getElementById('username').value;
        let p = document.getElementById('password').value;
        let lu = localStorage.getItem('user');
        let lp = localStorage.getItem('pwd');
        if(!lu) {
            localStorage.setItem('user', u);
            localStorage.setItem('pwd', p);
            alert('首次登录，已自动注册');
        }
        if(u === localStorage.getItem('user') && p === localStorage.getItem('pwd')) {
            loginPage.style.display = 'none';
            mainPage.style.display = 'flex';
            showPage('home');
        } else alert('用户名或密码错误');
    };
}

// ========== 页面切换 ==========
function showPage(pageId) {
    const homeDiv = document.getElementById('homePage');
    const allModules = document.querySelectorAll('.module-section');
    const navLinks = document.querySelectorAll('.nav-item');
    
    if(homeDiv) homeDiv.style.display = 'none';
    allModules.forEach(mod => mod.style.display = 'none');
    
    if(pageId === 'home') {
        if(homeDiv) homeDiv.style.display = 'block';
    } else {
        let target = document.getElementById(pageId + 'Page');
        if(target) target.style.display = 'block';
    }
    
    navLinks.forEach(link => link.classList.remove('active'));
    const activeNav = document.querySelector(`.nav-item[data-page="${pageId}"]`);
    if(activeNav) activeNav.classList.add('active');
    
    if(pageId === 'knowledge' && typeof renderQuiz === 'function') renderQuiz();
}

// ========== 缺陷数据 ==========
const defectsList = [
    { scene: "road", title: "盲道被车辆/摊贩占用", desc: "共享单车、机动车随意停放，视障人士无法通行", imgBg: "🚧" },
    { scene: "road", title: "轮椅坡道过陡且无防滑", desc: "坡道坡度超过1:12，雨天湿滑无扶手", imgBg: "⚠️" },
    { scene: "traffic", title: "公交站台无坡道", desc: "站台与路面高差大，轮椅无法上下", imgBg: "🚌" },
    { scene: "traffic", title: "地铁无障碍电梯常关闭", desc: "无障碍电梯位置隐蔽或长期维护", imgBg: "🚇" },
    { scene: "mall", title: "收银台过高无低位窗口", desc: "轮椅使用者无法平视交流", imgBg: "💳" },
    { scene: "mall", title: "货架间距狭窄", desc: "轮椅在货架间无法转弯", imgBg: "🛒" },
    { scene: "hospital", title: "电梯无低位按钮", desc: "轮椅使用者够不到高层按钮", imgBg: "🏥" },
    { scene: "hospital", title: "无障碍卫生间被占用", desc: "专用卫生间堆放杂物", imgBg: "🚻" },
    { scene: "park", title: "出入口无坡道", desc: "公园大门只有台阶，轮椅无法进入", imgBg: "🌳" },
    { scene: "park", title: "游步道不平整", desc: "路面坑洼，轮椅推行困难", imgBg: "🚶" },
    { scene: "toilet", title: "无障碍卫生间上锁", desc: "长期锁闭或用于储物", imgBg: "🔒" },
    { scene: "toilet", title: "紧急呼叫按钮失灵", desc: "求助装置损坏，无法呼救", imgBg: "🆘" },
    { scene: "community", title: "单元门口无坡道", desc: "只有台阶，轮椅无法入户", imgBg: "🏘️" },
    { scene: "community", title: "夜间照明不足", desc: "小区道路昏暗，老人易摔倒", imgBg: "💡" }
];

function getSceneName(scene) {
    const map = { road: '城市道路', traffic: '公共交通', mall: '商场超市', hospital: '医院', park: '公园景区', toilet: '公共卫生间', community: '住宅小区' };
    return map[scene] || '其他';
}

function renderDefectCards(filterScene = 'all', keyword = '') {
    const container = document.getElementById('defectCardsContainer');
    const noResultMsg = document.getElementById('noResultMsg');
    if(!container) return;
    
    let filtered = defectsList;
    if(filterScene !== 'all') filtered = filtered.filter(card => card.scene === filterScene);
    if(keyword.trim()) {
        const kw = keyword.trim().toLowerCase();
        filtered = filtered.filter(card => card.title.toLowerCase().includes(kw) || card.desc.toLowerCase().includes(kw));
    }
    
    container.innerHTML = '';
    if(filtered.length === 0) {
        noResultMsg.style.display = 'block';
        return;
    }
    noResultMsg.style.display = 'none';
    
    filtered.forEach(card => {
        const cardDiv = document.createElement('div');
        cardDiv.className = 'defect-card';
        cardDiv.innerHTML = `
            <div class="card-img">${card.imgBg}</div>
            <div class="card-content">
                <span class="card-tag">${getSceneName(card.scene)}</span>
                <h3>${card.title}</h3>
                <p>${card.desc}</p>
                <a class="card-detail" onclick="openModal('${card.title}', '<p>${card.desc}</p><p style=\"margin-top:12px; color:#2E7D32;\">📍 建议反馈至当地住建或残联部门</p>')">查看详情 →</a>
            </div>
        `;
        container.appendChild(cardDiv);
    });
}

// 图表数据
const chartData = [
    { label: "盲道占用", percent: 65, desc: "共享单车/车辆占压" },
    { label: "无障碍卫生间缺失", percent: 40, desc: "设施不全或上锁" },
    { label: "坡道不规范", percent: 35, desc: "过陡/无防滑" },
    { label: "电梯无语音提示", percent: 30, desc: "无盲文按钮" },
    { label: "标识缺失", percent: 25, desc: "导视不清" }
];

function renderChart() {
    const container = document.getElementById('defectChart');
    if(!container) return;
    container.innerHTML = '';
    chartData.forEach(item => {
        const barHeight = Math.max(40, (item.percent / 100) * 150);
        container.innerHTML += `
            <div class="chart-item">
                <div class="chart-bar" style="height: ${barHeight}px;"><span class="value">${item.percent}%</span></div>
                <div class="chart-label">${item.label}</div>
                <div class="chart-desc">${item.desc}</div>
            </div>
        `;
    });
}

// ========== AI助手（模拟回复，无需API Key） ==========
function initAI() {
    const chatHistory = document.getElementById('chatHistory');
    const aiInput = document.getElementById('aiInput');
    const sendBtn = document.getElementById('sendAiBtn');
    const voiceBtn = document.getElementById('voiceMockBtn');
    
    // 智能回复库
    const replyMap = {
        '盲道': '如果遇到盲道被占用，建议：1. 拍照记录位置和时间 2. 拨打12345市民热线反映 3. 通过“随申办”等APP上报',
        '电梯': '无障碍电梯问题可向物业或商场管理处反馈，要求加装低位按钮和语音提示。',
        '坡道': '坡道过陡不符合国标（应≤1:12），可向住建部门投诉要求整改。',
        '卫生间': '无障碍卫生间被占用或上锁，可要求管理方立即开放并加强监管。',
        '公交': '公交无障碍问题可向交通委或公交公司反馈，要求配备伸缩踏板。',
        '医院': '医院无障碍设施问题可向卫健委或医院投诉办反映。',
        '默认': '感谢您的反馈！建议您记录具体位置，通过12345市民热线或当地残联反映问题。同时可以拍照留证，便于相关部门跟进处理。'
    };
    
    function getReply(msg) {
        for(let [key, reply] of Object.entries(replyMap)) {
            if(msg.includes(key)) return reply;
        }
        return replyMap['默认'];
    }
    
    function addMessage(role, text) {
        const msgDiv = document.createElement('div');
        msgDiv.className = `chat-message ${role}`;
        const avatar = role === 'ai' ? 'AI' : '我';
        msgDiv.innerHTML = `<div class="chat-avatar">${avatar}</div><div class="chat-bubble">${text}</div>`;
        chatHistory.appendChild(msgDiv);
        chatHistory.scrollTop = chatHistory.scrollHeight;
    }
    
    sendBtn.onclick = async () => {
        let txt = aiInput.value.trim();
        if(!txt) return;
        addMessage('user', txt);
        aiInput.value = '';
        addMessage('ai', '🤔 思考中...');
        await new Promise(r => setTimeout(r, 500));
        chatHistory.removeChild(chatHistory.lastChild);
        addMessage('ai', getReply(txt));
    };
    
    voiceBtn.onclick = () => {
        aiInput.value = "附近有无障碍卫生间吗？请指引";
        sendBtn.click();
    };
}

// ========== 知识自测 ==========
const quizBank = [
    { question: "盲道的主要作用是什么？", options: ["装饰城市道路", "引导视障人士安全出行", "划分非机动车道"], answer: 1, analysis: "盲道核心是保障视障人士出行安全。" },
    { question: "轮椅坡道的合理坡度最大为多少？", options: ["1:8", "1:12", "1:20"], answer: 1, analysis: "国标规定轮椅坡道最大坡度1:12。" },
    { question: "无障碍电梯的核心要求不包括？", options: ["高低位按钮", "语音报层", "仅限残疾人使用"], answer: 2, analysis: "无障碍电梯是全龄友好设施。" }
];

function getRandomQuestions(count=2) {
    return [...quizBank].sort(() => 0.5 - Math.random()).slice(0, count);
}

function renderQuiz() {
    const container = document.getElementById('quiz-questions');
    if(!container) return;
    currentQuiz = getRandomQuestions(2);
    container.innerHTML = currentQuiz.map((q, i) => `
        <div class="form-group">
            <label>${i+1}. ${q.question}</label>
            <select class="form-select quiz-select" data-index="${i}">
                <option value="-1">请选择答案</option>
                ${q.options.map((opt, idx) => `<option value="${idx}">${opt}</option>`).join('')}
            </select>
        </div>
    `).join('');
    document.getElementById('quiz-result').innerHTML = '';
}

function submitQuiz() {
    const selects = document.querySelectorAll('.quiz-select');
    if(!currentQuiz.length || !selects.length) return;
    
    let allSelected = true;
    selects.forEach(sel => { if(sel.value === '-1') allSelected = false; });
    if(!allSelected) {
        document.getElementById('quiz-result').innerHTML = '<span style="color:#D32F2F;">请完成所有题目</span>';
        return;
    }
    
    let correct = 0;
    let html = '';
    selects.forEach((sel, idx) => {
        const userVal = parseInt(sel.value);
        const correctAns = currentQuiz[idx].answer;
        if(userVal === correctAns) {
            correct++;
            html += `<p style="color:#2E7D32;">✅ 第${idx+1}题：正确</p>`;
        } else {
            html += `<p style="color:#D32F2F;">❌ 第${idx+1}题：错误，正确答案：${currentQuiz[idx].options[correctAns]}</p>`;
            html += `<p style="color:#666;">📖 ${currentQuiz[idx].analysis}</p>`;
        }
    });
    const score = Math.round((correct/selects.length)*100);
    document.getElementById('quiz-result').innerHTML = `<h4>得分：${score}分 (${correct}/${selects.length})</h4>` + html;
    setTimeout(() => renderQuiz(), 3000);
}

// ========== 初始化所有功能 ==========
document.addEventListener('DOMContentLoaded', function() {
    initAuth();
    renderChart();
    renderDefectCards('all', '');
    initAI();
    renderQuiz();
    
    // 页面切换
    document.querySelectorAll('.nav-item').forEach(link => {
        link.addEventListener('click', (e) => {
            showPage(link.getAttribute('data-page'));
        });
    });
    
    // 缺陷筛选
    const filterTags = document.querySelectorAll('#defectFilterTags .filter-tag');
    let currentScene = 'all';
    let currentKeyword = '';
    
    filterTags.forEach(tag => {
        tag.addEventListener('click', () => {
            filterTags.forEach(t => t.classList.remove('active'));
            tag.classList.add('active');
            currentScene = tag.getAttribute('data-scene');
            renderDefectCards(currentScene, currentKeyword);
        });
    });
    
    const searchInput = document.getElementById('defectSearchInput');
    const searchBtn = document.getElementById('defectSearchBtn');
    function doSearch() {
        currentKeyword = searchInput ? searchInput.value : '';
        renderDefectCards(currentScene, currentKeyword);
    }
    if(searchBtn) searchBtn.onclick = doSearch;
    if(searchInput) searchInput.onkeypress = e => { if(e.key === 'Enter') doSearch(); };
    
    // 知识科普选项卡
    const knowTags = document.querySelectorAll('#knowledgeTags .filter-tag');
    const panes = document.querySelectorAll('.tab-pane');
    knowTags.forEach(tag => {
        tag.addEventListener('click', () => {
            knowTags.forEach(t => t.classList.remove('active'));
            tag.classList.add('active');
            panes.forEach(p => p.classList.remove('active'));
            const targetPane = document.getElementById(`tab-${tag.getAttribute('data-tab')}`);
            if(targetPane) targetPane.classList.add('active');
        });
    });
    
    // 反馈提交
    document.getElementById('submitFeedbackBtn')?.addEventListener('click', () => {
        const identity = document.getElementById('feedbackIdentity').value;
        const type = document.getElementById('feedbackType').value;
        const desc = document.getElementById('feedbackDesc').value;
        const city = document.getElementById('feedbackCity').value;
        if(!desc) { alert('请填写具体描述'); return; }
        alert(`反馈已提交！\n身份：${identity}\n类型：${type}\n城市：${city || '未填写'}\n感谢您的宝贵意见！`);
        document.querySelector('.feedback-form').reset();
    });
    
    // 提交测验
    document.getElementById('submit-quiz')?.addEventListener('click', submitQuiz);
    
    // 默认显示首页
    showPage('home');
});
</script>
</body>
</html>

