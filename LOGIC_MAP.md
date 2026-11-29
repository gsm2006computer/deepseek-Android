# 逻辑对照表（原版 → 原生版）

这份表是为了回答一个问题：**「算法有没有被改？」**
结论先说：除了下面第 6 节列出的 1 处 bug 修正和若干平台性差异，其余逐行对应。

---

## 1. `server.py`（Python 后端，954 行）→ `core/`（Java）

| 原函数 / 路由 | 原生实现 | 说明 |
|---|---|---|
| `configure()` / `configure_logging()` | `AppContainer` 构造 + `AppLog.init()` | 数据目录换成 `context.getFilesDir()` |
| `memory_path()` / `write_json_atomic()` | `MemoryStore.file()` / `FileStore.writeAtomic()` | 临时文件 + `fsync` + `rename`，与原逻辑一致 |
| `default_memory()` | `MemoryData` 默认值 | 四字段 + `updated_at` |
| `coerce_memory(raw)` | `MemoryStore.coerce()` | 字符串 trim/截断、数字转字符串、数组用 `、`、对象用 `；`，字段上限 240 |
| `load_memory()` | `MemoryStore.load()` | 先主文件、再 `.bak`；`.bak` 命中时写一条 warning |
| `save_memory()` | `MemoryStore.save()` | 先备份旧文件、再原子写；`updated_at` = `%Y-%m-%d %H:%M` |
| `build_memory_system_prompt()` | `MemoryStore.buildSystemPrompt()` | 文案一字未改 |
| `require_token()` / `guard()`（中间件） | —— | 已删除：没有本地服务，也没有跨站风险 |
| `http_client()`（全局 AsyncClient） | `DeepSeekApi` 内复用 `HttpURLConnection` | 连接复用交给 JDK/HttpsURLConnection 内部连接池 |
| `ChatMessage` / `ChatRequest` / …（pydantic 模型） | `ChatMessage` + `PromptBuilder` 参数 | 原生侧不再有 HTTP 请求体模型 |
| `pick_model()` | `PromptBuilder.pickModel()` | 空值/超过 64 字符 → `deepseek-flash`，其余透传 |
| `resolve_api_key()` | `Prefs.resolvedApiKey()` | 设置页 Key → `BuildConfig.DEFAULT_API_KEY`（对应原 `DEEPSEEK_API_KEY` 环境变量） |
| `extract_txt()` | `DocumentParser.extractText()` | UTF-8 → (utf-8-sig BOM) → GB18030 → GBK → UTF-8 replace |
| `extract_docx()` | `DocxExtractor.extract()` | 先全部正文段落、再全部表格行，行内 ` | ` 拼接，单元格换行变空格 |
| `extract_pdf()` | `platform/PdfBoxExtractor.extract()` | 加密即拒绝；逐页 `[第 N 页]`；页间空行 |
| `parse_document()` | `DocumentParser.parseDocument()` | `.doc` / 未知格式的错误文案原样保留 |
| `GET /`、`/favicon.ico`、`/health` | —— | 已删除（没有前端页面和本地服务） |
| `GET /memory`、`POST /memory` | `MemoryStore.load()` / `save()` | 由 `SettingsActivity` 直接调用 |
| `_strip_code_fence()` | `MemoryExtractor.stripCodeFence()` | ```json 围栏 → 去反引号 → 去 `json` 前缀 |
| `POST /memory/extract` | `MemoryExtractor.extract()` | 最近 16 条、每条 1200 字、prompt 原文、temperature 0.2、thinking disabled、90s 超时、只合并非空字段 |
| `POST /upload` | `ChatViewModel.attachDocument()` + `DocumentParser.parse()` | 25MB 上限、空的/无文字/超长文案一致 |
| `POST /models` | `DeepSeekApi.listModels()` | `{data:[{id,name}]}`，name 缺省用 id |
| `sse(payload)` | `ChatEvent` | 不再拼 `data:` 字符串，直接是事件对象 |
| `map_upstream_error()` | `DeepSeekApi.mapUpstreamError()` | 401/402/429/400/422/5xx 文案逐字一致 |
| `build_messages()` | `PromptBuilder.buildMessages()` | 丢空消息 → 超 24 万字从最旧丢 → 开头非 user 丢掉 → system = 记忆 + 当天日期 |
| `build_payload()` | `PromptBuilder.buildPayload()` | `stream:true`、`stream_options.include_usage`、`thinking`、temperature 夹 0~2、`max_tokens`、`tools:[deepseek_web_search]` |
| `chat_stream()` + `event_stream()` | `DeepSeekApi.streamChat()` | 见下条 |
| 　├ 400 + tools + 含 `deepseek_web_search`/`tool` → 去掉 tools 重试一次 | 同左 | 先发 `notice` 事件再重试 |
| 　├ `chunk.error` → error 事件 | 同左 | `生成中断：{json 前 400 字}` |
| 　├ `usage` → usage 事件 | 同左 | 顺序 usage → reasoning → content → finish |
| 　├ `reasoning_content` / `content` / `finish_reason` | 同左 | |
| 　├ `[DONE]` 收尾 | 同左 | 发 `DONE` 事件 |
| 　├ 客户端断开 → 停止转发 | `CancelToken.cancel()` → `disconnect()` | |
| 　└ 网络异常文案 | 同左 | `连不上 DeepSeek：…，请检查网络` / `网络异常：…` |
| `ServerRuntime` / `find_free_port` / `start_server` / `wait_ready` / `stop_server` | —— | 已删除：App 进程就是后端 |

---

## 2. `index.html`（2375 行）→ `ui/` + `md/`

### 2.1 状态与算法

| 原 JS | 原生实现 | 说明 |
|---|---|---|
| `STORE_KEY` / `PREFS_KEY` / 常量 | `Config` | 数值全部照搬 |
| `uid(prefix)` | `ChatTree.uid()` | `prefix_base36(now)_random6` |
| `newNode()` | `ChatNode.create()` | 字段：id/parentId/role/content/docText/docLabel/reasoning/error/stopped/truncated/usage/children/lastSelectedChildId |
| `createSession()` | `ChatTree.createSession()` | 根节点 role=`system` |
| `currentSession()` | `ChatViewModel.currentSession()` | 先 draft 后列表，再兜底第一个 |
| `pathNodes()` | `ChatTree.pathNodes()` | 5000 次防成环 |
| `deepestLeaf()` / `selectLeaf()` | `ChatTree.deepestLeaf()` / `selectLeaf()` | 分支记忆完全一致 |
| `deleteSession()` / `promoteDraft()` / `touchSession()` | `ChatViewModel` 同名私有方法 | |
| `normalizeSession()` / `loadStore()` / `saveStore()` | `SessionStore.normalizeSession()` / `load()` / `save()` | v3 树结构 + v1 `messages` 兼容 |
| `loadPrefs()` / `savePrefs()` | `Prefs` | |
| `composeContent()` | `ChatTree.composeContent()` | `<document name="…">`、`</document>` 替换成空格、标签内引号替换 |
| `buildRequestMessages()` | `ChatTree.buildRequestMessages()` | 只回传最近 2 份文档正文 |
| `normalizeUsage()` | `Usage.fromRaw()` | prompt/completion/cached |
| `handleEvent()` | `ChatViewModel.handleEvent()` | 事件语义一致 |
| `runStream()` | `ChatViewModel.runStream()` + `DeepSeekApi.streamChat()` | 80ms 节流代替 rAF |
| `ensureSession()` / `addTurn()` / `sendMessage()` | `ChatViewModel.ensureSession/send/addTurn` | 标题取前 20 字、附件正文截 2 万字 |
| `stopGenerating()` | `ChatViewModel.stop()` | `CancelToken` |
| `submitEdit()` | `ChatViewModel.submitEdit()` | 从父节点分叉、继承原附件 |
| `regenerate()` | `ChatViewModel.regenerate()` | 新建兄弟 assistant 节点 |
| `switchBranch()` | `ChatViewModel.switchBranch()` | `deepestLeaf` + `selectLeaf` |
| `isAtBottom()` / `scrollToBottom()` | `MainActivity` | 70dp 容差 |
| `schedulePaint()` / `paintLive()` | `ChatViewModel.schedulePaint()` | 只刷新那一条 item |
| `usageLine()` / `assistantBody()` / `branchWidget()` | `ChatAdapter` | |
| `emptyTip()` / `updateStatusLine()` | `MainActivity` / `ChatViewModel.statusLine()` | 状态行：Flash/V4-Pro · 联网 · 思考 · 记忆 · ⚠️ 未填 Key |
| `autoGrow()` | `EditText` `maxLines=5` + `wrap_content` | |

### 2.2 Markdown

| 原 JS | 原生实现 | 说明 |
|---|---|---|
| `renderMarkdown()`（块解析） | `MarkdownParser.parse()` | 代码块、分割线、标题、引用、表格、列表、段落 |
| 表格判定：`|` + 下一行 `|---|` | 同左 | 正文里单独的 `|` 不再被吞 |
| 分隔行 `/^:?-{2,}:?$/` | `SEPARATOR_CELL` | |
| 代码围栏 ` ``` ` / `~~~` + 语言 | 同左 | |
| 引用逐行收集再拼 | 同左 | |
| 列表缩进 + 任务列表 | 同左（修正见第 6 节） | |
| `renderInline()` | `InlineRenderer.render()` | 反引号代码、`***粗斜体***`、`**粗体**`、`*斜体*`、`~~删除线~~`、`[文字](http…)` |
| `escapeHtml()` | —— | 原生是 Span 渲染，不存在 HTML 注入 |
| `codeBlock()` / `code-copy` | `MarkdownView.bindCode()` + `view_markdown_code.xml` | 语言标签、复制按钮 |
| `.md` 的 CSS | `MarkdownView` + `values/styles.xml` | 字号/间距/颜色按原 CSS 取值 |
| `>40000` 字符直接纯文本 | 同左 | 防止超长回答卡顿 |

