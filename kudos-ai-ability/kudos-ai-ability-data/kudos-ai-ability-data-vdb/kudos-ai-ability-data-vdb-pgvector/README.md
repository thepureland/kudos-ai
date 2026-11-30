# kudos-ai-ability-data-vdb-pgvector

## 职责

基于 PostgreSQL + pgvector 扩展的向量存储接入：引入 Spring AI 的 pgvector starter 与 PostgreSQL 驱动，让应用获得 Spring AI 的 `VectorStore` bean，并向 kudos 组件初始化机制登记本组件。

不负责：嵌入模型（`EmbeddingModel`）的提供、数据源的高级管理（多数据源、读写分离等）、对 `VectorStore` 的二次封装。`VectorStore` 的装配与建表全部由 Spring AI starter 完成，本模块没有自定义的 bean。

## 主要内容

| 路径 | 角色 |
|---|---|
| `src/io/kudos/ability/data/vdb/pgvector/init/PgVectorAutoConfiguration.kt` | `@Configuration`，实现 `io.kudos.context.init.IComponentInitializer`，组件名 `kudos-ability-data-vector-pgvector`；类体内没有 bean 定义 |
| `test-src/io/kudos/ability/data/vdb/pgvector/PgVectorTest.kt` | 基于 Spring AI `VectorStore` + `JdbcTemplate` 的端到端用例集合 |
| `test-resources/application.yml` | 测试用数据源、`spring.ai.vectorstore.pgvector.*` 与 Ollama 嵌入模型配置 |

自动配置入口：没有 `META-INF` 注册文件；`PgVectorAutoConfiguration` 依赖 kudos-context 的 `ComponentInitializerSelector` 按包扫描 `IComponentInitializer` 实现（扫描根包为 `io.kudos.context`、`io.kudos.ability`、`io.kudos.ai`、`io.kudos.ms`），本类位于 `io.kudos.ability` 下，可被扫描到。

`PgVectorTest` 覆盖：pgvector 扩展存在、写入与相似检索、元数据 DSL 过滤、按 id / 按 filter 删除、同 id 替换（delete + add）、批量写入、表结构校验（`embedding` 列为 `vector(维度)`）、SQL 运算符 `<=>` / `<->` 与 `VectorStore` 结果对齐、HNSW 与 IVFFlat 索引创建及 `hnsw.ef_search` / `ivfflat.probes` 调参。

## 依赖与使用方

依赖：

- `api(project(":kudos-ai-ability:kudos-ai-ability-data:kudos-ai-ability-data-vdb:kudos-ai-ability-data-vdb-common"))`
- `api(libs.spring.ai.starter.vector.store.pgvector)`
- `api(libs.postgresql)`

测试依赖：`kudos-ai-test-container`（`PgVectorTestContainer`、`OllamaMiniTestContainer`）、`kudos-ai-ability-model-text`（`TextEmbeddingModelEnum`）、`libs.spring.ai.starter.model.ollama`。

使用方：kudos-ai、kudos、kudos-console-ui 中目前都没有模块依赖本模块。

## 使用方式

引入：

```kotlin
implementation(project(":kudos-ai-ability:kudos-ai-ability-data:kudos-ai-ability-data-vdb:kudos-ai-ability-data-vdb-pgvector"))
```

应用还需自行提供一个 `EmbeddingModel`（测试中使用 Ollama starter）与可用的 PostgreSQL 数据源（数据库需安装 `vector` 扩展）。

测试中用到的主要设定键（值见 `test-resources/application.yml`，此处只列键名）：

- 数据源：`spring.datasource.driver-class-name`、`spring.datasource.url`、`spring.datasource.username`、`spring.datasource.password`
- 向量库：`spring.ai.vectorstore.pgvector.initialize-schema`、`remove-existing-vector-store-table`、`schema-name`、`table-name`、`index-type`、`dimensions`
- 嵌入模型：`spring.ai.model.embedding`、`spring.ai.ollama.base-url`、`spring.ai.ollama.embedding.options.model`

使用时注入 Spring AI 的 `org.springframework.ai.vectorstore.VectorStore` 即可，用法参考 `PgVectorTest`。

运行本模块测试：

```bash
./gradlew :kudos-ai-ability:kudos-ai-ability-data:kudos-ai-ability-data-vdb:kudos-ai-ability-data-vdb-pgvector:test
```

## 注意事项

- 测试需要 Docker：`PgVectorTest` 标注 `@EnabledIfDockerInstalled`，未安装 Docker 时整类跳过；通过 Testcontainers 启动 pgvector 容器（`PgVectorTestContainer`，宿主机固定端口 `25433`）和 Ollama 容器（`OllamaMiniTestContainer`，端口 `11434`），首次运行需拉取镜像及嵌入模型，耗时较长。
- 嵌入模型与维度以 `@DynamicPropertySource` 为准：测试用 `TextEmbeddingModelEnum.ALL_MINILM` 覆盖 `spring.ai.vectorstore.pgvector.dimensions` 与 `spring.ai.ollama.embedding.options.model`；`application.yml` 中写的 `dimensions` 与模型名只是本地手跑的默认值，与实际测试值不同。
- `PgVectorTestContainer` 注入的是 `spring.datasource.dynamic.datasource.postgres.*` 键，而测试 `application.yml` 使用的是 `spring.datasource.url` 等标准键；测试能连上是因为容器绑定的固定端口 `25433` 恰与 yml 中的 url 一致。改动端口或 yml 时需注意两边同步。
- `remove-existing-vector-store-table` 在测试配置中为开启状态，会删除已有向量表，生产环境不要照抄。
- 本模块包名为 `io.kudos.ability.data.vdb.pgvector`，与同级 milvus 模块的 `io.kudos.ai.ability.data.vdb.milvus` 不一致。
