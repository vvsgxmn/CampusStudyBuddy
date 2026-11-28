# 基于SpringBoot+Vue的校园学习搭子匹配系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向高校在校学生与教务督学管理员的校园学习搭子智能匹配与结伴督学平台，针对考研、英语四六级、算法刷题、学科竞赛及期末复习等场景中独自学习易拖延、寻搭渠道分散低效、结伴后缺少任务打卡闭环以及缺乏自律约束等问题，将学习画像智能匹配、寻搭招募广场、申请审批协作、结伴学习计划、每日实拍打卡墙、双栏私信沟通、三维互评信用分与合规举报治理整合至同一前后端分离工程中，形成“精准画像匹配—结伴计划协作—每日专注打卡—信用评价激励—平台安全治理”的完整闭环。

系统采用 SpringBoot + Vue 架构，按学生端与管理端严格权限隔离，基于 JWT 无状态鉴权与路由守卫保障数据归属安全；业务侧支持多维契合度推荐、满员状态联动、自律信用分动态区间管理与 ECharts 学风可视化看板，适合作为毕业设计、课程设计与高校信息化项目学习参考。

## 主要功能模块

- **统一登录与角色分流**：支持学生自助注册与统一账号登录，采用 JWT 鉴权与前端路由守卫，按学生/管理员角色自动分流
- **搭子广场与智能匹配**：基于学习方向、作息时段、常去地点与画像标签计算契合度，首页展示 Top 3 智能推荐与多条件组合筛选
- **寻搭招募发布与审核**：支持学生发布线上/线下/混合模式招募帖、配置人数上限、性别限制与封面上传，管理端支持审核通过与驳回
- **招募详情与结伴申请**：查看发起人档案、已结伴成员与匹配度明细，支持提交申请、审批同意/拒绝、取消申请及防重复提交
- **我的搭子与小组协作**：分标签管理收到的申请、发出的申请与结伴小组，支持一键私信成员及结伴后提交综合/守时/专注三维互评
- **结伴学习计划管理**：支持个人或小组创建每日学习任务清单、设定目标专注分钟数，实现待开始、进行中、已完成全状态流转
- **每日专注打卡与打卡墙**：记录学习时长、心情状态、复盘心得并上传实拍打卡图，自动累计专注时长，支持校园打卡墙互动点赞
- **双栏实时搭子私信**：提供左侧联系人列表与未读角标、右侧气泡聊天流，打开会话自动清除未读并与导航栏未读总数联动
- **学习画像与自律档案**：支持维护学院专业、目标方向、偏好时段与标签，实时展示自律信用分、累计专注小时数与收到的互评记录
- **校园公告与违规举报**：支持公告分类检索与置顶阅读，学生可对违规招募帖、用户或打卡上传举证截图举报，管理端核实处理并扣减信用分
- **教务督学数据看板**：管理端通过 6 项核心 KPI 与 3 组 ECharts 图表实时掌握学生规模、匹配趋势、热门学习方向与学院专注排行

## 技术架构

- **后端**：Spring Boot 2.7 + MyBatis-Plus + JWT + Hutool
- **前端**：Vue 3 + TypeScript + Vue Router + Pinia + Element Plus + Vite + ECharts
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/campusstudybuddy/%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/campusstudybuddy/%E5%AD%A6%E7%94%9F%E9%A6%96%E9%A1%B5.png" alt="学生首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/campusstudybuddy/%E6%8B%9B%E5%8B%9F%E8%AF%A6%E6%83%85.png" alt="招募详情" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/campusstudybuddy/%E6%88%91%E7%9A%84%E6%90%AD%E5%AD%90.png" alt="我的搭子" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/campusstudybuddy/%E5%AD%A6%E4%B9%A0%E8%AE%A1%E5%88%92%E4%B8%8E%E6%89%93%E5%8D%A1.png" alt="学习计划与打卡" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/campusstudybuddy/%E7%AE%A1%E7%90%86%E5%91%98%E4%BB%AA%E8%A1%A8%E7%9B%98.png" alt="管理员仪表盘" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/campusstudybuddy/%E5%AF%BB%E6%90%AD%E6%8B%9B%E5%8B%9F%E7%AE%A1%E7%90%86.png" alt="寻搭招募管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/campusstudybuddy/%E7%94%A8%E6%88%B7%E7%AE%A1%E7%90%86.png" alt="用户管理" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
