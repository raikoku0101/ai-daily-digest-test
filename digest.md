# AI Daily Digest — 2026-12-23

## 今日のハイライト
- **Claude Code の advisor 機能が 2027/1/5 に既定で無効化**: Anthropic の API・アプリ経由で使っている場合、実験的 advisor が止まります。使っているなら環境変数での再有効化を検討してください。
- **プロジェクト間メッセージがベータ開始**: Pro・Max・Ultra で、プロジェクト同士がメッセージを送れるようになりました。複数プロジェクトの連携運用に影響します。
- **エージェント研究が上位を占める**: 自己管理型エージェントチーム(174 票)と脆弱性発見ベンチマーク(162 票)が突出しています。ロボット操作系の論文も多数ランクインしました。


## Claude Code / Anthropic アップデート

### Claude 製品の更新(claude.com/changelog)
- **12/22 プロジェクト同士でメッセージ送信が可能に** — 1 つのプロジェクトから他のプロジェクトへメッセージを送れるようになりました。Pro・Max・Ultra プランでベータ提供です。 [原文](https://claude.com/changelog/projects-can-message-each-other)
- **12/21 Claude Code の実験的 advisor 機能が 1 月に無効化** — 2027 年 1 月 5 日から、Anthropic の API・アプリ経由で Claude Code を使う場合、実験的な advisor 機能が無効になります。当面は環境変数で再度有効化できます。 [原文](https://claude.com/changelog/claude-code-advisor-turns-off-by-default)

取得できなかった物: Claude Code のリリース情報(GitHub の API と Atom フィードがどちらも 403 で取得不可)

## 注目論文 TOP 10

1. Self-Managing Agent Teams Achieve Collective Intelligence | 👍174 | https://arxiv.org/abs/2612.34628
🎯背景: LLM エージェントのチームは、同じコストで単独エージェントを超える「集団知能」を期待されている。
🔧手法: 作業の編成そのものをチーム自身が管理する自己管理型のエージェントチームを提案(要旨冒頭より)。
📊結果: 要旨の取得範囲では数値は不明。
💡意義: チームの価値は個々の能力より仕事の組織化にあるという視点を示す。
⚠️限界: 要旨 200 文字のみで判断しており、詳細は原論文を要確認。

2. CyberPlayground: A Controllable Benchmark for Repository-Level Agentic Vulnerability Discovery | 👍162 | https://arxiv.org/abs/2612.18102
🎯背景: リポジトリ監査に LLM エージェントが使われるが、既知 CVE での評価は事前学習データの汚染の恐れがある。
🔧手法: 制御可能なベンチマークでリポジトリ規模の脆弱性発見を評価する。
📊結果: 要旨の取得範囲では数値は不明。
💡意義: 汚染を避けた脆弱性発見エージェントの評価基盤になりうる。
⚠️限界: 詳細な設計と結果は未確認。

3. Hidden Positives: Why Code Retrieval Benchmarks Underestimate Model Quality | 👍62 | https://arxiv.org/abs/2612.33656
🎯背景: テキスト-コード埋め込みの進歩は、コード検索ベンチマークの問題に妨げられている。
🔧手法: 正当な代替実装を不正解扱いにしてしまう点(隠れた正例)を分析する。
📊結果: 要旨の取得範囲では数値は不明。
💡意義: ベンチマークがモデル品質を過小評価している可能性を示す。
⚠️限界: 修正後の評価の影響度は未確認。

4. Ichnia: From General to Medical Deep Research | 👍44 | https://arxiv.org/abs/2612.34550
🎯背景: 医療分野の深層調査エージェントは、根拠の強さや適用可能性を評価する必要がある。
🔧手法: 汎用の deep research を医療向けに発展させる。
📊結果: 要旨の取得範囲では数値は不明。
💡意義: 医療領域での証拠統合型レポート生成に向けた取り組み。
⚠️限界: 詳細は未確認。

5. Keep Moving, Robot | 👍39 | https://arxiv.org/abs/2612.35234
🎯背景: VLM がロボット操作エージェントとして、カメラ・状態・指示から終端効果器コマンドを直接生成できるようになった。
🔧手法: 動作を止めずに連続して動かすための手法(題名と要旨冒頭より)。
📊結果: 要旨の取得範囲では数値は不明。
💡意義: VLM ベースのロボット制御の実用化に関わる。
⚠️限界: 詳細は未確認。

6. LLScenes: A Dataset of High-Fidelity 3D Scenes Modeled Agentically from Real-World Scans | 👍39 | https://arxiv.org/abs/2612.34577
🎯背景: 実環境の画像から物理シミュレーションの出発点となる編集可能な 3D シーンが求められる。
🔧手法: 実環境の画像から、エージェントによって編集可能な 3D シーンを再構成する。
📊結果: 撮影した視点を再現するシーンのデータセットを公開。
💡意義: シミュレーション用の高精細 3D 資産の供給源になる。
⚠️限界: 規模や品質の詳細は未確認。

7. CoSiT: Construct, Simulate, and Transfer for Real-to-Sim-to-Real Robot Manipulation | 👍36 | https://arxiv.org/abs/2612.34071
🎯背景: 実世界での試行錯誤はコストが高く、ロボットの経験獲得を制限する。
🔧手法: 多様なシミュレーションの中でエージェントの方策を進化させ、実機へ転移する real-to-sim-to-real 枠組み。
📊結果: 要旨の取得範囲では数値は不明。
💡意義: 実機試行を減らして方策を改善する道筋。
⚠️限界: 詳細は未確認。

8. SwiftWAM: Rolling Multi-Horizon Latent World-Action Models from Scratch for Real-Time Manipulation | 👍33 | https://arxiv.org/abs/2612.29342
🎯背景: 汎用なロボットエージェントは遅く、既存の WAM は数十億パラメータ級に依存している。
🔧手法: ローリング式のマルチホライズン潜在 world-action model をゼロから学習する。
📊結果: 要旨の取得範囲では数値は不明。
💡意義: 小型でリアルタイムな操作モデルの可能性を示す。
⚠️限界: 詳細は未確認。

9. Spatial Intelligence: Foundations, Architectures, Methodologies, Applications and Challenges | 👍29 | https://arxiv.org/abs/2612.31362
🎯背景: 環境を知覚・表現・推論し行動する空間知能は AGI への基盤的課題。
🔧手法: 基礎・アーキテクチャ・手法・応用・課題を整理するサーベイ。
📊結果: サーベイ論文のため実験結果はなし。
💡意義: 空間知能の全体像を把握する入口になる。
⚠️限界: 網羅性や最新性は原文で要確認。

10. Intellect-4 | 👍23 | https://arxiv.org/abs/2612.35428
🎯背景: オープンウェイトモデルの長時間エージェント作業は、後学習データ・環境・ハーネス・RL 基盤の共同設計に左右される。
🔧手法: これらを共同設計した INTELLECT-4 を提示する。
📊結果: 要旨の取得範囲では数値は不明。
💡意義: オープンウェイトでのエージェント開発の事例。
⚠️限界: 詳細は未確認。

