# DeepSeek 手机助手 · 原生版（Android XML + Java）

> 由 `安卓deepseek项目_改进版`（Kivy 外壳 + WebView + FastAPI）重写而来的**纯原生 Android 工程**。
>
> **界面 100% 用 XML 布局 + Material 3**；**业务逻辑 100% 用 Java**。
> 没有 Python，没有 WebView，没有本地 HTTP 服务，也没有 HTML/CSS/JS。

---

## 一、和原版的关系（一张表看懂）

| 原版 | 原生版 | 说明 |
|---|---|---|
| `main.py`：Kivy 外壳 + Android WebView（499 行） | `ui/MainActivity` + `ui/SettingsActivity` | 直接是原生 Activity，不再需要嵌套 WebView |
| `index.html`：单文件前端（2375 行 HTML/CSS/JS） | `res/layout/*.xml` + 若干自定义 View | 布局、气泡、卡片、抽屉、弹窗全部改成 XML |
| `server.py`：FastAPI + uvicorn 本地后端（954 行） | `core/` 包（约 20 个纯 Java 类） | 直接 HTTPS 连 DeepSeek，不再起本地服务 |
| 前端 `fetch("http://127.0.0.1:端口/chat")` | `core/DeepSeekApi.streamChat()` | 用 `HttpURLConnection` 自己读 SSE 流 |
| `X-App-Token` / CORS / 明文流量放行 | 全部删除 | 没有本地服务，这些安全补丁失去意义 |
| `localStorage` 存会话（5MB 配额） | `filesDir/store.json`（原子写） | 不再有配额问题，容量只受磁盘限制 |
| `pypdf` / `python-docx` | PDFBox-Android / 自写 docx 解析 | 依旧是纯 Java，不依赖 Python 运行时 |

原项目目录保持不动，方便对照。本工程是独立的新项目。

---

## 二、快速开始

### 1. 环境要求

- **Android Studio Koala（2024.1）或更新**（工程使用 AGP 8.5.2 + Gradle 8.7 + JDK 17）
- 手机 **Android 7.0（API 24）及以上**
- 首次 Sync 需要联网拉取 AndroidX / Material / PDFBox 依赖

> ⚠️ **工程路径请放在纯英文目录里**。
> Android Gradle Plugin 在 Windows 上遇到中文路径会直接报错退出（实测：`Your project path contains non-ASCII characters`），
> AAPT2 也读不了中文路径下的 SDK。本工程已在 `gradle.properties` 里加了 `android.overridePathCheck=true`，
> 但最稳妥的做法仍然是：**把整个文件夹放在 `D:\AndroidProjects\DeepSeekNativeAssistant` 这类纯英文路径下再构建**。

### 2. 打开 & 运行

1. Android Studio → `File → Open`，选择本文件夹；
2. 等 Gradle Sync 完成（第一次会下载依赖，约几分钟）；
3. 连手机或开模拟器，点 Run。

命令行构建：

```bat
gradlew.bat assembleDebug
```

产物：`app\build\outputs\apk\debug\app-debug.apk`

> 想先装到手机上看看效果：可以直接安装 `preview/app-debug.apk`
> （这是开发机用 debug 签名打出来的包，仅供试用；正式使用请自己构建/签名的 release 包）。

打包正式版（未签名 / 需自己配签名）：

```bat
gradlew.bat assembleRelease
```

### 3. 填 API Key

- 第一次启动会自动打开设置页；
- 在「🔑 DeepSeek API Key」里粘贴 `sk-...`，点「测试连接」验证；
- Key 只保存在本机 `SharedPreferences`，不会上传到任何服务器。

如果不想每次安装都填，可以在 `local.properties` 里写（**不要提交到 Git**）：

```properties
deepseek.apiKey=sk-你的key
```

或者设置同名环境变量 `DEEPSEEK_API_KEY`，构建时会写进 `BuildConfig.DEFAULT_API_KEY`。
设置页里手动填的 Key 优先级更高。

---

## 三、功能清单（与原版对齐）

**对话**
- SSE 流式输出，逐字显示；思考过程可折叠；显示 token 用量
- 停止生成（断开连接，回答会标记「已停止生成」）
- 错误以红色块显示，可一键「重新生成」
- 输出被长度上限截断时提示「输出达到长度上限，已被截断」

**模型能力**
- 默认 `deepseek-flash`，可选 `deepseek-v4-pro`；「刷新」会拉取真实模型列表
- 联网搜索：服务端工具 `deepseek_web_search`；当前模型不支持时**自动关掉工具重试**并提示
- 深度思考：`thinking: enabled`，先推理再回答
- 长期记忆开关

**长期记忆**
- 4 个字段：职业与背景 / 爱好与习惯 / 日常小兴趣 / 近期规划
- 手动编辑保存；「从当前对话提炼」让模型合并成 JSON（字段没提到的保留旧值）
- `memory.json` 原子写 + `.bak` 备份，主文件损坏自动回滚
- 记忆会拼进 system prompt（带中文标签）