### 2.3 界面与交互

| 原 JS / DOM | 原生实现 |
|---|---|
| `#sidebar` 抽屉 | `DrawerLayout` + `drawerPanel` |
| `#chatBox` | `RecyclerView` + `ChatAdapter` |
| `#promptInput` + `#sendBtn` + `#uploadBtn` | `activity_main.xml` 输入区 |
| `#drawer` 设置抽屉 | `SettingsActivity` |
| 记忆表单 | `activity_settings.xml` 四个 `TextInputLayout` |
| 模型 `<select>` | `MaterialAutoCompleteTextView` + 下拉 |
| 三个 chip 开关 | Material `Chip`（filter） |
| `alert/confirm/prompt` 替代弹窗 | `Ui.confirm()` / `Ui.prompt()` / `MaterialAlertDialogBuilder` |
| `toast()` | Android `Toast`（`ToastMessage` 跨线程投递） |
| `copyText()` / `legacyCopy()` | `Ui.copyToClipboard()` |
| 点击链接 → 复制 | `Ui.openLink()` 弹窗（打开 / 复制） |
| `__dshBack` / 双击退出 | `OnBackPressedCallback` + 2 秒判定 |
| `prefers-color-scheme` | `values-night/colors.xml` |
| `@media (max-width:768px)` | 手机单栏布局（原生只有手机形态） |

