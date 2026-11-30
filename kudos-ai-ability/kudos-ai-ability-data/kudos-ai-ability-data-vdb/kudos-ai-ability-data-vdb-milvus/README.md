# kudos-ai-ability-data-vdb-milvus

## 职责

基于 Milvus 的向量存储接入：引入 Spring AI 的 Milvus starter，让应用获得 Spring AI 的 `VectorStore` bean（实现类 `MilvusVectorStore`），并提供一个 kudos 组件初始化类。

不负责：嵌入模型（`EmbeddingModel`）的提供、对 `VectorStore` 的二次封装。`VectorStore` 的装配与 collection / 索引初始化全部由 Spring AI starter 完成，本模块没有自定义的 bean。

## 主要内容

| 路径 | 角色 |
|---|---|
| `src/io/kudos/ai/ability/data/vdb/milvus/init/MilvusAutoConfiguration.kt` | `@Configuration`，实现 `io.kudos.context.init.IComponentInitializer`，组件名 `kudos-ability-data-vector-milvus`；类体内没有 bean 定义 |
| `test-src/io/kudos/ai/ability/data/vdb/milvus/MilvusVectorStoreTest.kt` | 基于 Spring AI `VectorStore` 的端到端用例集合 |
| `test-resources/application.yml` | 测试用 `spring.ai.vectorstore.milvus.*` 与 Ollama 嵌入模型配置 |

自动配置入口：没有 `META-INF` 注册文件。kudos-context 的 `ComponentInitializerSelector` 只扫描 `io.kudos.context`、`io.kudos.ability`、`io.kudos.ms` 三个根包，而 `MilvusAutoConfiguration` 位于 `io.kudos.ai.ability...`，**不会被该机制扫描到**（见注意事项）。

`MilvusVectorStoreTest` 覆盖：`initialize-schema` 自动建 collection、写入与相似检索（`MilvusSearchRequest` 与通用 `SearchRequest`）、字符串表达式与 `FilterExpressionBuilder` DSL 过滤、按 id / 按过滤表达式删除、同 id 替换（delete + add）、`nativeExpression` 覆盖 `filterExpression`、`searchParamsJson`（`nprobe`）、`MilvusVectorStore.getNativeClient()` 获取原生客户端。

## 依赖与使用方

依赖：

- `api(project(":kudos-ai-ability:kudos-ai-ability-data:kudos-ai-ability-data-vdb:kudos-ai-ability-data-vdb-common"))`
- `api(libs.spring.ai.starter.vector.store.milvus)`

测试依赖：`kudos-ai-test-container`（`MilvusTestContainer`、`OllamaMiniTestContainer`）、`kudos-ai-ability-model-text`（`TextEmbeddingModelEnum`）、`libs.spring.ai.starter.model.ollama`。

使用方：kudos-ai、kudos、kudos-console-ui 中目前都没有模块依赖本模块。

## 使用方式

引入：

```kotlin
implementation(project(":kudos-ai-ability:kudos-ai-ability-data:kudos-ai-ability-data-vdb:kudos-ai-ability-data-vdb-milvus"))
```

应用还需自行提供一个 `EmbeddingModel`（测试中使用 Ollama starter），且 `embedding-dimension` 必须与嵌入模型的维度一致。

测试中用到的主要设定键（值见 `test-resources/application.yml`，此处只列键名）：

- 向量库：`spring.ai.vectorstore.milvus.initialize-schema`、`collection-name`、`embedding-dimension`、`host`、`port`、`metric-type`、`index-type`、`index-parameters`、`auto-id`
- 嵌入模型：`spring.ai.model.embedding`、`spring.ai.ollama.base-url`、`spring.ai.ollama.embedding.options.model`

使用时注入 `org.springframework.ai.vectorstore.VectorStore`；需要 Milvus 特有能力时可强转为 `MilvusVectorStore` 或使用 `MilvusSearchRequest`，用法参考 `MilvusVectorStoreTest`。

运行本模块测试：

```bash
./gradlew :kudos-ai-ability:kudos-ai-ability-data:kudos-ai-ability-data-vdb:kudos-ai-ability-data-vdb-milvus:test
```

## 注意事项

- 测试需要 Docker：`MilvusVectorStoreTest` 标注 `@EnabledIfDockerInstalled`，未安装 Docker 时整类跳过；通过 Testcontainers 以 compose 方式启动 Milvus（`MilvusTestContainer`，使用 `kudos-ai-test-container` 中的 `milvus/docker-compose-milvus.yml`，端口 `19530`，健康检查 `9091/healthz`）以及 Ollama 容器（`OllamaMiniTestContainer`，端口 `11434`），首次运行需拉取镜像及嵌入模型，耗时较长。
- `MilvusTestContainer` 会以 `@DynamicPropertySource` 覆盖 `spring.ai.vectorstore.milvus.host` / `port`；`OllamaMiniTestContainer` 覆盖嵌入模型名为 `TextEmbeddingModelEnum.ALL_MINILM` 对应的模型，`application.yml` 中的模型名只是本地手跑的默认值。
- 测试的 `registerProps` 注册的维度键是 `spring.ai.milvus.embedding-dimension`，而 `application.yml` 使用的是 `spring.ai.vectorstore.milvus.embedding-dimension`，前者看起来不会生效；当前测试能对上维度，是因为 yml 中写的值恰与 `ALL_MINILM` 的维度一致。
- `MilvusAutoConfiguration` 的包名为 `io.kudos.ai.ability.data.vdb.milvus.init`，不在 `ComponentInitializerSelector` 扫描范围内，也没有 `META-INF` 注册；该类目前没有 bean 定义，所以不影响 `VectorStore` 的装配，但组件初始化日志与 `beforeInit` / `afterInit` 不会对它生效。同级 pgvector 模块的包名为 `io.kudos.ability...`，两者不一致。
- Milvus 默认 `IVF_FLAT` 索引在小数据量下召回可能很差，测试中通过 `searchParamsJson("{\"nprobe\":64}")` 提高召回；写入后检索有可见性延迟，测试以重试等待非空结果。
