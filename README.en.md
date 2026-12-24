[简体中文](README.md) · **English** · [Español](README.es.md) · [日本語](README.ja.md)

![Hokkaido · projects and notes](assets/hero.svg)

I mostly write C++ and Python. My repositories also include a Java planning system, a Chrome extension and modeling projects. Here are a few projects with links to their code, tests or source material.

[Portfolio](https://hokkaidoooo.github.io/en/) · [Notes](https://hokkaidoooo.github.io/blog/en/) · [All repositories](https://github.com/Hokkaidoooo?tab=repositories)

## Selected projects

**[TraceDesk](https://github.com/Hokkaidoooo/tracedesk/blob/main/README.en.md) · A customer support prototype.** Each conversation is tied to a published source snapshot, and answers can point back to a page and source hash. I compared a two-role LangGraph workflow with a single-researcher baseline. The server handles refund eligibility, amounts and order state, with confirmation before a demo action runs. [Architecture](https://github.com/Hokkaidoooo/tracedesk/blob/main/docs/architecture.md) · [Evaluation](https://github.com/Hokkaidoooo/tracedesk/blob/main/docs/validation-v0.2.md) · [v0.2.0](https://github.com/Hokkaidoooo/tracedesk/releases/tag/v0.2.0)

**[Linux C++17 HTTP server](https://github.com/Hokkaidoooo/cpp-http-server/blob/main/README.en.md) · epoll and a worker pool.** One epoll thread owns sockets and parses requests incrementally. Workers handle request values and return results through eventfd; a full bounded queue returns 503. On the four-logical-core Ubuntu CI runner, hey measured 12,409 req/s at concurrency 64, with a 4.9 ms P50. [Request flow](https://github.com/Hokkaidoooo/cpp-http-server#结构) · [Benchmark data](https://github.com/Hokkaidoooo/cpp-http-server#性能) · [Build and checks](https://github.com/Hokkaidoooo/cpp-http-server#linux-构建与验证入口)

**[Supply-chain risk and credit analysis](https://github.com/Hokkaidoooo/supply-chain-risk-core/blob/main/README.en.md) · Guangzhou ICBC Cup entry.** Ranked first in both the preliminary and final rounds. The project uses NetworkX to analyze supplier relationships and risk propagation, then applies explicit credit rules to generate reports. Competition material is kept separate from the synthetic demo case. [Competition results and scope](https://github.com/Hokkaidoooo/supply-chain-risk-core/blob/main/docs/competition.md) · [Synthetic case](https://github.com/Hokkaidoooo/supply-chain-risk-core#运行完整案例)

## More projects

- [Material requirements planning](https://github.com/Hokkaidoooo/mrp-system/blob/main/README.en.md): calculates time-phased demand from a multilevel BOM, inventory, lead times and lot-sizing rules. A full planning run commits in one transaction and rolls back on error. [Calculation and edge cases](https://github.com/Hokkaidoooo/mrp-system#模块与计算过程) · [Database checks](https://github.com/Hokkaidoooo/mrp-system/blob/main/docs/optimization-validation.md)
- [Zhihu Column Exporter](https://github.com/Hokkaidoooo/zhihu-column-exporter/blob/main/README.en.md): saves columns you already have permission to read as Markdown, offline HTML and local images. It does not request cookie access and can retry individual failed chapters. [Usage](https://github.com/Hokkaidoooo/zhihu-column-exporter#使用) · [Download](https://github.com/Hokkaidoooo/zhihu-column-exporter/releases/latest)
- [Multibeam survey planning](https://github.com/Hokkaidoooo/cumcm-2023-multibeam/blob/main/README.en.md): our team’s CUMCM 2023 Problem B entry. An independent check found a missed edge in the original 32-line plan; a verified 34-line candidate covers the full width. [Geometry and checks](https://github.com/Hokkaidoooo/cumcm-2023-multibeam/blob/main/docs/geometry.md) · [Competition paper](https://github.com/Hokkaidoooo/cumcm-2023-multibeam/blob/main/paper/cumcm2023-b-paper.pdf)
- [Systems lab](https://github.com/Hokkaidoooo/cs-systems-lab/blob/main/README.en.md): step through cache replacement, x86-64 paging and TCP Reno. [Open the lab](https://hokkaidoooo.github.io/cs-systems-lab/)
- [Campus news portal](https://github.com/Hokkaidoooo/campus-news-portal/blob/main/README.en.md): a Vue 2 frontend with a Servlet/JSP administration backend.
- [Nanjing weather](https://github.com/Hokkaidoooo/nanjing-weather-visualization/blob/main/README.en.md): monthly charts and a word cloud built from 365 daily records from 2023.

## Open-source contributions

- [Kaiwu-PyTorch-Plugin #2786](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2786), [#2787](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2787), [#2788](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2788) and [#2789](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2789): fixes and regression tests for training flags, bfloat16 export, NumPy negative strides and invalid checkpoints. All four await upstream review.
- [IvorySQL #4481](https://github.com/IvorySQL/IvorySQL/pull/4481): YEAR TO MONTH interval EXTRACT support with regression coverage. Awaiting review.
- [mksglu/context-mode #1251](https://github.com/mksglu/context-mode/issues/1251): reported repeated Windows hook dependency installs and briefly visible console windows.
