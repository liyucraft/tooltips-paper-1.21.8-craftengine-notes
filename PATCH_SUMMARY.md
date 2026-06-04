# 补丁摘要

## 目标

把 Tooltips 本地补丁升级到 Paper 1.21.8，并修复 CraftEngine 0.0.67 家具在 `lookingatfurniture` 条件里的识别。

## 构建调整

- Bukkit/Spigot API 迁移到 Paper API `1.21.8-R0.1-SNAPSHOT`。
- Java 编译目标改为 21。
- CraftEngine API 依赖升级到 `0.0.67`。
- Maven 使用默认 `target/` 输出目录。
- 增加本地构建标记文件检查，避免拿到源码后直接构建。

## 插件元数据

- 插件版本升级到 `2.9`。
- `api-version` 改为 `1.21.8`。
- `softdepend` 增加 `CraftEngine`。
- 插件描述改为中文。

## CraftEngine 家具兼容

保留原有配置语义：

```yaml
conditions:
  - lookingatfurniture {id=namespace:furniture_id; distance=4}
```

CraftEngine provider 使用 0.0.67 的家具查询路径：

- `CraftEngineFurniture.rayTrace(player, distance)`
- `getLoadedFurnitureByBaseEntity`
- `getLoadedFurnitureByMetaEntity`
- `getLoadedFurnitureByCollider`
- `getLoadedFurnitureBySeat`

家具 ID 使用 `furniture.id().asString()`。

`furniture.name` 暂时返回同一个 ID，避免依赖不稳定的展示名接口。

## 行为范围

这个补丁只处理 CraftEngine 家具识别。

不新增 CraftEngine 自定义方块条件。
不新增 CraftEngine 自定义物品条件。

