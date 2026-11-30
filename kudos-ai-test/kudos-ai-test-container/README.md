# kudos-ai-test-container

## 职责

为 kudos-ai 的测试提供 AI 相关外部服务（向量库、模型推理服务）的 Testcontainers 封装：按需启动、跨测试复用，并把连接信息注册到 Spring 的 `DynamicPropertyRegistry`。

不负责：

- 通用容器基础设施（`TestContainerKit`、`bindingPort`、`@EnabledIfDockerInstalled` 等）——这些来自 kudos 的 `io.kudos:kudos-test-container`，见 kudos 仓库的 `kudos-test/kudos-test-container/README.md`。
- 生产运行期的任何能力；本模块只用于测试与本地调试。

## 主要内容

源码位于 `src/io/kudos/ai/test/container/containers/`，每个容器是一个 Kotlin `object`（单例）：

| 类 | 服务 | 镜像 / 启动方式 | 宿主机端口 | 注册的属性键 |
|---|---|---|---|---|
| `PgVectorTestContainer` | PostgreSQL + pgvector | `GenericContainer`，镜像见 `IMAGE_NAME` | `PORT`（固定） | `spring.datasource.dynamic.datasource.postgres.url` / `.username` / `.password` |
| `MilvusTestContainer` | Milvus（含 etcd、MinIO） | `ComposeContainer`，编排文件 `resources/milvus/docker-compose-milvus.yml` | 由编排文件指定 | `spring.ai.vectorstore.milvus.host` / `.port` |
| `ollama/OllamaMiniTestContainer` | Ollama（`alpine/ollama` 镜像） | 继承 `AbstractOllamaTestContainer` | 构造参数 `port` | `spring.ai.model.embedding`、`spring.ai.ollama.embedding.options.model`、`spring.ai.ollama.base-url` |
| `ollama/OllamaOfficialTestContainer` | Ollama（`ollama/ollama` 官方镜像） | 同上 | 构造参数 `port` | 同上 |
| `speaches/SpeachesTestContainer` | speaches（OpenAI API 兼容的 STT / TTS / VAD 服务） | `GenericContainer`，镜像见 `IMAGE_NAME` | `PORT`（固定） | `spring.ai.speaches.base-url`，可选 `spring.ai.speaches.api-key` |
| `sentencetransformers/SentenceTransformersTestContainer` | sentence-transformers 文本向量化服务 | `GenericContainer`，镜像见 `IMAGE_NAME` | `PORT`（固定） | `spring.ai.sentence-transformers.base-url` |
| `ClawdbotTestContainer` | —— | 空类，尚无实现 | —— | —— |

各容器提供的入口：

- `startIfNeeded(registry, ...)`：经 `TestContainerKit` 按 label 查找已运行的容器，没有才启动；`registry` 非空时注册属性。Ollama 版本额外接收模型名并在容器内拉取缺失的模型；speaches 与 sentence-transformers 版本接收模型 id 列表并下载 / 加载缺失的模型。
- `getRunningContainer()`：返回运行中的容器句柄，未运行时返回 `null`（`MilvusTestContainer` 没有这个方法，`startIfNeeded` 返回可空值）。
- `main(args)`：手动启动容器后挂起进程，供本地调试或手跑测试时复用。

`PgVectorTestContainer` 首次启动时在容器内执行 `CREATE EXTENSION IF NOT EXISTS vector / hstore / "uuid-ossp"`。

## 依赖与使用方

依赖：

- `api(libs.kudos.test.container)`，即 `io.kudos:kudos-test-container`（版本由根 `build.gradle.kts` 导入的 kudos BOM 决定）。

使用方（均为 `testImplementation`，`kudos-ai-tools` 为 `api`）：

- `kudos-ai-ability-model-text`、`-image`、`-audio`
- `kudos-ai-ability-data-vdb-pgvector`、`-milvus`
- [`kudos-ai-tools`](../../kudos-ai-tools/README.md)（`InteractiveAIChatTool` 使用 `OllamaMiniTestContainer`）

## 使用方式

在测试模块的 `build.gradle.kts` 中引入：

```kotlin
testImplementation(project(":kudos-ai-test:kudos-ai-test-container"))
```

测试类中在 `@DynamicPropertySource` 方法里调用对应容器的 `startIfNeeded(registry, ...)`，并用 `@EnabledIfDockerInstalled`（`io.kudos.test.container.annotations`）让没有 Docker 的环境跳过测试。可参考 `kudos-ai-ability` 下各模块 `test-src/` 中的现有测试。

手动启动容器：运行目标容器 `object` 的 `main` 方法。

本模块没有自己的测试；验证方式是运行使用方模块的测试，例如：

```bash
./gradlew :kudos-ai-ability:kudos-ai-ability-model:kudos-ai-ability-model-text:test
```

## 注意事项

- 需要本机 Docker；`MilvusTestContainer` 使用 Docker Compose。首次启动要拉取镜像与模型，耗时较长。
- 除 Milvus 外，各容器的宿主机端口都通过 kudos 的 `bindingPort` 固定绑定，端口被占用时容器无法启动。kudos 的 `bindingPort` 实现（`XGenericContainer.kt`）未指定宿主机 IP；Milvus 编排文件中的端口则限定为 `127.0.0.1`。
- Ollama、speaches、sentence-transformers 会把模型缓存挂载到宿主机用户目录下的 `~/.cache/ollama-tc`、`~/.cache/speaches-tc/huggingface/hub`、`~/.cache/transformers-tc/huggingface/hub`，可占用较多磁盘空间。
- 容器复用依赖 kudos `TestContainerKit` 的 label 机制与 JVM 关闭钩子；不要在测试类上加 `@Testcontainers`，否则会每个测试类启停一次容器。
- 与 kudos `kudos-test-container` 中的容器不同，本模块的 `main` 入口不会先清理同 label 的旧容器。
- `PgVectorTestContainer` 中的账号密码是测试专用常量，只用于本地容器。
