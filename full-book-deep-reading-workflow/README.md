![全书精读工作流：章节笔记 · 断点续读](../assets/brand/full-book-deep-reading-workflow.svg)

# 全书精读工作流

**让 AI 逐章读完原文，陪你把一个问题聊深。**

## 读完后，你手里有什么

| 核心交付 | 你可以怎么用 |
|---|---|
| [逐章精读笔记](templates/chapter-note.md) | 梳理关键情节或主张，对照原文区分事实与 AI 的解读，留下值得追问的问题。 |
| [阅读进度与索引](templates/reading-progress-report.md) | 查看已读章节和对应笔记，下次从标记的位置继续读。 |
| [所读范围的综述](templates/full-book-synthesis.md) | 串起人物变化或作者的论证过程，找出支持你看法的证据和可能的反例。 |

AI 按你指定的范围逐章、逐节阅读。只读了两章，综述就只涵盖这两章。**逐章核对原文和笔记，确认读完整本书后，才写全书综述。**

[先试一章](#第一次用先试一章) · [安装与使用条件](#安装与使用条件) · [看小说对话](#一张车票两种读法) · [读工作报告](#换成一篇工作报告怎么读)

### 还可以按需整理

- **小说或传记**　用[人物特写](templates/character-profile.md)梳理人物关系和关键选择，沿着[主题线索](templates/theme-map.md)追踪故事的转折。
- **长文或报告**　用[分节笔记](templates/section-note.md)和[概念图](templates/concept-map.md)梳理定义、论据和结论的适用条件。
- **读书会或复盘**　根据已核对的笔记，整理[一页导读](references/completion-and-one-pager.md)和[讨论题](templates/discussion-questions.md)，从书中观点谈到自己的工作和生活。

## 一张车票，两种读法

*虚构示例。* AI 把小说结局概括为“父亲终于理解了女儿”。你却记得第 6 章那张车票。

**你问**　父亲明明反对女儿去外地读书，为什么早在争吵前三天，他就替她买好了车票？他心里一直支持女儿吗？

**AI**　车票能说明他为女儿离开做了准备。再把笔记里的三处细节连起来看。

- **第 1 章**　女儿想走，父亲说不能去。
- **第 6 章**　女儿发现了车票，出票日期比争吵早了三天。
- **第 7 章**　女儿想留下照顾他，父亲又说必须走。

> **他对去留的态度变了。可他也许从头到尾都觉得，女儿的人生该由他决定。**

**你追问**　一个人能不能既支持女儿读书，又不愿意放手？

**AI**　可以。要判断他后来有没有学会放手，我想和你找一处更有说服力的情节。**有没有哪一次，父亲明明不赞成，仍让女儿自己做了决定？**

> **我的使用体会**　我和多位读者都试过这套方法。最让我受启发的，往往是读完之后的讨论。有些细节单看并不起眼，放在一起，AI 提出的解读会让我重新思考自己对这本书的判断。

## 换成一篇工作报告，怎么读

*虚构示例。* 一份报告建议全公司取消每周例会。第 2 节说试点团队交付更快了。到第 4 节才交代，团队同时启用了每天更新的共享进度表，遇到分歧才开会。

**你问**　这份报告能证明取消例会就能提高效率吗？

**AI**　报告提到的是交付速度。试点同时改了两件事。也许是少开会节省了时间，也许是进度每天都看得见，大家不用等到周会才发现问题。单凭这份报告，分不清是哪一项起了作用。

> **回想上一次周会，有多少时间在报进度，又有多少时间在解决分歧？**

## 第一次用，先试一章

[加载这个 Skill](#安装与使用条件) 后，给 AI 一份你有权使用、它能读取的原文。下面这段话可以直接复制。

> 请用全书精读工作流，这次只读我提供文件的第一章，用中文写笔记，不要剧透后文。请标出原文位置，把书里明确写出的事实和你的推断分开。最后，挑一个最值得讨论的问题问我，等我回答再继续。把笔记和进度保存在原文件旁边。

读完后，试着挑战它一次。

> 我不同意你的解释。请在已读范围里找出最不利于你判断的细节。它会让你修改哪一句结论？

换一次对话也能接上。让能访问原文件和笔记的 AI 打开 `reading-project` 文件夹，核对进度和上次的笔记，再继续讨论或阅读。

**想读全书？** 告诉 AI 这次要读完整本。长章按原文顺序分段读，每读完一段，先保存笔记，再更新进度。遇到缺页、文字提取失败或漏读，必须标出缺口。

## 安装与使用条件

1. 打开[仓库首页](https://github.com/JoyZhang666/joy-agent-skills)，选择 **Code → Download ZIP**，解压后保留整个 `full-book-deep-reading-workflow` 文件夹。[第一次使用 Skill](../docs/start-here.md) · [返回全部作品](../README.md#按任务选工具)
2. 按你的 AI 助手支持的方式加载这个文件夹，或让它先阅读 [SKILL.md](SKILL.md)。它需要能读你指定的文件，并能保存笔记。辅助脚本需 Python 3.9 或以上版本，只用标准库，无需额外安装其他 Skill。
3. 第一次建议用 UTF-8 的 TXT 或 Markdown。EPUB 和 PDF 需要可用的文字提取工具，扫描件还需要文字识别（OCR）。如果 AI 看不到原文，请先换成可读文本。[EPUB 说明](references/epub-stdlib-ingestion-and-continuation.md) · [PDF 与扫描件](references/ocr-pdf-execution-mode.md)

笔记和进度默认保存在原文件旁的 `reading-project` 文件夹。原文件保留不变。外部识别、上传和定时续读都需要另行授权，并取决于你使用的 AI 助手是否支持。[版权与隐私](references/copyright-privacy-policy.md)

<details>
<summary>想自己运行辅助脚本？查看命令和检查方法</summary>

将有权处理的 UTF-8 文本命名为 `book.txt`，放在单独的私人试用文件夹里。每章标题独占一行，例如“第一章 出发”。从这个文件夹打开终端，把下方 `技能目录` 换成解压后 `full-book-deep-reading-workflow` 文件夹的完整路径。按本机环境替换 `python`。

```text
python "技能目录/scripts/create_reading_project.py" "book.txt"
python "技能目录/scripts/split_markdown_chapters.py" "book.txt" "reading-project/chapters"
```

以上命令只建好文件夹、按标题拆分原文。接下来让 AI 助手实际阅读，例如先试两章。

> 按 SKILL.md 精读这个文件的前两章，使用刚才拆分好的章节，建立清单和进度，把笔记保存在书旁。本次只在当前会话处理，不上传、不安排后台任务。

AI 助手按[进度保存规则](references/durable-continuity-protocol.md)初始化状态并逐章写笔记。完成后可运行以下命令。

```text
python "技能目录/scripts/build_reading_index.py" "reading-project"
python "技能目录/scripts/validate_reading_project.py" "reading-project"
```

输入缺失、状态不一致或覆盖不完整时应报告实际错误。结构校验不能证明模型理解正确，笔记仍需核对原文。

</details>

<details>
<summary>版本、验证范围与限制</summary>

Full Book Deep Reading Workflow v2.0.1 包含 15 份专题参考、10 份空白模板和 6 个辅助脚本。此版在 v2.0.0 基础上修订了隐私处理、全文拆分、路径检查、进度核对和打包范围。不含书籍原文、私人书库、聊天记录或账号凭据。

阅读与分析由你使用的 AI 助手完成。脚本可以核对文件、章节顺序和进度是否一致，理解是否准确仍需对照原文判断。本包不内置 EPUB 提取、PDF 识别、定时调度或云端交付服务。公开版复验以静态审查为主，尚未完成真实整本书、外部接口和各平台的端到端验收。

</details>

## 来源、许可与反馈

本目录由提供者提交的 2.0.0 包修订而来。原包采用 MIT 许可，版权行原样保留于 [LICENSE](LICENSE)。本次没有复制第三方书籍或外部 Skill 的正文/代码。通用结构参考 [Agent Skills specification](https://agentskills.io/specification)，标准库接口参考 [Python 文档](https://docs.python.org/3/library/)。宿主相关能力由其自身文档和许可决定。

问题可通过 [仓库 Issues](https://github.com/JoyZhang666/joy-agent-skills/issues) 反馈。请只提供虚构或脱敏的复现资料，不上传书籍原文、私人笔记和凭据。
