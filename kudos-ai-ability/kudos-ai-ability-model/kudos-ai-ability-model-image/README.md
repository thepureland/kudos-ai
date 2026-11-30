# kudos-ai-ability-model-image

图像模型（视觉对话、图像向量嵌入）的模型枚举。

## 职责

以枚举登记 kudos-ai 使用的视觉对话模型与图像 embedding 模型及其元数据，供调用方按枚举选模型名与维度。

不负责：模型客户端的创建与调用。视觉对话通过 Spring AI 的 `ChatModel` 调用（测试中使用 Ollama）；图像 embedding 目前没有生产代码实现，只有测试源码中的适配类。本模块的自动配置类目前是空壳，不声明任何 bean。

## 主要内容

| 类型 | 说明 |
|---|---|
| [`ImageModelAutoConfiguration`](src/io/kudos/ai/ability/model/image/init/ImageModelAutoConfiguration.kt) | `@Configuration`，实现 `IComponentInitializer`，组件名 `kudos-ability-model-image`；无 bean |
| [`IImageChatModelEnum`](src/io/kudos/ai/ability/model/image/support/enums/ienums/IImageChatModelEnum.kt) | 视觉对话模型枚举接口，继承 `IAIModel`，无额外成员 |
| [`IImageEmbeddingModelEnum`](src/io/kudos/ai/ability/model/image/support/enums/ienums/IImageEmbeddingModelEnum.kt) | 图像 embedding 模型枚举接口，继承 `IEmbeddingModel`，无额外成员 |
| [`ImageChatModelEnum`](src/io/kudos/ai/ability/model/image/support/enums/impl/ImageChatModelEnum.kt) | 视觉对话模型：LLaVA、Llama 3.2 Vision、Gemma3 等 Ollama 模型名 |
| [`ImageEmbeddingModelEnum`](src/io/kudos/ai/ability/model/image/support/enums/impl/ImageEmbeddingModelEnum.kt) | 图像 embedding 模型：`SIGLIP2_BASE_PATCH16_224`、`SIGLIP2_BASE_PATCH16_256`（均 768 维） |

测试源码中的 [`TransformersImageEmbeddingModel`](test-src/io/kudos/ai/ability/model/image/transformers/TransformersImageEmbeddingModel.kt)（含 `TransformersImageEmbeddingOptions`）是对 Transformers Inference 服务 `POST /vectors` 的 Spring AI `EmbeddingModel` 适配，只在测试中使用，不随本模块发布。

本模块没有 `resources/`，也没有 `META-INF` 注册文件。

## 依赖与使用方

依赖：

- `api`：`kudos-ai-ability-model-common`（传递 `io.kudos:kudos-context`、`org.springframework.ai:spring-ai-model`）
- 仅测试：`kudos-ai-test:kudos-ai-test-container`、`org.springframework.ai:spring-ai-starter-model-ollama`

使用方：kudos-ai 内目前没有其他模块依赖本模块。

## 使用方式

引入：

```kotlin
implementation(project(":kudos-ai-ability:kudos-ai-ability-model:kudos-ai-ability-model-image"))
```

本模块自身不定义设定键；测试中用到的键：

- `spring.ai.model.chat`（测试设为 `ollama`）
- `spring.ai.ollama.base-url`、`spring.ai.ollama.chat.options.model`、`spring.ai.ollama.chat.options.temperature`
- `spring.ai.sentence-transformers.base-url`（`ImageEmbeddingModelTest` 注册；`TransformersImageEmbeddingModel` 实际使用测试内自建的 `RestClient`）

运行本模块测试：

```bash
./gradlew :kudos-ai-ability:kudos-ai-ability-model:kudos-ai-ability-model-image:test
```

- `ImageChatModelTest`：通过 `OllamaMiniTestContainer`（镜像 `alpine/ollama`，端口 11434）启动 Ollama，使用 `ImageChatModelEnum.GEMMA3_4B`，单个用例超时 120–180 秒。
- `ImageEmbeddingModelTest`：通过 `SentenceTransformersTestContainer`（镜像 `semitechnologies/transformers-inference`，端口 28002）加载 SigLIP2 两个模型。

## 注意事项

- 测试需要 Docker（标注 `@EnabledIfDockerInstalled`，未安装 Docker 时跳过），首次运行需联网拉取镜像与模型，视觉模型体积较大（`GEMMA3_4B` 约 3.3 GB）；不需要外部 API key。
- 自动配置类位于包 `io.kudos.ai.ability.model.image.init`，而 `kudos-context` 的 `ComponentInitializerSelector` 只扫描 `io.kudos.context` / `io.kudos.ability` / `io.kudos.ms`，本模块也没有 `META-INF` 注册文件，按当前代码它不会经 `@EnableKudos` 导入。该类目前不声明 bean，暂无实际影响。
- 组件名是 `kudos-ability-model-image`，与模块名 `kudos-ai-ability-model-image` 不一致（少了 `ai`）。
- `test-resources/application.yml` 中的 `spring.ai.ollama.chat.options.model` 为 `llava:7b`，测试运行时由 `@DynamicPropertySource` 覆盖为 `gemma3:4b`。
