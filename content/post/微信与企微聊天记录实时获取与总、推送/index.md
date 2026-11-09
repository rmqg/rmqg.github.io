---
title: "微信与企微聊天记录实时获取与总结、推送"
description: "介绍一套面向 Linux 服务器的自托管微信、企业微信与 QQ 聊天记录实时获取、增量导出、群聊日报生成、每 10 分钟重要消息分级推送及自动运维开源工具链。"

date: 2026-11-09T21:25:46+08:00
lastmod: 2026-11-09T21:40:00+08:00

categories:
  - 项目
  - 技术
  - 折腾
tags:
  - 开源
  - 微信
  - 企业微信
  - Linux
  - Docker
  - AI
  - DeepSeek Harness
  - Bark
---

## 人类写的废话

最近瞎折腾搓了一套轮子：

- **[rmqg/wechat-export-send](https://github.com/rmqg/wechat-export-send)**：可以实现实时获取微信的消息（包括群聊和私聊，支持文本、图片、文件、链接、引用、合并转发等所有常见消息类型），并可以实现向指定会话发送文字与图片消息。
- **[rmqg/wecom-export](https://github.com/rmqg/wecom-export)**：可以实现获取企业微信消息的功能（同上，但未开发发送功能，需要的话可以自行二次开发）。
- **[rmqg/chat-digest](https://github.com/rmqg/chat-digest)**：一个分析总结微信聊天记录（可指定群聊）并定时（比如每日凌晨五点总结前一天的消息）或自行指定时间区间的项目；结合 `wechat-export-send` 可以实现在群聊中监听群友的 `@总结` 请求并自动发送到群聊中，同时提供了对微信和 QQ（OneBot v11）的支持。
- **[rmqg/server-autoops](https://github.com/rmqg/server-autoops)**：一个基于 [DeepSeek Harness (`dsh`)](https://github.com/deepseek-ai/deepseek-harness) 的轻量化自动运维项目，**巡查整套项目（包括消息导出、处理、日报生成与发送全链路）**，在出 bug 时自动拉起受限 `dsh` 智能体进行排障修复，并支持可选配置 [Bark](https://github.com/Finb/Bark)（[Finb/Bark](https://github.com/Finb/Bark)）来报告每日运维汇总、需要人工扫码介入、服务熔断及故障恢复等状态。
- **[rmqg/wechat-wecom-monitor](https://github.com/rmqg/wechat-wecom-monitor)**：一个实时推送微信、企微重要消息的项目，配合 `wechat-export-send` 与 `wecom-export` 使用；重要消息推送**只实测过作者的生产环境配置——配合 muse 每 10 分钟扫描一次新增消息并按手册推送重要消息**（若想使用其他推送方案或脱离 Agent 运行，可参考项目内的 `classify()` 与判定手册模板自行二次开发）。

> [!NOTE]
> 因为项目是完全 vibe 出来的，可能存在小 bug ，有 bug 可自行使用 Agent 修复（或者添加作者联系方式拷打作者）。

{{<link title="wechat-export-send · 微信实时导出与消息发送" link="https://github.com/rmqg/wechat-export-send">}}

{{<link title="wecom-export · 企业微信 KVM 虚拟机实时导出" link="https://github.com/rmqg/wecom-export">}}

{{<link title="chat-digest · 群聊日报生成与本机报告网站" link="https://github.com/rmqg/chat-digest">}}

{{<link title="wechat-wecom-monitor · 微信/企微重要消息分级巡检与推送" link="https://github.com/rmqg/wechat-wecom-monitor">}}

{{<link title="server-autoops · 白名单策略驱动的服务器自动运维" link="https://github.com/rmqg/server-autoops">}}

---

## AI 写的项目小结

如果把每天涌入微信、企业微信和 QQ 的几十个群聊与私聊看作一条永不停歇的数据流，真正让人头疼的往往是两件事：**白天怕漏掉老师、辅导员、课题组或家人的紧急通知（信噪比极低），晚上又没精力爬完几百上千条群聊消息去拼凑发生了什么。**

这套开源方案没有把所有功能塞进一个臃肿的单体黑盒，而是按照 Unix 哲学的“单一职责 + 标准接口”拆成了 **五个可以独立运行、又能无缝咬合的 MIT 开源仓库**。

### 一、整体架构：用两个轻量接口串起五座积木

五个仓库之间不共享数据库，也不强绑定在同一个容器里，而是通过两套极简的标准接口（[`CONTRACT.md`](https://github.com/rmqg/wechat-export-send/blob/main/docs/CONTRACT.md)）解耦联调：

1. **接口 1：`chat-export/v1`（只追加增量导出目录接口）**：由上游采集器（`wechat-export-send`、`wecom-export`）产出，包含原子替换的 `manifest.json`、按会话拆分的增量消息流 `conversations/<id>.jsonl`、成员表 `members/<id>.json`（含按内容寻址的头像路径）以及 `media/<sha256>` 媒体库。
2. **接口 2：`chat-send/v1`（幂等发送命令接口）**：由 `wechat-export-send` 提供标准 CLI 接口，供下游（如 `chat-digest`）传入 `--to`、`--text`/`--image` 与 `--request-id` 幂等键往群里发文字或长图，返回严格区分的四种状态——`sent`（确认送达）、`failed`（提交前失败，可安全重试）、`unknown`（已提交或状态不明，**严禁自动重发**以免刷屏群聊）、`dry_run`（仅校验会话与草稿框，不点发送）。

![图 1：五仓库协同架构与接口数据流图](five-repos-architecture.png)
*▲ 图 1：五仓库自上而下协同架构图。上游 `wechat-export-send` 与 `wecom-export` 将微信、企微消息增量导出为统一的接口 1（`chat-export/v1`）；下游 `chat-digest` 定时或按需生成群聊日报并通过接口 2（`chat-send/v1`）投递回群，`wechat-wecom-monitor` 配合 `muse` 每 10 分钟扫描新增消息并推送重要提醒；底层 `server-autoops` 基于 `dsh` 巡查整套项目并可选通过 Bark 报告运维状态。*

### 二、五个仓库各自解决了什么工程痛点？

| 仓库 | 当前版本 | 核心职责 | 关键实现与防踩坑设计 |
|---|---|---|---|
| **[wechat-export-send](https://github.com/rmqg/wechat-export-send)** | `v1.0.0` | Linux 容器挂微信、SQLCipher 密钥提取、只读增量导出、X11 消息与图片发送 | 源数据库与 `-wal` 全程只读打开，WAL 仅应用到最后一个合法 commit 帧；导出容器默认 `--network none` 断网运行，头像下载拆到仅放行头像域名的受限步骤；每次导出自动比对最新头像链接与本地更新时间，并在日报生成前支持 `refresh-avatars` 优先刷新发言者头像；X11 发送器内置搜索下拉框瞬态窗口宽限期与超过 16.8 MB 大图的 ICCCM `INCR` 分块剪贴板传输。 |
| **[wecom-export](https://github.com/rmqg/wecom-export)** | `v0.1.0` | Docker + QEMU/KVM 运行 Windows 虚拟机常驻企业微信，提取密钥并导出 `chat-export/v1` | 针对企业微信 32 位客户端在无 IA32 宿主机内核下难以稳定运行的问题，采用 KVM 虚拟机方案；解密模块参照 `SQLite3MultipleCiphers`（MIT）公开规范以 clean-room 方式重写；客户机配置 `NoAutoRebootWithLoggedOnUsers=1` 防止夜间更新重启中断采集，配合宿主机 tar 流增量同步。 |
| **[chat-digest](https://github.com/rmqg/chat-digest)** | `v2.0.0` | 消费微信/企微接口 1（`chat-export/v1`）或直连 QQ（OneBot v11），生成每日**简报**与**回顾**两版报告（HTML + PNG）及群内 `@总结` | `v2.0.0` 采用 clean-room 全新设计的**浅紫简约风**渲染器（Resource Han Rounded 开源字体，手机竖屏紧凑排版，长图体积与高度缩减约 45%）；支持图片视觉描述、WXGF（HEVC）解码与链接正文摘要作为“辅助证据”；默认自带零外部依赖的本机密码报告网站（`./bin/chat-digest site`），同时保留远端发布与原图回源模式；调用接口 2（`chat-send/v1`）投递日报，投递看门狗支持可选配置 [Bark](https://github.com/Finb/Bark) 告警。 |
| **[wechat-wecom-monitor](https://github.com/rmqg/wechat-wecom-monitor)** | `v0.1.0` | 每 10 分钟扫描微信（主号+小号去重）与企微新增消息，提取 PDF/DOCX/XLSX/TXT 附件正文，识别 `CALL / DIGEST / IGNORE` 重要消息 | 包含 `wechat/`（`wechat_check.py` 本地库解密、去重、附件解析与关系表提取）、`wecom/`（`wecom_check.py` 增量拉取与 `classify()` 参考实现）和 `digest-bot/`；**重要消息判定与推送仅实测过作者的生产配置——由 muse 每 10 分钟扫描一次新消息并按判定手册推送提醒**；未开发推送到 Bark，如需脱离 Agent 或改用其他推送渠道，可参照 `wecom_check.py` 的 `classify()` 与 `docs/monitor-manual-TEMPLATE.md` 自行二次开发。 |
| **[server-autoops](https://github.com/rmqg/server-autoops)** | `v0.1.0` | 基于 [DeepSeek Harness (`dsh`)](https://github.com/deepseek-ai/deepseek-harness) **巡查整套项目（涵盖消息导出、处理、日报与发送全链路）**，在严格白名单策略（`policy.json`）约束下自动排障修复 | `dsh` 智能体容器无宿主机 root 权限，所有修复动作必须通过宿主机 Broker 校验服务名与命令白名单；内置 1h→24h 指数退避熔断器、短路径 `AF_UNIX` 套接字兼容、上线切换时一键抑制误告警的 `maintenance on/off` 维护模式；支持**可选配置 [Bark（Finb/Bark）](https://github.com/Finb/Bark)**（或自建 [bark-server](https://github.com/Finb/bark-server)）报告每日运维汇总（`daily`）、需人工扫码介入（`needs_scan`）、服务熔断（`breaker`）及看门狗故障/恢复通知（默认 `passive` 静默推送）。 |


### 三、实机运行界面与日报渲染效果预览

#### 1. 容器与虚拟机网页控制台实机画面（隐私内容已打码脱敏）

在实际部署中，微信与企业微信客户端均常驻运行在服务器后台，平时完全不需要人工干预；仅在首次部署扫码登录或偶尔需要查看客户端状态时，通过浏览器打开网页控制台即可操作：

![图 2：wechat-export-send 在 Linux Docker 容器内运行的微信桌面网页控制台实机截图（已脱敏）](wechat-container-real.png)
*▲ 图 2：`wechat-export-send` 实机运行画面。Linux 微信客户端运行在隔离的 Docker 容器虚拟桌面中，通过浏览器 `noVNC / Selkies` 即可远程扫码登录；后台每 2 分钟对 SQLCipher 数据库做一次只读快照增量导出，并在需要发送日报时通过 X11 幂等驱动窗口完成投递（图中 IP、群名、头像与聊天内容均已打码脱敏）。*

![图 3：wecom-export 在 QEMU/KVM Windows 11 虚拟机中常驻运行的企业微信网页控制台实机截图（已脱敏）](wecom-vm-real.png)
*▲ 图 3：`wecom-export` 实机运行画面。由于企业微信客户端为 32 位程序，项目通过 Docker + QEMU/KVM 运行轻量 Windows 11 虚拟机常驻挂机，关闭睡眠并配置 `NoAutoRebootWithLoggedOnUsers=1` 防止夜间更新重启；虚拟机内计划任务每分钟增量解密本地库，由 Linux 宿主机通过 tar 流同步为标准 `chat-export/v1` 目录（图中会话、群成员与背景水印均已打码脱敏）。*

#### 2. `chat-digest v2.0.0` 浅紫简约风日报长图与本机报告网站（虚构合成数据）

`chat-digest v2.0.0` 将群聊日报的 PNG 长图与本机报告网站统一为高对比度的**浅紫简约风**（`#B8A9E8` 点缀色 + `#5F4DA8` 正文强调色，达到 WCAG AA 标准）。以下三张预览图均由仓库自带的 `./bin/chat-digest demo` 使用完全虚构的“星河读书会”合成数据生成：

![图 4：chat-digest v2.0.0 浅紫简约风简报 PNG 长图渲染效果（虚构合成数据）](digest-lavender-brief.png)
*▲ 图 4：`chat-digest v2.0.0` 生成的「群聊日报 · 简报」PNG 长图（直接发往微信群/QQ 群的版本）。包含消息总量、参与成员、高峰时段、全天消息节奏折线、分时段话题讨论要点、群友金句以及按发言 Token 数统计的活跃榜，版式针对手机竖屏阅读做了紧凑优化，高度相比旧版缩减约 45%。*

![图 5：chat-digest 本机密码报告网站首页列表（虚构合成数据）](digest-site-home.png)
*▲ 图 5：`chat-digest` 内置的本机密码报告网站（`./bin/chat-digest site --serve`）首页列表。仅使用 Python 标准库即可在 `127.0.0.1` 启动带密码认证的报告归档站，按日期列出每一期的「简报」与「回顾」入口。*

![图 6：chat-digest 网页端单篇日报详情页（虚构合成数据）](digest-web-report.png)
*▲ 图 6：网页端单篇日报详情页。与 PNG 长图保持同一套浅紫简约视觉语言，同时每个话题和每条群友金句下方均可点击「来源 · N 条消息」直接展开核对原始聊天记录与关联图片，防止 AI 总结出现幻觉或遗漏细节。*
### 四、开箱体验：5 分钟零账号离线演示

为了不让想试试看的朋友一上来就被“装客户端、提密钥、配 Docker、填 API Key”劝退，五个仓库全部配备了交互式安装向导 `./install.sh`（同时支持 `--non-interactive` 与 `--config` 答案文件）、自带修复命令提示的 `doctor` 自检工具，以及**完全不联网、不需要任何微信/企微账号或模型 API Key 的离线合成数据演示（`demo`）**。

随便克隆其中任何一个仓库，在一台有 Python 3 的 Linux 机器上只需三行命令就能跑通完整闭环：

```sh
git clone https://github.com/rmqg/chat-digest.git
cd chat-digest
./install.sh --non-interactive
```

所有的 Release 压缩包均由 GitHub Actions 通过与本地完全相同的 `scripts/build-release.sh` 构建，附带 `SHA256SUMS` 与 GitHub 官方构建来源证明（可使用 `gh attestation verify <tarball> --repo rmqg/<repo>` 验证签名）。如果你也有一台吃灰的 Linux 服务器或软路由/NAS，欢迎拿这套积木搭一套属于自己的消息流管家～