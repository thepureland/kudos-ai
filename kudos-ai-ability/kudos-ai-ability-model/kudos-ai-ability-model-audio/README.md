# kudos-ai-ability-model-audio

语音模型（TTS 文本转语音、STT 语音转文本、音频向量嵌入）的模型与发音人枚举。

## 职责

以枚举登记 kudos-ai 使用的 TTS、STT 与音频 embedding 模型及其元数据，以及 TTS 模型可用的发音人（voice），供调用方按枚举选模型名、voice 与输出格式。

不负责：模型客户端的创建与调用。TTS / STT 通过 Spring AI 的 OpenAI 兼容接口调用（测试中指向 speaches 服务）；音频 embedding 目前没有生产代码实现，只有测试源码中的适配类。本模块的自动配置类目前是空壳，不声明任何 bean。

## 主要内容

| 类型 | 说明 |
|---|---|
| [`SpeechModelAutoConfiguration`](src/io/kudos/ai/ability/model/audio/init/SpeechModelAutoConfiguration.kt) | `@Configuration`，实现 `IComponentInitializer`，组件名 `kudos-ability-model-audio`；无 bean |
| [`ITTSModelEnum`](src/io/kudos/ai/ability/model/audio/support/enums/ienums/ITTSModelEnum.kt) | TTS 模型接口，继承 `IAIModel`；提供默认 / 中文 / 英文 voice、`findVoice`、`getAvailableVoices` |
| [`ISTTModelEnum`](src/io/kudos/ai/ability/model/audio/support/enums/ienums/ISTTModelEnum.kt) | STT 模型接口，继承 `IAIModel`；`maxSilenceMisrecognitionLength` 为静音音频允许的最大误识别字符数 |
| [`IVoiceEnum`](src/io/kudos/ai/ability/model/audio/support/enums/ienums/IVoiceEnum.kt) | 发音人接口（`voiceId`、`displayName`、`language`、`voiceType`、`gender`、`isDefault`），同文件定义 `VoiceType`、`VoiceGender` |
| [`TTSModelEnum`](src/io/kudos/ai/ability/model/audio/support/enums/impl/TTSModelEnum.kt) | TTS 模型：Kokoro-82M（含 `suronek` 中文版）、Piper `zh_CN-huayan`（medium / x_low） |
| [`STTModelEnum`](src/io/kudos/ai/ability/model/audio/support/enums/impl/STTModelEnum.kt) | STT 模型：`Systran/faster-whisper-*`（tiny / base / small / medium / large-v3） |
| [`AudioEmbeddingModelEnum`](src/io/kudos/ai/ability/model/audio/support/enums/impl/AudioEmbeddingModelEnum.kt) | 音频 embedding 模型：`WESPEAKER_VOXCELEB_RESNET34_LM`（256 维，说话人嵌入） |
| [`KokoroVoiceEnum`](src/io/kudos/ai/ability/model/audio/support/enums/impl/KokoroVoiceEnum.kt)、[`PiperVoiceEnum`](src/io/kudos/ai/ability/model/audio/support/enums/impl/PiperVoiceEnum.kt) | 对应 TTS 模型的 voice 列表与查找方法 |
| [`AudioModelTypeEnum`](src/io/kudos/ai/ability/model/audio/support/enums/impl/AudioModelTypeEnum.kt) | `TTS` / `STT` / `EMBEDDING` |
| [`AudioResponseFormatEnum`](src/io/kudos/ai/ability/model/audio/support/enums/impl/AudioResponseFormatEnum.kt) | 音频输出格式：mp3、opus、aac、flac、wav、pcm |

测试源码中的 [`SpeachesAudioEmbeddingModel`](test-src/io/kudos/ai/ability/model/audio/speaches/SpeachesAudioEmbeddingModel.kt) 与 [`SpeachesAudioEmbeddingOptions`](test-src/io/kudos/ai/ability/model/audio/speaches/SpeachesAudioEmbeddingOptions.kt) 是对 speaches `POST /v1/audio/speech/embedding` 的 Spring AI `EmbeddingModel` 适配，只在测试中使用，不随本模块发布。

本模块没有 `resources/`，也没有 `META-INF` 注册文件。

## 依赖与使用方

依赖：

- `api`：`kudos-ai-ability-model-common`（传递 `io.kudos:kudos-context`、`org.springframework.ai:spring-ai-model`）
- 仅测试：`kudos-ai-test:kudos-ai-test-container`、`org.springframework.ai:spring-ai-starter-model-ollama`、`org.springframework.ai:spring-ai-starter-model-openai`

使用方：kudos-ai 内目前没有其他模块依赖本模块。

## 使用方式

引入：

```kotlin
implementation(project(":kudos-ai-ability:kudos-ai-ability-model:kudos-ai-ability-model-audio"))
```

本模块自身不定义设定键；测试中用到的 Spring AI OpenAI 键（speaches 兼容 OpenAI API）：

- `spring.ai.openai.base-url`
- `spring.ai.openai.api-key`（speaches 默认不校验，测试填占位值）
- `spring.ai.openai.audio.speech.options.model`、`spring.ai.openai.audio.speech.options.response-format`

运行本模块测试：

```bash
./gradlew :kudos-ai-ability:kudos-ai-ability-model:kudos-ai-ability-model-audio:test
```

`TTSModelTest`、`STTModelTest`、`AudioEmbeddingModelTest` 均通过 `SpeachesTestContainer`（镜像 `ghcr.io/speaches-ai/speaches`，CPU 版，端口 28001）启动 speaches 并下载所需模型：TTS 用 `KOKORO_82M`、`PIPER_ZH_CN_HUAYAN_MEDIUM`；STT 用 `FASTER_WHISPER_TINY`、`FASTER_WHISPER_SMALL`；embedding 用 `WESPEAKER_VOXCELEB_RESNET34_LM`。测试资源含 `test-resources/audio/english_with_numbers.mp3`。

## 注意事项

- 测试需要 Docker（标注 `@EnabledIfDockerInstalled`，未安装 Docker 时跳过），首次运行需联网拉取镜像与模型；不需要真实的 OpenAI API key。
- `KOKORO_82M` 底层用 espeak 做音素化，不支持语言代码 `zh`，无法处理中文文本；中文用 `PIPER_ZH_CN_HUAYAN_MEDIUM`。`SURONEK_KOKORO_82M_V1_1_ZH_ONNX` 可能与 speaches 的 OpenAI voice 映射不兼容（详见枚举 KDoc）。
- 大型 STT 模型对静音音频更容易产生误识别，`maxSilenceMisrecognitionLength` 按模型大小给出容忍上限（10 / 30 / 50 字符）。
- `fedirz/segmentation_community_1` 在 speaches `0.9.0-rc.3` 下不被支持，已在 `AudioEmbeddingModelEnum` 中注释掉。
- 自动配置类位于包 `io.kudos.ai.ability.model.audio.init`，而 `kudos-context` 的 `ComponentInitializerSelector` 只扫描 `io.kudos.context` / `io.kudos.ability` / `io.kudos.ms`，本模块也没有 `META-INF` 注册文件，按当前代码它不会经 `@EnableKudos` 导入。该类目前不声明 bean，暂无实际影响。
- 组件名是 `kudos-ability-model-audio`，与模块名 `kudos-ai-ability-model-audio` 不一致；类名用 `Speech` 而模块名用 `audio`。
