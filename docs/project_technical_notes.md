# AIFriends 项目技术梳理

## 1. 文档目的

这份文档基于当前仓库中的真实代码实现，整理项目的：

* 项目框架与技术栈

* 核心数据模型

* 前后端工作流

* Agent、记忆、RAG、语音与音色链路

* 关键常量与实现限制

## 2. 项目概览

AIFriends 是一个角色陪伴型 AI 应用，整体上是一个前后端分离系统：

* 前端：`Vue 3 + Vite + Pinia + Vue Router + TailwindCSS + DaisyUI`

* 后端：`Django + Django REST Framework + SimpleJWT`

* AI 编排：`LangChain + LangGraph`

* 检索：``

* 数据存储：`SQLite`

* 语音链路：浏览器 VAD + 后端 ASR/TTS 外部服务



## 3. 总体架构

```mermaid
flowchart LR
    A["Vue3 SPA"] --> B["REST / SSE"]
    B --> C["Django + DRF"]
    C --> D["SQLite"]
    C --> E["ChatGraph"]
    E --> F["OpenAI-compatible LLM"]
    E --> G["Tools: get_time / search_knowledge_base"]
    G --> H["LanceDB"]
    A --> I["Mic VAD + PCM"]
    I --> C
    C --> J["外部 ASR / TTS WebSocket 服务"]
    C --> K["MemoryGraph"]
    K --> F
```

## 4. 技术栈

| 层         | 技术                              | 作用                           |
| --------- | ------------------------------- | ---------------------------- |
| 前端框架      | Vue 3                           | 单页应用                         |
| 构建工具      | Vite                            | 本地开发与打包                      |
| 状态管理      | Pinia                           | 用户登录态、用户信息                   |
| 路由        | Vue Router                      | 页面导航                         |
| UI        | TailwindCSS 4 + DaisyUI         | 页面样式与组件                      |
| 图片裁剪      | Croppie                         | 头像和背景图裁剪                     |
| 流式请求      | `@microsoft/fetch-event-source` | SSE 消费                       |
| 语音检测      | `@ricky0123/vad-web`            | 浏览器端语音活动检测                   |
| 后端框架      | Django 6                        | Web 服务与 ORM                  |
| API       | Django REST Framework           | REST 接口                      |
| 鉴权        | SimpleJWT                       | Access Token + Refresh Token |
| LLM 编排    | LangGraph                       | 对话图与记忆图                      |
| LLM SDK   | langchain-openai                | OpenAI 兼容接口接入                |
| 向量库       | LanceDB                         | 知识库检索                        |
| Embedding | `text-embedding-v4`             | 知识片段向量化                      |
| 数据库       | SQLite                          | 用户、角色、消息、提示词等业务数据            |



## 7. 页面与业务流程

### 7.1 登录与鉴权

前端登录成功后：

* `access token` 保存在 Pinia 内存中

* `refresh_token` 通过 HttpOnly Cookie 保存

请求流程：

1. 前端通过 `axios` 拦截器自动携带 `Authorization: Bearer <access token>`

2. 如果接口返回 401，则调用 `/api/user/account/refresh_token/`

3. 刷新成功后重放原请求

4. 刷新失败则清空前端登录态

这是一个典型的“内存 access token + cookie refresh token”方案。

### 7.2 首页与角色浏览

首页 `/` 用于展示公开角色：

* 支持关键字搜索

* 支持懒加载

* 后端分页方式是 `items_count` 偏移

### 7.3 创建角色

创建角色时，前端会完成：

* 头像裁剪

* 聊天背景图裁剪

* 音色选择

* 角色名输入

* 角色简介输入

然后以 `FormData` 上传后端。

### 7.4 会话建立

点击角色卡片不会直接进入聊天，而是先调用：

* `/api/friend/get_or_create/`

如果当前用户和该角色已经有 `Friend` 记录，则复用； 否则新建一个 `Friend` 记录，之后聊天都绑定到这个 `Friend` 上。

## 8. 聊天主链路

### 8.1 Prompt 组装方式

聊天前，后端会依次拼装：

1. 系统提示词

