[简体中文](README.md) · **English** · [Español](README.es.md) · [日本語](README.ja.md)

# Hokkaido

I mainly write C++ and Python, working on backend services, AI applications, and everyday tools, alongside notes on computer systems and project write-ups.

[Portfolio](https://hokkaidoooo.github.io/en/) · [Blog](https://hokkaidoooo.github.io/blog/en/) · [All repositories](https://github.com/Hokkaidoooo?tab=repositories)

## Selected projects

**[TraceDesk](https://github.com/Hokkaidoooo/tracedesk/blob/main/README.en.md)** — AI customer support prototype with source provenance
Conversations pin to a published knowledge snapshot so answers trace back to exact pages and sources. Supports hybrid lexical/semantic retrieval and a two-role LangGraph research flow; refund eligibility, amounts, and order state transitions live in server-side rules.
[Architecture](https://github.com/Hokkaidoooo/tracedesk/blob/main/docs/architecture.md) · [Evaluation](https://github.com/Hokkaidoooo/tracedesk/blob/main/docs/validation-v0.2.md) · [v0.2.0](https://github.com/Hokkaidoooo/tracedesk/releases/tag/v0.2.0)

**[cpp-http-server](https://github.com/Hokkaidoooo/cpp-http-server/blob/main/README.en.md)** — Linux C++17 HTTP server
A single `epoll` thread owns connections and parses requests incrementally; a bounded worker pool handles requests and returns responses via `eventfd`, replying with `503` when full. Measured 12,409 req/s on `GET /` (P50 4.9 ms) at concurrency 64 on a 4-core Ubuntu CI runner, with MongoDB-backed auth sessions and atomic PNG storage.
[Architecture](https://github.com/Hokkaidoooo/cpp-http-server#结构) · [Benchmarks](https://github.com/Hokkaidoooo/cpp-http-server#性能)

**[supply-chain-risk-core](https://github.com/Hokkaidoooo/supply-chain-risk-core/blob/main/README.en.md)** — Supply-chain risk and credit analysis
Ranked 1st in both preliminary and final rounds of the 5th Pazhou Algorithm Competition (Guangzhou ICBC Cup track). Uses NetworkX to model supplier relationships and risk propagation, combining financial indicators and credit rules to generate multi-format reports.
[Competition results](https://github.com/Hokkaidoooo/supply-chain-risk-core/blob/main/docs/competition.md) · [Synthetic demo](https://github.com/Hokkaidoooo/supply-chain-risk-core#运行完整案例)

**[cs-systems-lab](https://github.com/Hokkaidoooo/cs-systems-lab/blob/main/README.en.md)** — Interactive computer systems lab
Explore cache replacement (side-by-side LRU vs. FIFO on the same access trace), x86-64 four-level page translation, and TCP Reno congestion control in the browser.
[Open lab](https://hokkaidoooo.github.io/cs-systems-lab/)

## Tools & other projects

- **[zhihu-column-exporter](https://github.com/Hokkaidoooo/zhihu-column-exporter/blob/main/README.en.md)**: Chrome extension that exports readable Zhihu columns to Markdown, offline HTML, and local images with per-chapter retry. [Download](https://github.com/Hokkaidoooo/zhihu-column-exporter/releases/latest)
- **[mubu-exporter](https://github.com/Hokkaidoooo/mubu-exporter/blob/main/README.en.md)**: Converts Mubu outlines into portable Markdown, preserving folder structure, tables, formulas, and local images. [v0.1.0](https://github.com/Hokkaidoooo/mubu-exporter/releases/tag/v0.1.0)
- **[aistudio-paper-reader](https://github.com/Hokkaidoooo/aistudio-paper-reader/blob/main/README.en.md)**: Chrome/Edge extension that cleans up long Google AI Studio answers for reading and exports selected Q&A pairs to Markdown. [Download](https://github.com/Hokkaidoooo/aistudio-paper-reader/releases/latest)
- **[mrp-system](https://github.com/Hokkaidoooo/mrp-system/blob/main/README.en.md)**: Java / Struts2 / Hibernate coursework system computing time-phased demand from multilevel BOMs, inventory, lead times, and lot sizing in a single transaction. [Calculation notes](https://github.com/Hokkaidoooo/mrp-system#模块与计算过程)
- **[cumcm-2023-multibeam](https://github.com/Hokkaidoooo/cumcm-2023-multibeam/blob/main/README.en.md)**: Team entry for CUMCM 2023 Problem B; follow-up verification uncovered an edge coverage gap in the original 32-line plan and validated a full-width 34-line solution. [Geometry notes](https://github.com/Hokkaidoooo/cumcm-2023-multibeam/blob/main/docs/geometry.md) · [Paper](https://github.com/Hokkaidoooo/cumcm-2023-multibeam/blob/main/paper/cumcm2023-b-paper.pdf)

## Open-source contributions

- **Kaiwu-PyTorch-Plugin**: [#2786](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2786), [#2787](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2787), [#2788](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2788), [#2789](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2789) — fixes and regression tests for training flags, bfloat16 export, NumPy negative strides, and invalid checkpoints (PRs open)
- **IvorySQL**: [#4481](https://github.com/IvorySQL/IvorySQL/pull/4481) — `EXTRACT` support for `YEAR TO MONTH` intervals with regression tests (PR open)
- **mksglu/context-mode**: [#1251](https://github.com/mksglu/context-mode/issues/1251) — reported repeated Windows hook dependency installs and brief console window flashes
