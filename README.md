# LuHui

**Local-first Windows tools and offline executable-evidence checkers — reproducible, inspectable, and built to run on your own machine.**

两类东西，都是**离线、可复核、能自己改**的：

1. **本地优先的 Windows 桌面工具** —— 不套 Electron 壳、不接账号、不埋统计。
2. **「可执行证据」校验工具** —— 拿你真实的输入跑一遍，产出带哈希的报告和可复现的 PASS / FAIL，而不是一句「看起来没问题」。

先看 [60 秒证据](#60-秒证据)，再从对应仓库的 README 复制安装命令；没有发布到 PyPI/npm 的包使用 GitHub Release 资产安装。

---

#### 桌面工具

| 项目 | 一句话 | 技术 |
|---|---|---|
| [LuHui播放器](https://github.com/gedouluhui/luhui-player) | mpv 当内核、手绘 Fluent 外壳的本地视频播放器；硬解 / HDR / 真实帧缩略图 | Python · PyQt5 · mpv |
| [LuHui音乐播放器](https://github.com/gedouluhui/luhui-music-player) | WinUI 3 外壳 + 本地音频服务 + WASAPI 独占 / 逐位直通 | C# · WinUI 3 · Python |
| [番茄闹钟](https://github.com/gedouluhui/fanqie-alarm) | 整个应用就是一个 HTML 的番茄钟；零依赖、零网络请求 | HTML · C# · WebView2 |
| [pc-phone-proxy](https://github.com/gedouluhui/pc-phone-proxy) | 电脑 + 安卓双端自动选线，自建节点池、敏感域直连 | Python · Java · sing-box / Xray |

#### 可执行证据（18）

每个项目都提供三步入口：**README 快速开始 → 可复现证据 → 带 SHA256 的 Release 资产**。预发布版本会明确标注；不要把 prerelease 当作稳定 1.0。

| 方向 | 项目 | 可复现证据 | 发布资产 |
|---|---|---|---|
| 训练与推理 | [llm-systems-lab](https://github.com/gedouluhui/llm-systems-lab)（小型 decoder 的数值与 KV-cache 验收） | [README](https://github.com/gedouluhui/llm-systems-lab#readme) | [Releases](https://github.com/gedouluhui/llm-systems-lab/releases/latest) |
| 训练与推理 | [resumetrace](https://github.com/gedouluhui/resumetrace)（跨真实进程退出的断点恢复） | [README](https://github.com/gedouluhui/resumetrace#readme) | [Releases](https://github.com/gedouluhui/resumetrace/releases/latest) |
| 训练与推理 | [stepcontract](https://github.com/gedouluhui/stepcontract)（训练步契约与梯度累积） | [README](https://github.com/gedouluhui/stepcontract#readme) | [Releases](https://github.com/gedouluhui/stepcontract/releases/latest) |
| 训练与推理 | [mergeproof](https://github.com/gedouluhui/mergeproof)（LoRA 合并核验） | [README](https://github.com/gedouluhui/mergeproof#readme) | [Releases](https://github.com/gedouluhui/mergeproof/releases/latest) |
| 训练与推理 | [weight-witness](https://github.com/gedouluhui/weight-witness)（safetensors 分片归属） | [README](https://github.com/gedouluhui/weight-witness#readme) | [Releases](https://github.com/gedouluhui/weight-witness/releases/latest) |
| 训练与推理 | [attnwitness](https://github.com/gedouluhui/attnwitness)（真实 Transformers 注意力掩码见证） | [README](https://github.com/gedouluhui/attnwitness#readme) | [Releases](https://github.com/gedouluhui/attnwitness/releases/latest) |
| 训练与推理 | [roundoff-lab](https://github.com/gedouluhui/roundoff-lab)（量化误差、bootstrap 与队列重叠诊断） | [README](https://github.com/gedouluhui/roundoff-lab#readme) | [Releases](https://github.com/gedouluhui/roundoff-lab/releases/latest) |
| 训练与推理 | [stride-lens](https://github.com/gedouluhui/stride-lens)（张量布局与别名） | [README](https://github.com/gedouluhui/stride-lens#readme) | [Releases](https://github.com/gedouluhui/stride-lens/releases/latest) |
| 数据与检索 | [vector-result-audit](https://github.com/gedouluhui/vector-result-audit)（并列感知的召回审计与 pytest 门禁） | [README](https://github.com/gedouluhui/vector-result-audit#readme) | [Releases](https://github.com/gedouluhui/vector-result-audit/releases/latest) |
| 数据与检索 | [maskledger](https://github.com/gedouluhui/maskledger)（COCO 分割转换损失） | [README](https://github.com/gedouluhui/maskledger#readme) | [Releases](https://github.com/gedouluhui/maskledger/releases/latest) |
| 数据与检索 | [installscope](https://github.com/gedouluhui/installscope)（wheel 安装目标冲突） | [README](https://github.com/gedouluhui/installscope#readme) | [Releases](https://github.com/gedouluhui/installscope/releases/latest) |
| 文本与接口 | [chat-input-contract](https://github.com/gedouluhui/chat-input-contract)（分词与模板漂移） | [README](https://github.com/gedouluhui/chat-input-contract#readme) | [Releases](https://github.com/gedouluhui/chat-input-contract/releases/latest) |
| 文本与接口 | [schema-boundary](https://github.com/gedouluhui/schema-boundary)（JSON Schema 语义兼容反例） | [README](https://github.com/gedouluhui/schema-boundary#readme) | [Releases](https://github.com/gedouluhui/schema-boundary/releases/latest) |
| 文本与接口 | [stream-contract](https://github.com/gedouluhui/stream-contract)（SSE / 流式客户端边界） | [README](https://github.com/gedouluhui/stream-contract#readme) | [Releases](https://github.com/gedouluhui/stream-contract/releases/latest) |
| 文本与接口 | [bitequiv](https://github.com/gedouluhui/bitequiv)（定宽整数改写、语料批量与 UNSAT 重解） | [README](https://github.com/gedouluhui/bitequiv#readme) | [Releases](https://github.com/gedouluhui/bitequiv/releases/latest) |
| 文档与数据 | [plotproof](https://github.com/gedouluhui/plotproof)（Matplotlib 导出 PDF 的文字与字体 cmap 证据） | [README](https://github.com/gedouluhui/plotproof#readme) | [Releases](https://github.com/gedouluhui/plotproof/releases/latest) |
| 文档与数据 | [frameledger](https://github.com/gedouluhui/frameledger)（抽帧时间戳契约与数据集批量审计） | [README](https://github.com/gedouluhui/frameledger#readme) | [Releases](https://github.com/gedouluhui/frameledger/releases/latest) |
| 文档与数据 | [planbench-sqlite](https://github.com/gedouluhui/planbench-sqlite)（同一快照上比 SQL 与索引） | [README](https://github.com/gedouluhui/planbench-sqlite#readme) | [Releases](https://github.com/gedouluhui/planbench-sqlite/releases/latest) |

**共同点**：只读本机文件或只处理本机数据；该离线的一律离线，需要联网的把开关和流量路径写清楚；每个仓库都带自己的构建步骤和验收脚本 —— 信 README 之前先跑一遍。

中文为主，代码与报告尽量双语。欢迎提 issue 拍砖，也欢迎直接拿去做你自己的项目的「证据层」。

---

*Local-first Windows tools and offline "executable evidence" checkers. No Electron shells, no accounts, no telemetry. Each repository ships its build steps and its verification suite — read and run them before trusting the README.*
