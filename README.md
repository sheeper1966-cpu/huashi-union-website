# huashi-union-website
华师联盟官方网站.
<!DOCTYPE html>
<html lang="zh">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>华师学生联盟 - 官方网站</title>
    <!-- Bootstrap 5 CSS -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css" rel="stylesheet">
    <!-- 自定义样式 -->
    <style>
        body { font-family: 'Microsoft YaHei', sans-serif; }
        .navbar-brand { font-weight: bold; font-size: 1.5rem; }
        .hero { 
            background: linear-gradient(to bottom, #007bff, #0056b3); /* 纯色渐变背景 */
            color: white; 
        }
        .section-title { border-bottom: 3px solid #007bff; padding-bottom: 10px; }
    </style>
</head>
<body>

    <!-- 导航栏 -->
    <nav class="navbar navbar-expand-lg navbar-dark bg-primary sticky-top">
        <div class="container">
            <a class="navbar-brand" href="#">华师学生联盟</a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav ms-auto">
                    <li class="nav-item"><a class="nav-link" href="#home">首页</a></li>
                    <li class="nav-item"><a class="nav-link" href="#about">关于我们</a></li>
                    <li class="nav-item"><a class="nav-link" href="#activities">活动</a></li>
                    <li class="nav-item"><a class="nav-link" href="#join">加入我们</a></li>
                    <li class="nav-item"><a class="nav-link" href="#contact">联系我们</a></li>
                </ul>
            </div>
        </div>
    </nav>

    <!-- 英雄区（首页） -->
    <section id="home" class="hero py-5 text-center">
        <div class="container py-5">
            <h1 class="display-4">欢迎来到华师学生联盟</h1>
            <p class="lead">团结清丰高中学子，共建丰富校园生活</p>
            <a href="#join" class="btn btn-light btn-lg mt-3">立即注册加入</a>
        </div>
    </section>

    <!-- 关于我们 -->
    <section id="about" class="py-5 bg-light">
        <div class="container">
            <h2 class="section-title mb-4">关于我们</h2>
            <div class="row justify-content-center">
                <div class="col-lg-8">
                    <p>华师学生联盟是华中师范大学附属清丰高级中学学生自发组织的非盈利性社团联盟。我们致力于连接校内各班级、社团，促进校园文化交流、学习互助和社会实践。</p>
                    <p><strong>建立目标：</strong></p>
                    <ul>
                        <li>增强学生自治能力，培养领导力和团队协作精神；</li>
                        <li>丰富校园课余生活，组织有益身心健康的活动；</li>
                        <li>搭建学生与学校、老师沟通的桥梁，反映同学心声；</li>
                        <li>促进学风建设，助力每位同学全面发展与高考备战；</li>
                        <li>传承学校优秀传统文化，服务清丰高中长远发展。</li>
                    </ul>
                </div>
            </div>
        </div>
    </section>

    <!-- 活动展示 -->
    <section id="activities" class="py-5">
        <div class="container">
            <h2 class="section-title mb-4">近期活动</h2>
            <div class="text-center py-5">
                <p class="lead">目前暂无近期活动</p>
                <p>联盟正在筹备中，敬请期待！关注我们获取最新动态。</p>
            </div>
        </div>
    </section>

    <!-- 加入我们（注册系统） -->
    <section id="join" class="py-5 bg-light">
        <div class="container">
            <h2 class="section-title mb-4">加入我们</h2>
            <p class="text-center mb-4">填写注册信息，成为联盟成员！我们使用腾讯问卷平台收集信息，安全便捷。</p>
            <div class="row justify-content-center">
                <div class="col-md-8">
                    <div class="text-center mb-4">
                        <a href="https://wj.qq.com/s2/25407473/a844/" target="_blank" class="btn btn-primary btn-lg">点击这里填写注册表单</a>
                    </div>
                    <div class="text-center">
                        <img 
                    </div>
                </div>
            </div>
            <p class="text-center mt-4 text-muted">注册信息仅用于联盟内部管理，严格保密。</p>
        </div>
    </section>

    <!-- 联系我们 -->
    <section id="contact" class="py-5">
        <div class="container">
            <h2 class="section-title mb-4">联系我们</h2>
            <p>邮箱：459761750@qq.com 或 Sheeper1966@gmail.com</p>
            <p>地址：河南省濮阳市清丰县 华中师范大学附属清丰高级中学</p>
        </div>
    </section>

    <!-- 页脚 -->
    <footer class="bg-dark text-white py-4 text-center">
        <p>&copy; 2026 华师学生联盟 | 所有权利保留</p>
    </footer>

    <!-- Bootstrap JS -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>
</body>
</html>
