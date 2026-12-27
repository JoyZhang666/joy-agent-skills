# 第一次使用 Joy 的 Skill

[← 返回首页任务目录](../README.md#按任务选工具)

先选一个小任务。看完下面的准备清单，按[第 2 步](#2-下载完整目录)下载，再把[第 3 步的示例](#3-让-agent-先检查准备条件)发给你的 AI 助手。

## 1. 先选一件想完成的事

序号和首页一致。点名称看详细用法，第一次试用只准备你选的那一项。

| 序号 | 从这里开始 | 先准备什么 |
|:---:|---|---|
| 01 | [微信公众号写作助手](../kb-to-wechat-article/README.md) | 一个主题或一份资料。先写草稿，知识库和公众号连接都可跳过 |
| 02 | [横纵研究与商业尽调](../hv-analysis-joy/README.md) | 研究对象、想做的决定，以及能读资料和检索信息的 AI 助手 |
| 03 | [Get 会议行动](../getnote-meeting-actions/README.md) | 有权读取的会议原文，在 Get 官方命令行工具中登录授权 |
| 04 | [全书精读工作流](../full-book-deep-reading-workflow/README.md) | 一本有权使用的书，指定先读哪一章 |
| 05 | [YouTube 转写全文稿](../youtube-transcript/README.md) | 有权处理的视频链接和本地保存位置，优先试已有字幕 |
| 06 | [GetNote 知识库整理](../getnote-knowledge-manager/README.md) | 目标知识库、分类规则和 Get API 授权 |
| 07 | [适合手机阅读的 PDF 生成器](../mobile-pdf-report/README.md) | 一小段 Markdown 或 HTML 和电脑上的渲染环境。真实隔离渲染尚未验收 |
| 08 | [项目文件管理](../project-file-management/README.md) | 单独的测试文件夹，或明确授权整理的项目目录 |
| 09 | [课程课时台账](../class-hours-ledger/README.md) | Python 3.10+（含 SQLite）和虚构的购课、赠课、上课记录 |
| 10 | [mihomo 安装与运维](../mihomo-vpn-install/README.md) | 可管理的 Linux 环境、mihomo 程序和自己的有效节点或订阅 |
| 11 | [Crossborder Tunnel Kit](../crossborder-tunnel-kit/README.md) | 自有或获授权的 Linux 云服务器（VPS），默认无需自有域名 |
| 12 | [批量命名整理](../batch-name-curation/README.md#新手安装) | Windows、Python 3.10+ 和放有虚构文件的测试文件夹 |
| 13 | [多 Agent CRM](../multi-agent-crm/README.md#第一次使用在本机登记一条虚构客户记录) | 一台电脑、Python 3.10+（含 SQLite）和私有文件夹。可先离线试用 |

**10 和 11 怎么选？** 两项都需要 Linux 与网络基础。已有节点或订阅，想安装或排障，选 10。想用自己的 VPS 生成客户端 YAML 配置并导入，选 11。没有可用 VPS 就无法部署 11。域名、CDN、私密订阅与入口维护按需选择。国内服务绕行或语音卡顿可查[分流说明](../crossborder-tunnel-kit/references/domestic-routing.md)。

## 2. 下载完整目录

1. 打开[仓库首页](https://github.com/JoyZhang666/joy-agent-skills)。
2. 点击绿色 **Code** 按钮，再点击 **Download ZIP**。
3. 下载后先解压，找到你选中的项目文件夹，例如 `youtube-transcript`。
4. 保留整个项目文件夹，里面的脚本、操作说明和模板可能都要用到。单独复制 `SKILL.md` 容易漏掉这些文件。

不必安装 GitHub Windows 客户端。如果你的 Agent 能读取本地文件，可以先把解压后的项目完整路径告诉它。是否能自动发现 Skill、技能应该安装到哪个目录，取决于你使用的 Agent；不要猜路径。

## 3. 让 Agent 先检查准备条件

在电脑上另建一个仅自己可访问、不会同步到网盘的文件夹，例如“Skill 试用”。把它放在解压出的仓库文件夹外面，用来保存测试结果。

把下面三处方括号里的内容换成你的选择，再发给能读取本机文件的 AI 助手。例如在 Windows 中，打开目标文件夹，点击窗口上方的地址栏，按 `Ctrl+C` 复制路径。

> 请先阅读 [解压后选中的项目文件夹] 里的 README.md 和 SKILL.md。我的目标是 [例如，用虚构客户试一次 CRM]。请逐步检查需要的资料、软件和权限，缺什么就教我怎么准备。请先用虚构资料做一次小测试，若需要真实资料请告诉我最少要提供什么。结果存到 [刚建的“Skill 试用”文件夹路径]。遇到付费、发送数据给外部服务或修改现有资料的步骤，请先说明影响，等我确认。

如果 Agent 无法读取本地文件、执行所需脚本或调用指定服务，它会停在相应步骤。安装 Skill 不会自动补齐这些能力。项目 README 中的 Python 等要求，可以请 Agent 检查并解释后再安装。

## 4. 如需 API，按对应指南配置

API 是软件调用服务的入口，API Key 是访问凭据。**先看你选的任务是否需要密钥。**

- **公众号写作、横纵研究** 基础写作或研究不要求本包专用 API Key。公众号送草稿箱是可选步骤，按[公众号新手指南](../kb-to-wechat-article/references/getting-started.md)单独准备。研究工具见[安装指南](../hv-analysis-joy/references/setup.md)。
- **视频全文稿** 已有字幕路线不需要转写 API Key。需要云转写时，按[新手配置教程](../youtube-transcript/references/setup.zh-CN.md)选择服务、申请、配置并完成小样本验证。服务额度与价格以服务商当前页面为准。
- **GetNote 知识库整理** 需要自己的 Get API Key、Client ID 和相应权限，详见[依赖与使用](../getnote-knowledge-manager/README.md#依赖与使用)。Get 会议行动使用 Get 官方 CLI 的授权流程，请按[会议行动指南](../getnote-meeting-actions/README.md#开始使用)登录。
- **课程台账、项目文件管理、批量命名整理** 辅助工具无需外部业务 API。AI 助手自身的账号和模型费用另计。
- **多 Agent CRM** 在一台电脑上用本地数据库即可试用，无需飞书或云服务器。若用飞书，需联网并单独授权。跨电脑协作需要配置身份验证连接，当前版本尚未实测跨电脑部署。[环境与依赖](../multi-agent-crm/README.md#环境与依赖)

密钥和订阅链接优先按对应指南保存在本机私有位置。请勿写进公开文档、Issue、截图或提交记录。求助前先遮住凭据和私人路径。订阅链接的填写方法见 [mihomo 操作指南](../mihomo-vpn-install/references/server-vpn-authorization-workflow.md#如何提供订阅链接)。

## 5. 先完成一个小样本，再核对结果

用虚构资料或有权处理的一小段内容，按所选任务核对结果。

1. **公众号写作** 核对标题、提纲、草稿和资料来源，先不用送草稿箱。
2. **横纵研究** 对照[虚构供应商简报](../hv-analysis-joy/examples/synthetic-supplier/decision-brief.md)，看事实、推断和待核验事项是否分开。
3. **会议行动** 每项待办都能回到原文。原文没说的负责人和时间应保留“待确认”。
4. **全书精读** 选一章，检查笔记能否找到原文，下次能否接着读。
5. **视频全文稿** 打开 `.md` 文件，对照开头、结尾和中间几处，留意中断或待复核标记。
6. **知识库整理** 先看分类建议，逐条核对目标知识库，确认后再归档。
7. **手机 PDF** 用短文核对中文、分页和手机阅读效果。生成文件不能证明隔离渲染已通过验收。
8. **项目文件管理** 从测试文件夹生成索引，逐项点开，核对能否找到原文件。
9. **课程课时台账** 试填购入 10 节、赠送 2 节、上课 1 节，余额应为 11 节。
10. **mihomo** 先检查配置，再按授权验证连接。语法检查通过后，仍要核对实际连通性。
11. **Tunnel Kit** 在兼容客户端导入个人 YAML，核对实际连接和目标应用能否使用，保留恢复步骤。
12. **批量命名整理** 先看完整的新旧名称清单。批准执行后核对文件内容、修改时间和回滚预览。
13. **多 Agent CRM** 用[虚构客户“示例工坊”](../multi-agent-crm/README.md#第一次使用在本机登记一条虚构客户记录)做预检。`dry_run` 表示只做检查。授权保存后，再查客户记录和修改历史，核对经办的 AI 助手和记录来源。

看到“脚本运行结束”还不等于结果正确。确认交付物确实存在、范围正确、能打开，再逐步扩大使用范围。

## 遇到问题怎么描述

可以向 Agent 说明：“我选的是哪个项目、停在第几步、屏幕上的报错、希望得到什么”。公开反馈使用[仓库 Issues](https://github.com/JoyZhang666/joy-agent-skills/issues)，仅附虚构或脱敏示例。

