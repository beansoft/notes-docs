# Notes MCP Tools: User Guide

How to work with your Code Notes from an AI agent: find, list, create, update and open notes, pin a note to the code under the caret, and ask questions that are answered from the content of your notes. Chinese version: `cn/NOTES_MCP_GUIDE_zh.md` (keep both in sync). The embedding server and the search index are described in depth in `NOTES_RAG_GUIDE.md`; this guide only summarises them.

The examples use Claude Code. Any MCP client works the same way: Codex, Cursor, the JetBrains AI Assistant, and others.

## 1. What you get

The plugin adds ten tools to the IDE's own MCP server. An AI agent calls them on your behalf when you ask for something that concerns your notes.

| Group | Tool | What it does | Since plugin |
|---|---|---|---|
| Find | `search_code_notes_title` | Finds notes by a word or phrase in the title or body (case-insensitive substring) | 2026.2.0 |
| | `list_todo_notes` | Lists the TODO notes, newest first: open ones, done ones, or both | 2026.3.1.1 |
| | `list_folder_notes` | Lists the notes of one folder, by name, path or id, with or without its subfolders | 2026.3.1.1 |
| Write | `create_code_note` | Creates a note: title, body, type, folder, TODO | 2026.2.0 |
| | `update_code_note_content` | Replaces the body of a note | 2026.2.0 |
| Show | `select_code_note` | Opens a note in the notes tool window: folder in the tree, note in the list, body in the editor | 2026.3.1.1 |
| Code | `view_current_symbol` | Tells the agent which class, method, function or field the caret is on | 2026.2.1 |
| | `add_note_to_current_symbol` | Creates a note pinned to that symbol, so it follows renames and file moves | 2026.2.1 |
| Ask | `semantic_search_notes` | Finds the passages of your notes that answer a question, by keywords and by meaning | 2026.3.1.1 |
| | `reindex_notes` | Brings the search index up to date and reports its state | 2026.3.1.1 |

Things that hold for all of them:

- **Which notes:** the notes the notes panel of that project shows. With project-level notes enabled, those; otherwise the application-level notes. Notes in the trash are never returned.
- **Both storage engines** (SQLite and Git / Markdown) work the same; the tools go through the plugin's storage layer, not the files.
- **Every tool returns the note data**, so the agent can quote a note, cite it by title, or hand its id to the next tool: a search gives the id that `update_code_note_content` and `select_code_note` take.
- **The IDE has to be running** with the project open. The MCP server lives inside the IDE.

## 2. Setup

1. **Enable the MCP server of the IDE:** **Settings → Tools → MCP Server**. The page shows the address of the server and can configure known clients for you.
2. **Connect the client.** For Claude Code by hand, add the server to `.mcp.json` in the project root (take the port from the settings page; `64342` is only an example):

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

   or run `claude mcp add --transport http idea http://127.0.0.1:64342/stream`. Other clients take the same address in their MCP settings.

3. **Check the tools:** in Claude Code run `/mcp`, select the server, and look for the ten tools. Their full names are `mcp__<server name>__<tool>`, here `mcp__idea__search_code_notes_title` and so on. Only three or five of them present? The plugin is older than 2026.3.1.1; update it and restart the IDE.
4. **Optional, recommended: install the skills.** The repository <https://github.com/beansoft/code-notes-skill> ships two skills for Claude Code and Codex (`code-notes` and `notes-semantic-search`) that tell the agent when to use which tool, how to read the results, and what to confirm with you first. Without them, name the tool or the action in your request ("list my TODO notes with the notes MCP tool").
5. **Optional: an embedding server** for search by meaning (section 7). Without one, `semantic_search_notes` still works, by keywords only. Setup: `NOTES_RAG_GUIDE.md`, sections 3 and 4.

## 3. Finding notes

### 3.1 By a word in the title or body: `search_code_notes_title`

Finds every note whose title or body contains the text, case-insensitively. Up to 1000 notes per call (at most 5000); the result says whether there are more.