2. 角色设定（`character.profile`）

3. 长期记忆（`friend.memory`）

4. 最近 10 条历史消息

5. 当前用户输入

### 8.2 短期记忆

当前实现里，短期上下文是**硬编码**的最近 `10` 条 `Message`：

* 聊天时：取最近 `10` 条

* 记忆更新时：也取最近 `10` 条

这里的 `10` 指的是 10 条 `Message` 记录，而不是 10 个单独气泡。

因为每条 `Message` 会展开成：

* 1 条 `HumanMessage`

* 1 条 `AIMessage`

所以拼装成模型输入时，历史部分最多约等价于 20 条聊天消息。

### 8.3 流式回复

聊天接口不是普通 JSON，而是 SSE：

1. 前端发起 `/api/friend/message/chat/`

2. 后端创建 `ChatGraph`

3. LLM 流式生成文本

4. 后端一边把文本增量写入 SSE

5. 一边把文本增量喂给 TTS 服务

6. TTS 返回音频二进制流

7. 后端把音频转 Base64 后继续通过 SSE 推回前端

前端收到后：

* `content` 增量追加到最后一条 AI 消息

* `audio` 增量喂给浏览器端 `MediaSource + SourceBuffer`

因此项目实现的是“文本流 + 音频流”的混合实时输出。

## 9. ChatGraph 设计

### 9.1 当前工具

`ChatGraph` 里只有 个工具：

* ``

### 9.2 工作机制

1. 模型先基于上下文生成回复

2. 如果回复中带有 `tool_calls`

3. LangGraph 进入工具节点执行工具

4. 工具结果再返回给模型继续生成



## 10. 长期记忆设计

### 10.1 存储位置

长期记忆存放在：

* `Friend.memory`

### 10.2 更新方式

每次聊天结束后，后端都会：

1. 先把本轮消息落库

2. 调用 `update_memory(friend)`

3. 构造“旧长期记忆 + 最近 10 条对话”

4. 交给 `MemoryGraph`

5. 用模型返回的新摘要覆盖旧的 `friend.memory`

### 10.3 MemoryGraph 特点

`MemoryGraph` 比 `ChatGraph` 更简单：

* 没有工具调用

* 没有多分支

* 本质上就是一次单轮 `llm.invoke()`

它承担的是“摘要型长期记忆更新”，而不是复杂记忆检索。

## 11. RAG 与向量数据库

### 11.1 文档切块

知识库写入逻辑在 `insert_documents.py` 中：

* 数据源：`./web/documents/data.txt`

* 切块器：`RecursiveCharacterTextSplitter`

* `chunk_size=500`

* `chunk_overlap=50`

这里的 `500` 和 `50` 都是硬编码的经验值，不是动态调参结果。

### 11.2 为什么是 500

当前仓库里没有参数选择说明或实验记录，因此更合理的理解是：

* `500` 是一个折中值

* 希望单块不要太短，避免语义碎片化

* 也不要太长，避免单块检索后噪声过大

由于这里没有显式指定 `length_function`，按 LangChain 官方文档，它的 chunk size 语义是**按字符长度**计量，而不是按 token 计量。

参考官方文档：

