# YouTube 转写全文稿

**想找回一小时访谈里的一句话？把视频转成能搜索的文字稿，连前后的提问和解释一起看。**

## 转写后，你手里有什么

**一份保存在电脑上的全文稿（`.md`，待核对）。** 访谈、课程或演讲里的话按原顺序排列，用记事本就能打开。稿件开头附有原视频链接、转写方式和待核对提示。

| 你想做什么 | 这份稿子怎么用 |
|---|---|
| 复习一堂课 | 按 `Ctrl+F` 搜一个术语，把老师的解释、举例和后面的补充放在一起读。 |
| 写文章、做报告 | 搜人名或数字，查清这句话指的是谁、有哪些前提。引用前，回到原视频核对。 |
| 跟 AI 深入讨论 | 把核对过的稿子交给 AI，找出同一个观点在不同段落里的说法，比较前后的依据。 |

**准备一条视频链接，选好保存文件夹。** 有可用字幕就先用字幕，无需申请转写密钥。没有字幕时，由你决定是否使用可能收费的云转写服务。

[先试一个短视频](#新手从这里开始) · [看一个例子](#省了三成到底省了什么) · [找到文稿](#去哪里找稿子) · [安装与配置](references/setup.zh-CN.md)

## “省了三成”，到底省了什么？

*虚构访谈示例。* 你准备在报告里写“这家公司成本下降了 30%”。落笔前，你在稿子里搜“三成”，连着前后几句一起读。

> 当时我们只在一个仓库换了包装。以前每件包材一块钱，现在七毛钱，这一项就省了三成。人工和运费都没算进去。其他仓库还没试。

对照视频核实后，报告里可以这样写。

> **试点仓库的单件包装材料费从 1 元降至 0.70 元，下降 30%。这个数字不含人工和运费。**

同样是 30%，**一个仓库的包装材料费**和**全公司的总成本**，差别就在前后这几句话里。

### 有了全文稿，还能追问什么？

把核对过的访谈稿交给 AI，换个问题继续问。

> 我们打算把新包装推广到所有仓库。请找出访谈里支持和反对这个决定的原话。哪些是试点结果，哪些只是预测？要判断总成本能不能降，还缺什么数据？文稿没说的，标明“未提及”。

从这段话只能确认包材便宜了。换包装后，打包时间变长了还是变短了？运输途中破损率有没有变化？这些问题正好可以留到下一轮访谈。

**今天写报告，明天做决策，都能回到同一份稿子里找依据。**

这项 Skill 默认只转写，不自动做摘要、翻译或润色。想进一步分析，可以把核对过的稿子作为长文，交给 [04 全书精读工作流](../full-book-deep-reading-workflow/README.md) 分节细读。

## 新手从这里开始

1. **选视频。** 第一次先选一条你有权处理、确认有字幕的 1–3 分钟 YouTube 视频。复制视频链接，一次处理一条。
2. **安装并选好保存位置。** 按[新手指南](references/setup.zh-CN.md#2-下载与安装)下载并安装。在电脑的“文档”里新建一个“视频文字稿”文件夹，和 Skill 文件夹分开放。
3. **先试字幕。** 把下面这段话发给能读取本机文件、运行脚本的 AI 助手。也可以照着[字幕试跑步骤](references/setup.zh-CN.md#3-免费字幕首次试跑)自己操作。

> 请用 YouTube 转写全文稿处理这条视频：[粘贴链接]。把结果存到“文档”里的“视频文字稿”文件夹。先检查电脑上还缺什么，一步步教我安装。这次只用已有字幕。如果取不到字幕，请停下并告诉我原因，不要改用云转写。完成后告诉我文件在哪里、还要核对什么。

[第一次使用 Skill](../docs/start-here.md) · [返回全部作品](../README.md#按任务选工具)

## 去哪里找稿子

先看 AI 或程序本次给出的文件路径。也可以打开“视频文字稿”，进入以视频编号命名的子文件夹。**同一个视频每次生成的稿件都有独立编号。**

| 看到什么 | 接下来怎么做 |
|---|---|
| `draft-编号.md` | 已生成草稿。先读正文，再对照原视频抽查开头、中间、结尾和分段衔接处。 |
| `review-required-编号.md` | 程序发现疑点。请 AI 读取 `status.json`，解释哪里需要复查，再对照视频确认。 |
| 本次未完成 | 先查中断原因。旧稿和部分缓存不能算作本次成果。 |

**请逐一核对人名、数字和准备引用的原话。** 程序能检查空稿、疑似重复和指定词缺失。即使检查通过，也可能有漏段或听错的数字。搜不到“三成”时，试试“30%”或“包装”等相关词。

[找稿与核对步骤](references/setup.zh-CN.md#6-找到并核对全文稿) · [报错怎么处理](references/setup.zh-CN.md#7-遇到问题时) · [为什么有文字还要核对](../docs/notes/transcript-completeness.md)

## 没有字幕怎么办

确认视频没有可用字幕后，可选用 Groq 或 Gemini。先确认你有权把内容交给该服务，并接受可能产生的费用。密钥只在本机配置，不要发进聊天、Issue 或截图。

| 方式 | 会把什么交给谁 |
|---|---|
| 已有字幕 | 程序向 YouTube 读取字幕，无需转写密钥，也不会把字幕再发给其他转写服务。 |
| Groq 语音转写 | 把分段音频发给 Groq。 |
| Gemini 视频链接 | 把视频链接和指定的时间范围发给 Google。 |
| Gemini 音频上传 | 另行选择后，把音频上传给 Google，处理后程序会尝试删除远端文件。 |

如果遇到访问限制、限流或普通网络故障，先停下来排查原因。不能通过切换服务绕过限制。

[服务选择、申请与配置](references/setup.zh-CN.md#1-先选路线) · [常见问题](references/setup.zh-CN.md#7-遇到问题时)

### 使用前还要知道

- 支持单条 YouTube 视频链接（以 `https://` 开头）。当前命令行不直接接收整个播放列表或本地音频。
- 现有字幕可能与视频原声的语言或措辞不同。文稿不保证区分说话人或提供逐句时间戳，也不直接导出 Word、PDF 或 SRT。
- 本版云转写需要确认视频时长，单条最长 2 小时。运行中断也可能产生费用，重试前先查状态。
- 文稿和运行记录默认保存在本机，不自动上传知识库。把稿件交给其他服务前，请确认你有权分享。不要把文稿、缓存、备份或密钥提交到 GitHub。

## 技术说明

<details>
<summary>环境、依赖和密钥</summary>

Python 3.10–3.14。见 [requirements.txt](requirements.txt) 和 [安装指南](references/setup.zh-CN.md#2-下载与安装)。请在独立环境中只安装所选方式需要的依赖。文件固定了直接依赖版本，未锁定全部间接依赖。

| 方式 | 本机依赖 | 需要的密钥 |
|---|---|---|
| 字幕 | `youtube-transcript-api` | 无需转写密钥或 YouTube Data API |
| Groq | `groq`、`yt-dlp`、`ffmpeg`、`ffprobe` | `GROQ_API_KEY` |
| Gemini 视频链接 | `google-genai`、`yt-dlp` | `GEMINI_API_KEY` 或 `GOOGLE_API_KEY` |
| Gemini 音频上传 | 同上，另需 `ffmpeg`、`ffprobe` | 同上 |

云转写选一家即可。程序只从环境变量读取密钥，无需填写 Base URL。不能直接替换成任意兼容服务的密钥。YouTube 提取有时还需要受支持的 JavaScript 运行环境，详见 [yt-dlp 文档](https://github.com/yt-dlp/yt-dlp)。

</details>

<details>
<summary>运行命令、文件位置与中断处理</summary>

在 `youtube-transcript` 目录运行。把 `<URL>` 换成视频链接，把 `<data>` 换成 Skill 文件夹之外的保存路径。

```text
python scripts/yt2md.py "<URL>" --out "<data>"
```

默认只请求字幕。明确同意所选服务的数据处理方式和费用，配置好密钥后，才选用以下云转写命令之一。

```text
python scripts/yt2md.py "<URL>" --out "<data>" --engine groq --allow-cloud --model whisper-large-v3-turbo
python scripts/yt2md.py "<URL>" --out "<data>" --engine gemini --allow-cloud --model "<你账号可用的模型>"
```

如需先用字幕、没有字幕时才转用云服务，指定 `--engine auto`，从 `--fallback groq` 和 `--fallback gemini` 中选一个，同时提供 `--allow-cloud` 和 `--model`。遇到封锁、限流、版权或安全拒绝及普通故障时停止，不切换服务。音频上传必须单独指定 `--engine gemini-upload`。

云转写使用下载器提供的时长，或通过 `--duration` 提供你已核对的秒数。单条不超过 2 小时。Gemini 链接模式按 240 秒分段，最多 40 段，每段一次请求。次数上限不能控制实际费用。请先查看服务商的价格和账户额度。

- 本次稿件保存在 `<data>/<视频ID>/`，文件名为 `draft-<唯一编号>.md` 或 `review-required-<唯一编号>.md`。可查 `status.json` 和 `runs.csv`。字幕时间数据另存为 `caption-timing.json`。
- 主程序退出码 `0` 对应 `generated-needs-review`，`2` 对应 `qc-failed`，`1` 表示失败。中断时可能留下 `incomplete` 或原有状态。请核对本次运行和文件路径。
- Gemini 链接模式可在视频、模型、时长、版本及分段设置一致时复用已保存的有效分段。其他方式重试可能重新处理。先查失败原因、服务记录和费用。
- Gemini 音频上传后，请核对 `remote-upload.json`。若清理仍显示 `pending`，需核实远端文件是否已删除。

</details>

<details>
<summary>查找关键词、核对疑点与局部修复</summary>

用 `yt_find_context.py` 查找指定词和前后文字。例如在文稿中找“三成”，把 `draft.md` 换成你的实际文件路径。

```text
python scripts/yt_find_context.py "draft.md" "三成" --ctx 80
```

对照视频确认后，如需修改局部重复，先准备 `fixes.json`。以下为虚构示例。

```json
[{"old":"甲句重复甲句，乙句","new":"甲句，乙句","probes":["甲句","乙句"]}]
```

先运行第一条预检。核实修改内容后再执行带 `--apply` 的命令，最后复查。

```text
python scripts/yt_fix_artifacts_template.py draft.md fixes.json
python scripts/yt_fix_artifacts_template.py draft.md fixes.json --apply
python scripts/yt_transcript_qc.py draft.md --anchors "甲句,乙句"
```

预检要求待替换文字只出现一次，并检查指定的前后文片段是否仍在。实际写入前会备份。脚本无法判断修改后的意思是否准确，请再次对照原视频核实。

</details>

## 变更与来源

- **v2.2.1**　明确视频链接、文稿交付和 API 要求，补充新手安装、服务选择、密钥配置与首次试跑指南。技术目录名仍为 `youtube-transcript`。
- **v2.2.0**　修复隐私、处理范围、缓存、文本截断、检查和覆盖问题。取消未经授权的云端切换和默认改写。

本项目基于提供者交付的 2.1.0 版修订，保留原 [MIT 许可](LICENSE)。本包未复制外部项目源码。以下依赖和接口资料分别适用各自的许可。本版发布前的静态检查未调用真实视频或付费账号，也未上传音频。第三方服务可用性和跨平台运行情况仍需在实际环境中验证。

- [youtube-transcript-api](https://github.com/jdepoix/youtube-transcript-api)
- [Groq Python SDK](https://github.com/groq/groq-python) · [Speech to Text](https://console.groq.com/docs/speech-to-text)
- [Google Gen AI SDK](https://github.com/googleapis/python-genai) · [Video API](https://ai.google.dev/gemini-api/docs/video-understanding)

如需[反馈问题](https://github.com/JoyZhang666/joy-agent-skills/issues)，请提供虚构或脱敏示例。不要提交真实音频、私人稿件、缓存、备份或密钥。
