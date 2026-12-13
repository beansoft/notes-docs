# AI 笔记检索

如何让 AI 助手根据你的笔记回答问题。英文版见 `../NOTES_RAG_GUIDE.md`，两份需同步更新。设计与实现说明见 `NOTES_RAG_PLAN_zh.md`；OpenAI 兼容向量化服务（LM Studio 等）的方案见 `NOTES_RAG_OPENAI_COMPAT_zh.md`。

## 1. 功能说明

插件向 IDE 的 MCP server 增加两个工具：

- `semantic_search_notes`：按关键词和语义，找出笔记中与问题相关的片段。
- `reindex_notes`：把检索索引更新到最新，并报告索引状态。

MCP 客户端（Claude Code、JetBrains AI Assistant、Cursor 等）调用检索工具，再根据返回的片段写出答案，并以笔记标题作为出处。**插件只负责检索，答案由 AI 客户端自己的模型生成。** 插件内不运行任何大模型，也不保存 API key。

有两类数据会离开插件，去向由你决定：

- **笔记文本发给向量化服务**（Ollama，或 LM Studio 这类 OpenAI 兼容服务）计算向量。使用默认的本机地址时，文本不出本机。
- **检索返回的片段交给 AI 客户端**，客户端会像处理其他上下文一样把它发给自己的模型服务商。

## 2. 前提条件

