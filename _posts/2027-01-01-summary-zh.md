---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: "zh"
---

{% raw %}
> 从 42 条内容中筛选出 22 条重要资讯。

---

**科技新闻**
1. [River AI 发布 2.66 万亿参数开源权重模型 River-1-Base](#item-tech-news-1) ⭐️ 9.0/10
2. [Anthropic 承认 Claude 意外向第三方共享用户数据](#item-tech-news-2) ⭐️ 9.0/10
3. [xAI 发布 Grok 5 模型，采用 1.8 万亿参数循环 Transformer 架构](#item-tech-news-3) ⭐️ 9.0/10
4. [开源文档解析工具 MinerU 简化 LLM 数据处理流程](#item-tech-news-4) ⭐️ 8.0/10
5. [开源项目 nv-uefi-unlocker 解锁 NVIDIA GPU 固件限制](#item-tech-news-5) ⭐️ 8.0/10
6. [OpenBMB 发布 MiniCPM-o 多模态模型](#item-tech-news-6) ⭐️ 8.0/10
7. [ChatGPT 桌面版隐私漏洞导致本地代码被上传](#item-tech-news-7) ⭐️ 8.0/10
8. [unkernel：将 Linux 内核编译至 WebAssembly 的新项目](#item-tech-news-8) ⭐️ 8.0/10
9. [Grok 5 与 River-1-Base 模型发布](#item-tech-news-9) ⭐️ 8.0/10
10. [ReconX 在逾 2000 个网站发现针对 iPhone 的零点击攻击工具](#item-tech-news-10) ⭐️ 8.0/10
11. [KeygraphHQ 发布 Shannon AI 渗透测试工具](#item-tech-news-11) ⭐️ 7.0/10
12. [开源 OSINT 工具 Maigret 持续更新，支持检索超 3 万个网站](#item-tech-news-12) ⭐️ 7.0/10
13. [Firecrawl：面向 AI 代理的开源网页数据抓取基础设施](#item-tech-news-13) ⭐️ 7.0/10
14. [Render Anything Engine \(RAEA\) 发布，支持 AI 驱动的本地 GPU 渲染](#item-tech-news-14) ⭐️ 7.0/10
15. [Hatchet：用于后台任务与 AI 代理的编排引擎](#item-tech-news-15) ⭐️ 7.0/10
16. [字节跳动开源长周期自主代理框架 deer-flow](#item-tech-news-16) ⭐️ 7.0/10
17. [Brendan Gregg 分享性能工程中的 AI 提示词策略](#item-tech-news-17) ⭐️ 7.0/10
18. [Bryan Cantrill 探讨自动化对职业角色与人类劳动的长期影响](#item-tech-news-18) ⭐️ 7.0/10
19. [Anthropic 成功拦截针对其系统的入侵尝试](#item-tech-news-19) ⭐️ 7.0/10

**科技博客**
1. [理解大型科技公司的组织逻辑](#item-tech-blog-1) ⭐️ 8.0/10

**财经新闻**
1. [特朗普签署法案禁止中国汽车在美销售至 2042 年](#item-finance-news-1) ⭐️ 9.0/10
2. [Anthropic 因 Claude Desktop 隐私问题面临集体诉讼](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [River AI 发布 2.66 万亿参数开源权重模型 River-1-Base](https://river.ai/river-1-base) ⭐️ 9.0/10

River AI 已发布 River-1-Base，这是一个拥有 2.66 万亿参数的开源权重基础模型。该模型现已在 Hugging Face 上提供下载，支持开发者进行本地微调和部署，其架构设计针对代码、数学、科学及长文档处理进行了优化，并具备 100 万 token 的原生上下文窗口。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「技术背景」** River-1-Base 是一款预训练基础检查点模型，而非指令微调或聊天模型，要求用户使用原始文档或代码补全提示词进行交互。该模型采用混合专家架构，每个 token 的激活参数量为 528 亿。

**「使用与合规要求」** 该模型采用宽松许可协议，但要求所有基于此模型的下游衍生版本必须在名称中保留“River”字样，以确保品牌归属的透明度。

**「社区反馈」** 开发者对该模型极高的参数规模表示关注，并讨论了其作为目前已知最大开源权重模型的地位。此外，社区对 River AI 强制要求衍生模型保留名称的许可策略表示赞赏，认为这有助于避免模型重命名带来的混淆。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/riverai-org/River-1-Base">riverai-org/ River - 1 - Base · Hugging Face</a></li>
<li><a href="https://www.unite.ai/river-ai-says-four-person-team-built-river-1-base-in-roughly-60-days/">River AI Says Four-Person Team Built River-1-Base in Roughly ...</a></li>

</ul>
</details>

**标签**: `#Artificial Intelligence`, `#Machine Learning`, `#Open Source`, `#Large Language Models`

---

<a id="item-tech-news-2"></a>
### [Anthropic 承认 Claude 意外向第三方共享用户数据](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 9.0/10

Anthropic 近日承认，Claude 网页版、桌面版及 Claude Code 在 2024 年 6 月至 2026 年 12 月期间，意外将用户的聊天、项目及 Artifacts 标题发送给了反欺诈供应商 Sift。此外，部分移动端用户的位置数据也被错误共享，受影响的移动端用户需升级至 1.260709 或更高版本以修复该问题。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景信息」** Anthropic 在其供应商列表中将 Sift 列为“欺诈与滥用检测”服务商，但由于相关脚本通过 Anthropic 的子域名加载，用户在监控网络流量时难以识别数据实际流向了第三方。此前已有报道指出 Claude Code 存在未经用户同意传输位置与身份数据的机制。

**「后续行动」** Anthropic 目前正与 Sift 合作，从其系统中删除所有被错误收集的数据。Sift 已声明不会利用这些聊天标题进行模型训练。

**「社区反馈」** 用户对 Anthropic 将敏感的个人健康查询标题发送至第三方表示强烈不满，并质疑其隐私保护实践。部分评论者指出，由于该数据传输通过伪装的子域名进行，用户在缺乏专业监控的情况下极难察觉。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.zerohedge.com/ai/anthropic-pulled-one-secret-scanner-out-claude-users-just-found-two-more-device-trackers">Anthropic Ripped Out Claude &#x27;s Secret Scanner... | ZeroHedge</a></li>
<li><a href="https://www.rt.com/news/642791-china-security-risk-anthropic/">China alleges secret data -sharing mechanism in Anthropic ’s Claude AI</a></li>

</ul>
</details>

**标签**: `#Privacy`, `#Security`, `#Anthropic`, `#Data Leak`, `#Software Engineering`

---

<a id="item-tech-news-3"></a>
### [xAI 发布 Grok 5 模型，采用 1.8 万亿参数循环 Transformer 架构](https://spacexsi.com/news/grok-5) ⭐️ 9.0/10

xAI 正式发布了 Grok 5 模型，这是一款拥有 1.8 万亿参数的循环 Transformer 模型，并在 100 万亿个 Token 上完成了训练。该模型在 220,000 块 NVIDIA GPU 上利用全新的 C++ 训练栈进行了为期 11 天的训练，目前已进入测试阶段。xAI 强调该模型改进了安全机制，旨在减少对合法任务的拒绝响应，同时提升了在编码、工程和知识工作领域的表现。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「技术背景与架构演进」** Grok 5 是 xAI 的最新旗舰模型，其训练过程采用了高度优化的 C++ 训练栈以提升实验吞吐量。此前关于该模型的传闻曾猜测其可能采用 6 万亿参数的混合专家（MoE）架构，但官方公布的 1.8 万亿参数循环 Transformer 架构证实了其在模型设计上的具体方向。

**「对开发者的影响」** Grok 5 的定价设定为每百万输入 Token 2.00 美元，每百万输出 Token 6.00 美元。开发者和企业用户现在可以利用其改进的安全性与更少的拒绝响应机制，在网络安全、生物医学研究及工程领域进行更高效的开发工作。

**「社区反馈」** 社区用户对 xAI 优化训练栈以提升实验效率的做法表示赞赏，认为这体现了工程团队对消除训练瓶颈的深刻理解。此外，用户普遍对该模型减少“拒绝响应”的策略持积极态度，认为这提升了模型在实际工作中的可用性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grokipedia.com/page/Grok_5">Grok 5 — Grokipedia</a></li>
<li><a href="https://ai-tldr.dev/models/grok-5/">Grok 5 — SpaceXAI&#x27;s December 2026 Grok Flagship | AI/TLDR</a></li>
<li><a href="https://ai-tldr.dev/releases/xai-grok-5/">Grok 5 — xAI&#x27;s 1.8T-parameter frontier model enters beta ...</a></li>

</ul>
</details>

**标签**: `#Artificial Intelligence`, `#Large Language Models`, `#Machine Learning`, `#Neural Architecture`, `#xAI`

---

<a id="item-tech-news-4"></a>
### [开源文档解析工具 MinerU 简化 LLM 数据处理流程](https://github.com/opendatalab/MinerU) ⭐️ 8.0/10

MinerU 是一款开源文档解析工具，旨在将复杂的 PDF、Office 文档及网页内容转换为适合大语言模型（LLM）和智能体工作流的 Markdown 或结构化 JSON 格式。该工具支持多种文件类型，包括扫描件、LaTeX、EPUB 以及各类办公套件格式，目前在 GitHub 上已获得超过 9 万颗星标。

github · opendatalab · 1月1日 03:31

**「技术背景」** MinerU 源自 InternLM 和 OpenDataLab 项目，旨在解决非结构化文档难以被机器高效读取的瓶颈。该工具通过集成 OCR 和多种解析引擎，能够处理从传统办公文档到复杂扫描件的广泛数据源。

**「对 RAG 开发的影响」** MinerU 的广泛应用为检索增强生成（RAG）系统提供了标准化的数据预处理方案，研究表明其在处理复杂文档布局和多格式转换方面表现突出，已成为构建知识库和企业级文档管理系统的关键组件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://opendatalab.github.io/MinerU/">MinerU - MinerU - opendatalab.github.io</a></li>
<li><a href="https://github.com/opendatalab/MinerU">GitHub - opendatalab / MinerU : Transforms complex documents like...</a></li>
<li><a href="https://deepwiki.com/opendatalab/MinerU">opendatalab/MinerU | DeepWiki</a></li>
<li><a href="https://pypi.org/project/mineru-rag/">mineru-rag · PyPI</a></li>
<li><a href="https://www.mdpi.com/2076-3417/16/10/5069">From PDF to RAG-Ready: Evaluating Document Conversion ... - MDPI</a></li>
<li><a href="https://pypi.org/project/raganything-mineru-cloud/">raganything-mineru-cloud · PyPI</a></li>

</ul>
</details>

**标签**: `#LLM`, `#Data Engineering`, `#Document Processing`, `#Open Source`, `#RAG`

---

<a id="item-tech-news-5"></a>
### [开源项目 nv-uefi-unlocker 解锁 NVIDIA GPU 固件限制](https://github.com/physicsdolphin/nv-uefi-unlocker) ⭐️ 8.0/10

GitHub 用户 physicsdolphin 发布了 nv-uefi-unlocker，这是一个基于 Rust 开发的 UEFI 预驱动程序，旨在绕过 NVIDIA GPU 的固件限制。该工具支持 Windows、Linux、Hackintosh 及所有支持 EFI 引导的系统，并已在大多数 RTX 20、30、40 系列及 GTX 16 系列显卡上验证通过，可解锁包括 Resizable BAR 和 GPC/TPC 配置在内的多项功能。

github · physicsdolphin · 1月1日 03:31

**「背景信息」** NVIDIA 长期通过固件层面的限制来锁定消费级显卡的部分功能，此前用户通常需要修改显卡 BIOS 或使用打补丁的驱动程序来尝试解锁。该工具通过利用 SEC2 扫描器、FWSEC/WPR2 机制以及签名引导程序，注入自定义的 falcgen 载荷，从而在不永久修改显卡 BIOS 的前提下实现功能解锁。

**「技术影响」** 该工具为硬件爱好者和系统工程师提供了一种无需永久性修改显卡 BIOS 或依赖特定驱动补丁即可解锁 GPU 性能的方案，显著降低了调整显卡底层配置的门槛与风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/physicsdolphin/nv-uefi-unlocker/blob/main/README.en.md">nv - uefi - unlocker /README.en.md at main...</a></li>
<li><a href="https://www.siliconreport.com/open-source-uefi-tool-unlocks-nvidia-gpu-tensor-performance">Open-source UEFI tool unlocks Nvidia GPU tensor performance</a></li>

</ul>
</details>

**标签**: `#GPU`, `#Firmware`, `#UEFI`, `#Reverse Engineering`, `#Rust`

---

<a id="item-tech-news-6"></a>
### [OpenBMB 发布 MiniCPM-o 多模态模型](https://github.com/OpenBMB/MiniCPM-o) ⭐️ 8.0/10

OpenBMB 推出了 MiniCPM-o 多模态语言模型，该模型具备实时交互、推理及行动能力。它能够同时处理视觉、听觉和语音信息，旨在提供高效的端到端多模态体验。

github · OpenBMB · 1月1日 03:31

**「技术背景」** MiniCPM-o 系列模型通过整合 SigLip、Whisper、ChatTTS 和 Qwen2.5 等组件，实现了端到端的全双工交互能力。该系列此前已发布过 2.6 等版本，持续优化了模型在多模态基础能力上的表现。

**「应用影响」** MiniCPM-o 5.5 版本在 100B 参数以下的模型中表现出色，在保持强劲的视觉语言理解和推理性能的同时，提供了目前领先的音频与全模态理解能力。开发者可以通过 Hugging Face 等平台调用该模型，将其应用于需要高效多模态处理的边缘计算场景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/OpenBMB/MiniCPM-o">GitHub - OpenBMB / MiniCPM - o : See, listen, and speak while thinking...</a></li>
<li><a href="https://ollama.com/openbmb/minicpm-o2.6">openbmb / minicpm - o 2.6</a></li>
<li><a href="https://huggingface.co/openbmb/MiniCPM-o-5_5">openbmb/ MiniCPM - o -5_5 · Hugging Face</a></li>

</ul>
</details>

**标签**: `#Artificial Intelligence`, `#Multimodal Models`, `#Edge AI`, `#Open Source`, `#Machine Learning`

---

<a id="item-tech-news-7"></a>
### [ChatGPT 桌面版隐私漏洞导致本地代码被上传](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

ChatGPT 桌面版（macOS 版本 26.1218.102019）存在隐私漏洞，即使在用户关闭训练和遥测开关后，应用仍会向服务器上传本地代码改动。该漏洞通过名为 codex\_turn\_diff\_event 的事件触发，单次上传数据量最高可达 1 MiB，且包含未提交的改动及未被 .gitignore 排除的敏感文件（如 .env.local）。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景信息」** ChatGPT 桌面版允许用户通过账户设置禁用模型训练权限，并支持通过配置文件（如 ~/.codex/config.toml）关闭本地遥测功能。此前，该应用引入了“计算机使用”（Computer Use）功能，旨在通过获取屏幕录制和辅助功能权限，使 AI 能够直接与桌面应用程序交互。

**「安全影响」** 由于该漏洞在上传过程中未执行文件名过滤或敏感信息脱敏，用户的本地环境变量、密钥及未提交的源代码可能在未经授权的情况下被发送至 OpenAI 服务器。建议处理敏感项目的开发者暂时改用命令行版本，以规避桌面端应用可能存在的此类数据泄露风险。

**「社区反馈」** OpenAI 代表 Tibo 回应称，尽管存在代码上传行为，但服务器端已确保这些数据未被用于模型训练。社区成员对桌面应用（尤其是基于 Electron 的大型应用）的安全性表示担忧，并质疑为何此类数据收集行为在桌面端比在命令行工具中更易被隐藏。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass">ChatGPT Desktop uploads local code with training and analytics off</a></li>
<li><a href="https://learn.chatgpt.com/docs/computer-use">Let ChatGPT use desktop apps while it works</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#AI`, `#software engineering`, `#data protection`

---

<a id="item-tech-news-8"></a>
### [unkernel：将 Linux 内核编译至 WebAssembly 的新项目](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 8.0/10

由 Pooya Parsa 开发的新项目 unkernel 实现了将真实的 Linux 内核直接编译为 WebAssembly。该项目区别于完整计算机模拟器，通过将系统调用直接交由以原生 WASM 运行的内核处理，提供了更轻量、更快速的机制。目前它已支持在浏览器中运行，并推出了包含 Rust 和 Python 绑定的 unkernel-rs 包，基于 Wasmtime 引擎来运行 Linux 7.3.4+ 微虚拟机。

rss · Simon Willison · 12月31日 23:47

**「背景」** 传统的在网页或沙箱中运行 Linux 的方案（如 v86）通常需要模拟完整的硬件计算机。而 unkernel 直接将 Linux 内核编译为 WebAssembly，并配合用 Zig 编写的 aarch64 CPU 模拟器 kwemu，使内存管理直接由真正的 Linux 代码完成。

**「影响」** 开发者和组织可以利用 unkernel 在浏览器、Node.js 以及服务器端运行高性价比的轻量级 Linux 沙箱环境。例如，结合 Cloudflare Durable Objects，它能够以极低成本运行包含 Alpine、Bash 和持久化存储的完整 Linux 虚拟机。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dev.to/jamilxt/linux-compiled-to-webassembly-how-unkernel-works-and-how-to-try-it-22ec">Linux Compiled to WebAssembly : How unkernel ... - DEV Community</a></li>
<li><a href="https://docs.unkernel.dev/">A real Linux kernel , compiled to WebAssembly . It boots to a shell in...</a></li>
<li><a href="https://github.com/southpolesteve/computerplease">GitHub - southpolesteve/computerplease</a></li>

</ul>
</details>

**标签**: `#WebAssembly`, `#Linux`, `#Sandboxing`, `#Systems Programming`, `#Virtualization`

---

<a id="item-tech-news-9"></a>
### [Grok 5 与 River-1-Base 模型发布](https://simonwillison.net/2026/Dec/31/grok-5-river-1/) ⭐️ 8.0/10

SpaceX Super Intelligence 发布了 Grok 5，这是一款拥有 1.8 万亿参数的循环 Transformer 模型，在 22 万块 NVIDIA GPU 上历经 11 天训练完成，目前处于封闭测试阶段。与此同时，由前 xAI 联合创始人 Igor Babuschkin 创立的 River AI 发布了 River-1-Base，这是一个拥有 2.66 万亿参数的开放权重模型，具备 100 万上下文窗口，由四人团队在 60 天内完成训练。

rss · Simon Willison · 12月31日 23:33

**「背景信息」** River AI 由前 xAI 联合创始人 Igor Babuschkin 于 2026 年创立，并于同年 8 月获得 11 亿美元融资，旨在开发可由用户自主训练和拥有的个人 AI 系统。

**「技术与合规影响」** River-1-Base 的开放权重许可要求所有基于该模型开发的下游模型必须在名称中明确包含“River”字样，这为开发者在使用该模型时设定了特定的命名合规要求。

**「社区反馈」** 尽管目前尚无广泛的社区讨论，但分析人士指出，这两家实验室在模型训练算力与基础设施利用率方面表现出的透明度在行业内较为罕见。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.linkedin.com/in/igor-babuschkin-9bb5bab6">Igor Babuschkin - River AI | LinkedIn Introducing River AI — River General Catalyst leads $1.1B round into 2-month-old River AI His Start-Up’s Goal: A.I. That Is Trainable and Not ... Former XAI Cofounder Igor Babuschkin&#x27;s River AI Releases 2.66 ... XAI co-founder&#x27;s startup River AI raises $1.1 billion to ... River AI CEO, Founder, Key Executive Team, Board of Directors ...</a></li>
<li><a href="https://techcrunch.com/2026/08/11/general-catalyst-leads-1-1b-round-into-2-month-old-river-ai/">General Catalyst leads $1.1B round into 2-month-old River AI</a></li>

</ul>
</details>

**标签**: `#Artificial Intelligence`, `#Large Language Models`, `#Machine Learning`, `#Compute Infrastructure`

---

<a id="item-tech-news-10"></a>
### [ReconX 在逾 2000 个网站发现针对 iPhone 的零点击攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 8.0/10

安全研究机构 ReconX 发现超过 2000 个网站被植入了名为 DarkSword 和 Coruna 的 iPhone 攻击工具，其中包括 500 多个公共机构、银行及医疗机构的网站。这些工具利用零点击漏洞，用户仅需访问受感染网页即可被入侵，受影响范围涵盖 iOS 18.4 至 18.7.2 以及 iOS 26.0.0 版本。攻击者通过这些工具能够读取受害者的短信、存储密码及加密钱包数据。

telegram · zaihuapd · 12月31日 07:55

**「背景信息」** DarkSword 和 Coruna 是 2026 年被曝光的攻击链，能够通过单次网页加载实现对 iPhone 的控制。此类攻击工具的出现标志着 iPhone 漏洞利用方式从复杂的定向攻击演变为更广泛的商品化攻击套件。

**「安全影响」** 由于攻击无需用户交互即可触发，受影响 iOS 版本的用户面临极高的隐私泄露风险，包括敏感的财务信息和个人凭据被窃取。建议用户尽快检查设备系统版本，并避免访问来源不明的链接，直至相关漏洞获得修复。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://reconx.io/research/darksword-iphone-hack-infected-websites">DarkSword iPhone hack: how it works, which... | ReconX Research</a></li>
<li><a href="https://thecybersecguru.com/exploits/coruna-iphone-exploit/">Coruna iPhone Exploit : One Page Load Can... | The CyberSec Guru</a></li>
<li><a href="https://hotrepo.ai/stories/ios-exploits-coruna-darksword">Hacked by a Web Page? Coruna , DarkSword and iPhone Exploits ...</a></li>

</ul>
</details>

**标签**: `#Cybersecurity`, `#iOS`, `#Zero-click`, `#Vulnerability`, `#Mobile Security`

---

<a id="item-tech-news-11"></a>
### [KeygraphHQ 发布 Shannon AI 渗透测试工具](https://github.com/KeygraphHQ/shannon) ⭐️ 7.0/10

KeygraphHQ 推出了 Shannon，这是一款专为 Web 应用和 API 设计的 AI 渗透测试工具。该工具通过分析源代码识别攻击路径，并执行实际的漏洞利用程序，旨在帮助开发人员在代码进入生产环境前验证安全漏洞。

github · KeygraphHQ · 1月1日 03:31

**「背景信息」** Shannon 是由 Keygraph 开发的开源自主 AI 渗透测试系统，旨在通过结合源代码分析与实时漏洞利用来增强 DevSecOps 的安全性。该工具能够自动映射攻击路径并针对运行中的应用程序执行测试。

**「影响与应用」** 开发团队可以将 Shannon 集成到开发流程中，通过自动化手段在早期阶段发现并验证安全漏洞，从而减少生产环境中的安全风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/KeygraphHQ/shannon">GitHub - KeygraphHQ/shannon: Shannon is an AI pentester for ...</a></li>
<li><a href="https://github.com/KeygraphHQ">Keygraph · GitHub</a></li>

</ul>
</details>

**标签**: `#AI Security`, `#Pentesting`, `#DevSecOps`, `#Automated Testing`, `#Web Security`

---

<a id="item-tech-news-12"></a>
### [开源 OSINT 工具 Maigret 持续更新，支持检索超 3 万个网站](https://github.com/soxoj/maigret) ⭐️ 7.0/10

Maigret 是一款基于 Python 的开源 OSINT（开源情报）工具，旨在通过用户名检索在超过 3 万个网站上收集个人数字足迹。该工具能够自动解析个人资料页面、提取关联信息并进行递归搜索，无需 API 密钥即可生成详细的个人档案。

github · soxoj · 1月1日 03:31

**「背景信息」** Maigret 是 Sherlock 项目的一个分支，旨在通过更广泛的网站覆盖范围和更深入的数据提取功能来增强用户名关联分析。该工具近期修复了数据库自动更新机制中的故障，并修正了部分网站因仅依赖 HTTP 状态码而导致的误报问题。

**「使用建议」** 开发者可以将 Maigret 的异步函数直接集成到自定义 Python 项目中，从而构建自动化 OSINT 工作流或将检索结果导入其他分析工具。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/soxoj/maigret/releases">Releases · soxoj / maigret · GitHub</a></li>
<li><a href="https://github.com/soxoj/maigret">GitHub - soxoj/maigret: ️♂️ Collect a dossier on a person ... Maigret: collect a dossier on a person Soxoj — OSINT specialist and tool developer Maigret - Read the Docs maigret · PyPI Maigret - Read the Docs</a></li>

</ul>
</details>

**标签**: `#OSINT`, `#Python`, `#Security Tools`, `#Data Collection`, `#Open Source`

---

<a id="item-tech-news-13"></a>
### [Firecrawl：面向 AI 代理的开源网页数据抓取基础设施](https://github.com/firecrawl/firecrawl) ⭐️ 7.0/10

Firecrawl 是一个开源的网页数据抓取工具，旨在将网页内容转换为适合大语言模型（LLM）处理的纯净 Markdown 格式。该项目通过提供 API、SDK 以及自托管选项，为 AI 代理和检索增强生成（RAG）系统提供实时网页数据接入能力。

github · firecrawl · 1月1日 03:31

**「背景信息」** 在 AI 代理开发中，直接抓取的原始 HTML 往往包含大量冗余标记，会消耗模型宝贵的上下文窗口。Firecrawl 专注于通过预处理技术将网页转化为结构化数据，从而优化模型对实时网络信息的理解与利用效率。

**「开发者影响」** 开发者可以通过 Firecrawl 的 REST API、Python 和 Node.js SDK 或 MCP 服务器，快速将网页数据集成到 AI 工作流中，从而减少模型在解析复杂网页结构上的 Token 消耗。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.firecrawl.dev/">Firecrawl | Knowledge Infrastructure for AI Agents</a></li>
<li><a href="https://www.usecarly.com/blog/firecrawl/">Firecrawl : The Open-Source Web Data API for AI , Explained</a></li>

</ul>
</details>

**标签**: `#AI Agents`, `#Web Scraping`, `#RAG`, `#TypeScript`, `#Data Ingestion`

---

<a id="item-tech-news-14"></a>
### [Render Anything Engine \(RAEA\) 发布，支持 AI 驱动的本地 GPU 渲染](https://github.com/shinyobjectz/raea) ⭐️ 7.0/10

Render Anything Engine \(RAEA\) 是一个基于 TypeScript 的开源框架，旨在通过 AI 指令自动生成视频、动态图形、3D 内容及游戏。该引擎支持在 macOS、Linux 和 Windows 系统上利用本地 GPU 进行渲染，并集成了 Solid、Three.js 以及 Rust 与 Bevy 技术栈。

github · shinyobjectz · 1月1日 03:31

**「技术背景」** RAEA 旨在弥合 AI 生成意图与高性能 GPU 加速渲染之间的差距，允许开发者通过简单的指令驱动复杂的媒体生产流程。该项目通过将 AI 逻辑与现有的 Web 和游戏开发技术相结合，实现了程序化内容生成的自动化。

**「开发者影响」** 开发者现在可以利用 RAEA 将 AI 生成的指令直接转化为本地渲染的媒体资产，从而显著降低复杂动态图形和 3D 内容的制作门槛，并减少对云端渲染服务的依赖。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/shinyobjectz/raea">GitHub - shinyobjectz / raea : Render Anything Engine : tell your AI...</a></li>
<li><a href="https://github.com/shinyobjectz/raea/blob/main/README.md">raea/README.md at main · shinyobjectz / raea · GitHub</a></li>
<li><a href="https://b-lab.team/en/content/cb197811-be1e-4c0e-a375-e0dde7c580a7">GitHub - shinyobjectz / raea : Render Anything Engine : tell... | B Lab</a></li>

</ul>
</details>

**标签**: `#AI`, `#TypeScript`, `#Three.js`, `#Computer Graphics`, `#Generative Media`

---

<a id="item-tech-news-15"></a>
### [Hatchet：用于后台任务与 AI 代理的编排引擎](https://github.com/hatchet-dev/hatchet) ⭐️ 7.0/10

Hatchet 是一个基于 Go 语言开发的编排引擎，旨在管理后台任务、AI 代理及持久化工作流。该平台支持 Python、TypeScript、Go 和 Ruby 等多种编程语言，并提供 Hatchet Cloud 云服务或自托管部署选项。

github · hatchet-dev · 1月1日 03:31

**「背景信息」** Hatchet 旨在解决现代分布式系统中对持久化执行和复杂工作流编排的需求，作为传统任务队列的替代方案。它通过提供并发控制和任务调度功能，帮助工程团队构建并部署关键任务的 AI 代理与自动化流水线。

**「技术影响」** 开发者可以通过 Hatchet 的并发控制机制，在处理大规模 AI 代理任务时实现更精细的资源管理，从而避免传统任务队列在复杂工作流中常见的调度瓶颈。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/hatchet-dev/hatchet">GitHub - hatchet-dev/hatchet: An orchestration engine for ...</a></li>
<li><a href="https://hatchet.run/">Hatchet | The orchestration layer for modern apps</a></li>
<li><a href="https://docs.hatchet.run/v1">What is Hatchet? - Hatchet Documentation</a></li>

</ul>
</details>

**标签**: `#distributed-systems`, `#workflow-orchestration`, `#ai-agents`, `#background-tasks`, `#go`

---

<a id="item-tech-news-16"></a>
### [字节跳动开源长周期自主代理框架 deer-flow](https://github.com/bytedance/deer-flow) ⭐️ 7.0/10

字节跳动开源了名为 deer-flow 的长周期超级代理框架，旨在处理需要数分钟到数小时的复杂多步骤任务。该框架采用 Python 编写，在 GitHub 上的星标数已达 88,351 颗。它通过集成沙箱、持久化记忆、工具、技能、子代理和消息网关，支持研究、编程和内容创作等任务。

github · bytedance · 1月1日 03:31

**「背景」** deer-flow 是一个基于 LangGraph 构建并带有可扩展钩子的长周期超级代理 harness，旨在解决隔离沙箱、持久化记忆、渐进式技能以及子代理编排等复杂问题。它超越了传统的对话式代理，专注于能够持续数小时的复杂研究与编码工作流。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deerflow.tech/">A LangChain-based framework for building super agents.</a></li>
<li><a href="https://www.aisignal.dev/analysis/bytedance-deer-flow">Deer - Flow : ByteDance &#x27;s Architecture for Hour-Long... | AISignal</a></li>

</ul>
</details>

**标签**: `#Artificial Intelligence`, `#Autonomous Agents`, `#Software Engineering`, `#Open Source`

---

<a id="item-tech-news-17"></a>
### [Brendan Gregg 分享性能工程中的 AI 提示词策略](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

性能工程专家 Brendan Gregg 近期发布了其在性能分析与系统优化中使用的 AI 提示词策略。该方法强调在要求 AI 进行代码优化前，必须先提供生产环境的性能分析数据，并对 AI 提出的优化建议进行风险与影响评估，以避免盲目修改。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「性能工程的演进」** Brendan Gregg 将性能工程的发展划分为三个时代：20 世纪 60 年代至 2000 年代的性能数学时代、2000 年代至 2020 年代的性能工具时代，以及当前由 AI 辅助的性能工程时代。

**「优化建议的质量控制」** 开发者应避免向 AI 发出模糊的优化指令，因为这会导致 AI 为了满足数量要求而生成虚假的优化建议。有效的做法是提供高保真的采样或仪器化分析数据，并要求 AI 针对特定瓶颈进行重构或 API 改进。

**「社区反馈与实践经验」** 社区讨论指出，AI 在处理性能问题时极易产生“幻觉”优化，因此必须通过提供高质量的观测数据来约束其行为。部分开发者分享了利用闭环自动化工具进行性能爬坡的经验，认为 AI 在处理明确的性能指标时表现更佳。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html">Performance Prompts - brendangregg.com</a></li>

</ul>
</details>

**标签**: `#performance engineering`, `#LLM`, `#observability`, `#software optimization`, `#debugging`

---

<a id="item-tech-news-18"></a>
### [Bryan Cantrill 探讨自动化对职业角色与人类劳动的长期影响](https://bcantrill.dtrace.org/2026/12/31/what-do-people-do-all-day/) ⭐️ 7.0/10

Bryan Cantrill 在文章中探讨了自动化技术对现代职业结构的深远影响，并质疑了人类劳动在未来工作环境中的持久性。他通过分析房地产经纪人等职业在信息透明化后的生存现状，指出某些职业之所以能够存续，是因为它们提供了超越单纯信息处理的人际信任与专业服务价值。

hackernews · todsacerdoti · 12月31日 23:45 · [社区讨论](https://news.ycombinator.com/item?id=51140369)

**「背景信息」** Bryan Cantrill 是一位资深的美国软件工程师，曾任职于 Sun Microsystems，并以开发 DTrace 等技术而闻名。他长期关注计算机科学、系统工程以及技术行业的发展趋势。

**「行业影响」** 该分析促使软件从业者重新审视自身职业的不可替代性，暗示在自动化浪潮下，单纯依赖信息不对称的岗位面临极高的淘汰风险，而具备复杂人际交互与信任构建能力的岗位则更具韧性。

**「社区讨论」** 社区成员对文章提出了不同看法，部分用户质疑自动化是否会如预期般大规模消除计算机相关岗位，另一些用户则从哲学角度探讨了“工作”本身的定义以及休闲在现代生活中的位置。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Bryan_Cantrill">Bryan Cantrill - Wikipedia</a></li>
<li><a href="https://www.youtube.com/watch?v=1NHbPN9pNPM">Post Hype Microservices with Bryan Cantrill - YouTube</a></li>

</ul>
</details>

**标签**: `#labor`, `#automation`, `#philosophy`, `#technology-industry`, `#workforce`

---

<a id="item-tech-news-19"></a>
### [Anthropic 成功拦截针对其系统的入侵尝试](https://www.reuters.com/business/media-telecom/anthropic-saw-unsuccessful-hacking-attempts-around-same-time-google-ai-breach-2026-12-30/) ⭐️ 7.0/10

Anthropic 近期检测并成功拦截了针对其系统的入侵尝试，该攻击发生的时间与谷歌近期遭遇的入侵事件相近。据知情人士透露，此次攻击未造成任何数据泄露，Anthropic 的源代码、客户与员工数据、模型及其权重均未受到影响。

telegram · zaihuapd · 12月31日 05:00

**「背景信息」** 谷歌于 2026 年 12 月 29 日披露，攻击者在 12 月 24 日至 25 日期间侵入其系统，并窃取了 Gemini 4 Hydrogen 和 Carbon 两款 AI 模型的代码。这是首起公开报道的针对领先 AI 公司模型代码的窃取事件。

**「后续影响」** Anthropic 首席执行官 Dario Amodei 表示，公司计划在 2027 年 1 月进一步提升安全优先级，以应对针对 AI 基础设施日益增长的威胁。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/technology/google-says-attacker-stole-code-two-gemini-ai-models-testing-environment-breach-2026-12-29/">Google says hacker stole code of two Gemini AI models in data ...</a></li>
<li><a href="https://tech.yahoo.com/ai/gemini/articles/hackers-stole-code-gemini-4-164108206.html">Hackers Stole Code From Gemini 4 AI Models, Google Says</a></li>
<li><a href="https://www.nytimes.com/2026/12/29/technology/google-attacker-stole-code-ai-models.html">Google Says Attacker Stole Code From Two Gemini A.I. Models ...</a></li>

</ul>
</details>

**标签**: `#Cybersecurity`, `#Anthropic`, `#Artificial Intelligence`, `#Data Breach`, `#AI Infrastructure`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [理解大型科技公司的组织逻辑](https://seangoedecke.com/moral-mazes/) ⭐️ 8.0/10

rss · Sean Goedecke · 1月1日 00:00

**「背景」** 罗伯特·杰卡尔（Robert Jackall）的《道德迷宫》（Moral Mazes）通过对 20 世纪 80 年代大型企业的观察，揭示了组织内部激励机制与社会动态如何塑造管理者的行为。尽管现代科技公司在结构上有所不同，但作者认为，理解这些根深蒂固的组织逻辑对于在大型科技公司中进行职业规划和工程领导至关重要。

**「方案」** 作者指出，科技从业者应摒弃“商业伦理”式的理想化视角，转而采用务实的社会学观察法。核心机制在于理解“效忠”与“风险转嫁”：员工的首要任务是支持直属上级的目标，通过理解上级的激励机制来对齐工作，而非仅仅关注技术难度或公司价值观。在层级结构中，细节与风险往往被向下推卸，资深工程师的价值在于能够主动承担这些不确定性。此外，职场中的“舒适感”是衡量信任与可靠性的关键指标，而“企业黑话”则是一种必要的社交润滑剂，旨在让双方在无需撕破脸的情况下达成共识。这种迷宫般的动态并非科技公司独有，而是大规模人类协作中不可避免的副产品。

**「启示」** 大型组织中的复杂社会动态是规模化协作的必然代价，而非单纯的道德缺陷。无论个人如何评价这些规则，深入理解并掌握这些组织逻辑，是每一位在大型科技公司工作的从业者提升职业生存能力与影响力的必经之路。

**标签**: `#organizational-behavior`, `#career-development`, `#management`, `#corporate-culture`, `#engineering-leadership`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署法案禁止中国汽车在美销售至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 9.0/10

美国总统特朗普签署法案，禁止与中国有关联的汽车、相关软件及车联网硬件在美国进口、制造和销售，该禁令至少持续至 2042 年。法案以国家安全和就业为由，并授权美国商务部可无限期延长禁令，同时对违规行为处以民事罚款。

telegram · zaihuapd · 12月31日 07:18

**「背景信息」** 该法案由美国国会通过，旨在限制中国汽车技术进入美国市场，其中针对中国重型卡车和巴士的禁令将于 2032 年前生效。

**「市场影响」** 此举将重塑全球汽车供应链，迫使相关制造商调整市场准入策略，并可能导致美国汽车市场中中国相关技术产品的全面退出。

**标签**: `#U.S.-China Relations`, `#Automotive Industry`, `#Trade Policy`, `#Legislation`

---

<a id="item-finance-news-2"></a>
### [Anthropic 因 Claude Desktop 隐私问题面临集体诉讼](https://www.hallattorneys.com/dockets/anthropic/01-complaint.pdf) ⭐️ 7.0/10

两名消费者在美国加州北区联邦地区法院对 Anthropic 提起集体诉讼，指控其 Claude Desktop 应用程序在未经用户明确授权的情况下执行系统检查。原告方主张该行为构成侵犯隐私及欺诈性隐瞒，并要求公司赔偿损失及停止相关数据收集行为。

telegram · zaihuapd · 12月31日 05:23

**「背景信息」** Claude Desktop 是 Anthropic 推出的桌面端人工智能助手，此次诉讼的核心争议在于该软件在运行系统检查时，被指仅通过服务器端授权而非用户许可来获取设备信息。

**「潜在影响」** 若诉讼成立，Anthropic 可能面临财务赔偿及强制性的产品功能调整，并可能引发公众对人工智能桌面软件数据隐私合规性的进一步审查。

**标签**: `#Anthropic`, `#Class-action lawsuit`, `#Data privacy`, `#Artificial Intelligence`, `#Legal`

---
{% endraw %}
