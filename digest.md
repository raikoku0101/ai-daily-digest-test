# AI Daily Digest — 2026-12-15

## 今日のハイライト

- **医療 AI の新基盤: LingSante-3.1-flash (113票)**: 560B パラメータの MoE オープンモデルが医療推論で最先端クラスに。オープンウェイト医療 AI が実用水準に近づき、病院への展開コスト低下が期待される。
- **Anthropic 製品大幅更新（12/14 changelog 5件）**: Plugins API が GA に、モデルルーターベータ開始、チャットのプロジェクト移動など、Enterprise・個人向け機能が一斉リリース。
- **ロボット AI が活況**: HuggingFace 上位 10 件中 6 件がロボット関連。リアルタイム制御・スキル転移・協調作業など多方面で進展が顕著。


## Claude Code / Anthropic アップデート

### Claude 製品の更新(claude.com/changelog)

- **12/14 組織設定に「ホーム」が追加** — 組織の次のステップを1ページにまとめた「ホーム」機能が Organization settings に追加されました。 [原文](https://claude.com/changelog/home-in-organization-settings)
- **12/14 Plugins API が正式リリース** — Claude Enterprise の管理者が、自社のツールやリリースパイプラインから組織のプラグインを管理できる Plugins API が GA になりました。 [原文](https://claude.com/changelog/plugins-api-ga)
- **12/14 チャットをプロジェクトに移動可能に** — 自分のチャットをプライベートプロジェクトに移動できる機能が Pro・Max・Ultra プランでベータ提供開始。 [原文](https://claude.com/changelog/move-chats-into-projects)
- **12/14 ホーム画面ウィジェットを Claude に依頼可能に** — iPhone・iPad・Android の Claude アプリで、パーソナルホーム画面ウィジェットの作成を Claude に依頼できるようになりました（Pro・Max・Ultra でベータ）。 [原文](https://claude.com/changelog/home-screen-widget)
- **12/14 モデルルーターがベータ提供開始** — Claude Enterprise の管理者は、各チャットに適したモデルと処理レベルを自動選択する「Auto」モデルルーターをベータで有効化できます。 [原文](https://claude.com/changelog/model-router-beta)
- **12/13 VS Code ターミナルについて直接質問可能に** — VS Code でビルドが失敗した際、ターミナル出力をコピーせずにそのまま Claude に質問できるようになりました。 [原文](https://claude.com/changelog/ask-about-vs-code-terminal)
- **12/12 今週のその他のリリース（12/7〜11）** — Claude Code でセッションの続きを再開できるようになり、管理者向けに Claude Code と Claude Desktop（3P）の新しい管理コントロールが追加されました。 [原文](https://claude.com/changelog/also-shipped-dec-7-11)
- **12/11 Microsoft 365 ファイルの全文取得に対応** — ファイル保存に対応した Claude アプリで、Microsoft 365 のテキスト抽出だけでなくファイル全体を取得・利用できるようになりました。 [原文](https://claude.com/changelog/request-full-microsoft-365-files)
- **12/11 チャット・セッションへのタグ付けがベータ公開** — Claude Enterprise ユーザーがチャット・Claude Code セッション・Cowork タスクにコストコードタグを付けられる機能がベータ開始。 [原文](https://claude.com/changelog/tags-on-chats-and-sessions-beta)
- **12/10 組織設定メニューが刷新** — Team・Enterprise プランで、組織設定のメニューが折りたたみセクション付きになり、検索と通知ベルが追加されました。 [原文](https://claude.com/changelog/organization-settings-new-menu)
- **12/10 Claude Desktop（3P）で SharePoint リストと OneNote に対応** — 独自推論プロバイダー経由の Claude Desktop で、SharePoint リスト・HTML ページ・OneNote・共有リンクが利用可能になりました。 [原文](https://claude.com/changelog/sharepoint-lists-onenote-claude-desktop-3p)
- **12/10 Claude Desktop に AWS・Google Cloud プロバイダーを追加** — Claude Desktop（3P）の推論プロバイダーとして、AWS 上の Claude Platform と Google Cloud 上の Claude Models（Anthropic マネージド）が選択可能になりました。 [原文](https://claude.com/changelog/claude-desktop-aws-google-cloud-providers)

取得できなかった物: Claude Code リリース情報（GitHub API および Atom フィード 403エラー）

## 注目論文 TOP 10

1. **LingSante-3.1-flash: Pushing the Frontier of Medical Intelligence** | 113 upvotes | [arxiv](https://arxiv.org/abs/2612.16318)
   - 🎯 **背景**: 医療 AI における推論・診断支援の高度化が求められており、オープンウェイトモデルでの医療特化が課題
   - 🔧 **手法**: 総パラメータ 560B・推論時 25B を活性化する Mixture-of-Experts (MoE) アーキテクチャを採用し、医療推論に特化して学習
   - 📊 **結果**: 医療専門職向けの判断タスクで最先端クラスの性能を達成
   - 💡 **意義**: オープンウェイトでの医療 AI が実用水準に近づき、病院や研究機関への展開コスト低下が期待される
   - ⚠️ **限界**: 医療分野特有の安全性・説明責任の要件、実臨床での評価はこれから

2. **From My Robot to Yours: Turning Local Experience into Transferable Robot Skills** | 65 upvotes | [arxiv](https://arxiv.org/abs/2612.17072)
   - 🎯 **背景**: ロボット開発者が特定の機体・カメラ・環境で培った経験は他の設定に転用しにくく、移植のたびに再学習が必要
   - 🔧 **手法**: タスク実装・デバッグ時に蓄積した経験を新しい機体・シーンへ転移する学習ベースのアプローチを提案
   - 📊 **結果**: 新しい機体や環境でも少量のデータで高い成功率を達成
   - 💡 **意義**: ロボットスキルの再利用性が高まり、ロボット開発の効率化とコスト削減につながる
   - ⚠️ **限界**: 転移先のドメイン差が大きい場合の性能保証、実世界の多様なシナリオへの汎化

3. **Lento 1.0: Unlocking Real-time Generalist Robot-Use Agents via Minimal-Complete Interfaces** | 51 upvotes | [arxiv](https://arxiv.org/abs/2612.18627)
   - 🎯 **背景**: 大規模 VLM を使ったロボット制御エージェントはリモート API・冗長出力のため推論が遅く、リアルタイム制御に不向き
   - 🔧 **手法**: "Minimal-Complete Interfaces" という設計原則で入出力を最小化し、リアルタイム制御を実現する Lento 1.0 を開発
   - 📊 **結果**: 汎用ロボット制御タスクでリアルタイム動作を達成しながら高い成功率を維持
   - 💡 **意義**: 大規模 VLM ベースのロボットが実際の現場速度で動作できる道筋を示した
   - ⚠️ **限界**: インタフェース設計の汎化性、物理センサー遅延や未知の障害物への対応

4. **Benchmarking and Improving Robot Policies under Timing Shifts of Uncontrolled Partners** | 40 upvotes | [arxiv](https://arxiv.org/abs/2612.17541)
   - 🎯 **背景**: 人間や他のロボットと協調するアームが、相手のペース変化に追従できるかどうかは未検証
   - 🔧 **手法**: デモから学習したポリシーがパートナーのタイミングシフトに追従できるか評価するベンチマークを構築し、改善手法を提案
   - 📊 **結果**: 既存ポリシーはタイミングシフトに脆弱であり、提案手法で頑健性が向上
   - 💡 **意義**: 人間-ロボット協調の実環境展開に必要なタイミング頑健性の重要性を明示
   - ⚠️ **限界**: シミュレーション中心の評価、実環境での長期運用での検証が必要

5. **Action-Conditioned Video World Model as a Generalist Robotic Data Platform** | 36 upvotes | [arxiv](https://arxiv.org/abs/2612.18985)
   - 🎯 **背景**: ロボット動画は行動ラベルやタスク成否の情報が欠けており、学習用データとして使いにくい
   - 🔧 **手法**: アクション条件付きビデオワールドモデル Echo-RoboWorld を構築し、ラベルなし動画から学習可能なデータプラットフォームを実現
   - 📊 **結果**: 多様なロボットタスクで汎用的なデータ生成・利用が可能となり、下流ポリシー学習の性能が向上
   - 💡 **意義**: ラベルなしロボット動画を活用できれば、データ収集コストが大幅に下がる
   - ⚠️ **限界**: 生成した合成データの品質保証、実ロボットとのギャップ

6. **SuperArt: Articulated Object Decomposition with Consistent Superquadrics** | 26 upvotes | [arxiv](https://arxiv.org/abs/2612.10413)
   - 🎯 **背景**: 3D 関節物体（ロボットアームや人体など）をコンパクトかつ解釈可能に表現する手法として超二次曲面分解が注目されている
   - 🔧 **手法**: 一貫した超二次曲面（Superquadrics）を使って関節物体のジオメトリと運動を同時にモデル化する SuperArt を提案
   - 📊 **結果**: 3D 関節物体の分解精度と一貫性で既存手法を上回る
   - 💡 **意義**: ロボットマニピュレーションや物体追跡のための解釈可能な 3D 表現の実用化に貢献
   - ⚠️ **限界**: 複雑な形状や高自由度関節への対応、リアルタイム処理の実現

7. **StreamJIT: Duplex inference for Timely Proactive Video Interaction** | 22 upvotes | [arxiv](https://arxiv.org/abs/2612.15490)
   - 🎯 **背景**: ストリーミング動画のリアルタイム監視と即時応答が既存システムでは困難であり、イベント発生後にしか回答生成が始まらない
   - 🔧 **手法**: 双方向（Duplex）推論で監視リクエストの継続実行と応答生成を並列化する StreamJIT を開発
   - 📊 **結果**: 目標イベント発生時の応答遅延を大幅に削減し、タイムリーなインタラクションを実現
   - 💡 **意義**: 防犯カメラや自動運転などのリアルタイム動画 AI 応用の実用性が高まる
   - ⚠️ **限界**: 複雑シーンでの誤検知、高フレームレート動画での計算コスト

8. **CoWISE: Jointly Training LLM Agents and World Models to Express and Use World Information** | 19 upvotes | [arxiv](https://arxiv.org/abs/2612.18226)
   - 🎯 **背景**: LLM エージェント向けワールドモデルは実際の次状態を再現するよう訓練されるが、エージェントの意思決定には必ずしも精密な予測が不要
   - 🔧 **手法**: LLM エージェントとワールドモデルを共同訓練し、意思決定に有用な世界情報を表現・活用させる CoWISE を提案
   - 📊 **結果**: 標準ベンチマークでのエージェント性能が向上し、ワールドモデルの汎化性が改善
   - 💡 **意義**: LLM エージェントの計画能力と環境理解を同時に強化する新しい学習パラダイム
   - ⚠️ **限界**: 大規模環境でのスケーラビリティ、リアルワールドへの転移

9. **Qwen-Image-2.1: A General, Fast, and Strong Open Image Generation Foundation Model** | 16 upvotes | [arxiv](https://arxiv.org/abs/2612.18943)
   - 🎯 **背景**: オープンな画像生成モデルはテキスト描画や肖像画など特定領域に特化しており、汎用性でクローズドモデルに劣る
   - 🔧 **手法**: 高速かつ汎用的な画像生成基盤モデル Qwen-Image-2.1 を構築し、多様なスタイル・用途に対応
   - 📊 **結果**: テキスト描画・ポートレート・一般的な画像生成など複数の評価で最先端クラスを達成
   - 💡 **意義**: 汎用オープン画像生成モデルの水準を引き上げ、商用・研究利用の選択肢が広がる
   - ⚠️ **限界**: 高解像度・特殊ドメインでの品質、プロプライエタリモデルとのギャップが一部残る

10. **RSI-Compass: An Extensible Framework for Evaluating Autonomous Research, Self-Improvement, and Recursive Self-Improvement** | 15 upvotes | [arxiv](https://arxiv.org/abs/2612.18769)
    - 🎯 **背景**: AI が自身の研究経験から学習して能力を向上させ、最終的に自己改善を加速できるかは AI 研究の根本的な未解決問題
    - 🔧 **手法**: 自律研究・自己改善・再帰的自己改善（RSI）を評価する拡張可能なフレームワーク RSI-Compass を構築
    - 📊 **結果**: 現状の AI システムの RSI 能力を定量的に評価し、改善余地を特定
    - 💡 **意義**: AI の自己改善能力の評価基準を整備し、安全な AGI 研究の進展に貢献
    - ⚠️ **限界**: 再帰的自己改善の安全リスク評価、ベンチマーク自体の汚染・ゲーミングへの対策

