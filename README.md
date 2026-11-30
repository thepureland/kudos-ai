# kudos-ai

## 职责

kudos 的 AI 能力扩展：基于 Spring AI 与 Embabel Agent，提供模型（文本、图像、音频）、向量库（pgvector、Milvus）与智能体相关模块，以及这些模块测试所需的容器封装和开发期工具。Kotlin / Gradle 多模块工程。

本仓库不包含 kudos 本身，以 Maven 坐标依赖 kudos（见下文“依赖 kudos 的方式”）。

## 主要内容

模块以 `settings.gradle.kts` 为准，共 11 个：

| 模块 | 说明 |
|---|---|
| [`kudos-ai-ability-model-common`](kudos-ai-ability/kudos-ai-ability-model/kudos-ai-ability-model-common/README.md) | 模型公共接口（`IAIModel`、`IEmbeddingModel`） |
| [`kudos-ai-ability-model-text`](kudos-ai-ability/kudos-ai-ability-model/kudos-ai-ability-model-text/README.md) | 文本模型：对话与向量化模型枚举、`TextModelAutoConfiguration` |
| [`kudos-ai-ability-model-image`](kudos-ai-ability/kudos-ai-ability-model/kudos-ai-ability-model-image/README.md) | 图像模型：图像对话与图像向量化模型枚举、`ImageModelAutoConfiguration` |
| [`kudos-ai-ability-model-audio`](kudos-ai-ability/kudos-ai-ability-model/kudos-ai-ability-model-audio/README.md) | 音频模型：STT / TTS / 音频向量化模型与音色枚举、`SpeechModelAutoConfiguration` |
| [`kudos-ai-ability-data-vdb-common`](kudos-ai-ability/kudos-ai-ability-data/kudos-ai-ability-data-vdb/kudos-ai-ability-data-vdb-common/README.md) | 向量库公共依赖（`kudos-context` + `spring-ai-vector-store`），目前没有源码 |
| [`kudos-ai-ability-data-vdb-pgvector`](kudos-ai-ability/kudos-ai-ability-data/kudos-ai-ability-data-vdb/kudos-ai-ability-data-vdb-pgvector/README.md) | pgvector 向量库：`PgVectorAutoConfiguration` |
| [`kudos-ai-ability-data-vdb-milvus`](kudos-ai-ability/kudos-ai-ability-data/kudos-ai-ability-data-vdb/kudos-ai-ability-data-vdb-milvus/README.md) | Milvus 向量库：`MilvusAutoConfiguration` |
| [`kudos-ai-ability-agent-embabel`](kudos-ai-ability/kudos-ai-ability-agent/kudos-ai-ability-agent-embabel/README.md) | 引入 Embabel Agent starter，目前只有 `test-src` 下的示例智能体与测试 |
| [`kudos-ai-test-container`](kudos-ai-test/kudos-ai-test-container/README.md) | AI 相关服务的 Testcontainers 封装（pgvector、Milvus、Ollama、speaches、sentence-transformers） |
| [`kudos-ai-tools`](kudos-ai-tools/README.md) | 开发期工具：基于 Ollama 测试容器的控制台交互式聊天 |
| [`buildSrc`](buildSrc/README.md) | Gradle 共享构建逻辑（提供 Kotlin Gradle 插件 classpath；约定插件目前未被套用） |

表中前 8 个模块位于 `kudos-ai-ability/` 下，Gradle 路径形如 `:kudos-ai-ability:kudos-ai-ability-model:kudos-ai-ability-model-text`。`buildSrc` 不在 `settings.gradle.kts` 的 `include` 中，由 Gradle 自动识别。

## 技术栈

版本以 `gradle/libs.versions.toml` 为准：

- Kotlin 2.4.0，Gradle Wrapper 9.5.1（`gradle/wrapper/gradle-wrapper.properties`）
- Spring Boot 4.0.6、Spring Cloud 2025.1.1、Spring AI 2.0.0-M8（里程碑版，原因见版本表注释）
- Embabel Agent 0.4.0
- 根 `build.gradle.kts` 给所有子模块导入四个 BOM：kudos（`io.kudos:kudos-dependencies`）、Spring Boot、Spring Cloud、Spring AI

## 依赖 kudos 的方式

- 不使用 `includeBuild` / composite build，而是以 Maven 坐标依赖：`io.kudos:kudos-dependencies`（BOM）、`io.kudos:kudos-context`、`io.kudos:kudos-test-common`、`io.kudos:kudos-test-container`，版本表中 `kudos = "1.0.0-SNAPSHOT"`。
- `settings.gradle.kts` 的仓库顺序为 `mavenLocal()`、`mavenCentral()`、`google()`、阿里云镜像，`mavenLocal()` 排第一。
- 因此构建前需先在 kudos 仓库执行：

  ```bash
  ./gradlew publishToMavenLocal
  ```

  否则 SNAPSHOT 依赖无法解析，或解析到本机旧版本。kudos 有改动时要重新发布到本机。

## 使用方式

在仓库根目录执行（Windows 用 `gradlew.bat`）。需要 JDK 25：kudos 以 JVM 25 为编译目标，`buildSrc` 声明 `jvmToolchain(25)`；子模块本身没有设置 toolchain，使用运行 Gradle 的 JDK。

| 命令 | 用途 |
|---|---|
| `./gradlew check` | 编译并运行全部测试 |
| `./gradlew build` | 编译、测试、打包 |
| `./gradlew :<模块路径>:test` | 运行单模块测试，例如 `./gradlew :kudos-ai-ability:kudos-ai-ability-model:kudos-ai-ability-model-text:test` |
| `./gradlew dependencyUpdates` | 依赖更新报告（`com.github.ben-manes.versions` 插件），输出到 `build/dependencyUpdates` |

子模块统一约定（根 `build.gradle.kts`）：

- 源码目录 `src`、测试源码 `test-src`、资源 `resources`、测试资源 `test-resources`。
- 构建输出集中到根目录的 `build/<模块名>`。

## 注意事项

- 模型与向量库相关的测试需要 Docker：这些测试类标注了 `@EnabledIfDockerInstalled`（来自 kudos 的 `kudos-test-container`），没有 Docker 时会被跳过而不是失败。首次运行要拉取镜像与模型，耗时较长，并占用宿主机 `~/.cache` 下的磁盘空间。
- 测试任务设置了 `outputs.upToDateWhen { false }`，每次构建都会重新运行测试；测试日志实时输出标准输出与错误流。
- kudos 与 kudos-ai 的版本表各自维护（Kotlin、Spring Boot、Gradle 版本可能不同），且本仓库同时导入 kudos BOM 与自己的 Spring Boot / Spring Cloud / Spring AI BOM。遇到依赖冲突或兼容性问题时先对比两边的版本表。
- `gradle.properties` 开启了构建缓存与配置缓存。
