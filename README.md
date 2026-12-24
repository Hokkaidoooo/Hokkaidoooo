[**简体中文**](https://github.com/Hokkaidoooo/Hokkaidoooo/blob/main/README.md) · [English](https://github.com/Hokkaidoooo/Hokkaidoooo/blob/main/README.en.md) · [Español](https://github.com/Hokkaidoooo/Hokkaidoooo/blob/main/README.es.md) · [日本語](https://github.com/Hokkaidoooo/Hokkaidoooo/blob/main/README.ja.md)

![Hokkaido · 项目与手记](assets/hero.svg)

### 关于

我主要写 C++ 和 Python，也做过 Java 系统、浏览器扩展和数学建模。下面挑了几项项目，代码、测试和比赛资料都能从链接里查看。

[个人作品集](https://hokkaidoooo.github.io/) · [技术手记](https://hokkaidoooo.github.io/blog/) · [GitHub 仓库列表](https://github.com/Hokkaidoooo?tab=repositories)

---

## 重点项目

**[TraceDesk](https://github.com/Hokkaidoooo/tracedesk) · 客服原型。** 对话绑定到已发布的资料版本，回答可以回到原文页码和来源散列。双角色 LangGraph 流程与单研究者基线做过消融对比。退款资格、金额和订单状态由服务端规则处理，演示操作需要用户确认。 [架构说明](https://github.com/Hokkaidoooo/tracedesk/blob/main/docs/architecture.md) · [评测记录](https://github.com/Hokkaidoooo/tracedesk/blob/main/docs/validation-v0.2.md) · [v0.2.0](https://github.com/Hokkaidoooo/tracedesk/releases/tag/v0.2.0)

**[Linux C++17 HTTP 服务](https://github.com/Hokkaidoooo/cpp-http-server) · epoll 与线程池。** epoll 线程持有连接并增量解析请求，工作线程处理请求值，通过 eventfd 回传结果；有界队列满时返回 503。Ubuntu CI 的四核 runner 上，hey 并发 64 压测中 GET / 达到 12,409 req/s，P50 为 4.9 ms。 [请求流程](https://github.com/Hokkaidoooo/cpp-http-server#结构) · [压测数据](https://github.com/Hokkaidoooo/cpp-http-server#性能) · [构建与验证](https://github.com/Hokkaidoooo/cpp-http-server#linux-构建与验证入口)

**[产业链风险与授信分析](https://github.com/Hokkaidoooo/supply-chain-risk-core) · 工行杯参赛工程。** 初赛和决赛均排名第一。用 NetworkX 分析供应链关系与风险传导，并按授信规则生成报告。仓库把参赛材料和合成演示案例分开保存。 [比赛结果与范围](https://github.com/Hokkaidoooo/supply-chain-risk-core/blob/main/docs/competition.md) · [合成案例](https://github.com/Hokkaidoooo/supply-chain-risk-core#运行完整案例)

## 其他项目

- [MRP 物料需求计划](https://github.com/Hokkaidoooo/mrp-system)：从多层 BOM、库存、提前期和批量规则计算分期需求；整批结果在一个事务中提交，异常时回滚。 [计算与边界](https://github.com/Hokkaidoooo/mrp-system#模块与计算过程) · [数据库验证](https://github.com/Hokkaidoooo/mrp-system/blob/main/docs/optimization-validation.md)
- [知乎专栏离线归档](https://github.com/Hokkaidoooo/zhihu-column-exporter)：Chrome 扩展，将有权阅读的专栏保存为 Markdown、离线 HTML 和本地图片。不申请 Cookie 权限，失败章节可以单独补读。 [使用说明](https://github.com/Hokkaidoooo/zhihu-column-exporter#使用) · [下载](https://github.com/Hokkaidoooo/zhihu-column-exporter/releases/latest)
- [多波束测线规划](https://github.com/Hokkaidoooo/cumcm-2023-multibeam)：2023 数模国赛 B 题团队作品。独立复核发现原 32 条测线方案有边缘漏测，34 条候选方案覆盖全宽。 [几何推导与复核](https://github.com/Hokkaidoooo/cumcm-2023-multibeam/blob/main/docs/geometry.md) · [参赛论文](https://github.com/Hokkaidoooo/cumcm-2023-multibeam/blob/main/paper/cumcm2023-b-paper.pdf)
- [系统原理实验室](https://github.com/Hokkaidoooo/cs-systems-lab)：在浏览器中观察 Cache 替换、x86-64 四级页表和 TCP Reno。 [在线体验](https://hokkaidoooo.github.io/cs-systems-lab/)
- [校园新闻门户](https://github.com/Hokkaidoooo/campus-news-portal)：Vue 2 前台与 Servlet/JSP 管理后台。
- [南京气象数据可视化](https://github.com/Hokkaidoooo/nanjing-weather-visualization)：用 2023 年 365 天天气记录生成月度图表和年度词云。

## 开源参与

- [Kaiwu-PyTorch-Plugin #2786](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2786)、[#2787](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2787)、[#2788](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2788)、[#2789](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2789)：涉及训练标记、bfloat16 导出、NumPy 负 stride 和无效 checkpoint 的修复与回归测试，均待上游审阅。
- [IvorySQL #4481](https://github.com/IvorySQL/IvorySQL/pull/4481)：YEAR TO MONTH interval 的 EXTRACT 支持与回归测试，待上游审阅。
- [mksglu/context-mode #1251](https://github.com/mksglu/context-mode/issues/1251)：报告 Windows Hook 依赖重复安装和控制台短暂弹出的问题。
