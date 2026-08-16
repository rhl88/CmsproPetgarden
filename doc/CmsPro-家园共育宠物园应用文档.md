# CmsPro-家园共育宠物园应用文档

> 版本：v1.0.0 | 创建日期：2026-08-12
> 适用系统：CmsPro v5.0.0+
> 应用 ID：`cmspro.petgarden`

---

## 一、应用概述

### 1.1 用途

家园共育宠物园（PetGarden）是面向**幼儿园/小学家园共育场景**的综合激励系统。它以"宠物养成"为核心载体，将学生的行为表现（上课发言、完成作业、帮助同学等）转化为**积分、宠物经验与心情**，并提供**积分商店、家庭任务、彩蛋系统**等玩法，串联老师、家长、学生三方角色，实现"学校评价 + 家庭共育"的完整闭环。

### 1.2 背景与适用范围

- **背景**：传统家园共育依赖纸质评价与口头表扬，缺乏数据沉淀与激励抓手。本应用将评价体系游戏化：老师/家长对学生表现加分扣分，积分可兑换商店物品，宠物随经验成长升级并呈现不同状态（饥饿/开心/学习等），家庭可布置任务并审核完成情况，学生可敲彩蛋孵化宠物。
- **适用范围**：
  - **老师端**（`/pet/teacher`）：管理班级、学生、宠物，发放/扣除积分，管理商店与商品，查看排行榜，管理班级分组。
  - **家长端**（`/pet/parent`）：管理孩子宠物（喂食/玩耍/升级），发放家庭积分，管理家庭任务与任务审核，管理家庭商店。
  - **学生端**（`/pet/student`）：查看自己的宠物并互动，查看积分记录，用积分购买商品并使用背包物品，领取/执行/完成家庭任务，敲彩蛋孵化新宠物。
  - **管理员**（后台）：年级/班级/老师/家长/学生等基础数据管理，宠物类型/等级/设置/成长记录，商品与购买记录，积分规则与记录，任务与分配审核，激活码，数据统计。

### 1.3 核心能力一览

| 能力 | 说明 |
|------|------|
| 宠物养成 | 8 种宠物类型、10 级成长体系、饥饿/心情随时间消耗、10 种状态形象（正常/饥饿/吃撑/开心/沮丧/玩耍/发呆/学习/劳动/睡觉） |
| 积分体系 | 学校积分 + 家庭积分双账户，增扣规则化，流水记录，余额不足校验 |
| 积分商店 | 商品分类/上下架/购买/发放/背包使用，商品按来源（school/family）隔离 |
| 家庭任务 | 分类管理、任务创建、分配给学生、领取、执行、提交完成、家长审核、奖励阶梯 |
| 彩蛋系统 | 每日敲蛋（基础 3 次 + 每只满级宠物 +3 次）、选蛋、孵化（需全部宠物满级） |
| 排行榜 | 积分榜、奖牌榜、宠物等级榜、宠物心情榜 |
| 激活码 | 按角色（student/parent/teacher）生成，注册关联角色用 |
| 数据统计 | 后台概览/宠物/积分趋势/商店/任务五类统计 |

---

## 二、功能说明

### 2.1 后台管理功能（manifest.json 菜单结构）

后台菜单入口为「宠物园管理」（路径 `/admin/cmspro/petgarden`），共 24 个子菜单：