* [LangChain RecursiveCharacterTextSplitter](https://docs.langchain.com/oss/python/integrations/splitters/recursive_text_splitter)

### 11.3 Embedding 与索引

Embedding 配置：

* 模型：`text-embedding-v4`

* 维度：`1024`

向量库存储位置：

* `./web/documents/lancedb_storage`

向量表名：

* `my_knowledge_base`

### 11.4 检索方式

工具 `search_knowledge_base(query)` 的行为：

1. 打开 LanceDB

2. 用 embedding 把 query 向量化

3. 做相似度检索

4. 取 `k=3`

5. 把三个片段拼接回上下文，继续交给模型生成

### 11.5 当前仓库状态

虽然代码支持知识库检索，但当前这份仓库中：

* `backend/web/documents/data.txt` 不存在

* `backend/web/documents/lancedb_storage/` 不存在

并且它们都被 `.gitignore` 忽略了。

所以对当前工作区来说：

* 向量数据库**设计上**应该存储知识库文本切块

* 但当前仓库里**并没有可直接查看的实际索引内容**

## 12. 模型上下文窗口

聊天模型当前写死为：

* `deepseek-v3.2`

根据 DeepSeek 官方模型卡，`DeepSeek V3.2` 的上下文长度为：

* `128K`

参考：

* [DeepSeek V3.2 Model Card](https://fe-static.deepseek.com/chat/transparency/deepseek-v3.2-model-card-0414-EN.pdf)

注意：

* 这是模型官方能力上限

* 当前项目代码本身**没有**做 token 预算控制

* 也没有按 token 数动态裁剪聊天历史、RAG 结果或长期记忆

因此当前实现更像“固定规则拼接上下文”，而不是“按上下文窗口最优分配”的工程化版本。

## 13. 语音输入与语音输出

### 13.1 语音输入

前端语音输入链路：

1. 浏览器用 `@ricky0123/vad-web` 检测说话开始/结束

2. 语音结束后将音频转为 PCM 16-bit

3. 以 `FormData` 上传到后端

4. 后端通过 WebSocket 调外部 ASR 服务

5. 返回文本

6. 前端再把识别结果当作普通消息发送

所以前端并不是实时逐字 ASR，而是：

* 浏览器端先做 VAD 断句

* 然后上传整段 PCM

* 后端再做 ASR

### 13.2 语音输出

后端收到 LLM 的文本增量后，会实时送入外部 TTS 服务：

* `task`: `tts`

* `function`: `SpeechSynthesizer`

* `model`: `cosyvoice-v3-flash`

TTS 返回的是音频流，后端把音频片段转 Base64 推给前端。

## 14. 音色克隆 / 参考音色机制

### 14.1 当前真实机制

项目里“模仿上传音频的音色”不是本地训练，而是调用外部 `voice-enrollment` 服务。

后端 helper 已经预留了三类操作：

* `create_voice`

* `delete_voice`

* `list_voice`

其中 `create_voice(voice_url, prefix)` 会向外部服务发送：

* `model: "voice-enrollment"`

* `action: "create_voice"`

* `target_model: "cosyvoice-v3-flash"`

* `url: voice_url`

* `prefix: prefix`

即：

* 不是直接上传音频二进制到当前 Django 服务中做训练

* 而是把“参考音频 URL”交给外部语音平台

* 平台返回一个 `voice_id`

### 14.2 运行时如何使用该音色

角色实体只保存：

* `voice` 外键

`Voice` 里保存：

* `name`

* `voice_id`

聊天时，后端把：

* `friend.character.voice.voice_id`

传给 TTS 服务的 `parameters.voice`，这样生成出来的音频就使用了该音色。

### 14.3 当前仓库的落地程度

当前仓库里：

* 后端已经有自定义音色 helper

* 角色也支持关联 `Voice`

* 但前端创建角色页目前只是“从已有音色下拉选择”

* 没有“上传参考音频 -> 注册音色 -> 写入 `Voice` 表 -> 前端可选”的完整产品链路

因此“音色克隆”属于**部分实现、未完全接线**。

## 15. 当前实现中的硬编码常量

下面这些值在代码中是硬编码的：

* 最近历史消息：`10`

* 记忆摘要使用的历史消息：`10`

* RAG chunk size：`500`

* RAG chunk overlap：`50`

* RAG top-k：`3`

* 保存的 `user_message` 长度：`500`

* 保存的 `output` 长度：`500`

* 保存的 `input` 长度：`10000`

* TTS 采样率：`22050`

* TTS 语速：`1.25`

这些参数目前都没有配置化，也没有看到配套实验记录。



## 18. 一句话总结

当前仓库中的 AIFriends，本质上是一个 `Vue + Django + LangGraph` 驱动的角色陪伴应用：它通过 `ChatGraph` 完成轻量工具调用式对话，通过 `MemoryGraph` 做长期记忆摘要，通过 LanceDB 预留 RAG 能力，并通过外部 ASR/TTS/voice-enrollment 服务打通了语音交互与音色复用能力
