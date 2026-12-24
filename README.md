[**简体中文**](https://github.com/Hokkaidoooo/Hokkaidoooo/blob/main/README.md) · [English](https://github.com/Hokkaidoooo/Hokkaidoooo/blob/main/README.en.md) · [Español](https://github.com/Hokkaidoooo/Hokkaidoooo/blob/main/README.es.md) · [日本語](https://github.com/Hokkaidoooo/Hokkaidoooo/blob/main/README.ja.md)

# Hokkaido

主要写 C++ 和 Python，平时做服务端、AI 应用和效率工具，也零散记一些系统原理与项目复盘。

[作品集](https://hokkaidoooo.github.io/) · [技术博客](https://hokkaidoooo.github.io/blog/) · [全部仓库](https://github.com/Hokkaidoooo?tab=repositories)

## 代表项目

**[TraceDesk](https://github.com/Hokkaidoooo/tracedesk)** — 带原文溯源的 AI 客服原型
对话绑定到已发布的资料版本，回答可以回溯到具体页码与来源，支持词面/语义混合检索和双角色 LangGraph 研究流程；退款资格、金额计算与订单状态流转均由服务端规则控制。
[架构说明](https://github.com/Hokkaidoooo/tracedesk/blob/main/docs/architecture.md) · [评测记录](https://github.com/Hokkaidoooo/tracedesk/blob/main/docs/validation-v0.2.md) · [v0.2.0](https://github.com/Hokkaidoooo/tracedesk/releases/tag/v0.2.0)

**[cpp-http-server](https://github.com/Hokkaidoooo/cpp-http-server)** — Linux C++17 HTTP 服务器
单 epoll 线程负责连接与增量解析，有界线程池处理业务后通过 `eventfd` 回传响应，队列满时返回 `503`。在 Ubuntu CI 四核 runner 上，64 并发压测 `GET /` 为 12,409 req/s（P50 4.9 ms）；包含基于 MongoDB 的账号会话和 PNG 原子存储。
[设计结构](https://github.com/Hokkaidoooo/cpp-http-server#结构) · [压测数据](https://github.com/Hokkaidoooo/cpp-http-server#性能)

**[supply-chain-risk-core](https://github.com/Hokkaidoooo/supply-chain-risk-core)** — 产业链风险与授信分析
第五届琶洲算法大赛广州工行杯赛题初赛、决赛均排名第一。用 NetworkX 分析供应链关系与风险传导路径，结合财务指标与授信规则自动生成多格式分析报告。
[赛事结果](https://github.com/Hokkaidoooo/supply-chain-risk-core/blob/main/docs/competition.md) · [合成演示](https://github.com/Hokkaidoooo/supply-chain-risk-core#运行完整案例)

**[cs-systems-lab](https://github.com/Hokkaidoooo/cs-systems-lab)** — 计算机系统交互实验
在浏览器中交互观察 Cache 替换（支持同序列对比 LRU 与 FIFO）、x86-64 四级页表翻译和 TCP Reno 拥塞控制。
[在线打开](https://hokkaidoooo.github.io/cs-systems-lab/)

## 工具与其他项目

- **[zhihu-column-exporter](https://github.com/Hokkaidoooo/zhihu-column-exporter)**：Chrome 扩展，将有权阅读的知乎专栏导出为 Markdown、离线 HTML 和本地图片，支持单章失败重试。[下载](https://github.com/Hokkaidoooo/zhihu-column-exporter/releases/latest)
- **[mubu-exporter](https://github.com/Hokkaidoooo/mubu-exporter)**：将幕布大纲转换为可迁移的 Markdown，保留目录层级、表格、公式与本地图片。[v0.1.0](https://github.com/Hokkaidoooo/mubu-exporter/releases/tag/v0.1.0)
- **[aistudio-paper-reader](https://github.com/Hokkaidoooo/aistudio-paper-reader)**：Chrome/Edge 扩展，优化 Google AI Studio 长回答阅读排版，并将选中问答导出为 Markdown。[下载](https://github.com/Hokkaidoooo/aistudio-paper-reader/releases/latest)
- **[mrp-system](https://github.com/Hokkaidoooo/mrp-system)**：Java / Struts2 / Hibernate 课程工程案例，根据多层 BOM、库存、提前期和批量规则计算分期需求，单事务提交。[计算说明](https://github.com/Hokkaidoooo/mrp-system#模块与计算过程)
- **[cumcm-2023-multibeam](https://github.com/Hokkaidoooo/cumcm-2023-multibeam)**：2023 数模国赛 B 题团队作品；后续独立复核发现原 32 条测线存在边缘漏测，并给出覆盖全宽的 34 条方案。[几何推导](https://github.com/Hokkaidoooo/cumcm-2023-multibeam/blob/main/docs/geometry.md) · [论文](https://github.com/Hokkaidoooo/cumcm-2023-multibeam/blob/main/paper/cumcm2023-b-paper.pdf)

## 开源参与

- **Kaiwu-PyTorch-Plugin**：[#2786](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2786)、[#2787](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2787)、[#2788](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2788)、[#2789](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2789) — 训练标记、bfloat16 导出、NumPy 负 stride 与无效 checkpoint 修复及回归测试（PR 待审）
- **IvorySQL**：[#4481](https://github.com/IvorySQL/IvorySQL/pull/4481) — `YEAR TO MONTH` interval 的 `EXTRACT` 支持与回归测试（PR 待审）
- **mksglu/context-mode**：[#1251](https://github.com/mksglu/context-mode/issues/1251) — 反馈 Windows Hook 依赖重复安装与控制台闪窗问题