| # | 菜单 | 路径 | 权限码（示例） |
|---|------|------|----------------|
| 1 | 年级管理 | `/admin/cmspro/petgarden/grades` | `cmspro.petgarden.manage` |
| 2 | 班级管理 | `/admin/cmspro/petgarden/classes` | 同上 |
| 3 | 班级分组 | `/admin/cmspro/petgarden/class-groups` | `cmspro.petgarden.class_group` |
| 4 | 老师管理 | `/admin/cmspro/petgarden/teachers` | `cmspro.petgarden.teacher` |
| 5 | 家长管理 | `/admin/cmspro/petgarden/parents` | `cmspro.petgarden.parent` |
| 6 | 学生管理 | `/admin/cmspro/petgarden/students` | `cmspro.petgarden.student` |
| 7 | 宠物类型 | `/admin/cmspro/petgarden/pet-types` | `cmspro.petgarden.pet_type` |
| 8 | 宠物管理 | `/admin/cmspro/petgarden/pets` | `cmspro.petgarden.pet` |
| 9 | 宠物蛋 | `/admin/cmspro/petgarden/pet-eggs` | `cmspro.petgarden.pet_egg` |
| 10 | 宠物成长记录 | `/admin/cmspro/petgarden/pet-records` | `cmspro.petgarden.pet_record` |
| 11 | 宠物设置 | `/admin/cmspro/petgarden/pet-settings` | `cmspro.petgarden.pet_setting` |
| 12 | 宠物等级 | `/admin/cmspro/petgarden/pet-levels` | `cmspro.petgarden.manage` |
| 13 | 商品分类 | `/admin/cmspro/petgarden/shop-categories` | `cmspro.petgarden.shop_category` |
| 14 | 商品管理 | `/admin/cmspro/petgarden/shop-items` | `cmspro.petgarden.shop_item` |
| 15 | 购买记录 | `/admin/cmspro/petgarden/shop-records` | `cmspro.petgarden.shop_record` |
| 16 | 积分规则 | `/admin/cmspro/petgarden/points-rules` | `cmspro.petgarden.points_rule` |
| 17 | 积分记录 | `/admin/cmspro/petgarden/points-records` | `cmspro.petgarden.points_record` |
| 18 | 任务分类 | `/admin/cmspro/petgarden/task-categories` | `cmspro.petgarden.task_category` |
| 19 | 家庭任务 | `/admin/cmspro/petgarden/tasks` | `cmspro.petgarden.task` |
| 20 | 任务分配 | `/admin/cmspro/petgarden/task-assignments` | `cmspro.petgarden.task_assignment` |
| 21 | 背包管理 | `/admin/cmspro/petgarden/backpacks` | `cmspro.petgarden.backpack` |
| 22 | 敲蛋记录 | `/admin/cmspro/petgarden/egg-records` | `cmspro.petgarden.egg_record` |
| 23 | 激活码 | `/admin/cmspro/petgarden/activation-codes` | `cmspro.petgarden.activation_code` |
| 24 | 数据统计 | `/admin/cmspro/petgarden/statistics` | `cmspro.petgarden.statistics` |

### 2.2 前台功能

manifest.json `home_menus` 注册三个前端入口：

| 端 | 路径 | 说明 |
|----|------|------|
| 宠物园老师端 | `/pet/teacher` | 班级/学生/宠物/积分/商店/彩蛋/排行榜管理 |
| 宠物园家长端 | `/pet/parent` | 孩子宠物、家庭积分、家庭任务、家庭商店 |
| 宠物园学生端 | `/pet/student` | 我的宠物、积分记录、商店购物、任务、彩蛋 |

公共入口 `/pet`：登录页（已登录自动按角色跳转）、注册页（选择 teacher/parent/student 角色，注册后自动关联角色记录）。

### 2.3 权限清单

manifest.json 定义的权限（22 项）：宠物园管理、老师/家长/学生管理、宠物类型/宠物设置/积分规则/激活码/数据统计、宠物管理/宠物蛋/宠物成长记录、商品分类/商品/购买记录、积分记录、任务分类/家庭任务/任务分配审核、背包管理、班级分组、敲蛋记录。

---

## 三、技术架构

### 3.1 整体架构

```
浏览器（三端页面）
   │  ── HTTP/JSON（CmsPro users 会话认证）──
   ▼
CmsPro 路由（ServiceProvider 注册）
   ├─ 后台页面（admin/cmspro/petgarden/*，web + auth:admin）
   ├─ 后台 API（admin/cmspro/petgarden/api/*，web + auth:admin）
   ├─ 公共入口（pet/*，web）
   ├─ 老师端（pet/teacher/*，web + auth:web）＋ API（api/pet/teacher/*）
   ├─ 家长端（pet/parent/*，web + auth:web）＋ API（api/pet/parent/*）
   └─ 学生端（pet/student/*，web + auth:web）＋ API（api/pet/student/*）
   │
   ▼
Controllers（32 个）
   ├─ Admin/（25）   年级/班级/分组/老师/家长/学生/宠物类型/宠物/宠物蛋/成长记录/设置/等级/商品/积分/任务/背包/激活码/统计等
   ├─ Home/（1）     登录/注册/登出（基于 CmsPro users 表 + 角色关联）
   ├─ Teacher/（8）  宠物/积分/商店/彩蛋/排行/班级/学生
   ├─ ParentUser/（5） 宠物/积分/商店/任务
   └─ Student/（5）  宠物/积分/商店/任务/彩蛋
   │
   ▼
Services（10 个）
   RoleService / PetService / PetStatusService / PointsService / ShopService /
   BackpackService / TaskService / EggService / StudentService / RankingService
   │
   ▼
Models（29 个）→ 数据库（31 张表）
```

