# kudos-ai-ability-data-vdb-common

## 职责

向量数据库能力的公共层：为 `kudos-ai-ability-data-vdb-pgvector`、`kudos-ai-ability-data-vdb-milvus` 等具体向量库实现统一传递 kudos 上下文与 Spring AI 的向量存储抽象。

不负责：任何具体向量库的连接、建表/建 collection、嵌入模型选择；这些由具体实现模块及其 Spring AI starter 负责。

## 主要内容

本模块目前**没有任何源码与资源**（只有 `build.gradle.kts`），是一个仅聚合依赖的空壳模块：

- 没有自定义的 SPI、接口或类；业务侧面向的统一抽象是 Spring AI 的 `org.springframework.ai.vectorstore.VectorStore`（来自 `spring-ai-vector-store`）。
- 没有 `IComponentInitializer` 实现，也没有 `META-INF` 注册文件。

公共抽象与各实现的对应关系：

| 抽象 | 实现模块 | 实现来源 |
|---|---|---|
| `VectorStore` | `kudos-ai-ability-data-vdb-pgvector` | `spring-ai-starter-vector-store-pgvector` 自动装配 |
| `VectorStore` | `kudos-ai-ability-data-vdb-milvus` | `spring-ai-starter-vector-store-milvus` 自动装配（`MilvusVectorStore`） |

## 依赖与使用方

依赖（均为 `api`，会传递给使用方）：

- `io.kudos:kudos-context`（`libs.kudos.context`）
- `org.springframework.ai:spring-ai-vector-store`（`libs.spring.ai.vector.store`）

使用方（kudos-ai 内）：

- `kudos-ai-ability-data-vdb-pgvector`
- `kudos-ai-ability-data-vdb-milvus`

`kudos` 与 `kudos-console-ui` 中没有引用本模块。

## 使用方式

业务侧通常不直接引入本模块，而是引入某个具体实现模块，由其传递本模块：

```kotlin
implementation(project(":kudos-ai-ability:kudos-ai-ability-data:kudos-ai-ability-data-vdb:kudos-ai-ability-data-vdb-pgvector"))
```

本模块没有设定键，也没有测试源码；如需确认编译：

```bash
./gradlew :kudos-ai-ability:kudos-ai-ability-data:kudos-ai-ability-data-vdb:kudos-ai-ability-data-vdb-common:build
```

## 注意事项

- 模块名带 `common`，但目前不含任何公共代码；向量库之间若要共享 kudos 自己的约定（例如统一的元数据字段、租户过滤），尚无落脚处，需要时再在本模块新增。
- 无测试，不需要 Docker 或外部服务。
