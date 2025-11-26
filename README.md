
# grc-player 实施方案 v2.0

## 📋 项目目标

开发一个 **YouTube 直播实时翻译字幕桌面应用**，通过"双时间线"架构实现字幕与视频的完美同步。

---

## 一、核心技术栈 (Tech Stack)

### 1.1 桌面端基础设施
| 技术 | 选型 | 官方文档 |
|------|------|----------|
| **应用框架** | Electron (electron-egg 脚手架) | https://www.kaka996.com/ |
| **包管理器** | pnpm | https://pnpm.io/ |
| **开发语言** | TypeScript | https://www.typescriptlang.org/docs |

### 1.2 前端渲染层 (独立前端项目)
| 技术 | 选型 | 官方文档 |
|------|------|----------|
| **构建工具** | Vite | https://vitejs.dev/guide |
| **UI 框架** | Vue 3 (Composition API) | https://vuejs.org/guide/introduction.html |
| **状态管理** | Pinia | https://pinia.vuejs.org/introduction.html |
| **播放器** | xgplayer | https://v3.h5player.bytedance.com/ |
| **样式框架** | Tailwind CSS v4 | https://tailwindcss.com/docs |
| **UI 组件库** | DaisyUI | https://daisyui.com/ |

### 1.3 主进程/后端层
| 技术 | 选型 | 官方文档 |
|------|------|----------|
| **流媒体提取** | yt-dlp | https://github.com/yt-dlp/yt-dlp/wiki |
| **音频处理** | FFmpeg | https://ffmpeg.org/documentation.html |
| **本地存储** | electron-store | https://github.com/sindresorhus/electron-store |

