# 教务管理系统

<div align="center">

![Vue](https://img.shields.io/badge/Vue-3.4-42B883?logo=vuedotjs&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.7.18-6DB33F?logo=springboot&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-5.7%20%7C%208.x-4479A1?logo=mysql&logoColor=white)
![Element Plus](https://img.shields.io/badge/Element%20Plus-2.x-409EFF?logo=element&logoColor=white)
![uni-app](https://img.shields.io/badge/uni--app-小程序端-2B9939)
![GitHub stars](https://img.shields.io/github/stars/waitrain72-byte/education-admin-system?style=social)

</div>

前后端分离的教务管理系统：Web 端基于 Vue 3 + Vite + TypeScript + Element Plus，后端基于 Spring Boot + MyBatis + MySQL，另提供基于 uni-app（Vue 3）的微信小程序端（连接同一后端）。系统包含管理员、教师、学生三类角色，覆盖学院、专业、班级、课程、选课、课表、成绩、考试安排、教室安排、请假、作业、考勤、通知、评教等教务管理功能。

Web 端按「**课程空间**」组织：顶部导航只有「首页 / 课程 / 日程 / 消息」，师生点进一门课就能完成签到、作业、成绩、评价、资料等这门课的全部事情；选课在课程广场，课表与请假在日程；管理员的维护工作集中在「教务后台」。

## 演示视频

两部 2K（2560×1440）视频放在 [Releases 发布页](https://github.com/waitrain72-byte/education-admin-system/releases/tag/videos-v2)，下载后用系统自带的播放器即可观看：

| 视频                                                                                                                  | 内容                                                                           | 时长 |
| --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ | ---- |
| [功能演示](https://github.com/waitrain72-byte/education-admin-system/releases/download/videos-v2/feature-demo-2k.mp4) | 管理员、教师、学生三类角色的主要功能与微信小程序；无配音，画面下方有文字说明 | 5:20 |
| [部署教程](https://github.com/waitrain72-byte/education-admin-system/releases/download/videos-v2/deployment-tutorial-2k.mp4) | 小螃蟹 Claude 主讲：Docker 一键部署、手动部署、微信小程序、常见问题；配音 + 字幕 | 7:55 |

> 部署教程没有讲到服务器上的跨域配置：用服务器 IP 或域名访问时，还要按下文「[修改配置](#修改配置改-docker-composeyml)」把 `CORS_ALLOWED_ORIGINS` 改成实际访问地址。

## 我该怎么用这个项目？（先看我）

根据你的目的选择路径，每一节都是手把手步骤，照着做即可：

| 你的目的                           | 看哪一节                                                     | 难度                             |
| ---------------------------------- | ------------------------------------------------------------ | -------------------------------- |
| 只想在自己电脑上把它跑起来看看效果 | [Web 端部署 → 方式一：Docker 一键部署](#部署说明--web-端)    | ⭐ 最简单，只需装一个 Docker     |
| 想在代码上二次开发、改功能         | [Web 端部署 → 方式二：手动部署](#方式二手动部署适合二次开发) | ⭐⭐ 需要装 Node/JDK/Maven/MySQL |
| 想要手机端（微信小程序）           | [App 端部署（微信小程序）](#部署说明--app-端微信小程序)      | ⭐⭐ 需要微信开发者工具          |

## 仓库分支说明

| 分支     | 内容                                                                                    |
| -------- | --------------------------------------------------------------------------------------- |
| `cn-en`  | **Web 端 + Spring Boot 后端**（「课程空间」版，中英文、深浅色；本 README 对应此分支）   |
| `mobile` | 微信小程序端（uni-app，与 Web 端同步按「课程空间」改版，共用同一后端；部署说明见下文） |

## 技术栈

- **Web 前端**：Vue 3 + Vite 5 + TypeScript + Element Plus + Pinia + Vue Router + Vue I18n + ECharts + Axios + Vitest + ESLint/Prettier
- **后端**：Java 8 + Spring Boot 2.7.18 + MyBatis + PageHelper + MySQL + JWT + Knife4j + EasyExcel + Spring AOP + Hutool + Easy Captcha + JUnit 5/Mockito
- **小程序端**：uni-app（Vue 3）+ Pinia + 自研轻量 i18n（词条与 Web 端共用）+ WebSocket 实时通知 + Vitest（渐进式 TypeScript）
- **部署**：Docker / docker-compose + nginx

## 功能总览

**三类角色的业务闭环**

- 管理员：教务后台——课程管理与三步开课向导（只列出该时段空着、坐得下的教室）、教室与每周占用表、请假审批看板、组织架构树（学院 → 专业 → 班级）、人员（学生 / 教师 / 管理员，Excel 导入导出）、考试安排、学业预警、教学记录、学期设置、权限与日志；数据大屏看全校
- 教师：课程空间里发起课堂签到（4 位签到码）、布置与批改作业、在成绩册里录平时 / 期末分并发布总评、看匿名评价、传资料、发公告；首页看今天的课、待批改作业与需要关注的学生（可一键提醒），从首页进数据大屏看本人任课的出勤、作业、评教与预警
- 学生：课程广场选课退课（推荐、名额、时间冲突提示）、周课表与月历、在月历上请假、课程空间里签到 / 交作业 / 看成绩 / 评价、成绩单（已修学分、平均学分绩点）、消息中心

**系统亮点**

| 方面                      | 说明                                                                                                                                                                                                                                          |
| ------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 课程空间                  | 每门课七个分页：概览（简介、公告、待办）/ 签到 / 作业 / 成绩 / 评价 / 资料 / 成员；有人签到、交作业、发公告时，对应分页经 WebSocket 静默事件自动刷新 |
| 成绩册                    | 总评 = 考勤分 + 作业分（按记录自动折算）+ 平时分 + 期末分，四项权重每门课自定；先存草稿、发布后学生才看得到；已修学分只累加「已发布且及格」的课程 |
| 数据一致性                | 删除保护：下面还有东西的学院 / 专业 / 班级、有人选的课、还有课的老师、有选课的学生、排着课的教室都不能删（错误码 5029–5034）；换任课教师、教室改编号时相关记录自动同步 |
| RBAC 权限（数据库可配置） | `@RequirePermission` 注解 + AOP 切面做接口级鉴权；`sys_role` / `sys_permission` / `sys_role_permission` 三表存授权，【教务后台 → 权限设置】页在线勾选即时生效；ADMIN 超管放行；路由级（`meta.roles`）、导航级、按钮级（`v-permission`）三层联动 |
| JWT 登录鉴权              | 独立签名密钥（`JWT_SECRET` 可覆盖）、过期时间可配；Axios 拦截器自动带 token，401 统一处理                                                                                                                                                     |
| 密码安全                  | BCrypt 哈希存储（历史明文首次登录自动升级）；管理员可重置密码为 `123456`（库里存哈希），且不能重置自己                                                                                                                                        |
| 登录保护                  | 图形验证码 + 15 分钟内连续输错 5 次密码锁定 10 分钟（错误码 4008；验证码错误不计数，零星输错过了 15 分钟重新计数），成功/失败均写登录日志                                                                                                     |
| 操作/登录日志             | AOP 自动记录非 GET 请求（密码脱敏、超长截断），每天凌晨 2 点定时清理 90 天前日志                                                                                                                                                              |
| 数据隔离                  | 教师只看自己任课课程的成绩/考勤/作业/评教，学生只看自己的数据，管理员看全部；挂在某门课下的考试只有这门课的师生看得到                                                                                                                         |
| 中英文国际化              | vue-i18n 全页面覆盖；语言/主题偏好存数据库，一次设置多端同步                                                                                                                                                                                  |
| 深浅色主题                | light / dark / 跟随系统三档，CSS 变量体系 + Element Plus 暗色联动 + ECharts 重绘                                                                                                                                                              |
| 自定义主题色（按账号）    | 顶栏取色面板：8 个预设 + 任意取色 + 恢复默认；按 Element Plus 同款算法派生完整色阶（深色模式自动提亮基色并反向派生），颜色存账号表 `theme_color`，换终端登录自动跟随；小程序在「我的」页提供同一套 8 个预设色板（没有原生取色器），与 Web 端双向同步                                        |
| 数据大屏                  | `/dashboard` 全屏页（1920×1080 等比缩放，每分钟刷新，投屏模式隐藏学生姓名）：今日按节次汇总的上课情况与签到提醒、本周排课热力格、各周出勤走势与出勤率最低的课程、作业提交与批改、评教、学业预警分级与按学院分布、近期考试与全校通知；管理员看全校，教师只看本人任课，学生不能打开 |
| 智能算法                  | 课程推荐：基于物品的协同过滤（选课矩阵 + 余弦相似度），冷启动自动降级热门推荐；学业预警：不及格占比/平均分差距/异常考勤率加权合成风险指数，三级预警并经 WebSocket 实时推送提醒                                                                |
| WebSocket 实时通知        | 成绩发布、作业批改、请假审核、学业预警、课程公告推送给相关的人，同时存进站内消息中心（离线也能回看、有未读数）；发通知全员广播，断线自动重连 |
| 全局搜索                  | 任意页面按 `Ctrl K`（或 `/`）搜课程、通知、学生、教师和页面，键盘直达 |
| 考试倒计时（两端）        | 考试安排新增「考试时间」（与发布时间分开，精确到分钟）；列表与首页显示「今天 / 明天 / 还有 N 天 / 已结束」标签（3 天内红、一周内橙），首页按离开考远近排序，页面开着跨过零点自动更新；老库由后端启动时自动补列 |
| 课程考试与全校考试（两端） | 考试安排可选「所属课程」：不选是全校考试，人人可见；选了只给这门课的任课教师和选课学生看——首页近期考试、日程、数据大屏、考试列表口径一致，并标出课程名；删除没人选的课时，它的考试一起删掉 |
| Excel 导入导出            | 学生批量导入（EasyExcel 校验、跳过重复）/ 导出，成绩导出                                                                                                                                                                                      |
| 防重复提交与 XSS          | `@NoRepeatSubmit` 关键写接口 2 秒内拦截同一份内容的重复提交（内容不同的连续操作照常放行）；Jackson 反序列化中和脚本标签                                                                                                                       |
| 文件上传安全              | 扩展名白名单（图片/常见文档/压缩包）+ 20MB 大小上限，拒绝可执行等危险文件；Excel 批量导入限 .xlsx/.xls；下载边读边发（不整份读进内存），文件名即内容 MD5 所以带一年的浏览器缓存（头像换页不再重复下载），禁止类型嗅探，找不到返回 404 |
| 通用 CRUD 框架            | `useCrud` + `CrudTable`/`CrudPage` + 后端 `CrudController/CrudService/CrudMapper`，教务后台的记录与日志页共用一套样板；带删除保护的实体批量删除逐条检查、整体回滚                                                                         |
| 性能优化                  | 请求级用户缓存（单个写请求原先要查 3~4 遍同一行账号，收敛为 1 次）；成绩分段/考勤占比统计下推数据库 `GROUP BY`；学业预警按角色过滤下推 SQL；数据大屏按查看人缓存 30s、课程推荐 60s 进程内缓存；Element Plus 按需引入（JS 深导入 + CSS 按需，首屏样式 355→216 KB） |
| 加载骨架屏                | 数据回来之前按每个页面自己的版式画出占位块（标题、按钮、表头照常显示），一道浅光扫过整页；0.2 秒内加载完的不显示骨架，显示了至少停 0.5 秒，不会一闪而过；表格的占位按真实表头的列宽生成；深色模式换暗色占位，系统开了「减少动态效果」时不扫光；小程序同一套（页面取数据不再弹全屏转圈，只有提交、保存这类操作才转圈） |
| 单元测试与规范            | 前端 Vitest 81 个用例（课表与课程空间纯函数、中英文词条一致性、Pinia store、useCrud、主题色派生、考试倒计时、数据大屏、骨架屏显示时机）；后端 JUnit 5 + Mockito 265 个用例（选课规则、签到、作业、成绩册与学分记账、请假、删除保护、学业预警与协同过滤、数据大屏与考试的可见范围、登录锁定、RBAC 权限判定、课程空间准入、文件下载、启动迁移等）；vue-tsc + ESLint + Prettier |
| Docker 化部署             | 三容器编排（MySQL 自动导库 + healthcheck、后端、前端 nginx 反代 `/api`）                                                                                                                                                                      |

**内置账号**（初始密码均为 `123456`，数据库存 BCrypt 哈希，登录后可修改）：

```text
管理员：admin
教师：luys（路易斯）、chenmin（陈敏）、liuyang（刘洋）、wangqiang（王强）
学生：zhangsan（张三）、lisi（李四）、wangwu（王五）、zhaoliu（赵六）等 15 人
```

数据库种子文件 `sql/xm_educational_manager-full.sql`（27 张表结构、RBAC 权限表与授权、按 2026-2027 学年第一学期编排的演示数据：课程、选课、考勤、作业、成绩册、评价、公告、请假齐全；日志、消息、课程资料表仅结构），导入即得可演示环境；头像文件仅 5 个，与演示账号对应。演示数据按 2026 年秋季学期排课，系统日期不在这个学期里时，首页会显示「学期还没开始 / 本学期已结束」、日程上的课不显示，到【教务后台 → 学期设置】改开学日期即可。

数据库 ER 图（Mermaid，含设计要点说明）见 [docs/数据库ER图.md](docs/数据库ER图.md)；系统流程与全部代码文件说明见 [docs/系统设计与文件说明.md](docs/系统设计与文件说明.md)。

## 核心模块之间的联系（数据怎么流转）

系统以 **「课程」** 为中心把各模块串联起来，理解下面这条主线就知道每个模块的数据从哪来、给谁用：

```
学院 → 专业 → 班级 → 学生（教务后台「组织架构」一棵树维护）
教务后台开课（向导：基本信息 → 时间与教室 → 确认）──► 课程 ◄── 任课教师
学生在课程广场选课 ──► 选课记录（学生 × 课程 × 教师）
                              │
                 课程空间 ─────┼─► 签到：老师发起签到码 → 学生签到 → 结束时没签的记缺勤、请假中的记请假
                              ├─► 作业：老师布置任务 → 学生提交 → 老师批改
                              ├─► 成绩：考勤分、作业分自动折算 + 平时分、期末分 → 成绩册草稿 → 发布 → 计入学分
                              ├─► 评价：学生五维打分（对老师匿名）
                              └─► 资料、公告、成员
日程：选课 + 学期设置 → 周课表 / 月历；月历上请假 → 教务后台审批 → 批准后已过去日子的考勤记为请假
```

- **基础档案链**：`学院 → 专业 → 班级 → 学生` 层层包含，数据大屏按学院统计学业预警、人员页的组织筛选都依赖这条链；下面还有东西时不能删。
- **课程与教师的归属**：每门课程有唯一任课教师（`course.teacher_id`），教师登录后只看到自己开的课；换任课教师时选课记录同步。
- **选课是枢纽**：`choice` 表把「学生 ↔ 课程 ↔ 教师」绑定，课表、考勤、作业、成绩、评价全部围绕"某学生选了某老师的某门课"展开。
- **权限隔离口径**：教师/学生按身份看数据（教师看自己任课课程，学生看自己），管理员看全部。
- **站内消息**：成绩发布、作业批改、请假审核、学业预警、课程公告都会给相关的人发一条消息（实时推送 + 消息中心可回看），点开直达对应页面。
- **数据大屏**：汇总 `course`（今日与本周排课）、`attendance` / `attendance_session`（各周与各课出勤、未发起签到）、`assignment` / `homework`（提交与批改）、`course_eval`（评教）、学业预警、`examplan`、全校 `notice`。管理员看全校，教师只看本人任课；学生不能打开（即使在权限设置里勾了也不行）。从旧库升级的，到【教务后台 → 权限设置】给教师勾上「数据大屏」。
- **通知 / 考试安排 / 教室**：通知分全校通知与课程公告；考试安排有两个时间：发布时间 `time`（新增时后端生成，不可改）与考试时间 `exam_time`（`yyyy-MM-dd HH:mm`），首页据后者显示考试倒计时、日程上标出考试；所属课程 `course_id` 为空是全校考试，非空只给这门课的任课教师和选课学生看；教室按「编号 + 星期 + 大节」占用。

## 项目结构

```text
education-admin-system（cn-en 分支）
+-- sql/                          # 全量数据库种子（表结构 + 演示数据 + RBAC 授权）
+-- docs/                         # 数据库 ER 图、系统流程与文件说明（Mermaid，GitHub 原生渲染）
+-- vue/                          # Web 前端（components/composables/locales/stores/views 等）
+-- springboot/                   # 后端（controller/service/mapper/entity/common 等）
+-- docker-compose.yml            # 三容器编排
+-- files/                        # 文件上传目录（仅 5 个演示头像）
```

小程序端（`BISHE-mobile`，独立目录 / `mobile` 分支）结构与构建方式见下文 App 端部署。

## 部署说明 · Web 端

### 方式一：Docker 一键部署（推荐新手，全程只需 3 条命令）

这条路不需要你安装 Node.js、JDK、MySQL——它们全部在 Docker 容器里自动搭好。

#### 第 1 步：安装 Docker

Docker 可以理解为"一键把整个运行环境打包带走"的工具。

- **Windows 10/11**：到 [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop/) 下载 **Docker Desktop**，双击安装（一路默认即可），安装完启动它，等左下角状态变成绿色 **Running**；
  - 如果启动报错提示 WSL2，按提示安装 WSL2 即可（或到"启用或关闭 Windows 功能"里勾选"适用于 Linux 的 Windows 子系统"后重启）；
- **macOS**：同一个页面下载 Mac 版安装即可；
- **Linux 服务器**（Ubuntu/CentOS/Debian）执行：

```bash
curl -fsSL https://get.docker.com | sh
systemctl enable --now docker
```

装好后打开命令行（Windows 按 `Win+R` 输入 `cmd` 回车），输入下面两条命令，**能显示版本号就说明装好了**：

```bash
docker -v
docker compose version
```

#### 第 2 步：下载代码（克隆仓库）

如果没装过 Git：到 [git-scm.com](https://git-scm.com/downloads) 下载安装（一路下一步）。装好后，**选一个你方便找的文件夹**（比如 `D:\`），在它的地址栏输入 `cmd` 回车，执行：

```bash
git clone -b cn-en https://github.com/waitrain72-byte/education-admin-system.git
cd education-admin-system
```

执行完你会发现多了一个 `education-admin-system` 文件夹，代码就在里面。

#### 第 3 步：一条命令启动

在 `education-admin-system` 文件夹里继续执行：

```bash
docker compose up -d --build
```

- **首次运行约 5~10 分钟**，会滚动大量英文日志——这是在下载依赖和构建镜像，属于正常现象，耐心等它结束；
- 之后再启动就是秒级；
- 结束后执行 `docker compose ps`，看到 mysql / backend / frontend 三行状态都是 `Up`（mysql 后面还带 `(healthy)`）就说明成功了。首次启动时数据库要先导入演示数据，backend 会等 mysql 健康检查通过后才启动，所以命令会在 `Waiting` 停一会儿，属于正常现象。

这一条命令自动完成了：创建数据库 → 导入全部表结构和演示数据 → 启动后端 → 启动前端。**你不需要手动建库导库。**

#### 第 4 步：打开系统

用浏览器（推荐 Chrome/Edge）打开：

| 地址                             | 说明                                                      |
| -------------------------------- | --------------------------------------------------------- |
| `http://localhost:8080`          | **系统入口**（部署在服务器上则用 `http://服务器IP:8080`） |
| `http://localhost:9091/doc.html` | 接口文档（可选看）                                        |

> 部署在服务器上、用 `http://服务器IP:8080` 或域名访问时，要先按下文「[修改配置](#修改配置改-docker-composeyml)」把 `CORS_ALLOWED_ORIGINS` 改成这个地址，否则登录会被后端拦下（403 `Invalid CORS request`）。

登录页输入账号密码和图片验证码（**验证码不区分大小写**）点登录，不用选身份，系统按账号判断：

```text
管理员：admin      密码 123456
教师：luys         密码 123456（chenmin、liuyang、wangqiang 同）
学生：zhangsan     密码 123456（lisi、wangwu、zhaoliu 等同）
```

三类账号各登录一次，体验不同角色的首页与功能。**正式使用前请到右上角头像 → 个人中心改掉默认密码。**

#### 第 5 步：日常停止 / 再启动

```bash
docker compose ps                  # 查看三个容器是否在运行
docker compose logs -f backend     # 出问题时看后端日志（按 Ctrl+C 退出查看）
docker compose restart backend     # 重启某个服务（backend/mysql/frontend）
docker compose stop                # 停止（数据保留，下次 start 即可）
docker compose down                # 停止并删除容器（数据卷仍保留，不丢数据）
docker compose down -v             # ⚠️ 连数据一起清空（想彻底重来才用，之后重新 up 会重新导库）
docker compose up -d --build       # 改了代码后重新构建启动
```

#### 修改配置（改 docker-compose.yml）

Docker 部署时，下面几项配置直接写在 `docker-compose.yml` 里——在命令行里先设同名环境变量再 `docker compose up` 是**不生效**的，要改就编辑这个文件：

| 位置                      | 配置项                       | 作用                                   | 默认值                                        |
| ------------------------- | ---------------------------- | -------------------------------------- | --------------------------------------------- |
| `backend` → `environment` | `JWT_SECRET`                 | 登录令牌签名密钥                       | `change-me-in-production`，**公网部署必须改** |
| `backend` → `environment` | `CORS_ALLOWED_ORIGINS`       | 允许访问后端的前端地址（逗号分隔多个） | `http://localhost:8080`                       |
| `backend` → `environment` | `SPRING_DATASOURCE_PASSWORD` | 后端连数据库用的密码                   | `123456`                                      |
| `mysql` → `environment`   | `MYSQL_ROOT_PASSWORD`        | 数据库 root 密码                       | `123456`                                      |

改完保存，执行 `docker compose up -d`，Compose 会用新配置重建对应的容器。

- **`CORS_ALLOWED_ORIGINS`**：填用户在浏览器地址栏里看到的地址（协议 + IP 或域名 + 端口），如 `http://192.168.1.10:8080`、`https://edu.example.com`，多个用逗号隔开。只在本机用 `http://localhost:8080` 访问时不用改；换成服务器 IP 或域名访问却没改这里，登录会报 403（`Invalid CORS request`）。
- **数据库密码**：`MYSQL_ROOT_PASSWORD` 和 `SPRING_DATASOURCE_PASSWORD` 必须改成同一个（`healthcheck` 那行里的 `-p123456` 不影响健康检查结果，顺手改成一样即可）。注意 `MYSQL_ROOT_PASSWORD` 只在**第一次**创建数据卷时生效：已经跑起来的环境要换密码，先在数据库里改，再改上面两处并执行 `docker compose up -d`：

  ```bash
  docker exec edu-mysql mysql -uroot -p123456 -e "ALTER USER 'root'@'%' IDENTIFIED BY '新密码'; ALTER USER 'root'@'localhost' IDENTIFIED BY '新密码';"
  ```

  不需要保留现有数据的话，也可以 `docker compose down -v` 清空后重新 `up`（会重新导入演示数据）。

- **`JWT_SECRET`**：改成一串只有你知道的随机长字符串；改完后已登录的用户需要重新登录。

**部署到云服务器给别人访问时**：① 编辑 `docker-compose.yml` 把 mysql 的 `"3306:3306"` 端口映射删掉或改成 `"127.0.0.1:3306:3306"`（数据库绝不暴露公网）；② 按上面「修改配置」把 `CORS_ALLOWED_ORIGINS` 改成实际访问地址，并改掉 `JWT_SECRET` 和数据库密码；③ 登录后改掉管理员默认密码；④ 云安全组只需放行 **8080**；⑤ 要 HTTPS 就在前面加一层 nginx/Caddy 反代（`CORS_ALLOWED_ORIGINS` 相应写成 `https://你的域名`）。

### 方式二：手动部署（适合二次开发）

这条路要真实安装开发环境，好处是改代码能即时看到效果。

#### 1. 安装基础环境（四样）

| 工具            | 下载地址                                                                                    | 验证命令            |
| --------------- | ------------------------------------------------------------------------------------------- | ------------------- |
| Node.js 18+     | [nodejs.org](https://nodejs.org/) 选 LTS 版                                                 | `node -v`、`npm -v` |
| JDK 8           | 搜索 "JDK 8 下载"（Oracle 或 Adoptium）                                                     | `java -version`     |
| Maven 3.6+      | [maven.apache.org](https://maven.apache.org/download.cgi)（解压后把 bin 目录加入 PATH）     | `mvn -v`            |
| MySQL 5.7 / 8.x | [dev.mysql.com/downloads](https://dev.mysql.com/downloads/)（安装时记住你设置的 root 密码） | `mysql --version`   |

每装一个就开一个新命令行窗口执行验证命令，**都报出版本号再继续**。如果提示"不是内部或外部命令"，说明该工具的 bin 目录没加入系统 PATH 环境变量——把安装目录下的 bin 路径追加到"系统属性 → 环境变量 → Path"后重开命令行。

#### 2. 创建数据库并导入演示数据

打开命令行，进入 MySQL 安装目录的 bin 文件夹（或已配置 PATH 则直接执行）：

```bash
mysql -uroot -p123456 -e "CREATE DATABASE IF NOT EXISTS xm_educational_manager DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;"
mysql -uroot -p123456 xm_educational_manager < sql/xm_educational_manager-full.sql
```

- 第一条：创建数据库（`-p123456` 换成你自己的 root 密码）；
- 第二条：导入全量种子（表结构 + 演示数据 + RBAC 授权一次到位），没有任何输出就是成功；
- 要换库名，就同时改上面两条命令和 `application.yml` 里的 `spring.datasource.url`（Docker 部署还要改 `docker-compose.yml` 的 `MYSQL_DATABASE`）。
- 如果你的 MySQL 账号密码与后端默认（`root/123456@localhost:3306`）不同，改 `springboot/src/main/resources/application.yml`。
- **已经装过改版前的版本（库里有旧数据）**：不用重新导入，直接用新版后端连这个库即可——新版本新增的表、列与权限点（课程空间的签到场次、作业任务、课程评价、课程资料、站内消息、学期参数，成绩册的权重与发布状态等）由后端启动时自动补齐（`common/config/SchemaMigration`，已有的什么也不做）；数据库账号没有建表 / ALTER 权限时，启动日志会打印要手动执行的 SQL。旧数据补齐后没有本学期的演示课程，想看完整效果就先备份旧库，再按上面两条命令重新导入新种子。

#### 3. 启动后端

```bash
cd springboot
mvn spring-boot:run
```

看到日志出现 `Started SpringbootApplication` 即成功。浏览器打开 `http://localhost:9091/`，返回一段 JSON 就说明后端正常。接口可视化文档在 `http://localhost:9091/doc.html`。

也可以用 IntelliJ IDEA 打开 `springboot` 文件夹，等 Maven 依赖下载完，直接运行 `SpringbootApplication` 类。

#### 4. 启动前端

**新开一个命令行窗口**（后端那个别关）：

```bash
cd vue
npm install        # 首次执行，下载依赖约 2~5 分钟
npm run dev
```

看到 `Local: http://localhost:8080/` 后浏览器打开即可登录（账号同上）。

> 如果 8080 被占用，Vite 会自动改用 8081——而后端跨域白名单只放行 8080，会出现请求失败。结束旧的 node 进程后重启 `npm run dev` 即可（见常见问题 5）。

#### 5. 改代码怎么看效果

前端改 `.vue`/`.ts` 文件保存后浏览器自动热更新；后端改 Java 文件需重启 `mvn spring-boot:run`。改完前端执行 `npm run lint`（格式检查）、`npx vue-tsc --noEmit`（类型检查）和 `npm run test`（81 个单元测试）；后端执行 `mvn test`（265 个单元测试）。

### Web 端打包发布

```bash
cd vue && npm run build            # 前端产物在 vue/dist/（生产环境接口走 /api，由 nginx 反代到 9091）
cd springboot && mvn clean package # 后端 jar 在 springboot/target/
java -jar target/springboot-0.0.1-SNAPSHOT.jar
```

## 部署说明 · App 端（微信小程序）

小程序与 Web 端同步按「课程空间」改版，调用同一套接口：底部五个 tab「首页 / 课程 / 日程 / 消息 / 我的」对应 Web 端顶部导航，管理员的第三个 tab 是教务后台入口。共 22 个页面（主包 9 个 + 课程分包 4 个 + 后台分包 9 个），三类角色、中英文、深浅色主题与自定义主题色，偏好按账号两端同步。

- 学生、教师：课程空间七个分页（签到、作业提交与批改、成绩册、评价、资料、公告、成员），课程广场选课 / 退选，成绩单，周课表 / 月历与请假
- 管理员：课程管理与三步开课向导（只列空闲教室）、教室与每周占用、请假审批、考试安排、学业预警、组织架构、人员、学期设置
- WebSocket 推送实时刷新「消息」tab 的未读角标；有人签到、交作业、发公告时，打开着的课程空间自动刷新
- 教务后台的「教学记录」表格、权限设置、日志、数据大屏、全局搜索、Excel 导入导出只在 Web 端

完整功能与目录见小程序仓库（`mobile` 分支）的 README。

### 第 1 步：准备两样东西

1. **微信开发者工具**：到 [developers.weixin.qq.com/miniprogram/dev/devtools/download.html](https://developers.weixin.qq.com/miniprogram/dev/devtools/download.html) 下载 **稳定版**，安装；
2. **小程序 AppID**：到 [mp.weixin.qq.com](https://mp.weixin.qq.com) → 立即注册 → 选"小程序" → 用一个没注册过公众平台的邮箱完成注册 → 登录后左侧"开发管理 → 开发设置"里能看到 AppID（形如 `wx1234567890abcdef`）。个人主体免费，够学习演示用。
   - 只想先跑起来、暂时不想注册：微信开发者工具导入项目时可选"测试号"，但无法真机预览。

### 第 2 步：获取小程序代码

```bash
git clone -b mobile https://github.com/waitrain72-byte/education-admin-system.git BISHE-mobile
cd BISHE-mobile
npm install
```

### 第 3 步：改两处配置（必改）

| 文件                  | 改什么                                                                                                                                                                |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `src/manifest.json`   | 找到 `"mp-weixin"` 里的 `"appid"`，把值换成你自己的 AppID                                                                                                             |
| `.env.development` / `.env.production` | `VITE_API_BASE_URL`（开发 / 生产构建各读一个）：**开发者工具模拟器**用 `http://localhost:9091`；**真机预览**用电脑局域网 IP（命令行执行 `ipconfig`，找"IPv4 地址"，如 `http://192.168.1.10:9091`）；改完要**重启** `npm run dev:mp-weixin`（env 只在启动时读取） |

### 第 4 步：构建并导入开发者工具

```bash
npm run dev:mp-weixin     # 开发模式（改代码实时热更新），产物在 dist/dev/mp-weixin
# 或
npm run build:mp-weixin   # 生产构建，产物在 dist/build/mp-weixin
```

打开微信开发者工具 → **导入项目** → 目录选择 `dist/dev/mp-weixin`（或 `dist/build/mp-weixin`，**注意选的是编译产物目录，不是源码根目录**）→ AppID 填你自己的 → 后端服务选"不使用云服务"→ 导入。

模拟器里立即能看到登录页。**后端要先启动**（Web 端部署的第 3/4 步任选一种方式，保持 9091 在运行）。

> 开发者工具编辑器里的代码挤成一行、没有换行，是因为打开的是**编译产物**：`dist/build/mp-weixin`（生产构建）会把代码压缩成一行，这是正常的，上传发布就用它。想看换行的代码就导入 `dist/dev/mp-weixin`（开发模式不压缩，页面模板 `.wxml` 仍是一行）；读代码、改代码请用 VS Code 打开 `BISHE-mobile` 根目录，改 `src/` 里的文件，格式和 Web 端源码一样。

### 第 5 步：真机预览（手机上看）

1. 工具栏点**"预览"**按钮，生成二维码，用手机微信扫码；
2. 手机和电脑必须连**同一个 Wi-Fi**；
3. `VITE_API_BASE_URL` 必须是电脑的局域网 IP（不是 localhost）；电脑 IP 被路由器重新分配后要同步改 env 文件并重启编译；
4. Windows 防火墙放行 9091 端口（管理员 PowerShell 执行）：
   ```powershell
   New-NetFirewallRule -DisplayName 'edu-manager-9091' -Direction Inbound -Protocol TCP -LocalPort 9091 -Action Allow
   ```
5. 若手机上一直加载失败，检查开发者工具 **详情 → 本地设置 → 勾选"不校验合法域名"**；
6. 工具报 `ECONNREFUSED 127.0.0.1:xxxx`：设置 → 代理设置 → 选"不使用任何代理"；
7. **改了代码后要重新点「预览」生成新二维码**——预览二维码是生成那一刻代码的快照，之后改的代码不会进入旧二维码（真机调试则关闭重开一次）。

> 权限说明：Web 端【教务后台 → 权限设置】页调整角色授权后，App 端用户**重新登录**即同步按钮显隐（如消息页的「发通知」；登录时拉取 `/permission/my`），无需重新打包小程序。

### 发布上线（仅演示可跳过）

正式发布要求：① 一个**已备案的 HTTPS 域名**部署后端（localhost/局域网 IP 不行）；② 公众平台"开发管理 → 服务器域名"登记该域名：request / uploadFile / downloadFile 合法域名填 `https://` 地址，socket 合法域名填 `wss://` 地址（实时通知走 WebSocket，作业附件查看走下载）；③ 把 `.env.production` 的 `VITE_API_BASE_URL` 改成该域名，用 `RELEASE=1 npm run build:mp-weixin` 构建（PowerShell 写作 `$env:RELEASE=1; npm run build:mp-weixin`），地址仍不是 HTTPS、是局域网 / 本机地址或带端口时直接构建失败；④ 开发者工具点"上传"→ 公众平台提交审核 → 审核通过后发布。

## 配置速查

| 配置          | 文件                                                                                                               | 默认值                                                 |
| ------------- | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------ |
| 后端端口      | `springboot/src/main/resources/application.yml`                                                                    | `9091`                                                 |
| 数据库连接    | 同上（`ip` / `spring.datasource.*`）                                                                               | `localhost:3306/xm_educational_manager`，`root/123456` |
| JWT 密钥/过期 | 同上 `jwt.*`（支持环境变量 `JWT_SECRET`）                                                                          | 内置默认值 / `2` 小时                                  |
| CORS 白名单   | 同上 `app.cors.allowed-origins`（环境变量 `CORS_ALLOWED_ORIGINS`）                                                 | `http://localhost:8080,http://localhost:5173`          |
| 文件访问前缀  | 同上，可加 `files.url-prefix` 覆盖（未配置时用代码默认值）                                                                                            | `/api/files/`                                          |
| 前端接口地址  | `vue/.env.development`（开发）/ `.env.production`（生产 `/api`）                                                   | 见文件                                                 |
| 前端开发端口  | `vue/vite.config.ts`                                                                                               | `8080`                                                 |
| 上传文件目录  | 后端启动目录 `user.dir` 下的 `files/`（MD5 去重；演示头像随仓库 `files/` 目录分发，Docker 部署以绑定挂载方式提供） | —                                                      |

## 安全加固清单（上线前必做）

- [ ] 数据库不用 root/弱口令，通过配置或环境变量注入
- [ ] `JWT_SECRET` 环境变量覆盖默认值
- [ ] `CORS_ALLOWED_ORIGINS` 收紧到实际前端域名
- [ ] 小程序 AppID 替换为自己的
- [ ] 修改默认管理员密码
- [ ] 生产环境 Nginx 屏蔽外网访问 `/api/doc.html`、`/api/v3/api-docs`、`/api/webjars/` 及隐藏文件，并补充安全响应头（`X-Frame-Options`、`X-Content-Type-Options`）
- [ ] 保持 SQL 注入防御约定：Mapper 一律 `#{}` 预编译（禁用 `${}`）、不开 `allowMultiQueries`、枚举入参白名单校验
- [ ] 高并发场景：调整 `spring.datasource.hikari.maximum-pool-size`，多实例部署需引入 Redis 外置 Session/验证码（登录失败计数、防重复提交、大屏与推荐缓存目前都是进程内实现，仅适用单实例）

## 数据库索引设计

种子已为数据隔离与高频查询建好索引（导入即生效，无需额外操作）：

| 表 | 索引 | 服务的查询 |
| --- | --- | --- |
| `choice` | `student_id` / `course_id` / `teacher_id` | 按角色隔离选课数据、按课程统计已选人数 |
| `score` | **`(course_id, student_id)`** / `student_id` / `teacher_id` | 联合索引对应「查某学生某门课是否已录成绩」的精确查找；最左前缀同时服务按课程过滤 |
| `attendance` | **`(student_id, course_id)`** / `course_id` / `teacher_id` | 联合索引对应「同一学生同一课程同一天只能一条考勤」的重复校验 |
| `homework` | `student_id` / `course_id` / `teacher_id` / `assignment_id` | 作业列表的角色隔离；某个作业任务的全部提交 |
| `course_eval` | **`(course_id, student_id)` UNIQUE** / `teacher_id` | 每名学生对每门课只能评价一次；教师看评价汇总 |
| `message` | `(user_id, role, is_read)` | 消息中心列表与顶栏未读数 |
| `assignment` / `course_resource` / `attendance_session` / `notice` | `course_id`（签到场次为 `(course_id, status)`） | 课程空间按课程取作业、资料、进行中的签到、课程公告 |
| `admin` / `teacher` / `student` | `username` **UNIQUE** | 登录查询；同时从数据库层堵住「先查后插」的账号重复竞态 |
| `course` | `(room, week, segment)` | 教室占用校验与智能排课 |
| `sys_login_log` / `sys_oper_log` | `create_time` / `username` | 日志分页与按时间清理 |
| `roomplan` | `code` **UNIQUE** | 教室编号唯一，排课按编号精确匹配 |
| `sys_permission` / `sys_role` / `sys_role_permission` | `code` UNIQUE、`module` / `code` UNIQUE / `(role_id, permission_id)` UNIQUE、`permission_id` | 权限码与角色码唯一；权限设置页按模块分组列出；角色-权限关联查询 |

索引名与设计取舍见 [docs/数据库ER图.md](docs/数据库ER图.md) 的「索引设计」。

**实测执行计划**（`EXPLAIN`，演示数据量下）：

| 查询 | `type` | 使用的索引 | 说明 |
| --- | --- | --- | --- |
| `score WHERE teacher_id=?`（教师查自己的成绩） | `ref` | `idx_score_teacher` | 走索引 |
| `score WHERE course_id=? AND student_id=?` | `ref` | `idx_score_course_student` | 优化器在两个候选索引中正确选择了联合索引 |
| `student WHERE username=?`（登录） | `const` | `uk_student_username` | 唯一索引命中，最优的常量查找 |
| `apply WHERE status=?`（该列无索引，对照组） | `ALL` | 无 | 全表扫描 |

对照组说明了差异：同样的数据量下，有索引的列走 `ref`/`const`，没有索引的列退化为 `ALL` 全表扫描。数据量增长后这个差距会成数量级放大。

复现方式：`EXPLAIN SELECT * FROM score WHERE teacher_id=2\G`

## 常见问题

**1. 提示 `'npm' / 'mvn' / 'mysql' 不是内部或外部命令`**
对应工具没装或没加 PATH。重开一个命令行窗口再试（装完必须开新窗口才生效）；仍不行就检查环境变量 Path 里是否包含该工具的 bin 目录。

**2. 前端页面能打开，但接口请求失败**
依次检查：后端是否启动（开 `http://localhost:9091/` 看有没有 JSON）；`vue/.env.development` 的 `VITE_BASE_URL`；浏览器 F12 控制台是否报跨域（跨域 = 前端没跑在 8080，见问题 5）。

**3. 后端启动失败，提示数据库连接失败**
MySQL 没启动、库没建、备份没导入、账号密码不对——按手动部署第 2 步重来一遍。日志页/主题语言接口报错同理（缺表缺字段就重新导入全量备份）；考试安排缺 `exam_time` / `course_id` 列不用重导，后端启动时会自动补（见手动部署第 2 步）。

**4. 忘记密码**
BCrypt 无法反推原密码。用管理员账号在【教务后台 → 人员】里"重置密码"为 `123456`，登录后立即修改。管理员自己忘了密码只能直接改数据库。

**5. 前端端口变成 8081 且接口报跨域错误**
8080 被残留的旧 dev 服务占用。`netstat -ano | findstr 8080` 找 PID，`taskkill /PID <PID> /F` 结束，再重启 `npm run dev`。后端 9091 被占用同理。

**6. 登录提示"账号已锁定"**
15 分钟内连续输错 5 次密码触发保护，等 10 分钟自动解锁或重启后端（锁定状态在内存中）。

**7. Docker Desktop 启动失败 / 提示 WSL 2**
按报错指引安装 WSL2：管理员 PowerShell 执行 `wsl --install` 后重启电脑再启动 Docker Desktop。

**8. `git clone` 速度很慢或失败**
多试几次；或使用镜像加速（把克隆地址中的 `github.com` 换成 `gitclone.com/github.com` 等加速前缀）；网络允许时配代理最快。

**9. 小程序验证码不显示 / 真机连不上后端**
按 App 端部署"第 5 步真机预览"的清单逐项检查（`VITE_API_BASE_URL`、同一 Wi-Fi、防火墙、不校验合法域名、代理设置）；小程序 `src/utils/config.ts` 头部也有同样的排错清单。电脑的局域网 IP 变了的话，改两个 env 文件后重启 `npm run dev:mp-weixin`。

**10. Docker 部署到服务器后，页面能打开但登录失败（403 / `Invalid CORS request`）**
后端只放行 `CORS_ALLOWED_ORIGINS` 里的地址，默认只有 `http://localhost:8080`。把 `docker-compose.yml` 里的这一项改成浏览器地址栏里的地址（如 `http://服务器IP:8080`），再执行 `docker compose up -d`，见 Web 端部署「[修改配置](#修改配置改-docker-composeyml)」。

**11. 微信开发者工具里的小程序代码挤成一行，没有换行**
开发者工具打开的是编译产物，生产构建 `dist/build/mp-weixin` 本来就是压缩过的，不是代码坏了。看换行的代码导入 `dist/dev/mp-weixin`，改代码改 `src/` 里的源码，见 App 端部署「第 4 步」。

## 维护约定（两端必读）

1. **用户偏好多端同步**：主题（`theme`：light/dark/system）与语言（`locale`：zh-CN/en-US）存账号表，两端登录自动拉取、修改后防抖推送。自定义主题色（`theme_color`：`#RRGGBB`，空串=用内置默认色）走同一套机制，**两端都已实现**：Web 端可任意取色，小程序只提供 8 个预设色板（没有原生取色器），同一账号两端互通；预设色板两端各有一份（Web `vue/src/composables/useThemeColor.ts`、小程序 `src/utils/themeColor.js` 的 `PRESET_COLORS`），修改时两边同步。
2. **语言包词条键两端一致**：Web（vue-i18n）与小程序（自研 i18n）使用相同键名，改文案两端同步。
3. **数据库枚举值为中文**：考勤状态、请假状态、课程性质等按中文入库，后端统计按中文分组——界面只翻译展示文案，不要改入库枚举值。
4. **接口约定**：统一返回 `{ code, msg, data }`；token 放自定义请求头 `token`；错误码见 `ResultCodeEnum`，前端按码本地化、未知码回退后端消息。
5. **日志约定**：操作日志由 AOP 自动记录非 GET 请求（新接口无需埋点）；登录日志由 `LoginProtectService` 记录。
6. **典型模块阅读路径**：课程空间的作业——`vue/src/views/course/CourseAssignments.vue` → `controller/AssignmentController.java` → `service/AssignmentService.java` → `mapper/AssignmentMapper.java`（注解 SQL）→ `entity/Assignment.java`；旧式 CRUD 模块——`controller/CollegeController.java` → `service/CollegeService.java` → `mapper/CollegeMapper.java` → `resources/mapper/CollegeMapper.xml` → `entity/College.java`。
7. **给已有表加列 / 加表**：同时改 `sql/xm_educational_manager-full.sql`（新库）、`SchemaMigration.run()` 里加一行 `addColumnIfMissing` / `createTableIfMissing`（老库启动时自动补，幂等）、实体与 Mapper、`docs/数据库ER图.md`；日期时间字段两端统一存 `yyyy-MM-dd HH:mm` 字符串，前端手动解析（iOS / Safari 不认空格分隔的日期串）。

## 可个性化调整

| 想改什么    | 位置                                                                                                                          |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------- |
| 系统名称    | Web：`vue/src/locales/zh-CN.ts` / `en-US.ts` 的 `layout.title`（顶栏）、`login.systemName`（登录 / 注册页）、`pages.dashboard.adminTitle`（数据大屏标题），浏览器标签页标题在 `vue/index.html`；小程序：`BISHE-mobile/src/locales/zh-CN.js` / `en-US.js` 的 `login.systemName`（登录页）与 `layout.title`（转发标题），以及 `src/manifest.json` 的 `name`（微信里显示的小程序名称以公众平台登记的为准） |
| Logo / 配色 | Logo 是 SVG 组件 `vue/src/layout/BrandMark.vue`（顶栏与登录页共用），浏览器标签图标是 `vue/public/favicon.svg` / `favicon.ico`，小程序是 `BISHE-mobile/src/components/xm-brand-mark/`；主题变量 Web `vue/src/assets/css/theme.css`、小程序 `BISHE-mobile/src/styles/theme.scss`。**主题色不用改代码**——Web 端登录后点顶栏的彩色圆点、小程序在「我的」页即可换，按账号保存、两端同步；要调预设色板改 `vue/src/composables/useThemeColor.ts` 与 `BISHE-mobile/src/utils/themeColor.js` 的 `PRESET_COLORS` |
| 页面切换动画 | `vue/src/assets/css/layout.css` 的 `.page-fade-*`（离场 0.06s + 进场 0.18s，系统开了「减少动态效果」时自动关闭）；想完全关掉就把两条 `transition` 改成 `none` |
| 加载骨架屏  | 占位块颜色在 `vue/src/assets/css/theme.css` 的 `--xm-sk-*`（深浅色各一套）；扫光速度在 `layout.css` 的 `.sk`（`sk-sweep` 2.2s 一轮）；多久之后才显示、至少停多久在 `vue/src/composables/useSkeleton.ts`（0.2s / 0.5s，改延迟时 `layout.css` 的 `.sk-region` 一起改）；小程序对应 `BISHE-mobile/src/styles/theme.scss` 的 `.sk` 与 `src/composables/useSkeleton.js`，两端一起改 |
| 学期与教学周 | 不用改代码：【教务后台 → 学期设置】里改学期名称、开学日期、教学周数（存 `sys_config` 表）                                    |
| 大屏样式    | `vue/src/views/Dashboard.vue`（1920×1080 等比缩放）                                                                           |
| 演示数据    | `sql/` 下备份脚本可按需修改                                                                                                   |
