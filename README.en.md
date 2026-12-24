# Hokkaido

[简体中文](README.md) · **English** · [Español](README.es.md) · [日本語](README.ja.md)

I work on systems programming, backend services and AI agents whose answers and actions can be checked. Most of my work uses C++17, Python and Linux. I like a project with a question I can test: who owns a socket, which passage supports an answer, or where a survey plan leaves a gap.

[Portfolio](https://hokkaidoooo.github.io/en/) · [Notes](https://hokkaidoooo.github.io/blog/en/) · [All repositories](https://github.com/Hokkaidoooo?tab=repositories)

## Selected projects

**[TraceDesk](https://github.com/Hokkaidoooo/tracedesk/blob/main/README.en.md) · Customer support with traceable evidence.** A query is tied to a published knowledge snapshot. Answers can point back to a page and a source hash. A LangGraph researcher gathers evidence and a verifier checks it; refund amounts and state transitions are calculated by the server, and a user must confirm before a demo transaction runs. [Architecture](https://github.com/Hokkaidoooo/tracedesk/blob/main/docs/architecture.md) · [Evaluation](https://github.com/Hokkaidoooo/tracedesk/blob/main/docs/validation-v0.2.md) · [v0.2.0](https://github.com/Hokkaidoooo/tracedesk/releases/tag/v0.2.0)

**[Linux C++17 HTTP server](https://github.com/Hokkaidoooo/cpp-http-server/blob/main/README.en.md) · Who owns the connection?** A single epoll thread owns sockets and incrementally parses requests; workers receive request values and return results via an eventfd-backed completion queue. A full work queue returns 503. On the documented four-logical-core Ubuntu CI runner, `GET /` reached 12,409 requests/s (median; concurrency 64, P50 4.9 ms). [Benchmark setup](https://github.com/Hokkaidoooo/cpp-http-server/tree/main/bench)

**[Material requirements planning](https://github.com/Hokkaidoooo/mrp-system/blob/main/README.en.md) · From bill of materials to planned orders.** A Java service expands multilevel demand using inventory, lead times and lot sizes. Each run uses one input snapshot and commits its output as a batch. Cycles, missing inputs and overflow are explicit errors; a failed run rolls back. [Database and deployment checks](https://github.com/Hokkaidoooo/mrp-system/blob/main/docs/optimization-validation.md)

**[Zhihu Column Exporter](https://github.com/Hokkaidoooo/zhihu-column-exporter/blob/main/README.en.md) · Read offline.** This Chrome extension archives columns you already have permission to read as Markdown, offline HTML and local images. It reuses your normal signed-in browser session, does not request cookie access and can retry just the chapters that failed. [Download](https://github.com/Hokkaidoooo/zhihu-column-exporter/releases/latest)

**[Supply-chain risk and credit analysis](https://github.com/Hokkaidoooo/supply-chain-risk-core/blob/main/README.en.md) · Trace exposure through a network.** The project was ranked first in both the preliminary and final rounds of the Guangzhou ICBC Cup challenge. A Python package links financial indicators and upstream dependencies to explicit credit rules. Explore a reproducible synthetic case alongside the actual competition deliverables; the two use different data. [Competition notes](https://github.com/Hokkaidoooo/supply-chain-risk-core/blob/main/docs/competition.md) · [Sample report](https://github.com/Hokkaidoooo/supply-chain-risk-core/blob/main/examples/results/report.md) · [Final submission](https://github.com/Hokkaidoooo/supply-chain-risk-core/tree/main/case-studies/finals)

**[Multibeam survey planning](https://github.com/Hokkaidoooo/cumcm-2023-multibeam/blob/main/README.en.md) · CUMCM 2023, Problem B.** Our three-person team modeled sonar coverage over a sloping seabed. The public repository keeps the original paper alongside an independent overlap check. For Problem 3, the historical 32-line plan misses a boundary; the verified 34-line candidate covers the full width. [Paper (Chinese, PDF)](https://github.com/Hokkaidoooo/cumcm-2023-multibeam/blob/main/paper/cumcm2023-b-paper.pdf)

## Open-source contributions

- [Kaiwu-PyTorch-Plugin #2786](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2786), [#2787](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2787), [#2788](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2788) and [#2789](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2789): submitted fixes and regression tests for training flags, bfloat16 export, NumPy negative-stride inputs and invalid checkpoints. All four are awaiting upstream review.
- [IvorySQL #4481](https://github.com/IvorySQL/IvorySQL/pull/4481): submitted YEAR TO MONTH interval `EXTRACT` support with regression coverage. Awaiting upstream review.
- [mksglu/context-mode #1251](https://github.com/mksglu/context-mode/issues/1251): reported and diagnosed repeated Windows hook dependency installation and briefly visible console windows.

## More to explore

- [Systems lab](https://github.com/Hokkaidoooo/cs-systems-lab/blob/main/README.en.md): step through cache replacement, x86-64 paging and TCP Reno. [Open the lab (Chinese)](https://hokkaidoooo.github.io/cs-systems-lab/)
- [Campus news portal](https://github.com/Hokkaidoooo/campus-news-portal/blob/main/README.en.md): a Vue 2 news site and a Servlet/JSP administration backend.
- [Nanjing weather](https://github.com/Hokkaidoooo/nanjing-weather-visualization/blob/main/README.en.md): a notebook and scripts turn 365 daily records from 2023 into monthly charts and a word cloud.
- [Windows issue report for context-mode](https://github.com/mksglu/context-mode/issues/1251): diagnosis of repeated hook dependency installation and briefly visible console windows.
