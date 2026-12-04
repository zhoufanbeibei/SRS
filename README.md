# 症状查询系统 · PHP / MySQL 课程项目

这是一个前后端分离的症状查询课程项目。用户可以浏览症状内容、查看详情、记录浏览历史，并保存自己的展示模式偏好。后端通过 PHP 接口提供 JSON 数据，前端使用 Vue 和 Axios 完成页面交互。

## 我的负责范围

本项目为团队课程项目。我负责用户浏览历史和展示模式偏好的后端模块，包括：

- 设计历史记录查询与写入接口。
- 按设备标识区分用户的浏览记录。
- 读取和更新用户的展示模式偏好。
- 在 SRS/backend/service/UserService.php 中完成业务层与数据库读写。
- 对请求参数做基本校验，并统一返回 JSON。

## 功能流程

~~~text
前端页面
   ↓ HTTP / JSON
PHP API
   ↓
UserService / SymptomService / ContentService
   ↓
MySQL
~~~

- history.php 负责浏览历史相关请求。
- mode.php 负责展示模式偏好。
- symptom.php 提供症状查询接口。
- content.php 和 export.php 提供内容与导出能力。

## 技术栈

| 层次 | 技术 |
| --- | --- |
| 前端 | Vue、Axios、Bootstrap、原生 HTML |
| 后端 | PHP |
| 数据库 | MySQL、mysqli |
| 通信 | HTTP、JSON |

## 目录

~~~text
SRS/fronted/                  前端页面、Vue 组件和样式
SRS/backend/api/              HTTP API 入口
SRS/backend/service/          业务服务层
SRS/backend/config.php        数据库配置入口
SRS/create_tables.php         数据表初始化脚本
~~~

## 本地运行

需要 PHP 8、MySQL 和 Apache 或 Nginx。

1. 创建 MySQL 数据库，并根据 create_tables.php 初始化数据表。
2. 在 SRS/backend/config.php 填写本地数据库连接信息。
3. 将 SRS/ 放到 Web 服务器目录。
4. 打开 SRS/fronted/index.html，把前端请求地址指向本地 PHP 服务。
5. 依次检查症状查询、详情页、历史记录和模式切换。

数据库密码和服务器地址只应保存在本地配置文件中，不要提交到公开仓库。

## 阅读建议

先查看 fronted/js/main.js 了解页面请求，再阅读 backend/api/history.php 和 backend/api/mode.php，最后查看 backend/service/UserService.php 的数据库读写逻辑。项目用于演示信息查询、历史记录和偏好设置的实现方式，页面内容不构成医疗诊断或治疗建议。