---

## 3. `main.py`（Kivy 外壳，499 行）→ 不再需要

| 原逻辑 | 原生版 |
|---|---|
| 动态端口 + `X-App-Token` | 不需要 |
| WebView + `WebChromeClient`（文件选择器） | 系统 `ACTION_OPEN_DOCUMENT` |
| `WebViewClient` 错误页 | 不需要（没有页面加载） |
| 返回键 → JS 关面板 / 双击退出 | `OnBackPressedCallback` |
| `on_pause/on_resume` 暂停 WebView | 标准 Activity 生命周期 |
| `on_stop` 停后端 | `ChatViewModel.onCleared()` 取消流 |

---

## 4. 常量对照

| 常量 | 值 | 原位置 | 新位置 |
|---|---|---|---|
| `DEFAULT_MODEL` | `deepseek-flash` | server.py / index.html | `Config` |
| `ALLOWED_MODELS` | `deepseek-flash`, `deepseek-v4-pro` | server.py | `Config` |
| 接口地址 | `https://api.deepseek.com` | server.py | `Config` |
| `MAX_EXTRACTED_CHARS` | 30000 | server.py | `Config` |
| `MAX_UPLOAD_BYTES` | 25MB | server.py | `Config` |
| `MAX_CONTEXT_CHARS` | 240000 | server.py | `Config` |
| `MAX_MEMORY_FIELD_CHARS` | 240 | server.py | `Config` |
| `MAX_DOC_CHARS` | 20000 | index.html | `Config` |
| `KEEP_DOC_NODES` | 2 | index.html | `Config` |
| 记忆上下文 | 16 条 × 1200 字 | server.py | `Config` |
| 文本扩展名 | 29 种 | server.py | `Config.TEXT_EXTENSIONS` |
| 记忆字段与标签 | profession/hobbies/interests/plans | server.py | `Config.MEMORY_FIELDS` / `MEMORY_LABELS` |