### 1.4 AI 引擎层
| 功能 | 本地方案 | 云端方案 |
|------|----------|----------|
| **语音识别 (STT)** | [sherpa-onnx](https://k2-fsa.github.io/sherpa/onnx) | [Groq API](https://console.groq.com/docs/quickstart) / [OpenAI Whisper API](https://platform.openai.com/docs/guides/speech-to-text) |
| **语音活动检测 (VAD)** | sherpa-onnx 内置 | - |
| **翻译 (LLM)** | - | [OpenAI](https://platform.openai.com/docs/api-reference) / [DeepSeek](https://api-docs.deepseek.com/) / [Claude](https://docs.anthropic.com/) |


---

## 二、系统架构图 (Architecture)

```mermaid
graph TB
    User[用户输入 URL] --> Main[Electron 主进程]
    
    subgraph "🔗 流获取层"
        Main -->|spawn| YTDLP[yt-dlp 进程]
        YTDLP -->|返回| URL[m3u8 流地址 + ProgramDateTime]
    end

    subgraph "🎧 音频处理层 - 实时"
        URL -->|音频流| FFmpeg[FFmpeg 进程]
        FFmpeg -->|PCM 16kHz| VAD[sherpa-onnx VAD]
        VAD -->|有效语音段| STT{STT 路由}
        
        STT -->|本地| SherpaLocal[sherpa-onnx 流式识别]
        STT -->|云端| GroqAPI[Groq/OpenAI API]
        
        SherpaLocal & GroqAPI -->|原文 + UTC 时间戳| Context[上下文窗口]
        Context -->|聚合 3 句上文| LLM[翻译 API]
        LLM -->|译文| SubQueue["字幕队列 (Pinia)"]
    end

    subgraph "📺 视频播放层 - 延时 15 秒"
        URL -->|视频流| XGPlayer[xgplayer]
        XGPlayer -->|获取 ProgramDateTime| TimeSync[UTC 时间同步器]
        TimeSync <-->|当前 UTC 时间| SubQueue
        TimeSync -->|匹配字幕| Render[字幕渲染层]
    end
```

### 核心设计原理
1. **双流分离:** 音频流实时处理，视频流延迟 15 秒播放
2. **绝对时间对齐:** 基于 HLS `#EXT-X-PROGRAM-DATE-TIME` 的 UTC 时间戳同步
3. **VAD 预过滤:** 仅处理有效语音段，降低 API 成本和 CPU 占用

---

## 三、分步实施计划 (Implementation Roadmap)

> **⚠️ 重要提示:** 所有代码实现请参考各技术栈的最新官方文档。以下仅提供架构指导和关键要点。

---

### 📌 Phase 0: 项目初始化 (1-2 天)

**目标:** 完成基础脚手架搭建

#### 关键任务
1. **使用 electron-egg 创建项目**
   - 参考: [electron-egg 官方文档](https://www.kaka996.com/)
   - 包管理使用 `pnpm`
   - 采用前后端分离架构

2. **配置前端项目 (独立)**
   - **框架:** Vue 3 + TypeScript + Vite
   - **样式:** Tailwind CSS v4 (参考 [v4 文档](https://tailwindcss.com/docs))
   - **组件库:** DaisyUI (参考 [daisyui.com](https://daisyui.com/))
   - **状态管理:** Pinia
   - **播放器:** xgplayer

3. **安装核心依赖**
   - **主进程依赖:**
     - `electron-store` - 本地配置存储
     - `@ffmpeg-installer/ffmpeg` - FFmpeg 二进制
     - `execa` - 进程管理
     - `sherpa-onnx-node` - 本地 STT 引擎 ([查看最新版本](https://www.npmjs.com/package/sherpa-onnx-node))
   
   - **前端依赖:**
     - `vue`, `pinia` - 框架和状态管理
     - `xgplayer` - 视频播放器
     - `tailwindcss@next` - Tailwind v4
     - `daisyui` - UI 组件

4. **项目结构设计**
```
grc-player/
├── electron/              # Electron 主进程 (electron-egg)
│   ├── config/
│   ├── services/          # 业务服务层
│   │   ├── ytdlp.ts       # 流提取
│   │   ├── ffmpeg.ts      # 音频处理
│   │   ├── sherpa.ts      # 本地 STT
│   │   └── llm.ts         # 翻译服务
│   └── ipc/               # IPC 通信
├── frontend/              # 独立前端项目
│   ├── src/
│   │   ├── components/
│   │   │   ├── Player.vue
│   │   │   ├── SubtitleOverlay.vue
│   │   │   └── Settings.vue
│   │   ├── stores/
│   │   │   └── subtitle.ts
│   │   ├── App.vue
│   │   └── main.ts
│   ├── tailwind.config.js
│   ├── vite.config.ts
│   └── package.json
├── resources/             # 打包资源
│   ├── yt-dlp.exe
│   ├── ffmpeg.exe
│   └── models/            # sherpa-onnx 模型
└── package.json
```

**验证标准:**
- ✅ electron-egg 开发环境正常启动
- ✅ 前端热更新正常工作
- ✅ Tailwind v4 + DaisyUI 样式生效
- ✅ TypeScript 编译无错误

---

### 📌 Phase 1: 流获取与播放 (2-3 天)

**目标:** 输入 YouTube URL，播放器能显示视频

#### 1.1 集成 yt-dlp
- **参考文档:** [yt-dlp 使用指南](https://github.com/yt-dlp/yt-dlp/wiki)
- **关键要点:**
  - 使用 `execa` 调用 yt-dlp 二进制文件
  - 获取 m3u8 直播流地址
  - 支持 Cookie 文件导入（`--cookies` 参数）
  - 区分开发环境和生产环境的二进制路径

#### 1.2 前端播放器实现
- **参考文档:** [xgplayer 直播配置](https://v3.h5player.bytedance.com/plugins/live/)
- **关键要点:**
  - 设置 `isLive: true`
  - 配置 `liveStartTime: -15` 实现强制延迟
  - 处理播放器生命周期（创建/销毁）

#### 1.3 IPC 通信
- **参考文档:** [Electron IPC 通信](https://www.electronjs.org/docs/latest/tutorial/ipc)
- **关键要点:**
  - 主进程使用 `ipcMain.handle` 注册处理器
  - 渲染进程使用 `ipcRenderer.invoke` 调用

**验证标准:**
- ✅ 能获取 YouTube 直播流 URL
- ✅ 播放器正常播放
- ✅ Cookie 导入功能正常

---

### 📌 Phase 2: 音频提取管道 (2-3 天)

**目标:** 从直播流中实时提取音频 PCM 数据

#### 关键任务
- **参考文档:** [FFmpeg 文档](https://ffmpeg.org/ffmpeg.html)
- **关键命令参数:**
  - `-i [stream_url]` - 输入直播流
  - `-vn` - 禁用视频
  - `-ar 16000` - 16kHz 采样率（sherpa-onnx 要求）
  - `-ac 1` - 单声道
  - `-f s16le` - PCM 16位小端格式
  - `pipe:1` - 输出到 stdout

- **实现要点:**
  - 使用 Node.js `spawn` 启动 FFmpeg 进程
  - 监听 `stdout` 获取音频数据流
  - 使用 EventEmitter 传递音频块到下游

**验证标准:**
- ✅ 持续输出 PCM 数据
- ✅ 采样率正确
- ✅ 进程可正常启动/停止

---

### 📌 Phase 3: 本地 STT (sherpa-onnx) (3-4 天)

**目标:** 实时将音频转换为文字

#### 3.1 下载预训练模型
- **模型仓库:** [sherpa-onnx Hugging Face](https://huggingface.co/csukuangfj)
- **推荐模型:** 
  - Whisper Tiny (多语言，体积 < 50MB)
  - Whisper Base (更高准确率，体积 ~150MB)
- 存放路径: `resources/models/`

#### 3.2 sherpa-onnx 集成
- **参考文档:** [sherpa-onnx Node.js API](https://k2-fsa.github.io/sherpa/onnx/nodejs/index.html)
- **关键配置:**
  - 启用 VAD: `enableVad: true`
  - 设置采样率: `sampleRate: 16000`
  - 流式识别: 使用 `createStream()` 和 `acceptWaveform()`

- **实现要点:**
  - PCM Buffer → Float32Array 转换
  - 检测识别端点 (`isEndpoint()`)
  - 及时重置流 (`reset()`) 准备下一句

**验证标准:**
- ✅ 实时输出识别文本
- ✅ VAD 正确过滤静音
- ✅ 延迟 < 2 秒

---

### 📌 Phase 4: 云端 STT (备选方案) (1-2 天)

**目标:** 提供云端 API 作为备选

#### Groq API 集成
- **参考文档:** [Groq Whisper API](https://console.groq.com/docs/speech-text)
- **关键要点:**
  - 累积 3 秒音频再上传（减少请求次数）
  - 使用 `FormData` 上传音频文件
  - 处理速率限制和错误重试

#### OpenAI Whisper API
- **参考文档:** [OpenAI Audio API](https://platform.openai.com/docs/api-reference/audio)

**验证标准:**
- ✅ API 调用成功
- ✅ 音频分块正确

---

### 📌 Phase 5: 翻译服务 (2 天)

**目标:** 将识别的原文翻译为中文

#### LLM API 集成
- **支持的 API:**
  - [OpenAI Chat API](https://platform.openai.com/docs/api-reference/chat)
  - [DeepSeek API](https://api-docs.deepseek.com/)
  - [Claude API](https://docs.anthropic.com/claude/reference/messages_post)

- **关键设计:**
  - 实现"滑动窗口"上下文机制（保留最近 3 句）
  - 使用低 temperature (0.3) 保证稳定性
  - Prompt 优化: 强调口语化和流畅性

**验证标准:**
- ✅ 翻译准确流畅
- ✅ 上下文正确传递

---

### 📌 Phase 6: 时间同步 (3-4 天)

**目标:** 实现基于 UTC 的字幕精确对齐

#### 6.1 HLS 时间戳解析
- **参考标准:** [RFC 8216 - HLS Protocol](https://datatracker.ietf.org/doc/html/rfc8216)
- **关键字段:** `#EXT-X-PROGRAM-DATE-TIME` (绝对 UTC 时间)

- **实现方案:**
  - 解析 m3u8 文件获取每个分片的 UTC 时间
  - 在 FFmpeg 输出中关联音频时间戳
  - 或使用 xgplayer 的 segment metadata

#### 6.2 前端时间同步
- **参考文档:** [Pinia Store 最佳实践](https://pinia.vuejs.org/core-concepts/)
- **关键设计:**
  - 字幕队列存储 UTC 时间范围
  - 使用 `requestAnimationFrame` 高频更新播放器时间
  - Getter 自动匹配当前应显示的字幕

**验证标准:**
- ✅ 字幕与画面误差 < 500ms
- ✅ 断线重连后仍同步

---

### 📌 Phase 7: UI 完善 (2-3 天)

**目标:** 实现美观的 UI 和用户配置

#### 7.1 字幕渲染组件
- **参考文档:** [Vue 3 组件基础](https://vuejs.org/guide/essentials/component-basics.html)
- **设计要点:**
  - 使用绝对定位覆盖在播放器上
  - 支持双语显示（原文 + 译文）
  - 可自定义字体、颜色、大小

#### 7.2 设置面板
- **参考文档:** [DaisyUI 组件](https://daisyui.com/components/)
- **功能清单:**
  - API Key 配置
  - STT 模式切换（本地/云端）
  - 延迟时长调整
  - Cookie 文件导入

**验证标准:**
- ✅ UI 美观易用
- ✅ 配置持久化

---

### 📌 Phase 8: 打包与优化 (2-3 天)

**目标:** 生成可分发的安装包

#### 8.1 Electron Builder 配置
- **参考文档:** [Electron Builder 文档](https://www.electron.build/)
- **关键配置:**
  - `extraResources`: 打包 yt-dlp, ffmpeg, 模型文件
  - `asar: true`: 压缩主代码
  - 配置签名和公证（macOS）

#### 8.2 优化要点
- 使用 `electron-log` 记录日志
- 实现崩溃报告（`electron-crash-reporter`）
- yt-dlp 自动更新机制
- 性能监控和内存优化

**验证标准:**
- ✅ 安装包 < 200MB
- ✅ 无需额外依赖
- ✅ 支持自动更新

---

## 四、关键技术对比

### 4.1 为什么选择 sherpa-onnx?
| 对比项 | Python Whisper | sherpa-onnx |
|--------|----------------|-------------|
| 安装包大小 | 2GB+ | < 100MB |
| 依赖环境 | Python + PyTorch | 纯 ONNX 运行时 |
| 跨平台 | 需要分别打包 | 统一二进制 |
| 流式识别 | 需要自己实现 | 原生支持 |
| VAD | 需要额外集成 | 内置 |

### 4.2 时间同步原理
基于 HLS 协议的 `#EXT-X-PROGRAM-DATE-TIME` 实现绝对时间对齐，代替相对时间的 `currentTime`，彻底解决"漂移"问题。

---

## 五、开发时间线

| 阶段 | 任务 | 预计时间 |
|------|------|----------|
| Phase 0 | 项目初始化 | 1-2 天 |
| Phase 1 | 流获取与播放 | 2-3 天 |
| Phase 2 | 音频提取管道 | 2-3 天 |
| Phase 3 | sherpa-onnx STT | 3-4 天 |
| Phase 4 | 云端 STT | 1-2 天 |
| Phase 5 | 翻译服务 | 2 天 |
| Phase 6 | 时间同步 | 3-4 天 |
| Phase 7 | UI 完善 | 2-3 天 |
| Phase 8 | 打包优化 | 2-3 天 |
| **总计** |  | **18-26 天** |

---

## 六、风险与应对

| 风险 | 应对方案 |
|------|----------|
| sherpa-onnx 识别率不足 | 提供云端 Groq/OpenAI 作为备选 |
| YouTube 封锁 | 支持代理和定期更新 Cookie |
| 直播流 URL 过期 | 实现自动刷新机制 |
| 字幕延迟过长 | 动态调整播放器缓冲时长 |

---

## 七、下一步行动

1. **立即开始 Phase 0**，参考 [Electron 官方文档](https://www.electronjs.org/docs/latest/tutorial/quick-start) 搭建项目
2. 从 [sherpa-onnx 模型仓库](https://huggingface.co/csukuangfj) 下载测试模型
3. 准备测试用的 YouTube 直播链接（建议英文新闻频道）

**☁️ 实施时请务必查阅各技术栈的最新官方文档，确保使用最新 API 和最佳实践。**
