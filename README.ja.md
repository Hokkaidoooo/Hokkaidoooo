# Hokkaido

[简体中文](README.md) · [English](README.en.md) · [Español](README.es.md) · **日本語**

システムプログラミング、バックエンド、回答の根拠や操作結果を検証できる AI エージェントに取り組んでいます。主に使うのは C++17、Python、Linux です。ソケットを管理するのはどのスレッドか、回答の根拠は原文のどこか、測線の間に未測量の領域が残らないか。実際に確かめられる問いから開発を始めます。

[作品集](https://hokkaidoooo.github.io/ja/) · [学習ノート](https://hokkaidoooo.github.io/blog/ja/) · [リポジトリ一覧](https://github.com/Hokkaidoooo?tab=repositories)

## 主なプロジェクト

**[TraceDesk](https://github.com/Hokkaidoooo/tracedesk/blob/main/README.ja.md)｜根拠をたどれるカスタマーサポート。** 問い合わせごとに公開済みの資料の版を固定し、回答から原文のページとハッシュ値をたどれます。LangGraph の調査役が根拠を集め、検証役が照合します。返金額や状態遷移はサーバー側が決定し、デモ取引には利用者の確認が必要です。[設計](https://github.com/Hokkaidoooo/tracedesk/blob/main/docs/architecture.md) · [評価](https://github.com/Hokkaidoooo/tracedesk/blob/main/docs/validation-v0.2.md) · [v0.2.0](https://github.com/Hokkaidoooo/tracedesk/releases/tag/v0.2.0)

**[Linux 向け C++17 HTTP サーバー](https://github.com/Hokkaidoooo/cpp-http-server/blob/main/README.ja.md)｜接続をどのスレッドが管理するか。** 一つの epoll スレッドがソケットを管理し、リクエストを逐次解析します。ワーカーは要求の値だけを受け取り、完了キューと eventfd で結果を返します。処理待ちキューが満杯なら 503 を返します。公開した 4 論理コアの Ubuntu CI 環境では、同時接続数 64 の `GET /` で毎秒 12,409 件（中央値）、応答時間 P50 は 4.9 ms でした。[ベンチマークの条件](https://github.com/Hokkaidoooo/cpp-http-server/tree/main/bench)

**[資材所要量計画](https://github.com/Hokkaidoooo/mrp-system/blob/main/README.ja.md)｜部品表から計画オーダーまで。** Java の計算サービスが多段階の部品表を展開し、在庫、リードタイム、ロット規則を反映します。同じ入力スナップショットで計算し、結果を一つのトランザクションで更新。循環、入力不足、算術オーバーフローは明示的なエラーとして扱います。[データベースとデプロイの検証](https://github.com/Hokkaidoooo/mrp-system/blob/main/docs/optimization-validation.md)

**[知乎コラムのエクスポート](https://github.com/Hokkaidoooo/zhihu-column-exporter/blob/main/README.ja.md)｜オフラインで読む。** 閲覧権限のあるコラムを Markdown、オフライン HTML、ローカル画像として保存する Chrome 拡張です。Cookie へのアクセス権限を要求せず、通常のログイン状態を使います。失敗した章だけ再取得できます。[ダウンロード](https://github.com/Hokkaidoooo/zhihu-column-exporter/releases/latest)

**[サプライチェーンリスクと与信分析](https://github.com/Hokkaidoooo/supply-chain-risk-core/blob/main/README.ja.md)｜取引先を通じたリスクの波及をたどる。** このプロジェクトは Guangzhou ICBC Cup の予選と決勝でともに 1 位となりました。財務指標や企業間の依存関係を明示的な与信ルールと組み合わせた Python パッケージです。再現可能な合成事例と、コンテストの実際の提出物を分けて公開しています。[結果と境界](https://github.com/Hokkaidoooo/supply-chain-risk-core/blob/main/docs/competition.md) · [サンプルレポート](https://github.com/Hokkaidoooo/supply-chain-risk-core/blob/main/examples/results/report.md) · [決勝提出物](https://github.com/Hokkaidoooo/supply-chain-risk-core/tree/main/case-studies/finals)

**[マルチビーム測線の計画](https://github.com/Hokkaidoooo/cumcm-2023-multibeam/blob/main/README.ja.md)｜CUMCM 2023・B 問。** 3 人チームで、傾斜した海底に対するソナーの観測範囲をモデル化しました。元の論文と独立した重複率の検証を収録。第 3 問では当時の 32 本案に未測量の端部があり、再検証した 34 本案で全幅をカバーできます。[提出論文（中国語 PDF）](https://github.com/Hokkaidoooo/cumcm-2023-multibeam/blob/main/paper/cumcm2023-b-paper.pdf)

## オープンソースへの貢献

- [Kaiwu-PyTorch-Plugin #2786](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2786)、[#2787](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2787)、[#2788](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2788)、[#2789](https://github.com/qboson/kaiwu-pytorch-plugin/pull/2789)：学習フラグ、bfloat16 のエクスポート、NumPy の負の stride、無効な checkpoint に対する修正と回帰テストを提出しました。4 件とも上流のレビュー待ちです。
- [IvorySQL #4481](https://github.com/IvorySQL/IvorySQL/pull/4481)：YEAR TO MONTH interval の `EXTRACT` 対応と回帰テストを提出しました。レビュー待ちです。
- [mksglu/context-mode #1251](https://github.com/mksglu/context-mode/issues/1251)：Windows で hook 依存パッケージが繰り返しインストールされ、コンソールが一瞬表示される問題を報告・分析しました。

## そのほかの取り組み

- [システム実験室](https://github.com/Hokkaidoooo/cs-systems-lab/blob/main/README.ja.md)：キャッシュ置換、x86-64 のページング、TCP Reno をステップ実行できます。[実験室を開く（中国語）](https://hokkaidoooo.github.io/cs-systems-lab/)
- [学内ニュースポータル](https://github.com/Hokkaidoooo/campus-news-portal/blob/main/README.ja.md)：Vue 2 のニュース画面と Servlet/JSP の管理画面を備えています。
- [南京の気象データ可視化](https://github.com/Hokkaidoooo/nanjing-weather-visualization/blob/main/README.ja.md)：2023 年の気象記録 365 日分から月別グラフとワードクラウドを作成します。
- [context-mode への Windows 不具合報告](https://github.com/mksglu/context-mode/issues/1251)：フック依存パッケージの再インストールと、コンソールウィンドウが一瞬開く現象を調査しました。