**会话树（原版的核心设计，完整保留）**
- 编辑用户消息 → 从该节点分叉重新回答
- 「重新生成」→ 生成兄弟节点，可 `< 1/2 >` 切换分支
- 改名 / 删除 / 清空；新建对话是草稿状态，有内容后才进历史列表
- 导出 / 导入：走系统文件选择器存成 `.json`，格式与原版一致（`v:3`，也兼容早期的 `messages` 数组）

**文档附件**
- 支持：`txt/md/markdown/csv/json/xml/yaml/py/js/html/css/c/cpp/h/java/sql/log/ini/toml/bat/ps1/sh/vbs/lua/go/rs/ts` + `.docx` + `.pdf`
- 单文件 ≤ 25MB；单文档最多提取 3 万字；存进节点最多 2 万字
- 追问时只对**最近 2 个**文档节点回传正文，更早的变成一句占位说明（控制 token）
- `.doc` 会明确提示另存为 `.docx`

**界面 / 交互**
- Material 3，跟随系统深色模式
- 左侧历史抽屉；返回键先关抽屉，再按一次退出
- 消息区：贴底自动滚动、「回到底部」按钮、复制、代码块复制、链接弹窗（打开 / 复制）
- 输入框自动增高（最多 5 行），软键盘 `adjustResize`

---

## 四、工程结构

```
app/src/main/java/org/dshapp/deepseekmobile/
├── App.java                        Application：日志、PDFBox 初始化、崩溃记录
├── AppContainer.java               全局依赖容器（Prefs / Store / Memory / Api / 线程池）
├── core/                           纯 Java 业务层（不依赖 UI，可单独测试）
│   ├── Config.java                 所有常量（模型、上限、扩展名、记忆字段）
│   ├── Json.java                   手写 JSON 解析/序列化（零第三方依赖）
│   ├── FileStore.java              原子写（临时文件 + fsync + rename）
│   ├── DeepSeekApi.java            /chat 流式、/models、非流式补全、错误文案映射
│   ├── SseParser.java              SSE data: 行 → 事件
│   ├── ChatEvent.java              事件模型（delta/reasoning/usage/notice/error/finish/done）
│   ├── PromptBuilder.java          裁剪上下文、拼 system、组装 payload
│   ├── ChatTree.java               会话树算法（路径/最深叶子/切分支/带文档上下文）
│   ├── ChatNode.java / Session.java / Usage.java
│   ├── SessionStore.java           会话持久化（v3 JSON，兼容 v1）
│   ├── MemoryData.java
│   ├── MemoryStore.java            记忆读写、coerce、system prompt
│   ├── MemoryExtractor.java        从对话提炼记忆
│   ├── DocumentParser.java         扩展名判定、编码嗅探、大小/字数上限
│   ├── DocxExtractor.java          zip + SAX 解析 word/document.xml（含表格）
│   ├── PdfExtractor.java           接口
│   ├── Prefs.java                  SharedPreferences
│   └── AppLog.java                 logcat + 文件日志（512KB × 3 轮转）
├── platform/PdfBoxExtractor.java   PDFBox-Android 实现
├── md/                             Markdown
│   ├── MarkdownBlock.java          块模型
│   ├── MarkdownParser.java         块解析（代码块/表格/列表/引用/标题/分割线）
│   ├── InlineRenderer.java         行内样式 → Spannable
│   ├── MarkdownView.java           自定义 View：一个块一个子 View，流式时复用
│   └── LinkTouchMovementMethod.java
└── ui/
    ├── MainActivity.java           聊天页 + 历史抽屉 + 返回键
    ├── ChatViewModel.java          全部业务状态与流式控制（转屏不丢）
    ├── ChatAdapter.java            消息列表（用户/AI 两种 item）
    ├── SessionAdapter.java         历史列表
    ├── ChatUiState.java / ToastMessage.java
    ├── SettingsActivity.java       API Key / 模型 / 能力开关 / 记忆
    └── Ui.java                     系统栏、Toast、确认框、输入框、复制、链接弹窗

app/src/main/res/
├── layout/     activity_main、activity_settings、item_message_user、item_message_ai、
│               item_session、view_markdown_code、view_markdown_table、dialog_prompt、item_dropdown
├── drawable/   气泡、卡片、代码块、引用、表格、输入框、图标（全部矢量）
├── values/     颜色、字符串、尺寸、主题、样式、id
├── values-night/ 深色配色（与原先的 prefers-color-scheme 一一对应）
├── color/      Chip / 分支按钮的状态色
└── mipmap-*/   启动图标（Pillow 生成）
```

---

## 五、数据存在哪 / 隐私

| 文件 | 内容 |
|---|---|
| `/data/data/org.dshapp.deepseekmobile/files/store.json` | 全部会话（树结构） |
| `.../files/memory.json` + `memory.json.bak` | 长期记忆 |
| `.../files/app.log`（+ `.1` `.2`） | 运行日志，方便手机上排查 |
| `SharedPreferences("dsh_prefs")` | API Key、模型、三个开关 |

- 没有自建服务器，App 只和 `https://api.deepseek.com` 通信；
- 导出的 JSON 只在你自己选择的文件里；
- 卸载 App 即全部清除。

