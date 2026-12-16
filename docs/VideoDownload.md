# 流媒体视频下载 (VideoDownload)

高速解析并下载网页流媒体音视频，支持浏览器登录态 Cookie 读取、高级选项预设与格式转码配置。

## 运行参数

* **视频网页/流媒体地址 (URL) (`url`)**
  * 类型: `string`
  * 默认值: `"https://"`
  * 描述: 待解析下载的视频页面或流媒体播放链接。
* **保存目录或命名模板 (`output`)**
  * 类型: `DirectoryPicker`
  * 默认值: `""`
  * 描述: 下载完成的音视频文件存放路径或命名模板（如 `C:/Videos/%(title)s.%(ext)s`）。
* **提取 Cookie 的浏览器 (`browser`)**
  * 类型: `Enum`
  * 默认值: `"None"`
  * 描述: 自动从本地已登录浏览器中提取会话凭据。
  * 可选浏览器: `None` (不提取 Cookie), `chrome`, `edge`, `firefox`, `brave`, `vivaldi`, `opera`。
  * **单字段组合模式**: 支持直接填入 `chrome:Profile 1` 或 `edge:Default` 格式。
* **浏览器用户配置目录 (`profile_directory`)**
  * 类型: `DirectoryPicker`
  * 默认值: `""`
  * 描述: 指定多用户 Profile 文件夹名称（如 `Profile 1`, `Default`）或绝对磁盘路径（如 `C:\Users\...\User Data\Profile 1`）。
  * **优先级**: 若本字段非空，将自动优先于 `browser` 字段中解析出的 Profile。
* **Cookie 文件或文本 (`cookiefile`)**
  * 类型: `FilePicker`
  * 默认值: `""`
  * 描述: 用于会员或免登录验证的文本 Cookie 文件路径或直接粘贴的 Cookie 文本内容。**支持 F12 复制直接粘贴**：除了指定 `.txt` 文件路径外，亦可直接在此处粘贴从 F12 开发者工具（Network 标头或 Console）复制的原始 Cookie 字符串（如 `SESSDATA=...; bili_jct=...` 或 Netscape 格式文本），系统将自动识别并注入 HTTP 请求头与会话 CookieJar。
* **高级选项 (JSON配置) (`options`)**
  * 类型: `string`
  * 默认值: `""`
  * 描述: 自定义格式过滤与高级参数字典配置。可在输入框右键弹出菜单选择常用预设，或使用行内工具条快捷操作。

---

## Cookie 提取规则与 F12 免插件粘贴指南

1. **双模式自动提取 (从本地浏览器)**:
   * **方式一（单字段组合）**: 在“提取 Cookie 的浏览器”下拉框/文本框直接输入 `chrome:Profile 1`。
   * **方式二（双字段分离）**: “提取 Cookie 的浏览器”选择 `chrome`，“浏览器用户配置目录”填入 `Profile 1` 或完整绝对路径。
2. **F12 开发者工具全量 Cookie 复制与直贴（免安装插件 & 免关浏览器）**:
   * **获取方式**: 打开页面按 F12 $\rightarrow$ 切换到 **Network (网络)** 面板按 F5 刷新 $\rightarrow$ 点击任意主站请求 $\rightarrow$ 复制右侧 **Request Headers (请求标头)** 中的 `cookie:` 完整值（包含 `SESSDATA`、`HSID` 等核心登录凭据）。
   * **粘贴使用**: 将复制的 Cookie 字符串**直接粘贴至「Cookie 文件或文本 (`cookiefile`)」输入框中**，并将「提取 Cookie 的浏览器 (`browser`)」设为 `None` 即可生效。系统将自动检测非文件路径文本并解析注入 HTTP 请求头与 CookieJar。
3. **Chrome 独占文件锁智能自动降级重试**:
   * 当 Chrome 浏览器开启且 `browser` 配置为 `chrome` 时，若因 Windows 文件独占锁引发 `Could not copy Chrome cookie database` 异常，系统将**自动静默重试一次无 Cookie 下载**。对绝大多数公开视频（无需登录），无需关闭 Chrome 亦能顺畅完成下载。
