# AI Note Search: User Guide

How to let an AI assistant answer questions from your notes. Chinese version: `cn/NOTES_RAG_GUIDE_zh.md` (keep both in sync). Design and implementation notes: `NOTES_RAG_PLAN.md`; for the OpenAI-compatible embedding server (LM Studio and others): `NOTES_RAG_OPENAI_COMPAT.md`.

## 1. What it does

The plugin adds two tools to the IDE's MCP server:

- `semantic_search_notes` finds the passages of your notes that match a question, by keywords and by meaning.
- `reindex_notes` brings the search index up to date and reports its state.

An MCP client (Claude Code, JetBrains AI Assistant, Cursor, ...) calls the search tool and writes the answer from the passages it gets back, with the note titles as sources. **The plugin only retrieves; the model of your AI client writes the answer.** No model runs inside the plugin and no API key is stored in it.

Two things leave the plugin, and you decide where they go:

- **Note text goes to the embedding server** (Ollama, or an OpenAI-compatible server such as LM Studio) to be turned into vectors. With the default local addresses it stays on your machine.
- **The passages a search returns go to your AI client**, which sends them to its model provider like any other context.

## 2. What you need

| What | Notes |
|---|---|
| A JetBrains IDE 2026.3 with this plugin | |
| The bundled **MCP Server** plugin, enabled | Without it the tools do not exist. The other note tools (`search_code_notes_title`, `create_code_note`, ...) need it too. |
| An embedding server with an embedding model: [Ollama](https://ollama.com), or a server with the OpenAI embedding API such as [LM Studio](https://lmstudio.ai) | Optional, but without it the search is keyword only. Default model: `bge-m3`. |
| An MCP client | The examples below use Claude Code. |

It works with both storage engines (SQLite and Git / Markdown): the index reads notes through the plugin's storage layer, not from the files.

## 3. Set up the embedding server

One server turns text into vectors: Ollama (3.1), or a server with the OpenAI embedding API such as LM Studio (3.2). Which one the plugin uses is chosen in the settings (section 4).

### 3.1 Ollama

1. Install Ollama: download it from <https://ollama.com/download>, or
   - macOS: `brew install ollama`
   - Linux: `curl -fsSL https://ollama.com/install.sh | sh`
2. Start it: open the Ollama app, or run `ollama serve`. It listens on `http://localhost:11434`.
3. Pull the embedding model (about 1.2 GB):

   ```bash
   ollama pull bge-m3
   ```

4. Check it:

   ```bash
   ollama list                       # bge-m3 must be listed
   curl http://localhost:11434/api/embed -d '{"model": "bge-m3", "input": "你好"}'
   ```

   The second command prints a JSON object whose `embeddings` array holds one vector of 1024 numbers.

`bge-m3` is the default because it handles Chinese, Japanese, Korean and mixed-language notes well. `qwen3-embedding:0.6b` is a smaller multilingual alternative. English-first models such as `nomic-embed-text` work, but find Chinese text less reliably.

### 3.2 LM Studio or another OpenAI-compatible server

Any server with the OpenAI embedding API (`GET /v1/models`, `POST /v1/embeddings`) that needs no API key can be used. With [LM Studio](https://lmstudio.ai):

1. Download an embedding model in LM Studio, for example a GGUF build of `bge-m3`.
2. Start the local server of LM Studio (in the app, or with `lms server start`). It listens on `http://localhost:1234`.
3. Look up the name the server gives the model:

   ```bash
   curl http://localhost:1234/v1/models
   ```

   The answer lists every downloaded model, chat models included. For bge-m3 the name was `text-embedding-bge-m3` when we tried it. Use the `id` exactly as it is listed.

4. Check it:

   ```bash
   curl http://localhost:1234/v1/embeddings -H 'Content-Type: application/json' \
        -d '{"model": "text-embedding-bge-m3", "input": "你好"}'
   ```

   The answer holds one vector in `data[0].embedding` (1024 numbers for bge-m3), and its `model` field must be the name you asked for.

What is different from Ollama:

- **LM Studio does not refuse a model name it does not know.** It answers with whichever embedding model is loaded. The plugin therefore uses a model only when the server lists it, and refuses an answer whose `model` field names another model ("Asked for model ... but model ... answered"). Take the name from the list in step 3.
- **The model is loaded on the first request**, which takes a few seconds, and is unloaded after it was idle for a while (60 minutes by default).
- **The list also holds chat models**, and the plugin cannot tell the two kinds apart. Choose an embedding model.
- **Prefer a multilingual model here too.** With `text-embedding-nomic-embed-text-v1.5` a Chinese question did not rank the matching Chinese note above unrelated ones when we tried it.

Other servers: the `/v1` endpoints of Ollama work as well (`http://localhost:11434/v1`, model `bge-m3`). llama.cpp and vLLM serve the same API, but were not tried.

## 4. Configure the plugin

Open **Settings → Tools → Code Notes → AI Note Search**.

The page has two groups.

**AI Search**

| Control | Meaning |
|---|---|
| **Enable AI note search** | Ticked by default. Unticked: notes are not indexed, nothing is sent to the embedding server, and the two MCP tools answer that the search is turned off. The index on disk is kept and is used again when the search is turned back on. |
| **Build the index when a project opens** | Unticked by default: the index is built on first use (section 8). Ticked: the index is brought up to date in the background each time a project opens. Greyed out while the search is turned off. |
| **Rebuild Index** | Discards the index of the notes this project uses and embeds every note again. Rarely needed. Greyed out while the search is turned off; with unapplied changes on the page it asks you to apply them first. |

The same rebuild is on the toolbar of the notes tool window: the **Rebuild AI Search Index** button, the last one, after Help. It works with the applied settings and reports the outcome in a notification. It is greyed out while its rebuild runs and while the search is turned off; its tooltip has a link to this settings page.

**Embedding Server**

| Field | Meaning |
|---|---|
| **Server type** | **Ollama** (default) or **OpenAI-compatible (LM Studio and others)**. Each type keeps its own URL and model, so choosing the other type and coming back loses nothing. Another type rebuilds the index, as another model does. |
| **URL** | Ollama: the address of the server, default `http://localhost:11434`. OpenAI-compatible: the address up to and including `/v1`, default `http://localhost:1234/v1`; an address without a path gets `/v1` added. For an address that is not local, the page warns that the text of your notes is sent to that machine. |
| **Embedding model** | Default `bge-m3` for Ollama and `text-embedding-bge-m3` for the OpenAI-compatible type, where the name has to be the one the server lists. A different model rebuilds the index, because vectors of two models cannot be compared. |
| **Test Connection** | Asks the server for one embedding with the values in the fields (no need to apply first). |

What **Test Connection** answers:

| Message | What to do |
|---|---|
| Connected. Model bge-m3 returns vectors with 1024 dimensions. | Nothing, it works. |
| Ollama answers at ..., but model ... is not pulled. | Server type Ollama. Run the `ollama pull` command shown. |
| The server answers at ..., but does not list model .... Models it lists: ... | Server type OpenAI-compatible. Enter one of the listed names, or download the model in the server. |
| The server answers at ..., but lists no models. | Server type OpenAI-compatible. Download an embedding model in the server first. |
| Model ... is listed, but the embedding request failed: ... | The model is not an embedding model, the server cannot load it, or another model answered; see the log of the server. |
| Cannot reach the embedding server at ...: ... | Start the server, or correct the address. "is this an OpenAI-compatible server?" in the text means that something answers there, but not with a model list: the path is wrong (`/v1` missing or doubled), or the server type does not fit the server. |

Apply the settings. Indexes that are already open switch to the new settings at once; no restart is needed.

What applying the two switches does:

- **Enable AI note search** unticked: the open indexes are closed at once. An indexing run in progress stops after the note it is at, and a rebuild started from this page reports "AI note search is turned off."
- **Enable AI note search** ticked again: an index that was in use before is reopened and all notes are compared with it, so the changes made in the meantime are picked up. Notes that did not change are not embedded again.
- **Build the index when a project opens** ticked: the index of every project that is open right now is brought up to date as well, without waiting for the next time it opens.

## 5. Connect Claude Code

The tools are part of the IDE's own MCP server, so there is no second server to install.

1. In the IDE, open **Settings → Tools → MCP Server** and enable the server. The page shows the address of the server and can configure known clients for you.
2. If you configure Claude Code by hand, add the server to `.mcp.json` in the project root. Take the port from the MCP Server settings page; `64342` below is only an example:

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

3. Start Claude Code in the project and run `/mcp`. The server must be connected, and `semantic_search_notes` and `reindex_notes` must be in its tool list. In Claude Code the full names are `mcp__<server name>__semantic_search_notes` and `mcp__<server name>__reindex_notes`.

The IDE has to be running with the project open: the MCP server lives inside the IDE.

**Which notes are searched:** those of the project the call is made for. If the project uses project-level notes, these; otherwise the application-level notes. Each of the two has its own index.

## 6. Ask questions

Ask in plain language and say that the answer is in your notes:

```text
Search my notes: how did we fix the UI freeze after a Git pull? Name the notes you used.
```

```text
在我的笔记里查一下数据库迁移的步骤，并给出出处。
```

```text
What do my notes say about this class? Use semantic_search_notes.
```

Chinese and English can be mixed: a question in one language finds notes written in the other, as long as embeddings are available.

To make Claude Code look into the notes without being told each time, add a line to the project's `CLAUDE.md`:

```markdown
When a question may be answered by my notes, call `semantic_search_notes` first and cite the note titles you used.
```

Other useful requests:

```text
Run reindex_notes and tell me the state of the note index.
```

```text
Rebuild the note index (reindex_notes with force = true) and wait up to 5 minutes.
```

## 7. Reading the results

`semantic_search_notes(query, limit = 8)`; `limit` is at most 50. The result:

| Field | Meaning |
|---|---|
| `items` | The passages, best first. |
| `semantic` | `false`: only keywords were used, because no embedding was available for the query. |
| `indexReady` | `false`: the index is still being built, or the last update failed or was stopped. The passages found so far are still returned. |
| `message` | The reason, when one of the two flags is `false`. |

Each passage:

| Field | Meaning |
|---|---|
| `noteId`, `title` | The note it comes from. |
| `breadcrumb` | The headings above the passage (`Title > Heading > Subheading`). |
| `text` | The passage itself. |
| `matchedBy` | `keyword`, `semantic` or `both`. |
| `score` | Rank score; only its order means something. |
| `type`, `url`, `line` | For a note pinned to code: file type, file and line. |
| `chunkIndex`, `modified`, `parentId` | Position of the passage in the note, time of the last change, folder. |

Three things to know:

- **A result is a passage, not a whole note.** A long note is split at its headings, and several passages of one note can appear.
- **The list is always filled up to `limit`.** The vector search returns the nearest passages for any question, so the last ones can be unrelated. A passage with `matchedBy = semantic` far down the list is weak evidence.
- **Notes in the trash are left out.**

`reindex_notes(force = false, wait_seconds = 30)`; `wait_seconds` is 0 to 300. `force = false` compares all notes with the index and processes only the changed ones; `force = true` embeds everything again. The result says whether the update finished within the wait (`completed`), how many notes were indexed, deleted and unchanged, how many have no vectors (`withoutVectors`), and which model is used (`embeddingProvider`, for example `ollama:bge-m3` or `openai:text-embedding-bge-m3`). After a timeout the update goes on in the background.

## 8. How the index is kept up to date

- **It is built on first use** by default, not when the project opens: the first call of one of the two tools, **Rebuild Index** in the settings, or **Rebuild AI Search Index** on the toolbar of the notes tool window. Before that the plugin neither builds an index nor contacts the embedding server.
- **Or when a project opens**, if **Build the index when a project opens** is ticked in the settings: each time a project opens, all notes are compared with the index in the background. Only new and changed notes are embedded, so after the first build this is quick.
- **The first search waits up to 20 seconds** for the first build. With many notes this is not enough; the answer then has `indexReady = false` and a message such as "still being built (40 of 300 notes indexed)". Ask again a little later, or call `reindex_notes` with a longer `wait_seconds`.
- **Progress** is shown in the status bar ("Indexing notes for AI search", *n* of *m*) when 10 or more notes have to be indexed. The stop button there stops the indexing between two notes. What is indexed so far is kept and can be searched; the rest is indexed after the next note change or the next search. Stopping is a pause, not a switch that turns the feature off; that switch is **Enable AI note search** in the settings.
- **While the search is turned off** nothing is indexed and note changes are not recorded. When it is turned on again, all notes are compared with the index once.
- **Edits follow automatically**: about 2 seconds after a note is created, changed, moved to the trash or deleted in the IDE, only that note is indexed again. A Git refresh of the notes (pull, branch switch) and a change of the storage settings compare all notes with the index.
- **Changes the plugin did not see** (the database or the note files changed from outside) are picked up by `reindex_notes`.
- **The embedding server was down while indexing**: the notes are indexed for keyword search only. When the server is back, the next update adds the missing vectors; a search triggers it.
- **Where it is stored**: `<IDE system directory>/notes-rag/`. It is derived data: deleting the directory while the IDE is closed loses nothing, the index is built again on next use.

## 9. Troubleshooting

| Symptom | Cause and remedy |
|---|---|
| The tools are not in the client's list | The MCP Server plugin is disabled, the IDE is not running, or the port in the client configuration is wrong. Check `/mcp` in Claude Code. |
| The tool fails with "AI note search is turned off" | **Enable AI note search** is unticked in the settings. Tick it and apply. Until then `search_code_notes_title` finds notes by a substring of their title or body. |
| `semantic = false` | The embedding server is not running, the address or the server type is wrong, or the server does not have the model (Ollama: not pulled; OpenAI-compatible: not listed under that name). Use **Test Connection**. After a failed query the plugin does not ask the server again for 30 seconds. |
| `indexReady = false`, "still being built" | The first build is running. Wait, or call `reindex_notes` with `wait_seconds`. |
| `indexReady = false`, "indexing was cancelled" | Someone pressed stop in the status bar. The search that reported it has already restarted the indexing. |
| `withoutVectors` is greater than 0 | These notes were indexed while the embedding server was down or did not have the model. Start it, check with **Test Connection**, and run `reindex_notes`. |
| A note you just changed is not found | Wait 2 seconds; if the change was made outside the IDE, run `reindex_notes`. |
| Results look wrong after changing the model or the server type | The index is rebuilt after such a change; wait for it (`reindex_notes`). |
| Nothing helps | **Rebuild Index** in the settings, **Rebuild AI Search Index** on the notes toolbar, or `reindex_notes` with `force = true`. |

## 10. Alternative for the Git storage engine: an external vault MCP server

With the storage engine **Git / Markdown (project repository)** (project-level notes only; **Settings → Tools → Code Notes → Code Notes for Project**, section **Storage Engine**) your notes are plain Markdown files, so a stand-alone MCP server made for Markdown / Obsidian vaults can index them too. This is useful when you want to query the notes **without a running IDE**, or want something the built-in search does not have (a reranker, embeddings without a separate embedding server).

It is not available with the SQLite engine: there are no files to index.

| Project | What it is |
|---|---|
| [cxrobx/vault-mcp](https://github.com/cxrobx/vault-mcp) | Python. Ollama embeddings plus SQLite FTS5 keyword search over a folder of `.md` files. |
| [owrede/vault-memory](https://github.com/owrede/vault-memory) | npm package. Hybrid search (vectors + BM25, optional reranker), follows edits; Ollama or CPU-only ONNX embeddings. |
| [mpandudc/obsidian-hybrid-rag-mcp](https://github.com/mpandudc/obsidian-hybrid-rag-mcp) | Python. `bge-m3` plus a reranker in one process, heading-aware chunks. |
| [lstpsche/obsidian-mcp](https://github.com/lstpsche/obsidian-mcp) | Rust. Read and write access to a vault, semantic search with local or API embeddings. |

**None of these has been tested with a notes directory of this plugin.** Their descriptions are taken from their own READMEs; follow each project's instructions for installation. What you need to know about the directory:

```text
<repo path>/<notes sub-folder>/        default sub-folder: notes
  ├── <uuid>.md                        one note: YAML frontmatter + body
  ├── <folder name>/
  │     ├── .folder.yml                folder id and name
  │     └── <uuid>.md
  ├── .trash/<uuid>.md                 notes in the trash
  └── .iscratch/manifest.yml           engine metadata
```

- **Point the vault at `<repo path>/<notes sub-folder>`**, not at the repository root. **Repo path** and **Notes sub-folder** are on the same settings page. With "Store notes per Git branch" the notes are one level deeper, in `notes/<branch name>/`.
- **Exclude `.trash/` and `.iscratch/`**, otherwise deleted notes show up in the answers.
- **Files are named by id.** The title of a note is the `name:` field of the frontmatter, so a tool that cites file names cites `<uuid>.md`.
- **Use it read-only.** Do not let the external tool create, rename or rewrite files in this directory: the plugin expects its own frontmatter and `.folder.yml` files. Create and change notes through the plugin (or its MCP tools `create_code_note`, `update_code_note_content`).
- **Prefer a multilingual embedding model** (`bge-m3`) if your notes are not only in English; some of these tools default to an English-first model.

Compared with the built-in search:

| | Built-in | External vault server |
|---|---|---|
| Storage engines | SQLite and Git | Git only |
| Needs the IDE running | Yes | No |
| Setup | One settings page | A second MCP server with its own index and configuration |
| Knows titles, trash, code location of a note | Yes | Only what it reads from the files |

## 11. Known limits

- **Not yet tried with a real MCP client.** The tools are covered by automated tests up to the IDE's MCP tool objects, and the embedding path was tested against a real Ollama with `bge-m3`, the OpenAI-compatible one against LM Studio with `nomic-embed-text-v1.5` and against the `/v1` endpoints of Ollama with `bge-m3`; the transport and a client such as Claude Code were not part of these tests. The status bar progress was likewise tested without a real status bar, and the settings page without the Settings dialog around it: how the page looks was not checked in a running IDE.
- **The Git storage engine was not tested separately.** The index reads notes through the same storage layer for both engines; the automated tests with real storage use SQLite.
- **No tool returns a whole note by id.** If a passage is not enough, the client cannot fetch the rest of the note.
- **No score threshold.** See section 7: the end of the list can be unrelated.
- **A note open in the embedded editor is not reloaded** after `update_code_note_content` changed it.
- **Embedding servers: Ollama, and OpenAI-compatible servers that need no API key.** A hosted service that asks for a key cannot be used. Of the OpenAI-compatible servers only LM Studio and Ollama were tried, and LM Studio with `bge-m3` only by hand (it returned the same vectors as Ollama), not through the plugin.
