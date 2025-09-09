# jilin-power-market
吉林电力期货报价管理
 吉林省电力市场报价系统

这是一个为电力公司设计的Web应用，用于管理和分析电力市场报价数据。

## 主要功能

- **实时报价查询**：查看当前电力市场的实时报价数据，支持按地区、电力类型等多维度筛选
- **历史数据分析**：分析历史电价趋势和波动，支持多种时间粒度的数据聚合
- **价格预测**：基于历史数据预测未来电价走势，提供置信区间和置信度
- **交易申报**：提交电力交易申报信息，包括购电和售电两种类型
- **数据可视化**：通过图表直观展示电价数据和趋势，支持多种图表类型

## 技术栈

### 前端
- React.js - 用户界面库
- Ant Design - UI组件库
- ECharts - 数据可视化图表库
- Redux - 状态管理
- React Router - 路由管理
- Axios - HTTP客户端

### 后端
- Node.js - JavaScript运行时
- Express - Web应用框架
- MongoDB - NoSQL数据库
- Mongoose - MongoDB对象建模工具
- JWT - 用户认证

## 安装与运行

### 前提条件

- Node.js (v14.0.0+)
- MongoDB (v4.0+)

### 安装步骤

1. 克隆仓库
```
git clone [仓库地址]
cd jilin-power-market
```

2. 安装依赖
```
npm run install-all
```

3. 配置环境变量
创建一个`.env`文件在项目根目录，并添加以下内容：
```
NODE_ENV=development
PORT=5000
MONGO_URI=mongodb://localhost:27017/jilin-power-market
JWT_SECRET=your_jwt_secret
JWT_EXPIRE=1d
```

4. 启动开发服务器
```
npm run dev
```

5. 构建生产版本
```
npm run build
```

## 项目结构

```
jilin-power-market/
├── client/                 # 前端代码
│   ├── public/             # 静态资源
│   └── src/                # 源代码
│       ├── components/     # 组件
│       ├── pages/          # 页面
│       ├── services/       # API服务
│       ├── utils/          # 工具函数
│       └── App.js          # 主应用
├── server/                 # 后端代码
│   ├── controllers/        # 控制器
│   ├── models/             # 数据模型
│   ├── routes/             # 路由
│   └── server.js           # 服务器入口
├── .env                    # 环境变量
└── package.json            # 项目配置
```

## API文档

### 认证API

- `POST /api/auth/login` - 用户登录
- `POST /api/auth/register` - 用户注册
- `GET /api/auth/profile` - 获取用户资料
- `PUT /api/auth/profile` - 更新用户资料

### 价格API

- `GET /api/prices/realtime` - 获取实时电价数据
- `GET /api/prices/historical` - 获取历史电价数据
- `GET /api/prices/forecast` - 获取电价预测数据

### 交易API

- `GET /api/trades` - 获取所有交易申报
- `GET /api/trades/:id` - 获取单个交易申报
- `POST /api/trades` - 创建新的交易申报
- `PUT /api/trades/:id` - 更新交易申报
- `DELETE /api/trades/:id` - 删除交易申报

## 电力市场报价数据结构

电力市场报价数据通常包含以下信息：

- **分时电价**：不同时段的电价（峰时、平时、谷时）
- **地区信息**：不同地区的电价差异
- **电力类型**：如火电、水电、风电、光伏等
- **交易周期**：日前、日内、实时等不同交易周期的报价
- **电量信息**：交易电量大小
- **时间戳**：报价的生效时间和失效时间

## 开发者

- [开发者姓名] - [开发者联系方式]

## 许可证

[待定]
