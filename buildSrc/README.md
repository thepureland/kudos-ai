# buildSrc

## 职责

kudos-ai 的 Gradle 共享构建逻辑目录。实际起作用的是把 Kotlin Gradle 插件放到主构建的构建脚本 classpath 上，使根 `build.gradle.kts` 能以 `apply(plugin = "org.jetbrains.kotlin.jvm")` 给所有子模块应用 Kotlin JVM 插件。

不负责：子模块的源码目录、构建输出目录、BOM 导入、测试日志等通用配置——这些都写在根 `build.gradle.kts` 的 `subprojects { }` 中。

## 主要内容

| 文件 | 内容 |
|---|---|
| `build.gradle.kts` | 应用 `kotlin-dsl` 插件；`jvmToolchain(25)`；依赖 `libs.kotlinGradlePlugin`（`org.jetbrains.kotlin:kotlin-gradle-plugin`，版本取版本表的 `kotlin`） |
| `settings.gradle.kts` | 仓库只用 `mavenCentral()`；通过 `from(files("../gradle/libs.versions.toml"))` 复用主构建的版本表 `libs` |
| `src/main/kotlin/kotlin-jvm.gradle.kts` | 约定插件，包名 `buildsrc.convention`，插件 id 为 `buildsrc.convention.kotlin-jvm`：应用 `kotlin("jvm")`、`jvmToolchain(25)`、所有 `Test` 任务 `useJUnitPlatform()` 并输出 FAILED / PASSED / SKIPPED 事件 |

## 依赖与使用方

- 依赖：Kotlin Gradle 插件（经版本表）。
- 使用方：主构建。根 `build.gradle.kts` 依赖本目录提供的 Kotlin Gradle 插件 classpath。
- 约定插件 `buildsrc.convention.kotlin-jvm` 目前没有任何模块套用：仓库内所有 `build.gradle.kts` 都没有 `plugins { id("buildsrc.convention.kotlin-jvm") }`，子模块的 `build.gradle.kts` 只有 `dependencies { }` 块。

## 使用方式

Gradle 会在主构建之前自动编译本目录，不需要单独执行命令。

如需套用约定插件，在模块的 `build.gradle.kts` 中写：

```kotlin
plugins {
    id("buildsrc.convention.kotlin-jvm")
}
```

本目录没有测试；修改后运行任一主构建任务（例如 `./gradlew help`）即可验证能否编译。

## 注意事项

- 约定插件未被套用，其中的 `jvmToolchain(25)` 与测试配置对子模块不生效。子模块没有显式设置 toolchain，Kotlin 编译使用运行 Gradle 的 JDK；测试配置以根 `build.gradle.kts` 为准。
- `buildSrc/build.gradle.kts` 的 `jvmToolchain(25)` 只作用于编译 `buildSrc` 本身，需要本机能找到 JDK 25。`buildSrc/settings.gradle.kts` 没有声明 foojay toolchain 解析插件（主构建 `settings.gradle.kts` 有）。
- 约定插件中的注释说明根项目已有更详细的测试日志配置；若日后套用约定插件，两处的 `testLogging` 都会作用于同一 `Test` 任务，需要确认最终效果。
- 修改版本表中的 `kotlin` 版本会同时改变本目录引入的 Kotlin Gradle 插件版本。
