---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: "zh"
---

{% raw %}
> 从 47 条内容中筛选出 19 条重要资讯。

---

**科技新闻**
1. [GitHub 仓库发布 Langlands 互反性证明](#item-tech-news-1) ⭐️ 10.0/10
2. [glibc 爆出存在 26 年的本地提权漏洞](#item-tech-news-2) ⭐️ 9.0/10
3. [谷歌确认 Gemini 模型代码遭未经授权窃取](#item-tech-news-3) ⭐️ 9.0/10
4. [Linux 内核发现 ConfusedTCP 远程内存损坏漏洞](#item-tech-news-4) ⭐️ 9.0/10
5. [Telegram 开源 TinyASR 语音识别模型，支持 75 种语言](#item-tech-news-5) ⭐️ 8.0/10
6. [SpaceX 申请部署 605 颗“月链”卫星以构建地月通信网络](#item-tech-news-6) ⭐️ 8.0/10
7. [字节跳动发布 SeedWorld 世界模型，实现实时交互虚拟世界生成](#item-tech-news-7) ⭐️ 8.0/10
8. [开源 RAG 引擎 RAGFlow 持续获得开发者关注](#item-tech-news-8) ⭐️ 7.0/10
9. [40C3 演讲：隐私应被视为实现社会目标的手段而非终点](#item-tech-news-9) ⭐️ 7.0/10
10. [在 40C3 大会上展示的 10M 参数交互式语言模型训练项目](#item-tech-news-10) ⭐️ 7.0/10
11. [微信 Windows 端 wcprobe.dll 被指包含 113 项设备检查](#item-tech-news-11) ⭐️ 7.0/10
12. [谷歌 Gemini 测试端侧离线对话功能及 Gemma 4 模型下载](#item-tech-news-12) ⭐️ 7.0/10
13. [美国 NHTSA 将特斯拉门把手调查范围扩大至 370 万辆](#item-tech-news-13) ⭐️ 7.0/10
14. [索尼更新隐私政策，允许使用 PlayStation 用户数据训练 AI](#item-tech-news-14) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 引入 Cloud TPU 后端支持](#item-tech-blog-1) ⭐️ 5.0/10

**财经新闻**
1. [中国发布 2027 年设备更新与消费品以旧换新补贴政策](#item-finance-news-1) ⭐️ 8.0/10
2. [中国发布城市基础设施建设“十五五”规划](#item-finance-news-2) ⭐️ 8.0/10
3. [英伟达面临客户多元化采购压力](#item-finance-news-3) ⭐️ 8.0/10
4. [预测市场面临 2027 年监管与法律挑战](#item-finance-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [GitHub 仓库发布 Langlands 互反性证明](https://github.com/constantterm/gln) ⭐️ 10.0/10

一个名为 constantterm/gln 的 GitHub 仓库近日发布了一份关于数域上 GL\_n 的 Langlands 互反性证明。该证明若经学术界验证成立，将解决包括广义黎曼猜想、模性猜想及权重-单值猜想在内的多项重大数学难题。

hackernews · eab- · 12月29日 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**「Langlands 纲领背景」** Langlands 纲领是由数学家 Robert Langlands 提出的系列猜想，旨在建立数论、自守形式理论与几何学之间的深层联系。该纲领是现代数学的核心研究领域，其目标包括将 Fermat 大定理所涉及的模性猜想推广至更广泛的数域情形。

**「数学研究范式的潜在转变」** 该证明的出现可能标志着数学研究范式的重大转变，即从传统的长期攻关模式转向基于形式化验证的快速突破。若该结果被证实，它将直接确立数论中多个核心猜想的有效性，并为后续的代数几何与表示论研究提供统一的理论框架。

**「学术界与社区反应」** 社区讨论指出，该仓库内容可能源自数学家 Alpoge 及其合作者，且其格式特征与此前流传的匿名版本高度吻合。评论者普遍认为，如果该证明经得起同行评审，将是数学史上里程碑式的进展。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Langlands_program">Langlands program - Wikipedia</a></li>
<li><a href="https://github.com/constantterm/gln">GitHub - constantterm /gln · GitHub</a></li>
<li><a href="https://www.math.uwaterloo.ca/~mrubinst/langlands_gln/">The Langlands program over number fields: the Lean repository ...</a></li>

</ul>
</details>

**标签**: `#mathematics`, `#number-theory`, `#langlands-program`, `#research`

---

<a id="item-tech-news-2"></a>
### [glibc 爆出存在 26 年的本地提权漏洞](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 9.0/10

研究人员发现了一个存在于 GNU C 库（glibc）中长达 26 年的本地特权升级漏洞（CVE-2026-136270）。该漏洞源于对 OUTPUT\_CHARSET 环境变量的不安全处理，使得攻击者能够在特定条件下绕过限制并在受影响的系统上获得 root 权限。目前相关安全分析指出，部分主流 Linux 发行版受此影响，暂未披露通用的公开利用脚本。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** glibc 作为 Linux 系统中最核心的 C 语言基础库，长期承担着底层环境变理解析与字符串处理等关键任务。过去在处理特权程序时，部分敏感环境变量已被列入黑名单或进行了过滤，但诸如 OUTPUT\_CHARSET 等遗留接口未能在 setuid 执行上下文中被正确限制，从而引发了长期的安全隐患。

**「社区讨论」** 评论者指出，这类由复杂的字符串操作和遗留环境变量检查遗漏引发的漏洞，再次凸显了传统 C 语言基础软件栈中固有的安全风险。部分用户认为，底层基础设施的复杂性或将促使行业未来加速探索更为安全可靠的替代方案。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug , CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://xtralinux.org/news/glibc-cve-2026-136270-output-charset-privilege-escalation/">26 - Year - Old glibc OUTPUT _ CHARSET Flaw... — xtralinux.org</a></li>

</ul>
</details>

**标签**: `#security`, `#glibc`, `#linux`, `#vulnerability`, `#c-programming`

---

<a id="item-tech-news-3"></a>
### [谷歌确认 Gemini 模型代码遭未经授权窃取](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 9.0/10

谷歌确认其托管 Gemini 4 Hydrogen 和 Gemini 4 Carbon 模型代码的独立云测试环境于 12 月 24 日至 25 日遭到入侵。攻击者利用受损的员工凭据获取了上述两款已发布模型的代码副本，但谷歌表示未发现模型被篡改、内部人员参与或用户数据泄露的迹象。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景信息」** 随着 AI 行业竞争加剧，针对 AI 公司模型代码的窃取及模型蒸馏尝试呈现持续增长趋势。谷歌此次事件发生在其强调零信任安全架构的背景下，引发了外界对大型科技公司如何保护核心 AI 资产的关注。

**「影响与应对」** 此次代码泄露可能导致 Gemini 模型的架构细节被公开，从而增加模型被逆向工程或蒸馏的风险。谷歌目前已阻断攻击者访问权限，并正配合执法部门进行调查。

**「社区讨论」** 社区成员对谷歌主动披露此次未涉及用户数据的安全事件表示惊讶，并讨论了该事件对模型知识产权保护的长期影响。部分用户质疑在零信任安全体系下，为何员工凭据仍能导致如此规模的敏感代码泄露。

**标签**: `#AI Security`, `#Google`, `#Data Breach`, `#Intellectual Property`, `#Machine Learning`

---

<a id="item-tech-news-4"></a>
### [Linux 内核发现 ConfusedTCP 远程内存损坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 9.0/10

Linux 内核中被发现存在一个名为 ConfusedTCP 的远程内存损坏漏洞（CVE-2026-157840），该漏洞允许未经身份验证的远程攻击者触发内核越界读取，并将读取的值用作增量指针。此漏洞影响 Linux 内核的默认配置，可能导致系统不稳定或潜在的权限提升风险。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景信息」** ConfusedTCP 漏洞存在于 Linux 内核的 IP/TCP 协议栈中，该协议栈负责处理网络数据包的传输与路由。由于内核代码库极其庞大且复杂，网络协议栈的实现往往成为安全研究人员关注的重点，此前已多次发现涉及 IPv6 处理逻辑的类似安全缺陷。

**「影响与缓解」** 该漏洞对运行默认配置的 Linux 系统构成直接威胁，建议系统管理员尽快关注内核更新。在补丁部署前，用户可通过配置 iptables 规则（如丢弃特定的 ICMP 目标不可达数据包）来缓解潜在的攻击风险。

**「社区讨论」** 社区成员讨论了大型内核代码库维护的复杂性，认为随着代码行数增加，修复漏洞的同时往往会引入新的安全隐患。此外，用户还指出了邮件列表存档中 iptables 命令格式的错误，并提供了修正后的命令以供参考。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote...</a></li>

</ul>
</details>

**标签**: `#Linux Kernel`, `#Cybersecurity`, `#Vulnerability`, `#Networking`, `#Kernel Security`

---

<a id="item-tech-news-5"></a>
### [Telegram 开源 TinyASR 语音识别模型，支持 75 种语言](https://github.com/dkaraush/tinyasr) ⭐️ 8.0/10

Telegram 已在 GitHub 和 Hugging Face 上开源了 TinyASR 语音识别模型，该模型支持 75 种语言及脚本变体。通过采用 INT4 量化技术，模型体积被压缩至 30-38 MiB，能够高效运行在手机、电脑及浏览器（WebAssembly）等端侧设备上。

telegram · zaihuapd · 12月29日 16:11

**「技术背景」** Telegram 此前在 13.3 版本中引入了基于 Rust 引擎的端侧语音转文字功能，实现了离线语音听写与实时字幕。该模型通过 Telegram 客户端在运行时动态下载，并存储于本地以供离线调用。

**「开发者应用价值」** 由于 TinyASR 具备极小的内存占用（约 46 MB RAM）和跨平台兼容性，开发者可将其直接集成至各类轻量级应用中，无需依赖云端 API 即可实现低延迟的本地语音识别功能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR/blob/main/README.md">README.md · TelegramMessenger/ TinyASR at main</a></li>
<li><a href="https://github.com/aminghaseminia/telegram-offline-asr-tinyasr">GitHub - aminghaseminia/ telegram -offline- asr - tinyasr : Telegram ...</a></li>
<li><a href="https://mykreatool.com/en/news/telegram-13-3-ai-speech-recognition">Telegram 13.3: On-Device Voice Typing in Rust — MyKreaTool</a></li>

</ul>
</details>

**标签**: `#Artificial Intelligence`, `#Speech Recognition`, `#Edge Computing`, `#Open Source`, `#Machine Learning`

---

<a id="item-tech-news-6"></a>
### [SpaceX 申请部署 605 颗“月链”卫星以构建地月通信网络](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 8.0/10

SpaceX 已向美国联邦通信委员会（FCC）提交申请，计划部署由 605 颗卫星组成的“Lunarlink”网络，旨在为月球表面及地月空间航天器提供通信、导航及成像服务。该系统包含 288 颗环月卫星和 317 颗地月空间中继卫星，单颗卫星重约 2500 公斤，设计寿命为 5 年，将由星舰负责发射部署。

telegram · zaihuapd · 12月29日 16:39

**「地月通信基础设施建设背景」** 随着人类探索月球活动的增加，建立稳定、高带宽的地月通信链路已成为支持载人航天及月面长期驻留的关键基础设施需求。SpaceX 此次申请旨在通过扩展其现有的星链技术架构，为深空任务提供专用网络支持。

**「对月球任务的通信支持」** 该系统的部署将显著提升月球车遥控、月面导航以及载人航天器数据传输的可靠性，为星舰等航天器在执行地月往返任务时提供持续的通信中继保障。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.yahoo.com/technology/articles/spacex-seeks-fcc-approval-605-201700381.html?fr=sycsrp_catchall">SpaceX Seeks FCC Approval for 605 Satellite &quot;Lunarlink ...</a></li>
<li><a href="https://www.wesh.com/article/spacex-fcc-approval-lunarlink-satellite-network/74810323">SpaceX seeks FCC approval for 605-satellite LunarLink network</a></li>
<li><a href="https://interestingengineering.com/space/spacex-lunarlink-satellite-network-moon-fcc-approval">SpaceX seeks FCC approval for 605-satellite Lunarlink network ...</a></li>

</ul>
</details>

**标签**: `#SpaceX`, `#Satellite Communications`, `#Space Infrastructure`, `#Lunar Exploration`, `#Networking`

---

<a id="item-tech-news-7"></a>
### [字节跳动发布 SeedWorld 世界模型，实现实时交互虚拟世界生成](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 8.0/10

字节跳动 Seed 团队于 12 月 29 日发布了 SeedWorld 1.0 Preview 世界模型，该模型支持通过提示词或图片生成可实时交互的虚拟环境。在五项公开物理预测基准测试中，该模型以 61.00 分的成绩位居首位，超过了此前 55.10 分的最佳记录。目前该预览版仅向受邀企业开放，其他用户需申请候补。

telegram · zaihuapd · 12月30日 03:04

**「背景信息」** SeedWorld 是字节跳动 Seed 模型家族的最新成员，旨在从传统的提示词驱动转向可编程的世界模型。此前该团队已推出 Seed2.1 系列模型，专注于通用智能体与代码工程能力的提升。

**「应用影响」** SeedWorld 具备视角、物体运动及事件的精确控制能力，并支持同步生成音频，其在物理预测方面的表现可用于训练机器人，从而提升机器人在真实环境中的任务成功率。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://seed.bytedance.com/en/">ByteDance Seed</a></li>
<li><a href="https://seed.bytedance.com/en/models">Seed Models - seed.bytedance.com</a></li>
<li><a href="https://research.doubao.com/en/seedworld">ByteDance Seed</a></li>

</ul>
</details>

**标签**: `#Generative AI`, `#World Models`, `#ByteDance`, `#Robotics`, `#Computer Vision`

---

<a id="item-tech-news-8"></a>
### [开源 RAG 引擎 RAGFlow 持续获得开发者关注](https://github.com/infiniflow/ragflow) ⭐️ 7.0/10

RAGFlow 是一个开源的代理原生（agent-native）检索增强生成引擎，旨在为复杂的文档检索和生成工作流提供基础设施支持。该项目采用 Go 语言编写，目前在 GitHub 上已积累超过 96,000 个星标，并持续获得开发者社区的广泛关注。

github · infiniflow · 12月30日 03:15

**「背景信息」** RAGFlow 结合了深度文档理解与代理能力，通过 API 网关、服务层、工作节点层和存储层的分层架构，为企业级 AI 应用提供可靠的上下文基础设施。该项目最初定位为 RAG 引擎，现已演进为支持 AI 代理的综合上下文引擎。

**「技术影响」** RAGFlow 的开源策略使其成为企业构建文档驱动型对话 AI 的重要工具，开发者可以利用其端到端的 RAG 解决方案降低构建复杂上下文层的技术门槛。随着其从数据库向上下文引擎的演进，该项目正逐步成为企业级 AI 基础设施的重要组成部分。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/infiniflow/ragflow">GitHub - infiniflow/ragflow: RAGFlow is an agent-native ...</a></li>
<li><a href="https://deepwiki.com/infiniflow/ragflow/3-system-architecture">System Architecture | infiniflow/ragflow | DeepWiki</a></li>
<li><a href="https://medium.com/@infiniflowai/all-you-need-to-know-about-rag-past-present-and-future-e3dd8c7ae641">All you need to know about RAG: Past, Present, and Future</a></li>
<li><a href="https://www.houdao.com/d/12499-Interview-with-Yingfeng-Zhang-of-InfiniFlow-RAGFlow-s-OpenSource-Rise-and-Global-Journey">Interview with Yingfeng Zhang of InfiniFlow: RAGFlow&#x27;s Open ...</a></li>

</ul>
</details>

**标签**: `#RAG`, `#LLM`, `#Open Source`, `#Data Infrastructure`, `#Artificial Intelligence`

---

<a id="item-tech-news-9"></a>
### [40C3 演讲：隐私应被视为实现社会目标的手段而非终点](https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal) ⭐️ 7.0/10

在第 40 届混沌通信大会（40C3）上，演讲者提出隐私不应被视为最终目标，而应被视为实现更广泛社会目标的手段。该演讲挑战了当前技术界过度依赖隐私增强技术（PETs）作为解决所有问题的万能方案的现状，呼吁重新审视隐私在社会治理与技术伦理中的定位。

hackernews · layer8 · 12月29日 19:14 · [社区讨论](https://news.ycombinator.com/item?id=51108394)

**「背景信息」** 近年来，隐私保护已从少数活动家的诉求演变为监管、科研及产品开发的核心议题。随着隐私增强技术（PETs）的普及，学术界和工业界在隐私保护的定义与实现路径上投入了大量资源。

**「对技术实践的影响」** 该观点促使开发者和政策制定者重新评估隐私保护技术的局限性，即单纯的技术手段无法解决算法成瘾或商业滥用等深层社会问题，从而推动行业从单纯的技术防御转向更全面的伦理与社会影响考量。

**「社区讨论摘要」** 社区成员对隐私是否应被视为“手段”存在分歧。部分用户认为，在隐私权正遭受大规模侵蚀的现实环境下，讨论其哲学定义显得脱离实际；另有观点指出，将隐私视为手段可能导致人权被工具化，从而陷入功利主义的陷阱。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://media.ccc.de/v/40c3-3134-we-have-forgotten-that-privacy-is-a-means-not-a-goal">We have forgotten that privacy is a means , not a goal - media.ccc.de</a></li>

</ul>
</details>

**标签**: `#privacy`, `#ethics`, `#technology-policy`, `#societal-impact`, `#40c3`

---

<a id="item-tech-news-10"></a>
### [在 40C3 大会上展示的 10M 参数交互式语言模型训练项目](https://media.ccc.de/v/40c3-3594-small-quirky-needy-building-language-models-from-scratch) ⭐️ 7.0/10

在第 40 届混沌通信大会（40C3）上，研究人员展示了一个通过交互式对话训练小型语言模型的实验项目。该项目利用一个 Flask 应用，通过仅 30 万词汇量的对话训练了一个拥有 1000 万参数的聊天机器人“Botchen”，旨在探索当前大语言模型架构的局限性并推动 AI 能力的民主化。

hackernews · freelaptops · 12月29日 16:30 · [社区讨论](https://news.ycombinator.com/item?id=51106023)

**「背景信息」** 该项目由计算语义学家 Aurélie Herbelot 及其团队发起，旨在通过艺术与技术结合的方式对人工智能进行批判性研究。此前，Herbelot 的研究工作主要集中在语言模型的语义评估及概率约束下的意义构建，旨在解决当前大模型在处理复杂语义特征时的不足。

**「技术影响」** 该实验证明了在极低算力需求下训练特定领域小型模型的可行性，为开发者提供了一种无需依赖大规模预训练数据集即可构建个性化、小规模语言模型的替代路径。

**「社区讨论」** 社区成员对模型在处理否定、量化、模态等深层语言特征时的局限性表示关注，并讨论了在有限硬件资源（如 8GB 显存）下复现此类实验的可能性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aurelieherbelot.net/">The personal site of Aurelie Herbelot , Computational Semanticist.</a></li>
<li><a href="https://aclanthology.org/people/aurelie-herbelot/">Aurélie Herbelot - ACL Anthology</a></li>
<li><a href="https://dblp.org/pid/26/812.html">dblp: List of computer science publications by Aurélie Herbelot</a></li>

</ul>
</details>

**标签**: `#Large Language Models`, `#Machine Learning`, `#Artificial Intelligence`, `#Chaos Communication Conference`

---

<a id="item-tech-news-11"></a>
### [微信 Windows 端 wcprobe.dll 被指包含 113 项设备检查](https://x.com/sanyueqi879/status/2137759185391739310) ⭐️ 7.0/10

微信 Windows 客户端内嵌的 wcprobe.dll 模块被披露包含 113 项设备检查维度，涉及硬件序列号、网络信息、进程监控及键鼠输入特征等数据采集。该模块在登录、发送消息、截图及后台空闲等多种交互场景下触发，并对虚拟机、调试器及远程控制软件进行检测。

telegram · zaihuapd · 12月29日 09:06

**「背景信息」** 微信是腾讯开发的一款多功能即时通讯与社交媒体应用，其 Windows 客户端通过持续更新以适配不同操作系统环境。该软件在运行过程中常驻后台，并依赖多种动态链接库文件处理系统交互与安全校验功能。

**「影响分析」** 该模块的广泛采集行为引发了用户对隐私合规性的担忧，特别是涉及跨进程 TCP 连接记录及键鼠输入特征的监控。对于企业环境或对隐私敏感的用户，建议评估该软件在工作站上的运行权限，并关注后续关于数据采集边界的官方说明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.wechat.com/">wechat .com</a></li>
<li><a href="https://softradar.com/wechat/">Download WeChat for Windows 11, 10, 7, 8/8.1 (64 bit/32 bit)</a></li>

</ul>
</details>

**标签**: `#Privacy`, `#Security`, `#WeChat`, `#Reverse Engineering`, `#Software Compliance`

---

<a id="item-tech-news-12"></a>
### [谷歌 Gemini 测试端侧离线对话功能及 Gemma 4 模型下载](https://www.androidauthority.com/google-gemini-offline-chat-apk-teardown-3750608/) ⭐️ 7.0/10

谷歌正在安卓版 Gemini 应用中测试离线对话功能，允许用户下载约 2.6 GB 的 Gemma 4 模型以实现本地离线回复。该功能支持在同一对话中无缝切换云端与端侧模型，并包含后台下载、校验及失败重试机制。目前该功能处于 APK 拆解发现的测试阶段，谷歌尚未公布正式上线时间。

telegram · zaihuapd · 12月29日 15:26

**「背景信息」** 此前 Gemini 主要依赖云端服务器处理复杂的 AI 对话请求，而端侧 AI 旨在通过本地算力提升隐私保护与响应速度。近期开发者社区已开始探索在安卓设备上运行 Gemma 4 等轻量化大模型，以实现离线翻译、文档问答及图像生成等功能。

**「用户影响」** 一旦该功能正式上线，用户将能够在无网络连接的环境下继续使用 Gemini 进行对话，显著降低对云端连接的依赖，并提升敏感数据的处理隐私性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.androidauthority.com/google-gemini-offline-chat-apk-teardown-3750608/">Google could bring offline chats to Gemini on Android</a></li>
<li><a href="https://github.com/dineshsoudagar/local-llms-on-android">dineshsoudagar/local-llms-on- android : Run local LLMs ( Gemma ...)</a></li>

</ul>
</details>

**标签**: `#Gemini`, `#On-device AI`, `#Gemma`, `#Android`, `#Edge Computing`

---

<a id="item-tech-news-13"></a>
### [美国 NHTSA 将特斯拉门把手调查范围扩大至 370 万辆](https://static.nhtsa.gov/odi/inv/2026/INOA-EA26008-95646.pdf) ⭐️ 7.0/10

美国国家公路交通安全管理局（NHTSA）于 12 月 28 日将针对特斯拉电子门把手的调查升级为工程分析，覆盖范围扩大至约 370 万辆 Model S、X、3、Y 及 Cybertruck 车型。该机构目前已收到 34 起关于门把手失效的投诉，其中 29 起涉及乘员被困，并记录了 1 起受伤事件。

telegram · zaihuapd · 12月30日 00:05

**「技术背景」** 特斯拉车辆的电子门把手与门锁系统在高压系统断电后依赖 12V 电池供电，若该电池耗尽，车主通常需要通过外部跨接启动才能进入车辆。尽管车内配备了机械释放杆，但部分用户因难以定位或不熟悉操作流程而面临被困风险。

**「安全隐患与操作风险」** 此次调查升级意味着特斯拉可能面临更严格的监管审查，车主在 12V 电池失效的情况下可能无法通过常规方式开启车门，需提前熟悉车内机械释放杆的具体位置与使用方法以应对紧急情况。

**标签**: `#Automotive Engineering`, `#Tesla`, `#Safety Standards`, `#NHTSA`, `#Hardware Systems`

---

<a id="item-tech-news-14"></a>
### [索尼更新隐私政策，允许使用 PlayStation 用户数据训练 AI](https://therecord.media/playstation-privacy-policy-ai) ⭐️ 7.0/10

索尼已通知 PlayStation 用户，其隐私政策更新允许公司将个人数据用于开发和训练人工智能及机器学习模型。该政策修订于 2026 年 9 月 29 日正式生效，但索尼直至 12 月下旬才通过邮件向用户披露相关变更。目前，该政策未提供明确的退出机制以阻止个人数据被纳入 AI 训练数据集。

telegram · zaihuapd · 12月30日 01:24

**「背景信息」** 索尼在 9 月份悄然修改了隐私条款，旨在更广泛地解释其如何利用个人信息来运营服务及优化新技术。尽管政策已实施三个月，但用户直到近期才收到关于 AI 训练用途的正式通知。

**「用户影响」** 由于 PlayStation 隐私设置中缺乏针对 AI 训练的专门退出选项，用户目前无法通过现有设置（如关闭定向广告或语音转录收集）来阻止其个人数据被用于模型训练。这意味着用户在继续使用 PlayStation 服务的同时，实际上已同意其数据被用于索尼的 AI 开发流程。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theverge.com/games/1063188/sony-playstation-policy-update-ai-training">PlayStation has been training AI on your personal data... | The Verge</a></li>
<li><a href="https://tech.yahoo.com/ai/deals/articles/playstation-privacy-policy-allows-sony-182819704.html">PlayStation Privacy Policy Update Allows Sony to Develop and ...</a></li>
<li><a href="https://therecord.media/playstation-privacy-policy-ai">Sony notifies players their data may be used for AI training ...</a></li>
<li><a href="https://www.makeuseof.com/playstations-new-privacy-policy-lets-sony-train-ai-on-your-data-with-no-way-to-opt-out/">Sony’s PlayStation Privacy Policy uses your personal ... - MUO</a></li>
<li><a href="https://www.ign.com/articles/playstation-privacy-policy-update-allows-sony-to-develop-and-train-ai-with-users-personal-information">PlayStation Privacy Policy Update Allows Sony to Develop and ...</a></li>

</ul>
</details>

**标签**: `#Privacy`, `#Artificial Intelligence`, `#Machine Learning`, `#Sony`, `#Data Ethics`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 引入 Cloud TPU 后端支持](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 5.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 旨在为文本、图像、视频和音频等多模态模型提供统一的推理服务。为了将这一能力扩展至 Google Cloud TPU 硬件，开发团队推出了 vllm-omni-torchtpu 0.34.0 插件，旨在让现有的 vLLM-Omni 流水线和调度器能够直接在 TPU v7x 架构上运行。

**「方案」** 该插件作为 vLLM-Omni 的平台扩展，通过 vllm-torchtpu-core 提供底层 TPU 支持，使得模型代码无需修改即可运行。在性能优化方面，该方案引入了针对 TPU 深度定制的 Pallas 内核，包括默认的 Pallas Flash Attention 以及针对 Wan 模型的融合 QK-norm 和 RoPE 内核，并支持通过 VLLM\_OMNI\_COMPILE 开启 torch.compile 以进一步加速。针对大规模模型推理，该插件支持在单台 TPU v7x 主机上利用多达 8 个设备进行并行计算，涵盖了张量并行（TP）、CFG 并行、Ulysses 序列并行以及环形注意力（Ring Attention）等多种策略。目前，该版本已验证了 FLUX、Qwen-Image、Wan 和 LTX-2 等主流模型家族，并建立了完善的 CI/CD 流水线以确保输出结果与参考实现的一致性。

**「启示」** 通过将 TPU 专用内核与 vLLM-Omni 的通用调度框架解耦，该方案成功实现了多模态模型在高性能 TPU 硬件上的无缝部署。这一进展不仅扩展了 vLLM 的硬件生态，也为在云端大规模运行复杂生成式模型提供了标准化的基础设施路径。

**标签**: `#vLLM`, `#Cloud TPU`, `#Inference`, `#Diffusion Models`, `#Machine Learning Infrastructure`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [中国发布 2027 年设备更新与消费品以旧换新补贴政策](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 8.0/10

中国国家发展改革委与财政部正式发布 2027 年补贴政策，延续了 2026 年的支持方向，重点涵盖住宅基础设施升级及消费品以旧换新。

telegram · zaihuapd · 12月29日 11:22

**「政策背景」** 该政策旨在通过财政补贴推动设备更新与消费升级，支持范围包括住宅电梯改造、新能源汽车购置及家庭智能化设备更新等领域。

**「行业影响」** 相关补贴政策将直接惠及电梯制造、新能源汽车及智能家居行业，通过降低消费者与企业的更新成本，刺激国内相关产品的市场需求。

**标签**: `#Fiscal Policy`, `#China Economy`, `#Consumer Goods`, `#Infrastructure`, `#Subsidies`

---

<a id="item-finance-news-2"></a>
### [中国发布城市基础设施建设“十五五”规划](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 8.0/10

中国住房城乡建设部等六部门联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成现代化城市基础设施体系。该规划明确了包括建设改造 77 万公里地下管网在内的多项重点任务，旨在提升城市系统的安全性与智能化水平。

telegram · zaihuapd · 12月29日 15:00

**「政策背景」** “十五五”规划是中国国民经济和社会发展五年规划纲要的一部分，用于设定国家在特定五年周期内的发展目标与重点建设方向。

**「行业影响」** 该规划的实施将直接推动建筑、交通、水务及能源公用事业等相关行业的投资与技术升级，以满足城市韧性与现代化建设的需求。

**标签**: `#Infrastructure`, `#Policy`, `#Urban Development`, `#China Economy`

---

<a id="item-finance-news-3"></a>
### [英伟达面临客户多元化采购压力](https://www.reuters.com/world/nvidias-grip-ai-market-loosens-huangs-troubles-persist-2026-12-29/) ⭐️ 8.0/10

随着 Meta、谷歌和微软等主要客户寻求供应链多元化，谷歌预计其自研 AI 芯片 TPU 的产量将在 2027 年追平英伟达。

telegram · zaihuapd · 12月30日 02:09

**「背景信息」** 英伟达近期经历了高层动荡，首席执行官黄仁勋于 2026 年 11 月辞职后，在董事会推动及外部干预下于同月复职。

**「行业影响」** 大型科技公司通过转向替代芯片供应商以降低对单一供应商的依赖，这正在削弱英伟达在人工智能硬件市场的垄断地位。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/12/18/technology/nvidia-board-congress-letter-jensen-huang.html">Nvidia’s Board Tells Congress It Had to Bring Jensen Huang ...</a></li>
<li><a href="https://www.cbsnews.com/news/jensen-huang-nvidia-resignation-scandal-timeline/">Timeline of a scandal: How Jensen Huang&#x27;s resignation and ...</a></li>
<li><a href="https://www.theguardian.com/technology/2026/nov/23/jensen-huang-reinstated-as-nvidia-chief-executive">Jensen Huang reinstated as Nvidia CEO after Trump intervenes</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#Artificial Intelligence`, `#Semiconductors`, `#Google`, `#Market Competition`

---

<a id="item-finance-news-4"></a>
### [预测市场面临 2027 年监管与法律挑战](https://www.cnbc.com/2026/12/29/what-2027-has-in-store-for-prediction-markets.html) ⭐️ 7.0/10

预测市场在 2026 年因体育赛事和选举预测实现大幅增长，其中组合合约（Combo contracts）占 Kalshi 总交易量的 53%以上。2027 年，该行业将面临更严格的联邦监管审查及潜在的最高法院裁决，以明确州政府与联邦政府在体育类合约监管权上的归属。

rss · CNBC Finance · 12月29日 14:51

**「背景信息」** 预测市场允许用户对未来事件的结果进行押注，目前正处于联邦商品期货交易委员会（CFTC）与各州政府关于此类合约是否属于赌博的管辖权争议中。

**「市场影响」** 随着美国国会计划对市场操纵和内幕交易展开调查，预测平台可能面临更严格的合规要求及部分特定类型合约的禁令。

**标签**: `#Prediction Markets`, `#Regulation`, `#Financial Technology`, `#CFTC`, `#Legal`

---
{% endraw %}
