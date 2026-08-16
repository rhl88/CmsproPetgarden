# CmsPro-家园共育宠物园-使用指南

> 版本：1.0.0 | 更新日期：2026-08-13
> 应用版本：1.0.1 | 应用 ID：cmspro.petgarden

---

## 一、环境要求

| 项目 | 要求 |
|------|------|
| 系统 | CmsPro v5.0.0+ |
| PHP | >= 8.3 |
| 数据库 | MySQL |
| 依赖应用 | 无 |

---

## 二、安装

1. 将应用目录 `CmsproPetgarden` 放置于 `code/app/Apps/` 下。
2. 在 CmsPro 后台「应用管理」中安装应用（触发 `Install@install`：执行 31 个迁移 + 种子数据）。
   - 种子数据：1-6 年级；8 种宠物类型；1-10 级宠物等级；积分规则（学校 10 条 + 家庭 1 条）；宠物设置（hunger/mood/rest 三组 JSON）；800 条宠物状态图片记录（8 类型 × 10 等级 × 10 状态）。
3. 配置 manifest 中的基础/宠物/彩蛋/积分设置项（后台应用配置）。
4. 后台建立组织架构：年级 → 班级 → 老师/家长/学生（或使用注册页自助注册后关联）。
5. 升级：执行 `Install@upgrade`（仅执行迁移）。

> 卸载应用会按迁移文件逆序回滚 31 张表、清理 migrations 记录、刷新缓存。

---

## 三、功能验证

### 3.1 后台验证

后台入口前缀 `/admin/cmspro/petgarden`（中间件 `web + auth:admin`），共 24 个子菜单：

| 菜单 | 路径 | 验证点 |
|------|------|--------|
| 年级管理 | `/admin/cmspro/petgarden/grades` | 年级增删改查（安装种子 1-6 年级） |
| 班级管理 | `/admin/cmspro/petgarden/classes` | 班级增删改查 |
| 班级分组 | `/admin/cmspro/petgarden/class-groups` | 班级分组管理 |
| 老师/家长/学生管理 | `/admin/cmspro/petgarden/teachers` 等 | 三角色基础数据管理 |
| 宠物类型/宠物/宠物蛋/成长记录/设置/等级 | `/admin/cmspro/petgarden/pet-*` | 宠物体系管理 |
| 商品分类/商品/购买记录 | `/admin/cmspro/petgarden/shop-*` | 商店体系管理 |
| 积分规则/积分记录 | `/admin/cmspro/petgarden/points-*` | 积分体系管理 |
| 任务分类/家庭任务/任务分配 | `/admin/cmspro/petgarden/task-*` | 家庭任务体系管理 |
| 背包管理 | `/admin/cmspro/petgarden/backpacks` | 背包管理 |
| 敲蛋记录 | `/admin/cmspro/petgarden/egg-records` | 敲蛋记录 |
| 激活码 | `/admin/cmspro/petgarden/activation-codes` | 激活码生成/管理 |
| 数据统计 | `/admin/cmspro/petgarden/statistics` | 概览/宠物/积分趋势/商店/任务五类统计 |

### 3.2 三端前台验证

manifest.json `home_menus` 注册三个前端入口：

| 端 | 路径 | 验证点 |
|----|------|--------|
| 宠物园老师端 | `/pet/teacher` | 班级/学生/宠物/积分/商店/彩蛋/排行榜管理 |
| 宠物园家长端 | `/pet/parent` | 孩子宠物、家庭积分、家庭任务、家庭商店 |
| 宠物园学生端 | `/pet/student` | 我的宠物、积分记录、商店购物、任务、彩蛋 |

公共入口 `/pet`：登录页（已登录自动按角色跳转）、注册页（选择 teacher/parent/student 角色，注册后自动关联角色记录）。

**验证步骤**：
1. **管理员**：维护基础数据（年级/班级/分组/师生/家长/学生）→ 配置宠物类型/等级/设置 → 配置积分规则 → 配置商品 → 查看统计。
2. **老师**：登录 `/pet/teacher` → 班级学生管理 → 发放/扣除学校积分 → 管理学校商店 → 查看排行榜 → 查看彩蛋与未孵化蛋。
3. **家长**：登录 `/pet/parent` → 管理孩子宠物（喂食/玩耍）→ 发放家庭积分 → 创建家庭任务并分配/审核 → 管理家庭商店。
4. **学生**：登录 `/pet/student` → 查看/互动宠物 → 敲彩蛋/选蛋/孵化 → 用积分购物 → 领取并完成任务。
5. **前台注册**：`/pet/register` 选择角色注册，注册后自动创建对应角色记录并登录跳转。

### 3.3 API 验证

- 后台接口前缀 `admin/cmspro/petgarden`（页面）与 `admin/cmspro/petgarden/api`（JSON），要求 `auth:admin`。
- 三端前台 API 前缀 `api/pet/{teacher|parent|student}`，要求 `auth:web` 会话。
- 后台业务 API 成功返回 `ApiResponse::success(data, msg)`；失败 `ApiResponse::error(code, msg)`。

```bash
# 后台：年级列表
curl "http://www.cmspro.com/admin/cmspro/petgarden/api/grades"

# 后台：统计概览
curl "http://www.cmspro.com/admin/cmspro/petgarden/api/statistics/overview"

# 老师端：发放积分
curl -X POST "http://www.cmspro.com/api/pet/teacher/points/grant" \
  -H "Content-Type: application/json" \
  -d '{"student_id": 1, "rule_id": 1}'

# 学生端：敲蛋
curl -X POST "http://www.cmspro.com/api/pet/student/eggs/tap"
```

---

## 四、卸载验证

1. 在 CmsPro 后台卸载家园共育宠物园应用。
2. 确认 31 张 `app_cmspro_petgarden_*` 表被回滚删除。
3. 确认缓存已刷新（`Cache::flush()`）。

---

## 五、目录结构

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

---

## 六、常见问题

### Q1：登录提示"该账号未关联角色，请联系管理员"？

账号在 CmsPro `users` 表中存在，但 teachers/parents/students 三张关联表中均无记录。请在后台对应管理页为该账号创建关联，或使用注册页重新注册。

### Q2：注册时提示用户名已被占用？

`username` 唯一约束，且注册需 `password_confirmation` 与密码一致。

### Q3：扣分失败提示"积分余额不足"？

积分账户按 school/family 分账，请确认对应账户（学校/家庭）余额足够；扣分使用行锁保证并发安全。

### Q4：学生提示"今日敲蛋次数已用完"？

每日敲蛋上限 = 基础 3 次 + 满级宠物数 × 3（可配）。需等待次日重置，或将宠物升级至满级增加次数。

### Q5：孵化蛋提示"还有未满级的宠物"？

孵化前置条件为名下无未满级宠物（`pet_source=student`），需先将现有宠物升到满级。

### Q6：家长端看不到孩子？

需在后台或老师端建立"家长-学生"关联（parent_student 表），家长端 API 均基于关联的学生查询。

### Q7：宠物状态不变化/显示异常？

宠物饥饿/心情按小时消耗（见宠物设置），查看详情时触发消耗计算；状态形象图依赖 `Assets/pets/` 下的图片与 pet_status_images 记录，请确认资源存在。

### Q8：后台某菜单无权限？

本应用权限码粒度较细（22 项），请在后台角色权限中为管理员分配对应权限码。

---

## 七、版本历史

| 版本 | 日期 | 更新人 | 变更内容 |
|------|------|--------|----------|
| 1.0.0 | 2026-08-13 | 开发团队 | 初始版本（对应应用 v1.0.1） |
