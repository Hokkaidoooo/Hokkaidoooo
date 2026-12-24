[简体中文](README.md) · [English](README.en.md) · [Español](README.es.md) · **日本語**

![Hokkaido · プロジェクトとノート](assets/hero.svg)

主に C++ と Python を使っています。Java の資材計画システム、Chrome 拡張、数理モデリングのプロジェクトもあります。ここでは、コードやテスト、元資料を確認できるものをいくつか紹介します。

[作品集](https://hokkaidoooo.github.io/ja/) · [学習ノート](https://hokkaidoooo.github.io/blog/ja/) · [リポジトリ一覧](https://github.com/Hokkaidoooo?tab=repositories)

## 主なプロジェクト

**[TraceDesk](https://github.com/Hokkaidoooo/tracedesk/blob/main/README.ja.md) · カスタマーサポートのプロトタイプ。** 会話ごとに公開済み資料の版を固定し、回答から原文のページとハッシュ値をたどれます。LangGraph の二役構成を、一人の調査役だけのベースラインと比較しました。返金条件、金額、注文状態はサーバー側のルールで処理し、デモ操作には確認が必要です。 [設計](https://github.com/Hokkaidoooo/tracedesk/blob/main/docs/architecture.md) · [評価](https://github.com/Hokkaidoooo/tracedesk/blob/main/docs/validation-v0.2.md) · [v0.2.0](https://github.com/Hokkaidoooo/tracedesk/releases/tag/v0.2.0)

**[Linux 向け C++17 HTTP サーバー](https://github.com/Hokkaidoooo/cpp-http-server/blob/main/README.ja.md) · epoll とワーカープール。** 一つの epoll スレッドがソケットを管理してリクエストを逐次解析します。ワーカーはリクエストの値を処理し、eventfd 経由で結果を返します。上限付きキューが満杯なら 503 を返します。4 論理コアの Ubuntu CI runner で hey を実行し、同時実行数 64 の GET / は毎秒 12,409 件、P50 は 4.9 ms でした。 [リクエストの流れ](https://github.com/Hokkaidoooo/cpp-http-server#结构) · [負荷テスト](https://github.com/Hokkaidoooo/cpp-http-server#性能) · [ビルドと検証](https://github.com/Hokkaidoooo/cpp-http-server#linux-构建与验证入口)

**[サプライチェーンリスクと与信分析](https://github.com/Hokkaidoooo/supply-chain-risk-core/blob/main/README.ja.md) · Guangzhou ICBC Cup の参戦プロジェクト。** 予選と決勝の両方で 1 位でした。NetworkX で取引先の関係とリスク伝播を分析し、与信ルールに沿ってレポートを作成します。大会資料と合成デモ事例は分けて公開しています。 [大会結果と範囲](https://github.com/Hokkaidoooo/supply-chain-risk-core/blob/main/docs/competition.md) · [合成デモ](https://github.com/Hokkaidoooo/supply-chain-risk-core#运行完整案例)

## その他のプロジェクト

- [資材所要量計画](https://github.com/Hokkaidoooo/mrp-system/blob/main/README.ja.md)：多段階 BOM、在庫、リードタイム、ロット規則から期別需要を計算します。計画全体を一つのトランザクションで保存し、失敗時はロールバックします。 [計算と境界条件](https://github.com/Hokkaidoooo/mrp-system#模块与计算过程) · [データベース検証](https://github.com/Hokkaidoooo/mrp-system/blob/main/docs/optimization-validation.md)
- [知乎コラムのオフライン保存](https://github.com/Hokkaidoooo/zhihu-column-exporter/blob/main/README.ja.md)：閲覧権限のあるコラムを Markdown、オフライン HTML、ローカル画像として保存する Chrome 拡張です。Cookie 権限を要求せず、失敗した章だけ再取得できます。 [使い方](https://github.com/Hokkaidoooo/zhihu-column-exporter#使用) · [ダウンロード](https://github.com/Hokkaidoooo/zhihu-column-exporter/releases/latest)
- [マルチビーム測線計画](https://github.com/Hokkaidoooo/cumcm-2023-multibeam/blob/main/README.ja.md)：2023 年 CUMCM B 問のチーム作品です。独立検証では、元の 32 本案に端部の未測量領域が見つかり、確認済みの 34 本案では全幅をカバーできました。 [幾何と検証](https://github.com/Hokkaidoooo/cumcm-2023-multibeam/blob/main/docs/geometry.md) · [論文](https://github.com/Hokkaidoooo/cumcm-2023-multibeam/blob/main/paper/cumcm2023-b-paper.pdf)
- [システム実験室](https://github.com/Hokkaidoooo/cs-systems-lab/blob/main/README.ja.md)：キャッシュ置換、x86-64 ページング、TCP Reno をステップごとに確認できます。 [実験室を開く](https://hokkaidoooo.github.io/cs-systems-lab/)
- [学内ニュースポータル](https://github.com/Hokkaidoooo/campus-news-portal/blob/main/README.ja.md)：Vue 2 の画面と Servlet/JSP の管理バックエンド。
- [南京の気象データ可視化](https://github.com/Hokkaidoooo/nanjing-weather-visualization/blob/main/README.ja.md)：2023 年の気象記録 365 日分から月別グラフとワードクラウドを作成しました。

## オープンソースへの貢献

- [Kaiwu-PyTorch-Plugin #2786](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2786)、[#2787](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2787)、[#2788](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2788)、[#2789](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2789)：学習フラグ、bfloat16 出力、NumPy の負の stride、無効な checkpoint の修正と回帰テストです。4 件ともレビュー待ちです。
- [IvorySQL #4481](https://github.com/IvorySQL/IvorySQL/pull/4481)：YEAR TO MONTH interval の EXTRACT 対応と回帰テストを提出しました。レビュー待ちです。
- [mksglu/context-mode #1251](https://github.com/mksglu/context-mode/issues/1251)：Windows で hook の依存パッケージが繰り返しインストールされ、コンソールが一瞬表示される問題を報告しました。