```text
Find my notes about the JGit push retry.
搜一下笔记里有没有 "线程池"。
```

Use it when you know a word that is in the note. When you only remember what the note was about, ask by meaning instead (section 7).

### 3.2 TODO notes: `list_todo_notes`

Lists the TODO (checkbox) notes, most recently changed first. It goes by the kind of the note, not by a word in the title, so a TODO is found whatever it is called. The agent can ask for the open ones, the done ones, or both; 100 per call by default.

```text
List my open TODOs.
Show me the three most recent TODO notes.
What have I ticked off already?
```

Each item says whether it is done. The agent can then open one (section 5) or add to it (section 4.2).

### 3.3 A folder: `list_folder_notes`

Lists the notes of one folder, newest first, together with the folder's direct subfolders. The folder is given by its name, by its path from the root with the names joined by `/` (`Work/2026/Archive`), or by its id; `/` is the Uncategorized root. On request the notes of every subfolder are included.

```text
What is in my Deploys folder?
Summarise the notes under 客户需求, including the subfolders.
Which top-level folders do I have?
```

Names are compared case-insensitively. When two folders share a name, the tool answers with both candidates, their paths and ids, and the agent will ask you which one you mean, or pass the path. 100 notes per call by default; the result says whether there are more.

## 4. Writing notes

### 4.1 Create: `create_code_note`

Creates a note from a body the agent writes or copies. Everything else is optional:

| | Default |
|---|---|
| Title | The first 100 characters of the body |
| Type (highlighting) | `markdown`; `java`, `kotlin`, `json`, ... for code |
| Folder | The folder selected in the notes panel at that moment; otherwise Uncategorized |
| TODO | A plain note; "add a TODO" makes a TODO note, open or already done |
| Link to code | The file open in the last focused editor and its line. With the notes panel's **pin notes to symbol** switch on, the symbol at the caret instead, when the language supports it |

```text
Save this as a note titled "OAuth refresh quirk".
Add a TODO: rotate the staging API key.
Explain the current file and save the explanation to my notes, in the Design folder.
```

The new note appears in the panel at once, and the agent tells you its id.

### 4.2 Update: `update_code_note_content`

Replaces the body of a note. The agent first finds the note (section 3 or 7), and when several notes match, it should ask you which one. There is no append: to add to a note, the agent reads the whole body and writes it back with the addition, which the skills do by themselves.

```text
Append a section "2026-12 update" to my OAuth note: it also works with PKCE.
Rewrite the deployment checklist with the new smoke test step.
```

Known limit: a note that is open in the notes editor at that moment is not reloaded. Select another note and come back, or ask the agent to open it (section 5).

## 5. Showing a note in the IDE: `select_code_note`

Brings a note in front of you: the notes tool window is activated, the folder of the note is selected in the tree, the note in the list, and its body opens in the note editor. The agent passes the id it got from any other tool, including the `noteId` of a passage found by meaning.

```text
Open that note in the notes panel.
Show me the note you just created.
Locate the note about the Git refresh freeze in the notes window.
```

It moves your focus, so ask for it when you want to see the note, not after every search; the skills follow that rule. One note at a time: with several candidates the agent should ask. A note in the trash cannot be selected; restore it in the panel first.

## 6. Notes on the code under the caret

### 6.1 What am I on: `view_current_symbol`

Reports the symbol at the caret of the editor that had focus last: its short and qualified name, language, file and line, a snippet of its source, and, for Java, Kotlin, PHP, Python and TypeScript, the pin id that identifies the symbol independently of the file path. The agent uses it to write a note about exactly this method, or to answer "where am I".

```text
Which method is my caret in?
Give me the pin id of this class.
```

Click into the source editor and put the caret on the name before you ask. With the caret on whitespace, in a comment, in a diff or a decompiled class, the tool answers that there is no symbol at the caret.

### 6.2 Pin a note to it: `add_note_to_current_symbol`