### 3.2 技术栈

| 层面 | 技术 |
|------|------|
| 框架 | Laravel（CmsPro v5.0.0+，PHP >= 8.3） |
| 认证 | 后台 `auth:admin`；三端前台统一使用 **CmsPro `users` 表 + `auth:web` 会话认证**，通过 `RoleService` 按 user_id 在老师/家长/学生三张关联表中判定角色并路由跳转 |
| 前端 | Blade 服务端渲染视图（`Views/` 按端组织），宠物状态图存放于 `Assets/pets/` |
| 数据库 | MySQL，31 张应用数据表（前缀 `app_cmspro_petgarden_`） |
| 配置 | `Config/petgarden.php`（merge 到 `apps.cmspro.petgarden`）+ manifest config_groups + 数据库 settings 表 |

### 3.3 目录结构

```
CmsproPetgarden/
├── Assets/           静态资源（css/animal-island.css、pets/ 宠物图片）
├── Config/           petgarden.php（应用配置）
├── Controllers/      Admin/（25）、Home/（1）、Teacher/（8）、ParentUser/（5）、Student/（5）
├── Migrations/       31 个迁移文件
├── Models/           29 个模型
├── Routes/           admin / admin_api / home / teacher / teacher_api / parent / parent_api / student / student_api
├── Services/         RoleService / PetService / PetStatusService / PointsService / ShopService / BackpackService / TaskService / EggService / StudentService / RankingService
├── Views/            Admin/（24 个）、Home/（2）、Teacher/、ParentUser/、Student/、layouts/
├── Install.php       安装/卸载/升级
└── ServiceProvider.php 路由与视图注册
```

### 3.4 关键设计

1. **三角色体系**：复用 CmsPro `users` 表，老师/家长/学生分别维护关联表（teachers/parents/students，均含 `user_id`）。`RoleService::getCurrentRole()` 按优先级 teacher > parent > student 判定角色（一个账号仅一个角色），登录/注册后按角色跳转到对应端首页。
2. **积分双账户**：`PointsService` 按 `student_id + source(school/family)` 建立积分账户；增扣均使用**事务 + lockForUpdate 行锁**防并发；扣分余额不足抛异常；每次变动写 `PointsRecord` 流水；加分时同步宠物经验/心情（经 `PetStatusService`）。
3. **宠物状态消耗**：`PetStatusService` 计算饥饿/心情按小时消耗（默认饥饿 10/小时、心情 10/小时，休息时段消耗减半，可配置），`updatePetStatus()` 在查看宠物详情时执行并刷新状态；10 种状态（正常/饥饿/吃撑/开心/沮丧/玩耍/发呆/学习/劳动/睡觉）对应不同形象图（`Assets/pets/{类型}/status/{等级}/{状态}.png`，安装时种子写入 8×10×10 = 800 条状态图记录）。
4. **彩蛋系统**：`EggService` 每日敲蛋上限 = 基础 3 次 + 满级宠物数 × 3；敲蛋随机获得宠物类型并生成未孵化蛋；选蛋置 `selected=1`（取消其他选中）；**孵化前置条件：该学生无未满级宠物**（`pet_source=student`），孵化后蛋状态置 `hatched` 并关联宠物。
5. **家庭任务**：`TaskService` 管理任务分类（按 parent_id 隔离）、任务（含奖励 `TaskReward` 与阶梯奖励 `TaskRewardLadder`）、分配（`TaskAssignment`）、领取、完成提交（`TaskCompletion`）与家长审核；奖励计算支持阶梯（完成次数越多奖励越高）。
6. **商店与背包**：商品按 `source`（school/family）隔离，`status=available` 才可购买；购买走积分扣减 + 生成 `ShopRecord` + 物品入 `Backpack`；`useItem` 消耗背包物品。
7. **注册联动**：`IndexController@register` 校验用户名唯一、密码 ≥6 位并二次确认、角色枚举校验；注册 CmsPro 用户（bcrypt）后按角色创建老师/家长/学生关联记录并自动登录。
8. **激活码**：后台生成 `code`（唯一）+ 角色类型 + 状态（unused/used/expired）+ 过期时间，用于角色账号开通。
9. **日期格式**：模型 `$casts` 统一 `datetime:Y-m-d H:i:s`。