| 需要 | 说明 |
|---|---|
| 装有本插件的 JetBrains IDE 2026.3 | |
| IDE 自带的 **MCP Server** 插件，并已启用 | 没有它，这些工具不存在。其他笔记工具（`search_code_notes_title`、`create_code_note` 等）同样依赖它。 |
| 一个向量化服务和一个 embedding 模型：[Ollama](https://ollama.com)，或 [LM Studio](https://lmstudio.ai) 这类提供 OpenAI 向量化 API 的服务 | 可选；没有时只能按关键词检索。默认模型 `bge-m3`。 |
| 一个 MCP 客户端 | 下文以 Claude Code 为例。 |

两种存储引擎（SQLite 与 Git / Markdown）都支持：索引通过插件的存储层读取笔记，不直接读文件。

## 3. 准备向量化服务

需要一个把文本变成向量的服务：Ollama（3.1），或 LM Studio 这类提供 OpenAI 向量化 API 的服务（3.2）。插件用哪一个，在设置里选择（第 4 节）。

### 3.1 Ollama

1. 安装 Ollama：从 <https://ollama.com/download> 下载，或者
   - macOS：`brew install ollama`
   - Linux：`curl -fsSL https://ollama.com/install.sh | sh`
2. 启动：打开 Ollama 应用，或运行 `ollama serve`。服务地址为 `http://localhost:11434`。
3. 拉取 embedding 模型（约 1.2 GB）：

   ```bash
   ollama pull bge-m3
   ```

4. 检查：

   ```bash
   ollama list                       # 列表里应有 bge-m3
   curl http://localhost:11434/api/embed -d '{"model": "bge-m3", "input": "你好"}'
   ```

   第二条命令输出一个 JSON 对象，其中 `embeddings` 数组里有一个 1024 维的向量。

默认用 `bge-m3`，是因为它对中文、日文、韩文以及多语言混排的笔记效果好。`qwen3-embedding:0.6b` 是更小的多语言备选。`nomic-embed-text` 这类以英文为主的模型也能用，但检索中文不够可靠。

### 3.2 LM Studio 或其他 OpenAI 兼容服务

任何提供 OpenAI 向量化 API（`GET /v1/models`、`POST /v1/embeddings`）并且不需要 API key 的服务都可以用。以 [LM Studio](https://lmstudio.ai) 为例：

1. 在 LM Studio 里下载一个 embedding 模型，例如 `bge-m3` 的 GGUF 版本。
2. 启动 LM Studio 的本地服务（在应用里启动，或执行 `lms server start`）。服务地址为 `http://localhost:1234`。
3. 查出服务给这个模型起的名字：

   ```bash
   curl http://localhost:1234/v1/models
   ```

   返回的是所有已下载的模型，包括对话模型。我们试的时候 bge-m3 的名字是 `text-embedding-bge-m3`。请原样使用列表里的 `id`。

4. 检查：

   ```bash
   curl http://localhost:1234/v1/embeddings -H 'Content-Type: application/json' \
        -d '{"model": "text-embedding-bge-m3", "input": "你好"}'
   ```

   返回的 `data[0].embedding` 里有一个向量（bge-m3 是 1024 维），`model` 字段应当就是你请求的名字。

与 Ollama 不同的地方：

- **LM Studio 不会拒绝它不认识的模型名。** 它会用当前已加载的任意 embedding 模型作答。因此插件只使用服务列出的模型，并拒绝 `model` 字段是另一个模型的应答（"Asked for model ... but model ... answered"）。模型名请从第 3 步的列表里取。
- **模型在第一次请求时才加载**，需要几秒；空闲一段时间后会被卸载（默认 60 分钟）。
- **列表里也有对话模型**，插件分不出这两类。请选 embedding 模型。
- **这里同样建议用多语言模型。** 我们试的时候，用 `text-embedding-nomic-embed-text-v1.5` 提中文问题，对应的中文笔记没有排在无关笔记前面。

其他服务：Ollama 的 `/v1` 端点同样可用（`http://localhost:11434/v1`，模型 `bge-m3`）。llama.cpp 和 vLLM 提供同一套 API，但没有试过。

## 4. 配置插件

打开 **设置 → 工具 → 代码笔记 → AI 笔记检索**（英文界面：**Settings → Tools → Code Notes → AI Note Search**）。

页面分为两组。

**AI 搜索**

| 控件 | 含义 |
|---|---|
| **启用 AI 笔记检索** | 默认勾选。取消勾选后：不再索引笔记，不向向量化服务发送任何内容，两个 MCP 工具都回答检索已关闭。磁盘上的索引保留，重新启用后继续使用。 |
| **打开项目时构建索引** | 默认不勾选：索引在首次使用时才建（见第 8 节）。勾选后：每次打开项目都在后台把索引更新到最新。检索关闭期间置灰。 |
| **重建索引** | 丢弃当前项目所用笔记的索引，把每条笔记重新 embedding。很少需要。检索关闭期间置灰；页面上有未应用的修改时，会提示先应用。 |

笔记工具窗口的工具栏上也有同样的重建：**重建 AI 搜索索引**按钮，在最后一个，“帮助”之后。它按已应用的设置工作，用通知报告结果。重建进行中以及检索关闭期间置灰；它的提示里有一个打开本设置页的链接。

**向量化服务**

| 项 | 含义 |
|---|---|
| **服务类型** | **Ollama**（默认）或 **OpenAI 兼容（LM Studio 等）**。每种类型有自己的地址和模型，所以切到另一种再切回来不会丢设置。更换类型会重建索引，和更换模型一样。 |
| **地址** | Ollama：服务地址，默认 `http://localhost:11434`。OpenAI 兼容：填到 `/v1` 为止（含 `/v1`），默认 `http://localhost:1234/v1`；不带路径的地址会自动补上 `/v1`。填的不是本机地址时，页面会警告：笔记文本将被发送到那台机器。 |
| **向量模型** | Ollama 默认 `bge-m3`，OpenAI 兼容类型默认 `text-embedding-bge-m3`，后者必须是服务列出的名字。换模型会重建索引，因为不同模型的向量无法相互比较。 |
| **测试连接** | 用输入框里当前的值向服务请求一次 embedding（不必先应用）。 |

**测试连接** 的几种结果：

| 结果 | 处理 |
|---|---|
| 连接成功，模型返回 1024 维向量 | 无需处理，可以使用。 |
| Ollama 有应答，但模型尚未拉取 | 服务类型为 Ollama。执行提示里的 `ollama pull` 命令。 |
| 服务有应答，但没有列出该模型；并给出它列出的模型 | 服务类型为 OpenAI 兼容。改填列表里的某个名字，或在服务里下载该模型。 |
| 服务有应答，但没有列出任何模型 | 服务类型为 OpenAI 兼容。先在服务里下载一个 embedding 模型。 |
| 模型已在列表中，但向量化请求失败 | 该模型不是 embedding 模型、服务加载失败，或作答的是另一个模型；查看服务的日志。 |
| 无法连接向量化服务 | 启动服务，或更正地址。说明里出现 "is this an OpenAI-compatible server?" 时，表示那个地址有应答，但返回的不是模型列表：路径不对（少了 `/v1` 或多写了一次），或服务类型与服务不符。 |

应用设置。已经打开的索引会立即按新设置重开，无需重启 IDE。

应用两个开关时发生的事：

- 取消勾选 **启用 AI 笔记检索**：已打开的索引立即关闭。正在进行的索引在当前这条笔记之后停下；从本页发起的重建会显示“AI 笔记检索已关闭。”
- 重新勾选 **启用 AI 笔记检索**：之前用过的索引被重新打开，并把全部笔记与它比对一遍，关闭期间的改动因此被补上。没有变化的笔记不会重新 embedding。
- 勾选 **打开项目时构建索引**：当前已经打开的每个项目的索引也会立即更新，不必等到下次打开。

## 5. 连接 Claude Code

这些工具属于 IDE 自己的 MCP server，不需要另装一个 server。

1. 在 IDE 中打开 **设置 → 工具 → MCP Server**，启用 server。该页面显示 server 的地址，并可为已知的客户端自动写入配置。
2. 手工配置 Claude Code 时，把 server 加到项目根目录的 `.mcp.json`。端口以 MCP Server 设置页显示的为准，下面的 `64342` 只是示例：

   ```json
   {
     "mcpServers": {
       "idea": {
         "type": "http",
         "url": "http://127.0.0.1:64342/stream"
       }
     }
   }
   ```

3. 在项目目录启动 Claude Code，执行 `/mcp`。server 应为已连接，工具列表里应有 `semantic_search_notes` 和 `reindex_notes`。在 Claude Code 中，完整名称是 `mcp__<server 名>__semantic_search_notes` 和 `mcp__<server 名>__reindex_notes`。

IDE 必须在运行，并且打开了该项目：MCP server 运行在 IDE 进程内。

**检索的是哪些笔记：** 调用所针对的项目的笔记。项目启用了项目级笔记就检索项目级笔记，否则检索应用级笔记。两者各有一份索引。

## 6. 提问

用自然语言提问，并说明答案在笔记里：

```text
在我的笔记里查一下：Git pull 之后界面卡死的问题是怎么修的？请列出用到的笔记。
```

```text
在我的笔记里查一下数据库迁移的步骤，并给出出处。
```

```text
What do my notes say about this class? Use semantic_search_notes.
```

中英文可以混用：只要 embedding 可用，用一种语言提问也能找到用另一种语言写的笔记。

想让 Claude Code 不用每次提醒就去查笔记，可以在项目的 `CLAUDE.md` 里加一行：

```markdown
问题可能在我的笔记里有答案时，先调用 `semantic_search_notes`，并在回答中注明用到的笔记标题。
```

其他常用请求：

```text
执行 reindex_notes，告诉我笔记索引的状态。
```

```text
重建笔记索引（reindex_notes，force = true），最多等 5 分钟。
```

## 7. 读懂结果

`semantic_search_notes(query, limit = 8)`，`limit` 最大 50。返回：

| 字段 | 含义 |
|---|---|
| `items` | 片段列表，最相关的在前。 |
| `semantic` | `false`：查询没能得到 embedding，本次只用了关键词。 |
| `indexReady` | `false`：索引还在构建，或上次更新失败、被停止。已找到的片段照常返回。 |
| `message` | 上面两个标志之一为 `false` 时的原因。 |

每个片段：

| 字段 | 含义 |
|---|---|
| `noteId`、`title` | 片段所属的笔记。 |
| `breadcrumb` | 片段上方的各级标题（`标题 > 一级标题 > 二级标题`）。 |
| `text` | 片段正文。 |
| `matchedBy` | `keyword`（关键词）、`semantic`（语义）或 `both`（两者）。 |
| `score` | 排名分数，只有先后顺序有意义。 |
| `type`、`url`、`line` | 钉在代码上的笔记：文件类型、文件和行号。 |
| `chunkIndex`、`modified`、`parentId` | 片段在笔记中的序号、最后修改时间、所在文件夹。 |

需要知道的三点：

- **结果是片段，不是整条笔记。** 长笔记按标题切分，同一条笔记可能出现多个片段。
- **列表总会被填满到 `limit`。** 向量检索对任何问题都返回最近邻，所以排在后面的片段可能与问题无关。列表靠后且 `matchedBy = semantic` 的片段，证据力很弱。
- **回收站里的笔记不会出现在结果中。**

`reindex_notes(force = false, wait_seconds = 30)`，`wait_seconds` 取 0 到 300。`force = false` 把全部笔记与索引比对，只处理有变化的；`force = true` 全部重新 embedding。结果说明更新是否在等待时间内完成（`completed`），新索引、删除、未变的笔记各有多少，多少条没有向量（`withoutVectors`），以及所用的模型（`embeddingProvider`，例如 `ollama:bge-m3` 或 `openai:text-embedding-bge-m3`）。超时后更新在后台继续。

## 8. 索引如何保持最新

- **默认在首次使用时才建索引**，不是在打开项目时：第一次调用这两个工具之一，在设置页点 **重建索引**，或在笔记工具窗口的工具栏上点 **重建 AI 搜索索引**。在此之前插件既不建索引，也不访问向量化服务。
- **也可以在打开项目时建**：在设置里勾选 **打开项目时构建索引** 后，每次打开项目都会在后台把全部笔记与索引比对一遍。只有新增和改过的笔记需要 embedding，所以首次构建之后这一步很快。
- **第一次检索最多等 20 秒**，等首次构建完成。笔记很多时这段时间不够，此时结果带 `indexReady = false`，以及类似 "still being built (40 of 300 notes indexed)" 的说明。稍后再问一次，或调用 `reindex_notes` 并给一个更长的 `wait_seconds`。
- **进度**：需要索引的笔记达到 10 条及以上时，状态栏显示进度（“正在为 AI 检索索引笔记”，*n* / *m*）。点那里的停止按钮，索引会在两条笔记之间停下。已建好的部分保留并可检索，其余部分在下一次笔记变更或下一次检索之后继续。停止只是暂停，不是关闭该功能的开关；关闭的开关是设置里的 **启用 AI 笔记检索**。
- **检索关闭期间** 不索引任何内容，也不记录笔记的变更。重新启用时，会把全部笔记与索引比对一遍。
- **编辑自动跟进**：在 IDE 中新建、修改、移入回收站或删除笔记约 2 秒后，只重新索引这一条。笔记的 Git 刷新（pull、切换分支）以及存储设置的变更，会把全部笔记与索引比对一遍。
- **插件没看到的改动**（数据库或笔记文件被外部修改）由 `reindex_notes` 发现。
- **建索引时向量化服务不可用**：笔记只进关键词索引。服务恢复后，下一次更新会补上缺失的向量；一次检索就能触发。
- **存放位置**：`<IDE system 目录>/notes-rag/`。索引是派生数据：在 IDE 关闭时删除该目录不会丢任何东西，下次使用时重新构建。

## 9. 常见问题

| 现象 | 原因与处理 |
|---|---|
| 客户端的工具列表里没有这两个工具 | MCP Server 插件未启用、IDE 没在运行，或客户端配置里的端口不对。在 Claude Code 里用 `/mcp` 检查。 |
| 工具报错 "AI note search is turned off" | 设置里的 **启用 AI 笔记检索** 没有勾选。勾选并应用。在此之前可以用 `search_code_notes_title` 按标题或正文中的子串查笔记。 |
| `semantic = false` | 向量化服务没启动、地址或服务类型不对，或服务没有这个模型（Ollama：未拉取；OpenAI 兼容：列表里没有这个名字）。用 **测试连接** 检查。一次查询失败后，插件 30 秒内不再请求该服务。 |
| `indexReady = false`，"still being built" | 首次构建正在进行。等一会儿，或带 `wait_seconds` 调用 `reindex_notes`。 |
| `indexReady = false`，"indexing was cancelled" | 有人在状态栏点了停止。报告这一情况的那次检索已经重新启动了索引。 |
| `withoutVectors` 大于 0 | 这些笔记是在向量化服务不可用或没有该模型时索引的。启动服务，用 **测试连接** 检查，然后执行 `reindex_notes`。 |
| 刚改过的笔记查不到 | 等 2 秒；如果是在 IDE 之外改的，执行 `reindex_notes`。 |
| 换模型或服务类型后结果不对 | 这样的更换之后索引会重建，等它完成（`reindex_notes`）。 |
| 以上都不管用 | 在设置页点 **重建索引**，在笔记工具栏上点 **重建 AI 搜索索引**，或调用 `reindex_notes` 并设 `force = true`。 |

## 10. GIT 存储引擎用户的替代方案：外部 vault MCP server

存储引擎为 **Git / Markdown（项目仓库）** 时（仅项目级笔记可用；**设置 → 工具 → 代码笔记 → 代码笔记(项目)** 的 **存储引擎** 一节），笔记就是普通的 Markdown 文件，所以为 Markdown / Obsidian vault 设计的独立 MCP server 也能索引它们。适用场景：想在 **IDE 没有运行** 时查询笔记，或需要内置检索没有的能力（重排序模型、不依赖单独向量化服务的 embedding）。

SQLite 引擎无法使用这种方案：没有可供索引的文件。

| 项目 | 简介 |
|---|---|
| [cxrobx/vault-mcp](https://github.com/cxrobx/vault-mcp) | Python。对一个 `.md` 目录做 Ollama embedding 加 SQLite FTS5 关键词检索。 |
| [owrede/vault-memory](https://github.com/owrede/vault-memory) | npm 包。混合检索（向量 + BM25，可选重排序），跟随编辑；embedding 用 Ollama 或纯 CPU 的 ONNX。 |
| [mpandudc/obsidian-hybrid-rag-mcp](https://github.com/mpandudc/obsidian-hybrid-rag-mcp) | Python。单进程内的 `bge-m3` 加重排序模型，按标题切块。 |
| [lstpsche/obsidian-mcp](https://github.com/lstpsche/obsidian-mcp) | Rust。对 vault 的读写访问，语义检索可用本地或 API embedding。 |

**以上项目都没有用本插件的笔记目录实测过。** 简介取自各项目自己的 README；安装请按各项目的说明进行。关于目录需要知道的是：

```text
<仓库路径>/<笔记子目录>/               默认子目录：notes
  ├── <uuid>.md                        一条笔记：YAML frontmatter + 正文
  ├── <文件夹名>/
  │     ├── .folder.yml                文件夹的 id 和名称
  │     └── <uuid>.md
  ├── .trash/<uuid>.md                 回收站里的笔记
  └── .iscratch/manifest.yml           引擎元数据
```

- **vault 指向 `<仓库路径>/<笔记子目录>`**，不要指向仓库根目录。**仓库路径** 和 **笔记子目录** 就在上面那个设置页里。启用“按 Git 分支存储笔记”时，笔记再深一层，在 `notes/<分支名>/` 下。
- **排除 `.trash/` 和 `.iscratch/`**，否则已删除的笔记会出现在答案里。
- **文件以 id 命名。** 笔记标题是 frontmatter 里的 `name:` 字段，所以按文件名引用出处的工具给出的是 `<uuid>.md`。
- **只读使用。** 不要让外部工具在这个目录里新建、重命名或改写文件：插件依赖自己的 frontmatter 和 `.folder.yml`。新建和修改笔记请通过插件（或它的 MCP 工具 `create_code_note`、`update_code_note_content`）。
- **笔记不全是英文时，选多语言 embedding 模型**（`bge-m3`）；这些工具有的默认用以英文为主的模型。

与内置检索的比较：

| | 内置 | 外部 vault server |
|---|---|---|
| 存储引擎 | SQLite 和 Git | 仅 Git |
| 需要 IDE 运行 | 是 | 否 |
| 配置 | 一个设置页 | 第二个 MCP server，有自己的索引和配置 |
| 了解笔记的标题、回收站、代码位置 | 是 | 只知道从文件里读到的内容 |

## 11. 已知限制

- **尚未用真实的 MCP 客户端试过。** 自动化测试覆盖到 IDE 的 MCP 工具对象为止，embedding 一路用真实的 Ollama 和 `bge-m3` 测过，OpenAI 兼容的一路用 LM Studio 加 `nomic-embed-text-v1.5`、以及 Ollama 的 `/v1` 端点加 `bge-m3` 测过；传输层以及 Claude Code 这样的客户端不在这些测试之内。状态栏进度同样是在没有真实状态栏的环境下测试的，设置页则是在没有设置对话框的情况下测试的：页面的实际外观没有在运行中的 IDE 里检查过。
- **GIT 存储引擎没有单独测过。** 两种引擎的笔记都经同一个存储层读入索引；用到真实存储的自动化测试用的是 SQLite。
- **没有按 id 取整条笔记的工具。** 片段不够用时，客户端拿不到笔记的其余部分。
- **没有分数阈值。** 见第 7 节：列表末尾的片段可能与问题无关。
- **内嵌编辑器里打开着的笔记不会重新加载**：`update_code_note_content` 改了它之后，编辑器仍显示旧内容。
- **向量化服务：Ollama，以及不需要 API key 的 OpenAI 兼容服务。** 需要 key 的托管服务用不了。OpenAI 兼容服务里只试过 LM Studio 和 Ollama；LM Studio 加 `bge-m3` 只手工试过（返回的向量与 Ollama 相同），没有经过插件。
