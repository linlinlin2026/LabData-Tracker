# LabData - 个人实验数据记录与图表生成器

## 一、 项目简介
本项目为“赛道四”参赛作品。这是一款轻量级的个人实验/作业数据记录与图表生成工具，旨在解决传统 Excel 处理实验数据时配置繁琐、图表生成门槛高、易丢失数据等痛点。用户无需注册登录，打开网页即可实现数据录入、实时可视化预览及多格式导出。

## 二、 功能说明 (完全闭环)
1. **结构化表格录入**：支持动态添加/删除数据行，含 X轴、Y轴及备注字段，随改随存。
2. **多类型基础图表生成**：支持折线图、柱状图、散点图，图表随数据输入实时联动。
3. **样式自定义**：支持图表标题、X/Y轴名称、主题颜色的自定义配置，折线图/柱状图支持显示“平均值”辅助线。
4. **结果导出**：一键导出当前数据为 `.csv` 格式（已处理 Excel 中文乱码）；集成 ECharts 工具箱，支持将图表导出为 `.png` 图片。
5. **本地持久化**：利用浏览器 `localStorage`，关闭网页或刷新数据均不丢失。

## 三、 使用方式与运行环境
- **运行环境**：现代主流浏览器（Chrome, Edge, Firefox, Safari 均可）。
- **启动步骤**：本项目为单文件架构，无需安装任何依赖环境。直接双击 `index.html` 文件即可在浏览器中运行。或使用 VS Code 的 Live Server 插件打开。
- **操作说明**：在左侧输入框输入数据，右侧图表自动更新；点击顶部“导出 CSV”下载表格。

## 四、 技术栈
- 前端核心：HTML5 + CSS3 + 原生 JavaScript (ES6+)
- 可视化库：Apache ECharts 5.5
- 数据存储：Web Storage API (LocalStorage)

## 五、 第三方资源来源与许可证声明
- **ECharts**：本项目使用了开源可视化库 [Apache ECharts](https://echarts.apache.org/)，通过 CDN (jsDelivr) 引入。Apache ECharts 遵循 [Apache License 2.0](https://github.com/apache/echarts/blob/master/LICENSE) 开源协议。

## 六、 AI 工具使用声明（透明化）
本项目在开发过程中使用了 AI 辅助工具（如 ChatGPT/Claude 等），具体协作方式如下：
1. **代码生成**：项目的基础 HTML/CSS 结构、ECharts 实例化配置代码、LocalStorage 存取逻辑及 CSV 导出函数，由 AI 生成初版代码。
2. **人机协作与实质性修改**：本人负责了整体架构的设计与需求拆解，测试了所有闭环功能，并对 AI 生成的代码进行了逻辑校验与运行调试。
3. **核心设计决策**：确定了单文件轻量化架构，明确了 LocalStorage 的数据结构 (Array of Objects)，并主导了 UI 界面的响应式布局调整。

## 七、 项目结构
```text
LabData-Tracker/
├── index.html      # 包含全部 HTML/CSS/JS 的核心运行文件
└── README.md       # 项目说明文档
