# CmsPro-家园共育宠物园-扩展指南

> 版本：1.0.0 | 更新日期：2026-08-13
> 应用版本：1.0.1 | 应用 ID：cmspro.petgarden

---

## 一、概述

本文档面向 CmsPro 应用开发者，说明如何在自定义应用中调用 **家园共育宠物园（CmsproPetgarden）** 应用的 Service 层与模型，实现积分发放、宠物管理、商店购买、任务处理等扩展功能。

**核心原则**：扩展接口通过 Service 层内部调用，不暴露 HTTP 端点，防止模拟提交攻击。

---

## 二、前置检查

调用扩展接口前，建议先检查家园共育宠物园应用是否已安装并启用：

```php
use App\Models\AppModel;

$petgardenApp = AppModel::where('app_id', 'cmspro.petgarden')->first();
if (!$petgardenApp || $petgardenApp->status !== 1) {
    // 家园共育宠物园未安装或未启用，降级处理
    return;
}
```

---

## 三、Service 层调用

### 3.1 RoleService — 角色服务

```php
use App\Apps\CmsproPetgarden\Services\RoleService;
```

#### 公开方法

| 方法 | 说明 |
|------|------|
| `getCurrentRole(int $userId): ?string` | 获取用户当前角色（teacher/parent/student，按优先级 teacher > parent > student） |
| `getTeacherByUserId(int $userId): ?Teacher` | 根据用户 ID 获取老师记录 |
| `getParentByUserId(int $userId): ?ParentModel` | 根据用户 ID 获取家长记录 |
| `getStudentByUserId(int $userId): ?Student` | 根据用户 ID 获取学生记录 |
| `getHomePath(string $role): string` | 根据角色获取首页路径 |

#### 调用示例

```php
use App\Apps\CmsproPetgarden\Services\RoleService;

$roleService = app(RoleService::class);

// 获取用户角色
$role = $roleService->getCurrentRole($userId); // 'teacher' / 'parent' / 'student' / null

// 获取角色首页路径
$homePath = $roleService->getHomePath($role); // '/pet/teacher' 等
```

### 3.2 PointsService — 积分服务

```php
use App\Apps\CmsproPetgarden\Services\PointsService;
```

#### 公开方法

| 方法 | 说明 |
|------|------|
| `getOrCreatePointsAccount(int $studentId, string $source): Points` | 获取或创建积分账户（source: school/family） |
| `addPoints(int $studentId, int $points, string $reason, ?int $operatorId, string $source): Points` | 增加积分（事务 + lockForUpdate） |
| `reducePoints(int $studentId, int $points, string $reason, ?int $operatorId, string $source): Points` | 扣除积分（余额不足抛异常） |
| `getPointsRecords(int $studentId, string $source, int $perPage = 15)` | 获取积分记录（分页） |
| `getPointsRules(string $scope, ?int $creatorId = null)` | 获取积分规则列表 |
| `createPointsRule(array $data): PointsRule` | 创建积分规则 |
| `updatePointsRule(int $id, array $data): PointsRule` | 更新积分规则 |
| `deletePointsRule(int $id): bool` | 删除积分规则 |
| `grantPointsByRule(int $studentId, int $ruleId, ?int $operatorId, string $source): Points` | 按规则发放积分（自动判断增扣 + 同步宠物经验/心情） |

#### 调用示例

```php
use App\Apps\CmsproPetgarden\Services\PointsService;

$pointsService = app(PointsService::class);

// 增加积分（学校来源）
$account = $pointsService->addPoints($studentId, 10, '上课积极发言', $teacherId, 'school');

// 扣除积分（家庭来源）
$account = $pointsService->reducePoints($studentId, 5, '购买商品', null, 'family');

// 按规则发放积分（自动同步宠物经验/心情）
$account = $pointsService->grantPointsByRule($studentId, $ruleId, $teacherId, 'school');
```

### 3.3 PetService — 宠物服务

```php
use App\Apps\CmsproPetgarden\Services\PetService;
```

#### 公开方法

