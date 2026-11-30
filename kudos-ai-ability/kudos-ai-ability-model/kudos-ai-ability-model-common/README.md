# kudos-ai-ability-model-common

AI 模型描述的公共接口。

## 职责

定义 text / image / audio 各模型模块共用的模型元数据接口（模型名、参数量、上下文大小、体积、提供商、embedding 维度）。

不负责：模型调用、客户端装配、具体模型枚举（这些在 `-text`、`-image`、`-audio` 模块或 Spring AI 中）。本模块没有自动配置类，也没有资源文件，只有两个接口。

## 主要内容

| 类型 | 说明 |
|---|---|
| [`IAIModel`](src/io/kudos/ai/ability/model/common/support/enums/ienum/IAIModel.kt) | 模型枚举的基础接口：`modelName`、`parameters`（单位 B）、`contextSize`（token 数，单位 K）、`size`（体积，单位 GB）、`provider` |
| [`IEmbeddingModel`](src/io/kudos/ai/ability/model/common/support/enums/ienum/IEmbeddingModel.kt) | 继承 `IAIModel`，增加 `dimension`（向量维度） |

## 依赖与使用方

依赖（均为 `api`）：

- `io.kudos:kudos-context`（版本由 `io.kudos:kudos-dependencies` BOM 管理）
- `org.springframework.ai:spring-ai-model`（版本由 `spring-ai-bom` 管理）

本模块源码目前不引用上述两个依赖的任何类型，它们以 `api` 方式传递给下游模块（下游的自动配置类用到 `kudos-context` 的 `IComponentInitializer`）。

使用方（`api` 依赖）：

- `kudos-ai-ability-model-text`
- `kudos-ai-ability-model-image`
- `kudos-ai-ability-model-audio`

## 使用方式

一般不直接引入，通过 `-text` / `-image` / `-audio` 模块传递获得。新增模型枚举时实现 `IAIModel`（对话、语音等）或 `IEmbeddingModel`（向量嵌入）。

本模块没有设定键，也没有测试源码（无 `test-src/`）。编译检查：

```bash
./gradlew :kudos-ai-ability:kudos-ai-ability-model:kudos-ai-ability-model-common:build
```

## 注意事项

- 接口位于包 `...support.enums.ienum`（单数），而 `-text` / `-image` / `-audio` 模块的同类接口位于 `...support.enums.ienums`（复数），引用时注意包名。
- 各字段的单位只在 KDoc 中约定（B / K / GB），实现方须自行遵守，接口不做校验。