### 3.5 数据表结构（31 张）

| 表名 | 说明 |
|------|------|
| grades | 年级（安装种子：1-6 年级） |
| teachers / parents / students | 老师/家长/学生（均含 user_id 关联 CmsPro users） |
| classes / class_groups | 班级 / 班级分组 |
| parent_student / parent_class | 家长-学生 / 家长-班级 关联 |
| pet_types | 宠物类型（安装种子：小鸡/田园犬/小猫/小兔/仓鼠/小粉猪/小金鱼/鹦鹉） |
| pet_levels | 宠物等级（安装种子：1-10 级，每级 10 经验） |
| pets / pet_records | 宠物 / 宠物成长记录 |
| pet_settings / pet_status_images | 宠物设置（hunger/mood/rest）/ 状态图片（800 条种子） |
| pet_eggs | 宠物蛋（status: unhatched/hatched，selected 标记） |
| points / points_records / points_rules | 积分账户 / 流水 / 规则（种子：学校 10 条 + 家庭 1 条） |
| shop_categories / shop_items / shop_records | 商品分类 / 商品 / 购买记录 |
| backpacks | 背包 |
| task_categories / tasks / task_assignments / task_completions / task_rewards / task_reward_ladders | 任务分类 / 任务 / 分配 / 完成 / 奖励 / 奖励阶梯 |
| egg_records | 敲蛋记录 |
| activation_codes | 激活码 |
| settings | 应用设置 |

---

## 四、接口定义

### 4.1 约定说明

- 后台接口前缀 `admin/cmspro/petgarden`（页面）与 `admin/cmspro/petgarden/api`（JSON），要求 `auth:admin`。
- 三端前台 API 前缀 `api/pet/{teacher|parent|student}`，要求 `auth:web` 会话（登录 CmsPro 用户后按角色访问）。
- 后台业务 API 成功返回 `ApiResponse::success(data, msg)`；失败 `ApiResponse::error(code, msg)`。
- `Route::apiResource(...)->except(['create','edit'])` 生成标准 REST 路由：GET index、POST store、GET {id}、PUT {id}、DELETE {id}。

### 4.2 公共入口（前缀 `/pet`）

| 方法 | 路径 | 控制器方法 | 说明 |
|------|------|-----------|------|
| GET | `/` | `IndexController@index` | 登录页（已登录按角色跳转） |
| POST | `/login` | `IndexController@login` | 登录（CmsPro users 认证），成功返回 `{role, redirect}` |
| GET | `/register` | `IndexController@showRegister` | 注册页 |
| POST | `/register` | `IndexController@register` | 注册（username/password≥6+confirmed/name/role∈teacher,parent,student/phone），成功自动登录并返回 `{role, redirect}` |
| GET | `/logout` | `IndexController@logout` | 登出（失效 session，重定向 `/pet`） |

### 4.3 后台 API（前缀 `admin/cmspro/petgarden/api`）

**基础数据（apiResource REST）**：

| 资源 | 路径 | 额外接口 |
|------|------|----------|
| 年级 | `grades` | `PUT grades/{id}/status` |
| 班级 | `classes` | `PUT classes/{id}/status` |
| 老师 | `teachers` | `PUT teachers/{id}/status` |
| 家长 | `parents` | `PUT parents/{id}/status` |
| 学生 | `students` | `PUT students/{id}/status` |
| 宠物类型 | `pet-types` | `PUT pet-types/{id}/status` |
| 宠物等级 | `pet-levels` | — |
| 积分规则 | `points-rules` | `PUT points-rules/{id}/status` |
| 宠物 | `pets` | `PUT pets/{id}/status` |
| 宠物蛋 | `pet-eggs` | 仅 index/store/destroy |
| 成长记录 | `pet-records` | 仅 index/show |
| 商品分类 | `shop-categories` | — |
| 商品 | `shop-items` | `PUT shop-items/{id}/status` |
| 购买记录 | `shop-records` | 仅 index/show |
| 积分记录 | `points-records` | 仅 index/show；`POST points-records/adjust`（积分调整） |
| 任务分类 | `task-categories` | — |
| 家庭任务 | `tasks` | `PUT tasks/{id}/status` |
| 任务分配 | `task-assignments` | 仅 index/show；`GET task-completions`、`PUT task-completions/{id}/review`（审核） |
| 背包 | `backpacks` | 仅 index/show |
| 班级分组 | `class-groups` | — |
| 敲蛋记录 | `egg-records` | 仅 index/show |