| 方法 | 说明 |
|------|------|
| `getPetsByStudent(int $studentId, ?string $petSource = null)` | 获取学生宠物列表 |
| `getPetDetail(int $petId): ?Pet` | 获取宠物详情（含状态消耗计算） |
| `createPet(array $data): Pet` | 创建宠物（未指定等级/经验/饥饿/心情时从宠物类型取默认值） |
| `batchCreatePets(array $studentIds, array $data): array` | 批量创建宠物 |
| `updatePet(int $petId, array $data): Pet` | 更新宠物 |
| `deletePet(int $petId): bool` | 删除宠物 |
| `playWithPet(int $petId): Pet` | 玩耍（增加心情） |
| `addExperience(int $petId, int $exp): Pet` | 增加经验（含等级升级检测 + 成长记录） |
| `addPetRecord(int $petId, string $type, string $content): PetRecord` | 添加成长记录 |
| `getPetRecords(int $petId, int $perPage = 15)` | 获取成长记录（分页） |

#### 调用示例

```php
use App\Apps\CmsproPetgarden\Services\PetService;

$petService = app(PetService::class);

// 获取学生宠物列表
$pets = $petService->getPetsByStudent($studentId, 'student');

// 增加经验
$pet = $petService->addExperience($petId, 10);
```

### 3.4 ShopService — 商店服务

```php
use App\Apps\CmsproPetgarden\Services\ShopService;
```

#### 公开方法

| 方法 | 说明 |
|------|------|
| `getItems(string $source, ?int $creatorId = null, ?int $categoryId = null, ?string $status = null, int $perPage = 20)` | 获取商品列表（分页） |
| `getAvailableItems(string $source, ?int $creatorId = null)` | 获取上架商品列表 |
| `getItem(int $id): ?ShopItem` | 获取商品详情 |
| `createItem(array $data): ShopItem` | 创建商品 |
| `updateItem(int $id, array $data): ShopItem` | 更新商品 |
| `deleteItem(int $id): bool` | 删除商品 |
| `toggleItemStatus(int $id): ShopItem` | 切换商品上架/下架 |
| `purchase(int $studentId, int $itemId, int $quantity, string $source): ShopRecord` | 购买商品（事务：扣积分 + 减库存 + 记录 + 宠物用品更新宠物属性） |
| `grantItem(int $studentId, int $itemId, int $quantity): Backpack` | 发放商品到学生背包（老师/家长发放） |
| `getRecords(string $source, ?int $creatorId = null, ?int $studentId = null, int $perPage = 20)` | 获取购买记录（分页） |
| `getCategories(?int $creatorId = null)` | 获取分类列表 |
| `getCategoriesBySource(string $source)` | 按来源获取分类列表 |
| `createCategory(array $data): ShopCategory` | 创建分类 |
| `updateCategory(int $id, array $data): ShopCategory` | 更新分类 |
| `deleteCategory(int $id): bool` | 删除分类（将该分类下商品分类置空） |

#### 调用示例

```php
use App\Apps\CmsproPetgarden\Services\ShopService;

$shopService = app(ShopService::class);

// 学生购买商品（学校来源）
$record = $shopService->purchase($studentId, $itemId, 1, 'school');

// 老师发放商品到学生背包
$backpack = $shopService->grantItem($studentId, $itemId, 1);
```

### 3.5 TaskService — 任务服务

```php
use App\Apps\CmsproPetgarden\Services\TaskService;
```

#### 公开方法

| 方法 | 说明 |
|------|------|
| `getCategories(int $parentId)` | 获取任务分类列表（按家长 ID 隔离） |
| `createCategory(array $data): TaskCategory` | 创建分类 |
| `updateCategory(int $id, array $data): TaskCategory` | 更新分类 |
| `deleteCategory(int $id): bool` | 删除分类 |
| `getTasks(int $parentId, array $filters = [])` | 获取任务列表（按家长 ID 筛选） |
| `getTask(int $id): Task` | 获取任务详情（含奖励和阶梯） |
| `createTask(array $data): Task` | 创建任务（含奖励和阶梯） |
| `updateTask(int $id, array $data): Task` | 更新任务 |
| `deleteTask(int $id): bool` | 删除任务（级联删除关联数据） |
| `assignTask(int $taskId, array $studentIds): array` | 分配任务给学生 |
| `claimTask(int $taskId, int $studentId): TaskAssignment` | 学生领取任务 |
| `startTask(int $assignmentId): TaskAssignment` | 开始执行任务 |
| `completeTask(int $assignmentId): TaskCompletion` | 提交完成任务 |
| `reviewCompletion(int $completionId, string $status, int $reviewerId): TaskCompletion` | 审核完成（approved 时发放家庭积分 + 宠物经验） |
| `calculateReward(int $taskId, int $completionTimeMinutes): int` | 根据奖励阶梯计算积分 |
| `getStudentTasks(int $studentId, ?string $status = null)` | 获取学生任务列表 |
| `getPendingReviews(int $parentId)` | 获取待审核列表 |

