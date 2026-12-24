[简体中文](README.md) · [English](README.en.md) · [Español](README.es.md) · **日本語**

# Hokkaido

主に C++ と Python を使い、バックエンド開発・AI アプリ・実用ツールを作っています。計算機システムの原理や開発メモもブログに書いています。

[ポートフォリオ](https://hokkaidoooo.github.io/ja/) · [ブログ](https://hokkaidoooo.github.io/blog/ja/) · [全リポジトリ](https://github.com/Hokkaidoooo?tab=repositories)

## 主なプロジェクト

**[TraceDesk](https://github.com/Hokkaidoooo/tracedesk/blob/main/README.ja.md)** — 原文トレーサビリティ付き AI カスタマーサポート試作
会話を公開済み資料のバージョンに紐づけ、回答から該当ページと出典をたどれます。語彙・意味のハイブリッド検索と 2 役構成の LangGraph 調査フローを備え、返金条件・金額・注文状態の遷移はサーバー側のルールで制御しています。
[設計](https://github.com/Hokkaidoooo/tracedesk/blob/main/docs/architecture.md) · [評価](https://github.com/Hokkaidoooo/tracedesk/blob/main/docs/validation-v0.2.md) · [v0.2.0](https://github.com/Hokkaidoooo/tracedesk/releases/tag/v0.2.0)

**[cpp-http-server](https://github.com/Hokkaidoooo/cpp-http-server/blob/main/README.ja.md)** — Linux 向け C++17 HTTP サーバー
単一の `epoll` スレッドが接続管理と逐次パースを担当し、上限付きワーカープールが処理結果を `eventfd` 経由で返します（キュー満杯時は `503`）。4 コアの Ubuntu CI runner で 64 並列 `GET /` が毎秒 12,409 件（P50 4.9 ms）。MongoDB 認証セッションと PNG アトミック保存に対応しています。
[構成](https://github.com/Hokkaidoooo/cpp-http-server#结构) · [ベンチマーク](https://github.com/Hokkaidoooo/cpp-http-server#性能)

**[supply-chain-risk-core](https://github.com/Hokkaidoooo/supply-chain-risk-core/blob/main/README.ja.md)** — サプライチェーンリスク・与信分析
第 5 回琶洲アルゴリズム大会（広州 ICBC Cup 部門）予選・決勝ともに 1 位。NetworkX で取引関係とリスク伝播経路を解析し、財務指標と与信ルールを組み合わせて複数形式のレポートを生成します。
[大会結果](https://github.com/Hokkaidoooo/supply-chain-risk-core/blob/main/docs/competition.md) · [合成デモ](https://github.com/Hokkaidoooo/supply-chain-risk-core#运行完整案例)

**[cs-systems-lab](https://github.com/Hokkaidoooo/cs-systems-lab/blob/main/README.ja.md)** — 計算機システム対話型実験室
ブラウザー上でキャッシュ置換（同一アクセス列での LRU / FIFO 比較）、x86-64 4 段ページテーブル変換、TCP Reno 輻輳制御を動かして観察できます。
[実験室を開く](https://hokkaidoooo.github.io/cs-systems-lab/)

## ツール・その他のプロジェクト

- **[zhihu-column-exporter](https://github.com/Hokkaidoooo/zhihu-column-exporter/blob/main/README.ja.md)**：閲覧権限のある知乎コラムを Markdown・オフライン HTML・ローカル画像として保存する Chrome 拡張。失敗した記事だけ再試行できます。[ダウンロード](https://github.com/Hokkaidoooo/zhihu-column-exporter/releases/latest)
- **[mubu-exporter](https://github.com/Hokkaidoooo/mubu-exporter/blob/main/README.ja.md)**：Mubu のアウトラインをフォルダー構造・表・数式・ローカル画像ごと移行しやすい Markdown へ変換する CLI。[v0.1.0](https://github.com/Hokkaidoooo/mubu-exporter/releases/tag/v0.1.0)
- **[aistudio-paper-reader](https://github.com/Hokkaidoooo/aistudio-paper-reader/blob/main/README.ja.md)**：Google AI Studio の長文回答を読みやすく整え、選択した Q&A を Markdown に書き出す Chrome / Edge 拡張。[ダウンロード](https://github.com/Hokkaidoooo/aistudio-paper-reader/releases/latest)
- **[mrp-system](https://github.com/Hokkaidoooo/mrp-system/blob/main/README.ja.md)**：多段階 BOM・在庫・リードタイム・ロット規則から期別需要を計算し、1 トランザクションで反映する Java / Struts2 / Hibernate 授業課題システム。[計算仕様](https://github.com/Hokkaidoooo/mrp-system#模块与计算过程)
- **[cumcm-2023-multibeam](https://github.com/Hokkaidoooo/cumcm-2023-multibeam/blob/main/README.ja.md)**：2023 年 CUMCM B 問チーム作品。事後の独立検証で元の 32 本案の端部漏れを見つけ、全幅を覆う 34 本案を確認しました。[幾何検証](https://github.com/Hokkaidoooo/cumcm-2023-multibeam/blob/main/docs/geometry.md) · [論文](https://github.com/Hokkaidoooo/cumcm-2023-multibeam/blob/main/paper/cumcm2023-b-paper.pdf)

## オープンソース貢献

- **Kaiwu-PyTorch-Plugin**：[#2786](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2786)・[#2787](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2787)・[#2788](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2788)・[#2789](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2789) — 学習フラグ、bfloat16 出力、NumPy 負 stride、無効 checkpoint の修正と回帰テスト（PR レビュー待ち）
- **IvorySQL**：[#4481](https://github.com/IvorySQL/IvorySQL/pull/4481) — `YEAR TO MONTH` interval の `EXTRACT` 対応と回帰テスト（PR レビュー待ち）
- **mksglu/context-mode**：[#1251](https://github.com/mksglu/context-mode/issues/1251) — Windows で hook 依存パッケージが重複インストールされコンソールが一瞬表示される問題を報告