4. **空格与特殊字符处理**:
   * 图形界面传递字符串参数时，底层通过 PyO3 原生 Python 元组传参（如 `("chrome", "Profile 1")`），直接输入原始路径或名称即可完美支持包含空格的目录。

---

## 高级选项预设列表 (Options Presets)

在 `options` 输入框中右键点击，可直接应用以下标准结构化预设：

| 预设 ID | 预设名称 | 核心作用与配置 |
| :--- | :--- | :--- |
| `audio_best_mp3` | 🎵 提取最佳纯音频 (MP3 320kbps) | 抽取最高音质音轨并通过 FFmpeg 自动转码为 320kbps MP3 |
| `video_1080p_mp4` | 🎬 限 1080P 高清 (自动合并 MP4) | 限制最高 1080P 分辨率并自动混流封装为通用 MP4 格式 |
| `video_best_quality` | 🌟 最高原画画质与全音轨合并 (MKV) | 抓取平台提供的最高规格原生画质与多音轨，封装为 MKV |
| `subtitles_embed` | 📝 自动下载并内嵌中英双语字幕 | 抓取页面官方字幕、自动字幕及 B 站 AI 字幕 (`ai-zh`/`ai-en`，需提供登录态 Cookie) 并内嵌封装 |
| `subtitles_only` | 📄 仅下载独立字幕 (SRT 中英双语) | 跳过视频流下载 (`skip_download: true`)，仅抓取中英官方/自动字幕及 B 站 AI 字幕 (`ai-zh`/`ai-en`，需提供登录态 Cookie) 并转换为独立 `.srt` 文件保存 |
| `ratelimit_5m` | 🛡️ 限速 5MB/s 与高容错重试 (防封控) | 限制瞬时带宽为 5MB/s，设置 10 次重试，防止触发平台反爬风控 |
| `fast_no_metadata` | ⚡ 极速下载 (跳过封面与元数据注入) | 跳过缩略图提取与原子元数据写入，实现极速纯视频抓取 |

## 单字段行内工具条 (Field Toolbar)

在 `options` 字段输入内容后，可使用行内工具条：
* **`{ }` 格式化 JSON**: 将当前的 JSON 配置自动美化排版为易读的多行缩进格式。
* **`><` 压缩 JSON**: 压缩并移除所有的多余换行与空格，紧凑存储。
* **`🗑` 清空配置**: 快速重置高级选项为空。

---

## 使用示例

### 示例 1: 提取 Chrome 特定 Profile 的 Cookie 并下载 1080P 视频
```json
{
  "tag": "VideoDownload",
  "url": "https://www.bilibili.com/video/BV1xx411c7mD",
  "output": "D:/videos/",
  "browser": "chrome:Profile 1",
  "profile_directory": "",
  "cookiefile": "",
  "options": "video_1080p_mp4"
}
```

### 示例 2: 使用分离配置指定 Edge 绝对路径并提取 320k 纯音频
```json
{
  "tag": "VideoDownload",
  "url": "https://www.youtube.com/watch?v=dQw4w9WgXcQ",
  "output": "D:/Music/",
  "browser": "edge",
  "profile_directory": "C:\\Users\\Administrator\\AppData\\Local\\Microsoft\\Edge\\User Data\\Default",
  "cookiefile": "",
  "options": "audio_best_mp3"
}
```

### 示例 3: 直贴 F12 Network 复制的全量 Cookie 字符串
```json
{
  "tag": "VideoDownload",
  "url": "https://www.bilibili.com/video/BV1xx411c7mD",
  "output": "D:/videos/",
  "browser": "None",
  "profile_directory": "",
  "cookiefile": "SESSDATA=12345678%2Cabcd; bili_jct=abcdef12345678; DedeUserID=10001;",
  "options": "video_1080p_mp4"
}
```