**特殊接口**：

| 方法 | 路径 | 控制器方法 | 说明 |
|------|------|-----------|------|
| POST | `activation-codes` | `ActivationCodeController@store` | 生成激活码 |
| POST | `activation-codes/batch-destroy` | `ActivationCodeController@batchDestroy` | 批量删除激活码 |
| GET | `pet-settings` | `PetSettingController@index` | 宠物设置列表 |
| GET/PUT | `pet-settings/{type}` | `PetSettingController@show/update` | 宠物设置详情/更新（type=hunger/mood/rest） |
| GET | `statistics/overview` | `StatisticsController@overview` | 统计概览 |
| GET | `statistics/pet` | `StatisticsController@petStatistics` | 宠物统计 |
| GET | `statistics/points-trend` | `StatisticsController@pointsTrend` | 积分趋势 |
| GET | `statistics/shop` | `StatisticsController@shopStatistics` | 商店统计 |
| GET | `statistics/task` | `StatisticsController@taskStatistics` | 任务统计 |

### 4.4 老师端 API（前缀 `api/pet/teacher`）

| 分组 | 路由 | 说明 |
|------|------|------|
| 宠物 | `GET/POST pets`、`POST pets/batch`（批量发宠物）、`GET/PUT/DELETE pets/{id}`、`POST pets/{id}/play`（玩耍）、`PUT pets/{id}/level`（设等级）、`POST pets/{id}/use-item`（用背包物品）、`GET pets/{id}/records`（成长记录） | 宠物管理 |
| 积分 | `GET points`、`POST points/grant`、`POST points/batch-grant`（批量加分）、`GET points/students`、`GET/POST points/rules`、`GET/PUT/DELETE points/rules/{id}`、`GET points/records`、`GET points/students/{studentId}/records` | 积分与规则管理 |
| 商店 | `GET/POST shop/items`、`GET/PUT/DELETE shop/items/{id}`、`POST shop/items/{id}/toggle-status`、`GET shop/records`、`GET/POST shop/categories`、`PUT/DELETE shop/categories/{id}`、`POST shop/grant`（发放物品）、`GET shop/students` | 商店管理 |
| 彩蛋 | `GET eggs`、`GET eggs/unhatched` | 查看彩蛋/未孵化蛋 |
| 排行 | `GET ranking/points`、`GET ranking/medals`、`GET ranking/pet-level`、`GET ranking/pet-happiness` | 四类排行榜 |
| 班级 | `GET/POST classes`、`GET classes/grades`、`GET/PUT/DELETE classes/{id}`、`GET/POST classes/{classId}/groups`、`PUT/DELETE classes/{classId}/groups/{groupId}`、`GET classes/{classId}/parents`、`POST classes/{classId}/parents/import` | 班级与分组管理 |
| 学生 | `GET/POST students`、`GET/PUT/DELETE students/{id}`、`GET students/export`、`POST students/import` | 学生管理与导入导出 |

### 4.5 家长端 API（前缀 `api/pet/parent`）

| 分组 | 路由 | 说明 |
|------|------|------|
| 宠物 | `GET pets`、`GET/PUT pets/{id}`、`POST pets/{id}/play`、`PUT pets/{id}/level` | 孩子宠物管理 |
| 积分 | `GET points`、`POST points/grant`、`GET points/students`、`GET/POST points/rules`、`GET/PUT/DELETE points/rules/{id}`、`GET points/students/{studentId}/records` | 家庭积分与规则 |
| 商店 | `GET/POST shop/items`、`GET/PUT/DELETE shop/items/{id}`、`POST shop/items/{id}/toggle-status`、`GET shop/records`、`GET/POST shop/categories`、`PUT/DELETE shop/categories/{id}`、`POST shop/grant`、`GET shop/students` | 家庭商店 |
| 任务 | `GET/POST tasks`、`GET tasks/pending-reviews`（待审核）、`GET tasks/calculate-reward`（奖励计算）、`GET/POST tasks/categories`、`PUT/DELETE tasks/categories/{id}`、`POST tasks/assign`（分配任务）、`POST tasks/review`（审核完成）、`GET/PUT/DELETE tasks/{id}` | 家庭任务全流程 |