#### 调用示例

```php
use App\Apps\CmsproPetgarden\Services\TaskService;

$taskService = app(TaskService::class);

// 分配任务给学生
$assignments = $taskService->assignTask($taskId, [1, 2, 3]);

// 审核完成（通过时自动发放家庭积分 + 宠物经验）
$completion = $taskService->reviewCompletion($completionId, 'approved', $parentId);
```

### 3.6 EggService — 彩蛋服务

```php
use App\Apps\CmsproPetgarden\Services\EggService;
```

#### 公开方法

| 方法 | 说明 |
|------|------|
| `getDailyTapCount(int $studentId): int` | 获取今日剩余敲蛋次数 |
| `tapEgg(int $studentId): EggRecord` | 敲彩蛋（随机获得宠物类型，记录敲蛋） |
| `selectEgg(int $eggRecordId, int $petTypeId): PetEgg` | 选择宠物蛋（取消其他蛋选中） |
| `hatchEgg(int $eggId, string $petName): Pet` | 孵化宠物蛋（有未满级宠物时不允许孵化） |
| `getEggRecords(int $studentId, int $perPage = 15)` | 获取敲蛋记录（分页） |
| `getUnhatchedEggs(int $studentId)` | 获取未孵化蛋列表 |

#### 调用示例

```php
use App\Apps\CmsproPetgarden\Services\EggService;

$eggService = app(EggService::class);

// 敲蛋
$record = $eggService->tapEgg($studentId);

// 孵化宠物蛋
$pet = $eggService->hatchEgg($eggId, '小可爱');
```

### 3.7 BackpackService — 背包服务

```php
use App\Apps\CmsproPetgarden\Services\BackpackService;
```

#### 公开方法

| 方法 | 说明 |
|------|------|
| `getBackpack(int $studentId)` | 获取学生背包列表 |
| `useItem(int $studentId, int $itemId, int $petId): Backpack` | 使用物品（更新宠物属性 + 记录日志） |
| `addItem(int $studentId, int $itemId, int $quantity): Backpack` | 添加物品到背包 |
| `removeItem(int $studentId, int $itemId, int $quantity): bool` | 移除背包物品 |

### 3.8 StudentService — 学生服务

```php
use App\Apps\CmsproPetgarden\Services\StudentService;
```

#### 公开方法

| 方法 | 说明 |
|------|------|
| `getStudentsByClass(int $classId)` | 班级学生列表 |
| `getStudentDetail(int $id): ?Student` | 学生详情 |
| `addStudent(array $data): Student` | 添加学生 |
| `updateStudent(int $id, array $data): Student` | 更新学生 |
| `deleteStudent(int $id): bool` | 删除学生 |
| `exportStudents(int $classId)` | 导出 CSV |
| `importStudents(int $classId, array $data): array` | 批量导入学生 |

### 3.9 RankingService — 排行榜服务

```php
use App\Apps\CmsproPetgarden\Services\RankingService;
```

#### 公开方法

| 方法 | 说明 |
|------|------|
| `getPointsRanking(int $classId, int $limit = 10)` | 积分 Top10 |
| `getMedalsRanking(int $classId, int $limit = 10)` | 勋章 Top10 |
| `getPetLevelRanking(int $classId, int $limit = 10)` | 宠物等级 Top10 |
| `getPetHappinessRanking(int $classId, int $limit = 10)` | 宠物亲和度 Top10 |

### 3.10 PetStatusService — 宠物状态服务

```php
use App\Apps\CmsproPetgarden\Services\PetStatusService;
```