Creates a note like `create_code_note`, but bound to the symbol under the caret: the note's link is the pin id, so it follows the symbol through renames and file moves and shows as a gutter icon next to it, like a note pinned from the IDE. This happens regardless of the **pin notes to symbol** switch. For a language without pin support the note is linked to the file path instead, and the skills say so. The title defaults to the symbol's name.

```text
Pin a note to this method: it takes the cache mutex before touching the cache, see incident 4711.
Add a TODO on this class: add retries to the HTTP client.
Write down what this function does and pin it here.
```

When you are not sure which symbol the agent will pick, ask "which symbol am I on" first.

## 7. Asking your notes by meaning: `semantic_search_notes`

Finds the passages of your notes that match a question, by keywords (BM25, Chinese and other CJK text included) and by meaning (embeddings), and merges the two rankings. The agent reads the passages and writes the answer, naming the notes it used. **The plugin only retrieves; no model runs inside it.** A question in English finds a note written in Chinese and the other way round, as long as embeddings are available.

What it needs:

- **Enable AI note search** ticked in **Settings → Tools → Code Notes → AI Note Search** (the default). Unticked, the tool answers that the search is turned off.
- An **embedding server**, optional: Ollama with `bge-m3` (default) or an OpenAI-compatible server such as LM Studio, chosen on the same page. Without one the search is keyword-only. How to set it up and test it: `NOTES_RAG_GUIDE.md`, sections 3 and 4.

```text
What do my notes say about the UI freeze after a Git pull? Name the notes you used.
根据我的笔记，数据库迁移的步骤是什么？给出出处。
Which note mentions the port of the staging database?
Summarise my notes on the Git storage engine.
```

To make Claude Code consult the notes without being told each time, add to the project's `CLAUDE.md`:

```markdown
When a question may be answered by my notes, call `semantic_search_notes` first and cite the note titles you used.
```

What to expect:

- **The first search builds the index.** It waits up to 20 seconds; with many notes the first answer comes back incomplete, marked as such, and a later question is complete. A build of 10 or more notes shows in the status bar ("Indexing notes for AI search"); the stop button there pauses it, the next search continues. To have the index ready beforehand, tick **Build the index when a project opens**, or press **Rebuild AI Search Index** on the toolbar of the notes panel.
- **Results are passages, not whole notes.** A long note is split at its headings, so several passages of one note can come back, each with the heading path above it. To read the whole note, ask the agent to open it (section 5).
- **The list is always full.** Up to 8 passages by default (at most 50), the nearest ones however far away; the last ones can be unrelated. The skills tell the agent to judge each passage and to say when the notes have nothing on the question.
- **The agent should tell you when the result is degraded:** "keyword search only" means the embedding server was not reachable, so a note that says the same thing in other words may be missed; "the index is still being built" means the answer may be incomplete.

Good follow-ups: "open the note you cited" (section 5), "add this to that note" (the agent reads the whole note and appends, section 4.2), "save your answer as a new note in the same folder".

### 7.1 Keeping the index fresh: `reindex_notes`

The index follows your edits by itself: about 2 seconds after a note is created, changed, trashed or deleted it is indexed again; a Git refresh of the notes and a change of the storage settings compare every note with the index. Ask for `reindex_notes` only when:

- an answer looks stale, or a note you just wrote is not found;
- the embedding server was down for a while: notes indexed meanwhile are keyword-only until the next update adds their vectors;
- notes were changed outside the IDE (database or files);
- you want to wait for a running build before asking.

```text
Update the note index and tell me its state.
Rebuild the note index from scratch and wait up to 5 minutes.
```

The second request is a forced rebuild: every note is embedded again, which takes a while with many notes; the first one only processes new and changed notes. The report says whether the update finished within the wait, how many notes were indexed, removed and unchanged, how many are still without vectors, how many passages the index holds, and which server and model it uses. The same rebuild is available in the IDE: **Rebuild Index** on the settings page and **Rebuild AI Search Index** on the toolbar of the notes panel.