---

## 六、和原版的行为差异（都是必要的平台差异）

1. **去掉本地 HTTP 服务**：原版是「Python 后端起在 127.0.0.1 + WebView 访问」，原生版直接在 Java 里发 HTTPS 请求。
   随之去掉：`X-App-Token`、CORS 同源校验、`usesCleartextTraffic`、端口探测/健康检查。
2. **会话存储**：`localStorage`（5MB 配额 + 超限删最旧会话）→ 应用私有目录 JSON 文件（原子写）。
   「配额不足自动清理」的逻辑不再需要，改成写盘失败时记日志。
3. **导出 / 导入**：原版受 WebView 限制只能复制粘贴；原生版改成系统文件选择器（SAF），JSON 格式完全一致。
4. **点击链接**：原版是「复制链接 + 提示用浏览器打开」；原生版改成弹窗（打开 / 复制链接）。
5. **一个 bug 修正**：原 `renderMarkdown()` 的列表缩进栈把根层 `indent` 写成 `-1`，导致**同缩进的第二项会被错误嵌套**，
   普通的 `- a / - b / - c` 会渲染成一层套一层。原生版按原注释的本意（同缩进同级、更深才嵌套）修正。
   这是唯一一处有意改动的算法，详见 `LOGIC_MAP.md`。
6. **去掉「没有文件选择器」降级分支**：原生版用 SAF，一定能选文件，不再需要 `?nofile=1`。
7. **内置 Key**：原版读环境变量 `DEEPSEEK_API_KEY`，原生版编译期通过 `local.properties` / 环境变量写入 `BuildConfig`。

除此之外，**模型参数、上下文裁剪规则、记忆提炼 prompt、错误文案、文档解析顺序、分支算法都没有改**。

---

## 七、验证情况

本机实际构建环境：Corretto JDK 17 + Gradle 8.7 + AGP 8.5.2 + Android SDK 34 / build-tools 34.0.0。

- ✅ `:app:processDebugResources` 资源链接通过
- ✅ `:app:compileDebugJavaWithJavac` 编译通过
- ✅ `:app:assembleDebug` 打出 APK（约 14.8MB，含 PDFBox）
- ✅ 用 `aapt2 dump badging` 校验：包名 `org.dshapp.deepseekmobile`、版本 2.0.0、minSdk 24 / targetSdk 34、应用名与图标正确
- ✅ 123 项核心逻辑自测全部通过（JVM + 假 DeepSeek 上游）：JSON、会话树与分支、上下文裁剪、文档上下文、
  记忆 coerce / 原子写 / 坏文件回滚、txt/gbk/docx 解析、SSE 事件、流式端到端、工具降级重试、401 映射、停止生成、模型列表、记忆提炼

> 说明：本机没有 Android 设备/模拟器，所以没有做真机界面截图级验证；
> 编译期能查出来的问题（资源、类名、API、主题、依赖）都已通过实际构建确认。

---

## 八、常见问题

**1. 一 Sync 就报 `Your project path contains non-ASCII characters`**
把整个工程移到纯英文路径（例如 `D:\AndroidProjects\DeepSeekNativeAssistant`）再打开。
`gradle.properties` 里的 `android.overridePathCheck=true` 只是跳过检查，不保证后续 AAPT2 正常。

**2. Sync 很慢 / 下载超时**
给 `settings.gradle` 的两个 `repositories` 换成国内镜像（阿里云 / 腾讯云）即可，例如：

```groovy
maven { url 'https://maven.aliyun.com/repository/google' }
maven { url 'https://maven.aliyun.com/repository/public' }
```

**3. 打开 App 直接跳设置页**
正常：没检测到 API Key 时会自动打开设置页。

**4. 不想要 PDF 支持（减小 APK 约 7MB）**
删掉 `app/build.gradle` 里的 `pdfbox-android` 依赖、
`platform/PdfBoxExtractor.java`，再把 `AppContainer` 里 `new DocumentParser(new PdfBoxExtractor())`
改成 `new DocumentParser(null)` 即可（上传 PDF 会提示「未包含 PDF 解析组件」）。

**5. 提示 `API Key 无效或已失效（401）`**
去设置页重新填；注意不要带空格、不要用已被删除的旧模型名。

**6. 提示「当前模型不支持联网工具，已自动关闭联网后重试」**
说明所选模型不支持服务端联网工具，App 已经自动降级重试，不影响正常问答。

---

## 九、后续可以继续做的

1. 会话改存 Room / SQLite，支持全文搜索、多端同步；
2. 扫描件 PDF / 图片用 DeepSeek 文件解析或 OCR；
3. 代码块语法高亮（内置 highlight 规则，别引 CDN）；
4. 联网搜索的引用角标（`annotations` / `server_tool_use` 事件）；
5. 用 API 的 `title` 能力自动生成会话标题，替掉「取前 20 字」。

---

## 十、许可与致谢

与原项目一致，仅用于个人学习与自用。DeepSeek API 的使用需遵守 DeepSeek 开放平台的服务条款。
