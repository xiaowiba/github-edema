<div align="center">

# 🏥 水肿管理系统 (Edema Management System)

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![AngularJS](https://img.shields.io/badge/AngularJS-E23237?style=flat-square&logo=angularjs&logoColor=white)](https://angularjs.org/)
[![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=flat-square&logo=jquery&logoColor=white)](https://jquery.com/)

**📱 微信端 H5 健康管理应用**

[🌐 在线预览](http://demo.xiaowiba.com/demo/edema/edema/) | [📖 文档](#-功能特性) | [🚀 快速开始](#-快速开始)

</div>

---

## 📋 项目简介

这是一个基于微信端的 H5 健康管理应用，专注于淋巴水肿患者的日常健康数据记录与管理。通过简洁直观的界面，帮助用户轻松记录体重、运动、自我感受和四肢围度等关键健康指标。

## ✨ 功能特性

### 🎯 核心功能

- **📊 体重记录** - 记录和追踪每日体重变化，支持趋势图表展示
- **🏃 运动记录** - 记录运动类型和时长，帮助制定科学的运动计划
- **💭 自我感受** - 记录水肿情况和疼痛程度（NRS评分），实时监测身体状态
- **📏 四肢围度测量** - 精确记录四肢各部位围度数据，支持图片上传

### 🎨 界面特点

- 📱 响应式设计，完美适配移动端
- 🎯 卡片式布局，信息展示清晰
- 🌈 色彩分明的功能模块（橙色/蓝色/紫色/粉色）
- 📅 日期选择器，支持查看历史记录
- 🖼️ 图片预览功能，支持多图展示

## 🛠️ 技术栈

| 技术 | 说明 |
|------|------|
| 🎨 **前端框架** | AngularJS + Ionic |
| 📦 **UI 组件** | MUI (Mobile UI) |
| 🎭 **动画效果** | Animate.css |
| 📊 **图表库** | AntV F2 |
| 🎯 **工具库** | jQuery 2.2.4 |
| 💅 **样式预处理** | SCSS/Sass |
| 📱 **微信集成** | WeChat JSSDK 1.2.0 |

## 📁 项目结构

```
edema/
├── 📄 index.html              # 主入口页面
├── 📂 edema/                  # 水肿管理模块
│   ├── 📄 index.html          # 水肿记录首页
│   ├── 📄 addWeight.html      # 添加体重
│   ├── 📄 addMotion.html      # 添加运动记录
│   ├── 📄 addFeel.html        # 添加自我感受
│   ├── 📄 addLimb.html        # 添加四肢围度
│   ├── 📄 limb.html           # 四肢围度详情
│   ├── 📄 weightTrend.html    # 体重趋势图
│   └── 📂 resources/          # 资源文件
│       ├── 📂 css/            # 样式文件
│       ├── 📂 js/             # JavaScript 文件
│       ├── 📂 img/            # 图片资源
│       └── 📂 json/           # 模拟数据
├── 📂 css/                    # 全局样式
│   ├── 📂 modules/            # SCSS 模块
│   ├── 📂 kwjq/               # 第三方样式库
│   └── 📂 ionic/              # Ionic 框架样式
└── 📂 js/                     # 全局脚本
    └── 📂 plugin/             # 插件库
```

## 🚀 快速开始

### 📋 前置要求

- 现代浏览器（Chrome、Firefox、Safari 等）
- 本地 Web 服务器（如 Live Server、http-server 等）

### 💻 安装步骤

1. **克隆项目**
   ```bash
   git clone <repository-url>
   cd edema
   ```

2. **启动本地服务器**
   ```bash
   # 使用 Python
   python -m http.server 8080
   
   # 或使用 Node.js http-server
   npx http-server -p 8080
   ```

3. **访问应用**
   
   打开浏览器访问：`http://localhost:8080`

### 📱 微信端调试

1. 在微信开发者工具中打开项目
2. 配置微信公众号相关参数
3. 使用手机微信扫码预览

<!-- ## 📸 应用截图

<div align="center">

<img src='http://images.xiaowiba.com/19-1-4/99439957.jpg' alt='应用截图' width='300'>

*水肿记录主界面*

</div> -->

## 🎯 使用说明

### 添加记录

1. **体重记录**：点击橙色卡片，输入当前体重
2. **运动记录**：点击蓝色卡片，选择运动类型和时长
3. **自我感受**：点击紫色卡片，评估水肿情况和疼痛程度
4. **四肢围度**：点击粉色卡片，选择测量部位并输入数据

### 查看历史

- 使用顶部日期选择器切换日期
- 点击"今天"按钮快速返回当日记录
- 支持左右箭头切换前后日期

## 🔧 配置说明

### API 接口配置

在 `js/common.js` 中配置后端 API 地址：

```javascript
// 配置 API 基础路径
var API_BASE_URL = 'your-api-url';
```

### 微信配置

在相关页面中配置微信 JSSDK：

```javascript
wx.config({
    appId: 'your-app-id',
    timestamp: timestamp,
    nonceStr: nonceStr,
    signature: signature
});
```

## 📦 依赖库

- **AngularJS** - 前端 MVVM 框架
- **Ionic** - 移动端 UI 框架
- **MUI** - 移动端组件库
- **jQuery** - DOM 操作库
- **AntV F2** - 移动端图表库
- **Animate.css** - CSS3 动画库

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！

## 📄 许可证

本项目仅供学习和演示使用。

## 📞 联系方式

如有问题或建议，欢迎通过以下方式联系：

- 📧 Email: 734696413@qq.com

---

<div align="center">

**⭐ 如果这个项目对你有帮助，请给一个 Star！**

Made with ❤️ by xiaowiba

</div>