## 8. Recipes

**Morning triage.** "List my open TODOs" → pick one → "open it in the notes panel" → work → tick it off in the panel.

**Document the method you are reading.** Put the caret on it → "Explain what this method does and pin the explanation to it as a note." The agent calls `view_current_symbol`, reads the code, and `add_note_to_current_symbol`.

**Summarise a folder into a new note.** "Summarise the notes under Deploys, subfolders included, and save the summary as a note in that folder." The folder listing returns the folder's id, which the agent passes as the target folder of the new note.

**Ask, then extend.** "What do my notes say about the OAuth refresh?" → "Add to that note that refresh also works with PKCE." The agent takes the `noteId` of the passage, reads the whole note through a title search, and writes it back with the addition.

**Save a chat result.** "Save the steps you just gave me as a note titled 'Release steps', type markdown." Follow with "open it" to check it in the panel.

## 9. What the tools cannot do yet

- Delete or restore a note. Deletion stays in the IDE on purpose.
- Create, rename or move folders; move a note to another folder; change a note's title, type or done state. Only the body can be updated.
- Return one whole note by id. The agent gets whole notes from a title search or a folder listing, and passages from the search by meaning.
- List the pin notes of a file, or pin a note to a symbol that is not under the caret.
- Attach files or images.
- Filter a search by type, tag or date.

## 10. Privacy

- The MCP server listens on `localhost` only; nothing is exposed to the network by the plugin.
- Note text goes to the embedding server to be turned into vectors. With the default local addresses it stays on your machine; for a remote address the settings page warns you.
- What a tool returns (notes, passages, symbol info) goes to your AI client, which sends it to its model provider like any other context.
- The plugin calls no chat model and stores no API key. With **Enable AI note search** unticked, nothing is indexed and nothing is sent to the embedding server; the other eight tools are not affected.
- The index is stored under `<IDE system directory>/notes-rag/` and can be deleted while the IDE is closed; it is built again on next use.

## 11. Troubleshooting

| Symptom | Cause and remedy |
|---|---|
| The tools are not in the client's list | The MCP Server plugin is disabled, the IDE is not running, or the address or port in the client configuration is wrong. Check **Settings → Tools → MCP Server** and `/mcp`. |
| Only `search_code_notes_title`, `create_code_note` and `update_code_note_content` are there | Plugin 2026.2.0. With the symbol tools but without the list, select and search tools: 2026.2.1. Update to 2026.3.1.1 or newer and restart the IDE. |
| The agent reads note files or the database instead of calling a tool | Install the skills (section 2, step 4), or say "use the notes MCP tool" in the request. |
| "AI note search is turned off" | **Enable AI note search** is unticked. Tick it and apply; the next search catches up. `search_code_notes_title` works meanwhile. |
| The agent says it searched by keywords only | The embedding server is not running, or the address, server type or model is wrong. **Test Connection** on the AI Note Search page says which. After a failed request the server is asked again only after 30 seconds. |
| The agent says the index is still being built | First build, or a large change. Ask again a little later, or "update the note index and wait a minute". |
| A note you just wrote is not found by meaning | Wait 2 seconds and ask again; for a change made outside the IDE ask for `reindex_notes`. |
| "No symbol at caret in the focused editor" | Click into the source editor and put the caret on a name. Diffs, decompiled classes and files without language support give no symbol. |
| "Note ... is in the trash" | `select_code_note` cannot show a trashed note. Restore it in the panel. |
| "The notes tool window is not available in this project" | Open **View → Tool Windows → iScratch** once and ask again. |
| "Several folders are named ..." | Two folders share the name. Give the path (`Parent/Child`) or say which of the listed ones. |
| The note the agent updated still shows the old text | A note open in the note editor is not reloaded. Select another note and come back. |
| A note lands in the wrong IDE window | Two IDEs are open and the client is connected to the other one. Close one, or point the client at the right port. |
