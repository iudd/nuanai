# 暖爱AI学习助手

> 面向初中、高中学生的AI学习助手微信小程序，帮助管理错题集并提供个性化学习建议

## 📖 项目概述

### 项目背景
开发一款面向初中、高中学生的AI学习助手小程序，帮助学生通过错题集管理和智能推荐，提高学习效率，实现个性化学习路径。

### 项目目标
- 帮助学生记录和管理错题
- 通过AI分析提供个性化学习建议
- 针对性训练弱项知识点
- 预测下一阶段学习重点
- 初期服务100人，后期扩展到付费会员模式

### 目标用户
- 初中生（12-15岁）
- 高中生（15-18岁）
- 学习主动性较强的学生群体

---

## 🛠 技术架构

### 前端技术栈
```
- 框架：微信小程序原生框架
- 开发语言：JavaScript
- 样式：WXSS
- 组件库：WeUI 或 Vant Weapp
- 状态管理：小程序内置或MobX
- API调用：wx.request
```

### 后端技术栈
```
- Web框架：Flask（云部署）
- 数据库：MySQL（存储用户数据、错题记录）
- 缓存：Redis（热点数据、AI推荐结果缓存）
- AI服务：集成OpenAI API或本地AI模型
- 部署：云服务器（阿里云/腾讯云）
- 反向代理：Nginx
```

---

## 📱 功能需求

### 核心功能模块

#### 1. 用户模块
- 微信登录授权
- 用户信息录入（年级、科目偏好）
- 学习进度追踪
- 会员状态管理

#### 2. 错题集模块
- 错题录入（拍照识别/手动输入）
- 错题分类（科目、章节、知识点）
- 错题详情展示
- 错题统计与分析
- 错题筛选和搜索

#### 3. AI学习建议模块
- 基于错题的知识点分析
- 个性化学习路径推荐
- 复习重点生成
- 学习进度评估
- 下阶段预习重点预测

#### 4. 针对训练模块
- 根据薄弱点生成练习题
- 练习题目展示
- 答题功能
- 答题结果反馈
- 训练进度记录

#### 5. 个人中心模块
- 学习数据统计
- 错题趋势分析
- 会员信息管理
- 设置功能

---

## 🎨 界面设计（5个主要界面）

### 1. 首页界面
- 今日学习概况
- 快捷功能入口
- AI推荐内容
- 学习进度展示

### 2. 错题集界面
- 错题列表
- 筛选和搜索功能
- 错题详情页面
- 错题统计图表

### 3. 训练界面
- 推荐练习题
- 答题区域
- 答案解析
- 答题进度

### 4. AI助手界面
- 学习建议展示
- 知识点分析
- 复习计划
- 互动问答

### 5. 个人中心界面
- 用户信息
- 学习数据统计
- 会员管理
- 设置选项

---

## 🗄 数据库设计

### users表（用户表）
```sql
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    openid VARCHAR(100) UNIQUE NOT NULL,
    nickname VARCHAR(50),
    avatar_url VARCHAR(200),
    grade_level VARCHAR(20),  -- 初一/初二/初三/高一/高二/高三
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    is_member BOOLEAN DEFAULT FALSE,
    member_expire_time DATETIME
);
```

