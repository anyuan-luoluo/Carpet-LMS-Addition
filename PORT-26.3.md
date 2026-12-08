# Minecraft 26.3 社区移植版（非官方）

本仓库是 [Citrus-Union/Carpet-LMS-Addition](https://github.com/Citrus-Union/Carpet-LMS-Addition) 的 **Fork**，在原项目基础上追加了 **Minecraft 26.3 正式版**支持。上游官方目前只发布到 26.2，本分支并非官方版本。

## 下载

前往本仓库的 [Releases](../../releases) 页面下载 `carpet-lms-addition-v1.15.0-mc26.3.jar`。

## 使用要求

- Minecraft **26.3**（正式版）
- Fabric Loader **≥ 0.19.5**（Carpet 26.3 的硬性要求，版本过低无法加载）
- [Carpet 26.3](https://modrinth.com/mod/carpet/version/26.3)（`26.3+v261008`）
- 纯服务端模组，客户端无需安装

## 移植改动

上游代码已有 26.3 构建骨架，但停留在快照版（`26.3-snapshot-3` + Carpet beta-2），正式版存在破坏性 API 变更。本分支的改动：

| 文件 | 改动 |
|---|---|
| `versions/26.3/gradle.properties` | 依赖切换为正式版 `26.3` / Carpet `26.3+v261008`，元数据 `>=26.3 <26.4` |
| `ShulkerBoxFurnaceService.java` | 适配 `ServerLevel.fuelValues()` 移除、`getBurnDuration` 签名变更 |
| `ShulkerBoxFurnaceMixin.java` | 26.3 中 `getBurnDuration` 变为 `protected`，新增 `@Invoker` 暴露调用 |
| `carpet-lms-addition.accesswidener` | `getBurnDuration` 描述符更新为 26.3 签名 |
| `RecipeManagerMixin.java` | 26.3 删除了 `prepare`/`apply`，改用 `@Redirect` 拦截构造函数中的 `RecipeMap.create(HolderLookup)` 注入配方（旧版本逻辑保留） |

## 验证

已通过 JDK 25 + Gradle 9.6.1 编译，并在真实 26.3 Fabric 服务端启动验证：服务器输出 `Done`，模组正常初始化，所有 Mixin 成功应用，无注入失败。

## 许可

与原项目一致，遵循 **GPL-3.0-only**。本 Fork 的改动同样以该协议开源。
