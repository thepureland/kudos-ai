# kudos-ai-ability-agent-embabel

## 职责

基于 Embabel Agent 框架的 Agent 能力接入：以 `api` 方式传递 `embabel-agent-starter`，并在测试中示范如何编写 Agent 以及如何用 Embabel 的测试工具做单元测试。

不负责：kudos 自有的 Agent 抽象、LLM 提供方配置、Agent 的自动装配；本模块目前没有任何主源码。

## 主要内容

本模块**没有 `src` 主源码与资源**，也没有 `IComponentInitializer` 实现或 `META-INF` 注册文件；内容全部在测试目录：

| 路径 | 角色 |
|---|---|
| `test-src/io/kudos/ai/ability/agent/embabel/WriteAndReviewAgent.kt` | 示例 Agent（`@Agent` 名为 `write-and-review-agent`）：`craftStory` 根据 `UserInput` 写故事，`reviewStory`（`@AchievesGoal`）审稿并生成评论；同文件定义 `Story`、`ReviewedStory` |
| `test-src/io/kudos/ai/ability/agent/embabel/WriteAndReviewAgentTest.kt` | 用 `FakeOperationContext` + `FakePromptRunner` 模拟 LLM 响应，验证 prompt 内容、temperature 与 LLM 调用次数和顺序 |

## 依赖与使用方

依赖：

- `api(libs.ai.agent.starter.embabel)`（`com.embabel.agent:embabel-agent-starter`）

测试依赖：`libs.kotlin.test.junit5`、`libs.ai.agent.test.embabel`（`com.embabel.agent:embabel-agent-test`）。

本模块不依赖 kudos 的任何模块。使用方：kudos-ai、kudos、kudos-console-ui 中目前都没有模块依赖本模块。

## 使用方式

引入：

```kotlin
implementation(project(":kudos-ai-ability:kudos-ai-ability-agent:kudos-ai-ability-agent-embabel"))
```

本模块没有自定义设定键；Embabel 与 LLM 相关配置沿用 Embabel starter 自身的设定。编写 Agent 与单元测试的写法参考 `WriteAndReviewAgent` 与 `WriteAndReviewAgentTest`。

运行本模块测试：

```bash
./gradlew :kudos-ai-ability:kudos-ai-ability-agent:kudos-ai-ability-agent-embabel:test
```

## 注意事项

- 测试是纯单元测试：不启动 Spring 上下文，不调用真实 LLM（响应全部由 `expectResponse()` 模拟），不需要 Docker 或外部服务。
- 示例 Agent 只放在 `test-src`，不会打进本模块的产物；引入本模块实际得到的只有 `embabel-agent-starter` 依赖。
- `WriteAndReviewAgent.craftStory` 的 temperature 为 `0.2`，代码注释写“偏保守，做分类”，测试方法名却写 “use creative temperature”，两者说法不一致；以代码与断言（`0.2`）为准。
