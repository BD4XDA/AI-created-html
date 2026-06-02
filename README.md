# 🍵 中医食疗智慧平台

一个基于 **Python Flask + Java Spring Boot** 的中医食疗平台，支持体质辨识、食材药性查询、食疗食谱推荐。

---

## 📁 项目结构

```
sand/
├── backend-py/                  # Python Flask 主后端 (端口 5000)
│   ├── app.py                   # Flask 入口
│   ├── config.py                # 配置文件
│   ├── models.py                # 数据库模型
│   ├── requirements.txt         # Python 依赖
│   ├── routes/                  # API 路由模块
│   │   ├── auth.py              # 用户认证
│   │   ├── user.py              # 用户管理
│   │   ├── food.py              # 食材库
│   │   ├── recipe.py            # 食谱管理
│   │   └── recommendation.py    # 体质测试 & 推荐
│   ├── services/
│   │   └── tcm_client.py        # 调用 Java 微服务
│   ├── templates/               # 前端 HTML 页面
│   │   ├── index.html           # 首页
│   │   ├── login.html           # 登录/注册
│   │   ├── constitution.html    # 体质测试
│   │   ├── foods.html           # 食材库
│   │   ├── recipes.html         # 食疗食谱
│   │   └── profile.html         # 个人中心
│   ├── static/
│   │   ├── style.css            # 全局样式
│   │   └── app.js               # 前端逻辑
│   └── data/
│       └── init_db.py           # 数据库初始化（预置数据）
│
├── backend-java/                # Java Spring Boot 分析引擎 (端口 8080)
│   ├── pom.xml                  # Maven 配置
│   └── src/main/java/com/tcm/
│       ├── TcmApplication.java          # Spring Boot 入口
│       ├── controller/
│       │   └── AnalysisController.java  # REST API
│       ├── service/
│       │   └── ConstitutionService.java # 体质分析算法
│       └── model/
│           ├── Questionnaire.java       # 问卷模型
│           └── TcmResult.java           # 结果模型
│
└── README.md
```

---

## 🚀 快速启动

### 环境要求

| 工具 | 版本要求 | 说明 |
|------|---------|------|
| Python | 3.9+ | 运行 Flask 后端 |
| Java | 17+ | 运行 Spring Boot 分析引擎 |
| Maven | 3.6+ | 编译 Java 项目 |

### 第一步：启动 Python Flask 后端

```bash
# 进入 Python 后端目录
cd backend-py

# 安装依赖
pip install -r requirements.txt

# 初始化数据库（预置食材和食谱数据）
python data/init_db.py

# 启动 Flask 服务
python app.py
```

访问 http://localhost:5000 即可看到前端页面。

### 第二步：启动 Java Spring Boot 分析引擎（可选）

> 如果只启动 Python 服务，体质分析会自动使用 Python 本地算法兜底，功能不受影响！
> 启动 Java 服务可以使用更完善的体质分析引擎。

```bash
# 进入 Java 后端目录
cd backend-java

# 编译并启动
mvn spring-boot:run
```

Java 服务启动后访问 http://localhost:8080/api/health 确认运行正常。

### 第三步：开始使用

1. 浏览器打开 http://localhost:5000
2. 点击「开始体质测试」或先注册账号
3. 完成 9 道体质问卷题目
4. 查看体质分析结果
5. 浏览食材库和推荐食谱

---

## 🎯 功能一览

| 功能 | 说明 |
|------|------|
| 🏥 体质辨识 | 9 道标准化问卷，基于《中医体质分类与判定》标准 |
| 🥬 食材药性库 | 60+ 种食材，含性味归经、功效、适宜体质、禁忌 |
| 🍲 食疗食谱 | 20+ 道食谱，按体质智能推荐 |
| 👤 用户系统 | 注册/登录，体质档案管理，食谱收藏 |
| 🔍 搜索筛选 | 食材按名称、分类、性味筛选；食谱按体质筛选 |

---

## 🏗️ 技术架构

```
用户浏览器
    │
    ▼
Python Flask (端口 5000) ──── 页面渲染 / 用户管理 / 食材食谱 CRUD
    │
    ├── SQLite 数据库 (tcm.db)
    │
    └── HTTP 调用 ──► Java Spring Boot (端口 8080)
                        体质分析算法 / 智能推荐引擎
```

- **Python Flask**：主业务后端 + 页面渲染 + 数据库操作
- **Java Spring Boot**：体质分析核心算法（独立微服务，可选）
- **Python 兜底**：Java 不可用时自动切换到 Python 本地算法
- **SQLite**：零配置数据库，数据存储在 `tcm.db` 文件中

---

## ⚠️ 免责声明

本平台仅供学习和食疗参考，**不替代专业医疗诊断**。
如有健康问题，请及时咨询执业中医师或医疗机构。

---

## 📝 九种体质参考

| 体质 | 特征 | 食疗原则 |
|------|------|---------|
| 平和质 | 阴阳调和，健康状态 | 均衡饮食，保持良好习惯 |
| 气虚质 | 元气不足，易疲乏 | 益气健脾：山药、大枣、小米 |
| 阳虚质 | 阳气不足，畏寒怕冷 | 温阳补虚：羊肉、韭菜、生姜 |
| 阴虚质 | 阴液不足，口干舌燥 | 滋阴清热：银耳、百合、梨 |
| 痰湿质 | 水湿内停，身体困重 | 健脾化湿：薏米、冬瓜、赤小豆 |
| 湿热质 | 湿热内蕴，面垢油光 | 清热利湿：绿豆、苦瓜、黄瓜 |
| 血瘀质 | 血行不畅，面色晦暗 | 活血化瘀：山楂、黑豆、黑木耳 |
| 气郁质 | 气机郁滞，情绪低落 | 理气解郁：玫瑰花、柑橘、薄荷 |
| 特禀质 | 先天异常，易过敏 | 益气固表：黄芪、白术、糯米 |