### 4.6 学生端 API（前缀 `api/pet/student`）

| 分组 | 路由 | 说明 |
|------|------|------|
| 宠物 | `GET pets`、`GET pets/{id}`、`GET pets/{id}/records` | 查看宠物与成长记录 |
| 积分 | `GET points`、`GET points/school-records`、`GET points/family-records` | 积分账户与记录 |
| 商店 | `GET shop/items`、`GET shop/items/{id}`、`POST shop/purchase`（购买）、`GET shop/records`、`GET shop/backpack`（背包）、`POST shop/use-item`（使用物品）、`GET shop/categories` | 购物与背包 |
| 任务 | `GET tasks`、`GET tasks/available`（可领取）、`POST tasks/claim`（领取）、`POST tasks/start`（开始）、`POST tasks/complete`（提交完成）、`GET tasks/{id}` | 任务执行 |
| 彩蛋 | `GET eggs`、`POST eggs/tap`（敲蛋）、`POST eggs/select`（选蛋）、`POST eggs/hatch`（孵化） | 彩蛋玩法 |

---

## 五、操作使用指南

### 5.1 环境要求

- CmsPro v5.0.0+，PHP >= 8.3，MySQL。

### 5.2 安装部署

1. 将应用目录 `CmsproPetgarden` 放置于 `code/app/Apps/` 下。
2. 在 CmsPro 后台「应用管理」中安装应用（触发 `Install@install`：执行 31 个迁移 + 种子数据）。
   - 种子数据：1-6 年级；8 种宠物类型；1-10 级宠物等级；积分规则（学校 10 条 + 家庭 1 条）；宠物设置（hunger/mood/rest 三组 JSON）；800 条宠物状态图片记录（8 类型 × 10 等级 × 10 状态）。
3. 配置 manifest 中的基础/宠物/彩蛋/积分设置项（后台应用配置）。
4. 后台建立组织架构：年级 → 班级 → 老师/家长/学生（或使用注册页自助注册后关联）。
5. 升级：执行 `Install@upgrade`（仅执行迁移）。

### 5.3 日常操作流程

1. **管理员**：维护基础数据（年级/班级/分组/师生/家长/学生）→ 配置宠物类型/等级/设置 → 配置积分规则 → 配置商品 → 查看统计。
2. **老师**：登录 `/pet/teacher` → 班级学生管理 → 发放/扣除学校积分 → 管理学校商店 → 查看排行榜 → 查看彩蛋与未孵化蛋。
3. **家长**：登录 `/pet/parent` → 管理孩子宠物（喂食/玩耍）→ 发放家庭积分 → 创建家庭任务并分配/审核 → 管理家庭商店。
4. **学生**：登录 `/pet/student` → 查看/互动宠物 → 敲彩蛋/选蛋/孵化 → 用积分购物 → 领取并完成任务。
5. **前台注册**：`/pet/register` 选择角色注册，注册后自动创建对应角色记录并登录跳转。

### 5.4 卸载

后台卸载触发 `Install@uninstall`：按迁移文件逆序执行 `down()` 回滚 31 张表、清理 migrations 记录、刷新缓存。

---

## 六、配置参数说明

### 6.1 manifest.json config_groups（存储于 CmsPro 全局配置表）

**基础设置（basic_settings）**：

| 配置项 | 标题 | 类型 | 默认值 |
|--------|------|------|--------|
| `site_name` | 站点名称 | text | `家园共育宠物园` |

**宠物设置（pet_settings）**：

| 配置项 | 标题 | 类型 | 默认值 | 说明 |
|--------|------|------|--------|------|
| `hunger_decay_rate` | 饥饿度消耗值 | number | `2` | 宠物每小时减少的饱食度 |
| `happiness_decay_rate` | 心情消耗值 | number | `1` | 宠物每小时减少的心情值 |
| `rest_decay_multiplier` | 休息时消耗倍率 | number | `0.5` | 休息状态下消耗乘以此倍率 |

