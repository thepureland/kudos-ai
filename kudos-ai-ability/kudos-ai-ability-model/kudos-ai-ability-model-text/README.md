# kudos-ai-ability-model-text

文本模型（对话、文本向量嵌入）的模型枚举。

## 职责

以枚举登记 kudos-ai 使用的文本对话模型与文本 embedding 模型及其元数据，供调用方按枚举选模型名。

不负责：模型客户端的创建与调用。实际调用使用 Spring AI 的 `ChatModel` / `EmbeddingModel`，由使用方自行引入对应的 Spring AI starter（测试中使用 Ollama）。本模块的自动配置类目前是空壳，不声明任何 bean。

## 主要内容

| 类型 | 说明 |
|---|---|
| [`TextModelAutoConfiguration`](src/io/kudos/ai/ability/model/text/init/TextModelAutoConfiguration.kt) | `@Configuration`，实现 `IComponentInitializer`，组件名 `kudos-ability-model-text`；无 bean |
| [`ITextModelEnum`](src/io/kudos/ai/ability/model/text/support/enums/ienums/ITextModelEnum.kt) | 文本对话模型枚举接口，继承 `IAIModel`，无额外成员 |
| [`TextChatModelEnum`](src/io/kudos/ai/ability/model/text/support/enums/impl/TextChatModelEnum.kt) | 文本对话模型：Gemma3、Llama 3.x、DeepSeek-R1 等 Ollama 模型名 |
| [`TextEmbeddingModelEnum`](src/io/kudos/ai/ability/model/text/support/enums/impl/TextEmbeddingModelEnum.kt) | 文本 embedding 模型：`ALL_MINILM`（384 维，小、快）、`NOMIC_EMBED_TEXT`（768 维）；直接实现 `IEmbeddingModel` |

本模块没有 `resources/`，也没有 `META-INF` 注册文件。

## 依赖与使用方

依赖：

- `api`：`kudos-ai-ability-model-common`（传递 `io.kudos:kudos-context`、`org.springframework.ai:spring-ai-model`）
- 仅测试：`kudos-ai-test:kudos-ai-test-container`、`org.springframework.ai:spring-ai-starter-model-ollama`

使用方：

- `kudos-ai-tools`（`api`）：`InteractiveAIChatTool` 使用 `TextChatModelEnum`
- `kudos-ai-ability-data-vdb-pgvector`、`kudos-ai-ability-data-vdb-milvus`（仅 `testImplementation`）：测试中用 `TextEmbeddingModelEnum.ALL_MINILM` 取模型名与维度

## 使用方式

引入：

```kotlin
implementation(project(":kudos-ai-ability:kudos-ai-ability-model:kudos-ai-ability-model-text"))
```

用枚举的 `modelName` 作为 Spring AI 的模型名、用 `dimension` 作为向量维度。本模块自身不定义设定键；测试中用到的是 Spring AI Ollama 的键：

- `spring.ai.model.chat`、`spring.ai.model.embedding`（测试设为 `ollama`）
- `spring.ai.ollama.base-url`
- `spring.ai.ollama.chat.options.model`、`spring.ai.ollama.chat.options.temperature`
- `spring.ai.ollama.embedding.options.model`

运行本模块测试：

```bash
./gradlew :kudos-ai-ability:kudos-ai-ability-model:kudos-ai-ability-model-text:test
```

测试（`TextChatModelTest`、`TextEmbeddingModelTest`）通过 `OllamaMiniTestContainer`（镜像 `alpine/ollama`，端口 11434）启动 Ollama 并拉取模型，分别使用 `TextChatModelEnum.LLAMA_3_2_3B` 与 `TextEmbeddingModelEnum.ALL_MINILM`。

## 注意事项

- 测试需要 Docker（标注 `@EnabledIfDockerInstalled`，无 Docker 时跳过），首次运行需联网拉取镜像与模型，耗时较长；不需要外部 API key。
- 自动配置类位于包 `io.kudos.ai.ability.model.text.init`，而 `kudos-context` 的 `ComponentInitializerSelector` 只扫描 `io.kudos.context` / `io.kudos.ability` / `io.kudos.ms`，本模块也没有 `META-INF` 注册文件，按当前代码它不会经 `@EnableKudos` 导入。该类目前不声明 bean，暂无实际影响；日后往里加 bean 时须先解决发现机制。
- 组件名是 `kudos-ability-model-text`，与模块名 `kudos-ai-ability-model-text` 不一致（少了 `ai`）。
- `test-resources/application.yml` 中的 `spring.ai.ollama.embedding.options.model` 为 `all-minilm:l6-v2`，与枚举的 `all-minilm:33m` 不同；测试运行时由 `@DynamicPropertySource` 覆盖为枚举值。
- `TextEmbeddingModelEnum` 直接实现 `IEmbeddingModel`，没有 text 专属的 embedding 接口（`-image` 模块有 `IImageEmbeddingModelEnum`）。
