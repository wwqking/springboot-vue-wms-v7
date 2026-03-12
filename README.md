# 🚀 仓库管理系统（Spring Boot + Vue 实现）

> 🔥 企业级仓库管理系统，基于Spring Boot + Vue 3前后端分离架构，100%可运行，完美适配毕设、课设、学习、企业二次开发。
> 
> 💡 **企业管理开发必备项目**，Star收藏不迷路，少走三年弯路！
> 
> 📱 需要完整源码、视频教程、学习资料加微信：**你的微信号** 或 QQ：**你的QQ号**（备注：GitHub wms项目）

[![GitHub stars](https://img.shields.io/github/stars/wwqking/springboot-vue-wms-v7.svg?style=social)](https://github.com/wwqking/springboot-vue-wms-v7/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/wwqking/springboot-vue-wms-v7.svg?style=social)](https://github.com/wwqking/springboot-vue-wms-v7/network/members)
[![GitHub issues](https://img.shields.io/github/issues/wwqking/springboot-vue-wms-v7.svg)](https://github.com/wwqking/springboot-vue-wms-v7/issues)
[![GitHub license](https://img.shields.io/github/license/wwqking/springboot-vue-wms-v7.svg)](https://github.com/wwqking/springboot-vue-wms-v7/blob/master/LICENSE)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.7-brightgreen.svg)](https://spring.io/projects/spring-boot)
[![Vue](https://img.shields.io/badge/Vue-3-blue.svg)](https://vuejs.org/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-orange.svg)](https://www.mysql.com/)

---

## 📢 项目介绍
仓储管理系统WMS，包含入库管理、出库管理、库存管理、盘点管理、批次管理、库位管理等功能。
代码结构清晰，注释完善，非常适合作为毕业设计、课程设计、学习参考、企业二次开发使用。

> 🎁 **免费福利**：加微信 **你的微信号** 免费领取：
> - ✅ 完整前后端源码（带详细注释）
> - ✅ 配套MySQL数据库脚本（30+表设计）
> - ✅ 8小时全套视频教程（从环境搭建到项目部署）
> - ✅ 150页开发文档和部署教程
> - ✅ 毕设论文模板和答辩PPT
> - ✅ 免费技术答疑和远程调试帮助
> - ✅ 100+Java项目实战源码大礼包

---

## ✨ 功能特性
- ✅ 入库管理：采购入库、退货入库、生产入库
- ✅ 出库管理：销售出库、领料出库、退货出库
- ✅ 库存管理：实时库存、库存预警、批次管理
- ✅ 库位管理：库位划分、商品上架、移库调仓
- ✅ 盘点管理：周期盘点、动碰盘点、差异处理
- ✅ 批次管理：先进先出、效期管理、追溯功能
- ✅ 条码管理：条码打印、扫码出入库、PDA支持
- ✅ 统计分析：入库统计、出库统计、库存周转率
- ✅ 系统管理：用户、角色、权限、参数设置
- ✅ 接口对接：ERP系统对接、电商平台对接

---

## 🏗️ 技术架构

### 后端技术栈
| 技术 | 版本 | 说明 |
|------|------|------|
| Spring Boot | 2.7.x | 后端核心框架 |
| Spring Security | 5.7.x | 安全认证框架 |
| JWT | 0.11.x | 身份认证令牌 |
| MyBatis Plus | 3.5.x | ORM持久层框架 |
| MySQL | 8.0.x | 关系型数据库 |
| Redis | 6.x | 缓存数据库 |
| RabbitMQ | 3.x | 消息队列 |
| MinIO | 8.x | 分布式文件存储 |
| Swagger 3 | 3.0.x | API接口文档 |
| Druid | 1.2.x | 数据库连接池 |
| Quartz | 2.3.x | 定时任务框架 |

### 前端技术栈
| 技术 | 版本 | 说明 |
|------|------|------|
| Vue 3 | 3.x | 前端核心框架 |
| TypeScript | 4.x | 类型安全支持 |
| Element Plus | 2.x | UI组件库 |
| Pinia | 2.x | 状态管理 |
| Vue Router | 4.x | 路由管理 |
| Vite | 4.x | 构建工具 |
| ECharts | 5.x | 图表可视化 |
| Axios | 1.x | HTTP客户端 |

### 系统架构
```
┌─────────────────────────────────────────────────────────┐
│                     前端层 (Vue 3)                      │
├─────────────────┬─────────────────┬─────────────────────┤
│   PC管理端      │    移动端H5     │    微信小程序        │
└─────────────────┴─────────────────┴─────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────┐
│                      网关层 (Nginx)                      │
└─────────────────────────────────────────────────────────┘
                              ↓
┌─────────────────────────────────────────────────────────┐
│                     后端层 (Spring Boot)                 │
├─────────────────┬─────────────────┬─────────────────────┤
│  认证授权模块   │  业务功能模块   │  系统管理模块        │
└─────────────────┴─────────────────┴─────────────────────┘
                              ↓
┌─────────────────┬─────────────────┬─────────────────────┐
│   MySQL数据库   │    Redis缓存    │    MinIO文件存储     │
├─────────────────┼─────────────────┼─────────────────────┤
│ RabbitMQ消息队列│ Elasticsearch检索│ 定时任务            │
└─────────────────┴─────────────────┴─────────────────────┘
```

---

## 🚀 快速开始

### 环境要求
- JDK 1.8+
- Node.js 16+
- MySQL 8.0+
- Redis 6.0+
- Maven 3.6+

### 后端启动
```bash
# 1. 克隆项目
git clone https://github.com/{GITHUB_USER}/{project_info['repo_name']}.git

# 2. 导入数据库
cd {project_info['repo_name']}/sql
mysql -u root -p < database.sql

# 3. 修改配置文件
cd ../src/main/resources
# 复制 application-dev.yml.example 为 application-dev.yml
# 配置数据库、Redis、文件存储等信息

# 4. 启动后端
mvn spring-boot:run
```

### 前端启动
```bash
# 进入前端目录
cd frontend

# 安装依赖
npm install

# 启动开发服务器
npm run dev

# 生产环境构建
npm run build
```

### 默认账号
| 角色 | 账号 | 密码 | 权限说明 |
|------|------|------|----------|
| 超级管理员 | admin | 123456 | 系统最高权限 |
| 普通管理员 | manager | 123456 | 业务管理权限 |
| 普通用户 | user | 123456 | 普通业务权限 |

> 📢 更多角色权限和功能说明，请加微信 **你的微信号** 获取完整文档。

---

## 📸 系统截图

### 登录页面
![登录页面](docs/images/login.png)

### 控制台首页
![控制台首页](docs/images/dashboard.png)

### 功能管理页面
![功能管理](docs/images/module.png)

### 统计分析页面
![统计分析](docs/images/chart.png)

> 📢 完整系统截图和演示视频，请加微信 **你的微信号** 获取。

---

## 📁 项目结构
```
{project_info['repo_name']}/
├── backend/                     # 后端代码
│   ├── src/main/java/com/{project_info['suffix']}/
│   │   ├── common/              # 公共模块（工具类、异常处理、常量）
│   │   ├── framework/           # 框架核心（安全、认证、数据源）
│   │   ├── modules/             # 业务模块
│   │   │   ├── system/          # 系统管理模块
│   │   │   ├── business/        # 业务功能模块
│   │   │   └── tool/            # 工具模块
│   │   └── {project_info['suffix'].capitalize()}Application.java # 启动类
│   └── src/main/resources/
│       ├── mapper/              # MyBatis XML文件
│       ├── application.yml      # 主配置文件
│       └── application-dev.yml  # 开发环境配置
├── frontend/                    # 前端代码
│   ├── src/
│   │   ├── api/                 # API接口定义
│   │   ├── assets/              # 静态资源
│   │   ├── components/          # 公共组件
│   │   ├── views/               # 页面视图
│   │   ├── router/              # 路由配置
│   │   ├── store/               # 状态管理
│   │   └── utils/               # 工具函数
│   └── package.json
├── sql/                         # 数据库脚本
│   ├── database.sql             # 完整数据库脚本
│   └── update/                  # 升级脚本
└── docs/                        # 文档和截图
    ├── images/                  # 系统截图
    ├── deploy.md                # 部署文档
    ├── api.md                   # API文档
    └── development.md           # 开发文档
```

---

## 🔧 系统特色
- 🎯 **模块齐全**：覆盖所有常见业务场景，拿来即用
- 📱 **多端支持**：PC端、移动端、小程序完美适配
- 🔒 **安全可靠**：基于Spring Security的细粒度权限控制，防XSS、防SQL注入
- 📊 **数据可视化**：丰富的ECharts图表和BI分析功能
- ⚡ **高性能**：Redis缓存、异步处理、数据库连接池优化
- 📝 **文档完善**：详细的开发文档、部署教程、视频教程
- 🎨 **界面美观**：基于Element Plus的现代化UI设计，响应式布局
- 🔧 **易于扩展**：模块化设计，低耦合，便于二次开发和功能扩展
- 🐳 **容器化部署**：支持Docker + Docker Compose一键部署

---

## 🎓 适合场景
1. **毕业设计/课程设计**：完整的项目架构和功能，轻松应对毕设答辩，拿高分必备
2. **学习参考**：学习Spring Boot + Vue全栈开发的优秀实战案例，覆盖所有核心知识点
3. **企业二次开发**：可在此基础上快速开发定制化的{category}系统
4. **技术研究**：研究微服务架构、权限控制、工作流等技术的实践项目
5. **外包项目开发**：快速搭建项目框架，缩短开发周期，降低开发成本

---

## 🤝 技术支持
💡 有任何问题或需要完整源码，欢迎加微信或QQ交流：

**微信：你的微信号** （备注：GitHub {project_info['name']}）
**QQ：你的QQ号** （备注：GitHub {project_info['name']}）

提供服务：
- ✅ 完整源码交付（前后端+数据库，带详细注释）
- ✅ 8小时全套视频教程（从入门到精通）
- ✅ 免费技术答疑和问题解决
- ✅ 远程部署调试服务，帮你把项目跑起来
- ✅ 毕设指导和论文写作辅导
- ✅ 功能定制和二次开发服务
- ✅ 1000G Java学习资料大礼包（免费送）

---

## 📄 许可证
本项目采用 [MIT](LICENSE) 许可证，可自由使用和修改，请保留作者信息。

---

## ⭐ 支持项目
如果这个项目对您有帮助，请点个 Star ⭐ 支持一下！
您的支持是我们持续更新的最大动力！

---

### 📞 联系我们
- 微信：**你的微信号**
- QQ：**你的QQ号**
- GitHub：https://github.com/{GITHUB_USER}/{project_info['repo_name']}
- 邮箱：your_email@example.com

> 💡 加微信免费领取《Spring Boot + Vue全栈开发实战手册》和《100个Java项目实战源码》大礼包！
