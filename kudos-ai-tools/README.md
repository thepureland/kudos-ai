# kudos-ai-tools

## 职责

开发期辅助工具，目前只有一个基于 Ollama 测试容器的控制台交互式聊天工具，用于在本地手动试用文本对话模型。

不负责：任何运行期能力；本模块不被其他模块依赖，也不应作为业务依赖引入。

## 主要内容

| 类 | 说明 |
|---|---|
| `io.kudos.ai.tools.model.chat.InteractiveAIChatTool` | `object`，`main` 入口。启动 `OllamaMiniTestContainer` 并拉取模型，用 Spring AI 的 `OllamaChatModel` 在控制台进行多轮对话，保留对话历史作为上下文 |

控制台命令：`quit` / `exit` / `q` 退出，`clear` 清空对话历史。

## 依赖与使用方

依赖（均为 `api`）：

- `io.kudos:kudos-context`
- [`kudos-ai-ability-model-text`](../kudos-ai-ability/kudos-ai-ability-model/kudos-ai-ability-model-text/README.md)（模型名来自 `TextChatModelEnum`）
- Spring AI：`spring-ai-model`、`spring-ai-client-chat`、`spring-ai-ollama`
- [`kudos-ai-test-container`](../kudos-ai-test/kudos-ai-test-container/README.md)（`OllamaMiniTestContainer`）

使用方：无。

## 使用方式

在 IDE 中运行 `InteractiveAIChatTool.main`。第一个程序参数为模型名，可省略：

- 省略时使用 `TextChatModelEnum.LLAMA_3_1_8B` 对应的模型名。
- 参数与 `TextChatModelEnum` 某项的 `modelName` 相同时使用该项，否则把参数原样当作 Ollama 模型名。

本模块没有测试。编译检查：

```bash
./gradlew :kudos-ai-tools:compileKotlin
```

## 注意事项

- 需要本机 Docker；首次运行要拉取 Ollama 镜像与模型，耗时取决于模型大小。模型缓存在 `~/.cache/ollama-tc`。
- Ollama 地址固定为 `http://127.0.0.1:<OllamaMiniTestContainer.port>`，该宿主机端口被占用时容器无法启动。
- 温度固定为 `0.7`，写在代码中，没有对应设置键。
- 本模块以 `api` 依赖测试容器模块，引入本模块会把 Testcontainers 带入编译与运行 classpath。