#### 公开方法

| 方法 | 说明 |
|------|------|
| `calculateHunger(int $currentHunger, int $hoursElapsed, bool $isResting = false): int` | 计算饥饿度消耗 |
| `calculateHappiness(int $currentHappiness, int $hoursElapsed, bool $isResting = false): int` | 计算心情消耗 |
| `getHungerStatus(int $hunger): string` | 获取饥饿状态描述（full/satisfied/normal） |
| `getHappinessStatus(int $happiness): string` | 获取心情状态描述（happy/normal） |
| `getLevelByExperience(int $experience): int` | 根据经验值获取对应等级 |
| `calculateExpInfo(int $experience): array` | 计算经验值详细信息 |
| `processPlayAction(Pet $pet): Pet` | 处理玩耍行为（增加心情） |
| `updatePetStatus(Pet $pet): Pet` | 综合更新宠物状态（消耗计算 + 等级检查） |

---

## 四、钩子扩展点

家园共育宠物园应用当前**未注册任何 Action/Filter 钩子**（`manifest.json` 未声明 `hooks` 字段，应用内无 `Hooks.php`）。如需在积分变动、宠物升级等事件时联动其他应用，可监听模型事件或自行扩展。

---

## 五、辅助函数

家园共育宠物园应用**未提供全局辅助函数**（无 `helpers.php`）。

---

## 六、模型引用

应用包含 29 个模型，对应 31 张表（前缀 `app_cmspro_petgarden_`）。核心模型：

| 模型 | 对应表 | 说明 |
|------|--------|------|
| `Grade` | grades | 年级 |
| `Teacher` / `ParentModel` / `Student` | teachers / parents / students | 三角色（均含 user_id 关联 CmsPro users） |
| `ClassModel` / `ClassGroup` | classes / class_groups | 班级 / 班级分组 |
| `ParentStudent` / `ParentClass` | parent_student / parent_class | 家长-学生 / 家长-班级 关联 |
| `PetType` / `PetLevel` / `Pet` / `PetRecord` | pet_types / pet_levels / pets / pet_records | 宠物体系 |
| `PetSetting` / `PetStatusImage` | pet_settings / pet_status_images | 宠物设置 / 状态图片 |
| `PetEgg` / `EggRecord` | pet_eggs / egg_records | 宠物蛋 / 敲蛋记录 |
| `Points` / `PointsRecord` / `PointsRule` | points / points_records / points_rules | 积分体系 |
| `ShopCategory` / `ShopItem` / `ShopRecord` | shop_categories / shop_items / shop_records | 商店体系 |
| `Backpack` | backpacks | 背包 |
| `TaskCategory` / `Task` / `TaskAssignment` / `TaskCompletion` / `TaskReward` / `TaskRewardLadder` | task_* | 任务体系 |
| `ActivationCode` | activation_codes | 激活码 |
| `Setting` | settings | 应用设置 |

#### 调用示例

```php
use App\Apps\CmsproPetgarden\Models\Pet;

// 查询学生宠物
$pets = Pet::where('student_id', $studentId)->where('pet_source', 'student')->get();
```

---

## 七、注意事项

1. **积分双账户**：积分按 `student_id + source(school/family)` 分账，增扣均使用事务 + `lockForUpdate` 行锁防并发；扣分余额不足抛异常。
2. **宠物状态消耗**：`PetStatusService` 计算饥饿/心情按小时消耗，休息时段消耗减半；`updatePetStatus()` 在查看宠物详情时执行。
3. **彩蛋孵化前置**：孵化需名下无未满级宠物（`pet_source=student`）。
4. **任务奖励**：`reviewCompletion()` 审核通过时自动发放家庭积分 + 宠物经验/心情。
5. **商品来源隔离**：商品按 `source`（school/family）隔离，`status=available` 才可购买。
6. **数据隔离**：所有表使用 `app_cmspro_petgarden_` 前缀，与应用隔离。

---

## 八、版本与更新日志

| 版本 | 日期 | 更新人 | 变更内容 |
|------|------|--------|----------|
| 1.0.0 | 2026-08-13 | 开发团队 | 初始版本（对应应用 v1.0.1） |