**彩蛋设置（easter_egg_settings）**：

| 配置项 | 标题 | 类型 | 默认值 | 说明 |
|--------|------|------|--------|------|
| `daily_tap_limit` | 每日敲蛋次数 | number | `3` | 每日基础敲蛋次数 |
| `max_pet_bonus_taps` | 每满级额外次数 | number | `3` | 每只满级宠物额外敲蛋次数 |

**积分设置（points_settings）**：

| 配置项 | 标题 | 类型 | 默认值 | 说明 |
|--------|------|------|--------|------|
| `default_school_points` | 默认学校积分 | number | `0` | 学生默认学校积分 |
| `default_family_points` | 默认家庭积分 | number | `0` | 学生默认家庭积分 |

### 6.2 应用配置文件（Config/petgarden.php，merge 到 `apps.cmspro.petgarden`）

```php
return [
    'name' => '家园共育宠物园',
    'basic' => ['enabled' => true],
    'pet' => [
        'max_pets_per_student' => 3,   // 每名学生最多宠物数
        'hunger_decay_rate' => 1,       // 饥饿消耗（每小时）
        'happiness_decay_rate' => 1,    // 心情消耗（每小时）
    ],
    'egg' => [
        'max_eggs_per_day' => 5,        // 每日最大敲蛋数
        'discovery_points' => 10,       // 发现彩蛋积分
    ],
    'points' => [
        'feeding_points' => 5,          // 喂食积分
        'interaction_points' => 3,      // 互动积分
        'daily_limit' => 100,           // 每日积分上限
    ],
];
```

### 6.3 宠物设置数据（数据库 pet_settings 表，安装种子）

| setting_type | 默认值（JSON） | 说明 |
|--------------|----------------|------|
| `hunger` | `{play:{max:2,min:1,probability:8}, states:{full:90,normal:10,satisfied:70}, daily_consumption:10, hunger_consumption_per_hour:1}` | 饥饿设置 |
| `mood` | `{play:{max:2,min:1,probability:35}, states:{happy:70,normal:10}, mood_consumption_per_hour:1}` | 心情设置 |
| `rest` | `{time_periods:[{start_time:'20:00',end_time:'06:00'},{start_time:'12:00',end_time:'14:00'}]}` | 休息时段 |

---

## 七、常见问题解答

**Q1：登录提示"该账号未关联角色，请联系管理员"？**
A：账号在 CmsPro `users` 表中存在，但 teachers/parents/students 三张关联表中均无记录。请在后台对应管理页为该账号创建关联，或使用注册页重新注册。

**Q2：注册时提示用户名已被占用？**
A：`username` 唯一约束，且注册需 `password_confirmation` 与密码一致。

**Q3：扣分失败提示"积分余额不足"？**
A：积分账户按 school/family 分账，请确认对应账户（学校/家庭）余额足够；扣分使用行锁保证并发安全。

**Q4：学生提示"今日敲蛋次数已用完"？**
A：每日敲蛋上限 = 基础 3 次 + 满级宠物数 × 3（可配）。需等待次日重置，或将宠物升级至满级增加次数。

**Q5：孵化蛋提示"还有未满级的宠物"？**
A：孵化前置条件为名下无未满级宠物（`pet_source=student`），需先将现有宠物升到满级（宠物等级上限见 pet_levels 配置）。

**Q6：家长端看不到孩子？**
A：需在后台或老师端建立"家长-学生"关联（parent_student 表），家长端 API 均基于关联的学生查询。

**Q7：宠物状态不变化/显示异常？**
A：宠物饥饿/心情按小时消耗（见宠物设置），查看详情时触发消耗计算；状态形象图依赖 `Assets/pets/` 下的图片与 pet_status_images 记录，请确认资源存在。

**Q8：后台某菜单无权限？**
A：本应用权限码粒度较细（22 项），请在后台角色权限中为管理员分配对应权限码（如 `cmspro.petgarden.task_assignment` 对应"任务分配审核"）。

---

## 更新日志

| 版本 | 日期 | 更新人 | 变更内容 |
|------|------|--------|----------|
| v1.0.0 | 2026-08-12 | 开发团队 | 初始版本（基于应用 v1.0.1 代码编写文档） |