### wrong_questions表（错题表）
```sql
CREATE TABLE wrong_questions (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    subject VARCHAR(20) NOT NULL,  -- 数学/语文/英语/物理/化学/生物
    chapter VARCHAR(50),
    knowledge_point VARCHAR(100),
    question_content TEXT NOT NULL,
    question_answer TEXT,
    user_answer TEXT,
    wrong_reason TEXT,
    question_image_url VARCHAR(200),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

### training_records表（训练记录表）
```sql
CREATE TABLE training_records (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    question_id INT,
    training_date DATE NOT NULL,
    is_correct BOOLEAN,
    time_spent INT,  -- 用时(秒)
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id),
    FOREIGN KEY (question_id) REFERENCES wrong_questions(id)
);
```

### ai_recommendations表（AI推荐表）
```sql
CREATE TABLE ai_recommendations (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    recommendation_type VARCHAR(50),  -- study_point/review重点/preview重点
    content TEXT NOT NULL,
    priority INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_completed BOOLEAN DEFAULT FALSE,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

---

## 🔌 API接口设计

### 用户相关接口

#### 用户登录
```
POST /api/user/login
Request: { code: string }
Response: {
    token: string,
    user_info: {
        id: int,
        nickname: string,
        grade_level: string
    }
}
```

#### 更新用户信息
```
PUT /api/user/info
Request: { grade_level: string, subjects: array }
Response: { success: boolean }
```

### 错题相关接口

#### 添加错题
```
POST /api/wrong-question
Request: {
    subject: string,
    chapter: string,
    question_content: string,
    question_answer: string,
    user_answer: string,
    question_image_url: string
}
Response: { question_id: int }
```

#### 获取错题列表
```
GET /api/wrong-questions?subject={subject}&page={page}&limit={limit}
Response: {
    questions: array,
    total: int,
    page: int
}
```

#### AI分析错题
```
POST /api/ai/analyze-wrong-questions
Request: { user_id: int }
Response: {
    weak_points: array,
    study_suggestions: string,
    review_points: array
}
```

### 训练相关接口

#### 获取推荐训练题
```
GET /api/training/recommendations
Response: {
    questions: array,
    focus_areas: array
}
```

#### 提交训练答案
```
POST /api/training/submit
Request: {
    question_id: int,
    user_answer: string,
    time_spent: int
}
Response: {
    is_correct: boolean,
    explanation: string
}
```

### AI助手接口

#### 获取学习建议
```
GET /api/ai/study-suggestions
Response: {
    current_focus: string,
    weak_points: array,
    study_plan: string,
    preview_points: array
}
```

#### AI问答
```
POST /api/ai/chat
Request: { question: string, context: string }
Response: { answer: string }
```

---

## 🤖 AI功能实现

### 错题分析AI
- **输入**：用户错题记录
- **处理**：知识点提取、错误模式识别
- **输出**：薄弱知识点、学习建议、复习重点

### 个性化推荐AI
- **输入**：用户学习历史、错题数据、年级信息
- **处理**：协同过滤、内容推荐、知识图谱
- **输出**：个性化练习题、学习路径

### 预测分析AI
- **输入**：当前学习进度、知识点掌握情况
- **处理**：时间序列分析、知识关联分析
- **输出**：下阶段学习重点、预习建议

---

## 💎 会员功能设计

### 免费功能
- 基础错题记录（限制50题）
- 简单的统计分析
- 基础AI建议（每日3次）

### 会员功能
- 无限错题记录
- 详细的学习分析报告
- 无限AI对话次数
- 个性化训练题目
- 优先客服支持
- 学习数据导出

### 会员定价
| 套餐 | 价格 |
|------|------|
| 月会员 | ¥29 |
| 季会员 | ¥79 |
| 年会员 | ¥299 |

---

## 🚀 部署和运维

### 云服务器配置
```
- CPU: 2核
- 内存: 4GB
- 存储: 40GB SSD
- 带宽: 3Mbps
- 操作系统: Ubuntu 20.04
```

### 技术部署
```
- Nginx: 反向代理、静态文件服务
- Gunicorn: WSGI服务器
- Flask: Web应用框架
- MySQL: 数据库服务
- Redis: 缓存服务
```

---

## 📅 开发计划

### 第一阶段（基础功能）- 2周
- [ ] 用户登录注册
- [ ] 错题录入和展示
- [ ] 基础AI分析
- [ ] 4个基础页面

### 第二阶段（完善功能）- 2周
- [ ] 针对训练模块
- [ ] 详细统计分析
- [ ] AI对话功能
- [ ] 第5个页面

### 第三阶段（商业化）- 1周
- [ ] 会员系统
- [ ] 支付功能
- [ ] 高级AI功能
- [ ] 数据导出功能

---

## 📁 项目结构

```
nuanai/
├── frontend/                    # 微信小程序前端
│   ├── pages/                   # 页面文件
│   │   ├── index/              # 首页
│   │   ├── wrongbook/          # 错题集
│   │   ├── training/           # 训练页
│   │   ├── ai-assistant/       # AI助手
│   │   └── profile/            # 个人中心
│   ├── components/             # 公共组件
│   ├── utils/                  # 工具函数
│   ├── api/                    # API请求封装
│   └── app.js                  # 小程序入口
│
├── backend/                     # Flask后端
│   ├── app/
│   │   ├── __init__.py
│   │   ├── models/             # 数据模型
│   │   ├── routes/             # 路由接口
│   │   ├── services/           # 业务逻辑
│   │   └── utils/              # 工具函数
│   ├── config.py               # 配置文件
│   ├── requirements.txt        # 依赖包
│   └── run.py                  # 启动文件
│
├── docs/                        # 文档
│   ├── api.md                  # API文档
│   ├── database.md             # 数据库文档
│   └── deployment.md           # 部署文档
│
└── README.md                    # 项目说明
```

---

## 📞 联系方式

如有问题或建议，欢迎联系项目团队。

---

*让AI助力每一位学生高效学习，让学习变得更简单、更有趣！* ❤️
