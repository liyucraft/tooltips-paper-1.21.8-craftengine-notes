# 构建记录

## 环境

- macOS 本地构建
- Java 21
- Maven
- Paper API 1.21.8
- CraftEngine API 0.0.67

## 已执行检查

```bash
mvn -DskipTests clean package
```

结果：构建通过。

构建产物：

```text
target/tooltips-2.9.jar
```

jar 内 `plugin.yml` 核验结果：

```yaml
name: Tooltips
version: 2.9
api-version: 1.21.8
description: 显示自定义悬浮信息
softdepend: [ PlaceholderAPI, ItemsAdder, Nexo, Oraxen, CraftEngine, WorldGuard, WorldEdit, MythicCrucible, MythicMobs, Citizens, ProtocolLib, packetevents, BetonQuest ]
```

## 未执行检查

- 未启动 Paper 测试服。
- 未在真实 CraftEngine 0.0.67 服务器里跑行为测试。

## 本地构建门槛

源码补丁里要求存在 `.local-build.properties`：

```properties
enabled=true
```

这个文件不上传到 GitHub。拿到源码的人需要自己确认本地用途后再创建该文件。