---

## 5. 文案对照（原样保留）

- `API Key 无效或已失效（401），请到设置里重新填写`
- `账户余额不足（402），请到 DeepSeek 开放平台充值后重试`
- `请求太频繁被限流（429），等几秒再试`
- `请求被拒绝（400）：…` / `参数不合法（422）：…` / `DeepSeek 服务端异常（…），稍后重试`
- `当前模型不支持联网工具，已自动关闭联网后重试`
- `暂不支持旧版 .doc 二进制格式，请在 Word 里另存为 .docx 再上传`
- `没能从文件里提取到文字（可能是扫描版图片 PDF 或空文档）`
- `文件超过 25MB 上限，请先在电脑上裁剪`
- `PDF 有打开密码，暂不支持解析`
- `（已停止，没有返回内容）` / `已停止生成` / `输出达到长度上限，已被截断`
- 记忆提炼 prompt：整段原样复制（见 `MemoryExtractor.extract()`）

---

## 6. 唯一一处算法修正（列表缩进）

原 `renderMarkdown()` 的列表缩进栈：

```js
var stack = [{ indent: -1, children: items }];
...
if (indent > top.indent && top.children.length) { /* 嵌套到上一项 */ }
```

根层 `indent = -1`，所以任何后续条目都满足 `indent > -1`，**同缩进的第二项会被嵌进上一项**。
实测原逻辑：`- a / - b / - c` 会解析成 `a → [b, c]`，普通项目符号列表全部变成一格一格的嵌套。

原生版按原注释「支持一层缩进嵌套」的本意修正为：**同缩进是同级，只有缩进更深才嵌套**，
并且支持任意层级的正确回退。其余（任务列表、有序/无序、缩进宽度算法）不变。

> 如果你就是要和旧版表现完全一致（包括这个 bug），把 `MarkdownParser` 里列表段落的
> `rootIndent` 初始值改成 `-1` 且不按首个条目校准即可复现；一般不需要。

---

## 7. 平台性差异清单（不影响业务逻辑）

1. 取消本地 HTTP 服务 → 删除 token / CORS / 明文流量 / 端口探测；
2. 会话从 `localStorage` 改为应用私有 JSON 文件（原子写）；
3. 导出/导入从「复制粘贴 JSON」改为系统文件选择器（JSON 结构不变）；
4. 链接点击从「只复制」改为「打开 / 复制」弹窗；
5. 删除 `?nofile=1` 降级分支（SAF 一定可用）；
6. 内置 Key 从环境变量改为 `BuildConfig`（同样支持环境变量注入）；
7. 输入框自动增高从 JS 计算改为 `maxLines` + `wrap_content`；
8. 弹窗、Toast、下拉、Chip 等换成 Material 3 原生控件（行为等价）；
9. 模型名持久化不再强制校验白名单（原 JS 在重启后会把「刷新」出来的新模型重置成默认值，
   这里保留用户选择；下拉列表仍然只显示接口返回的 `deepseek*` 模型）；
10. 记忆提炼时列表/对象字段的拼接对空值和 `None` 的处理略有差异（Python 会把 `None` 拼成字符串
    `"None"`，这里会跳过空项），正常输入下结果一致。
