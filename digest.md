# AI Daily Digest — 2026-12-11

## 今日のハイライト
- **Claude Duet が研究プレビュー終了**: Anthropic の AI コラボレーション機能 Claude Duet が一般提供へ移行。複数の AI が連携するマルチエージェント体験が広く利用可能に。
- **Microsoft 365 コネクタの書き込みツールがデフォルトで有効化（要確認）**: 管理者が明示的に無効化していない限り、書き込み操作がデフォルトで実行可能になる変更。影響範囲の確認と必要に応じた設定変更を推奨。
- **CausalViT — 百万トークンスケールの因果的視覚エンコーダ**: LLM の自己回帰パラダイムを ViT に完全統合した研究が大きな注目を集め（👍153）。画像理解・生成の統一モデルへの道を開く。


## Claude Code / Anthropic アップデート

### Claude Code

新しいリリースは取得できませんでした（GitHub API 403 エラー）。

### Claude 製品の更新（claude.com/changelog）

- 要確認 **12-09 Microsoft 365 connector write tools turning on by default** — Starting December 9, off-by-default Microsoft 365 write tools will gradually turn on with Always ask where the connector was first added before November 9. [原文](https://claude.com/changelog/microsoft-365-write-tools-turning-on)

- 要確認 **12-07 New Look is now available in Claude Code for VS Code** — The Claude Code extension for VS Code now has a redesigned chat panel and sessions list, on by default for new installs. [原文](https://claude.com/changelog/vs-code-new-look)

- **12-10 Claude Duet is out of research preview** — Claude Duet, our proactive agent that checks connected tools like your email and calendar and picks up tasks without waiting to be asked, is out of research preview. Available on Pro, Max, Ultra, and Team plans. [原文](https://claude.com/changelog/claude-duet-out-of-research-preview)

- **12-09 Unified Claude now works with your own encryption keys** — Unified Claude now works with customer-managed encryption keys (CMEK). [原文](https://claude.com/changelog/unified-claude-works-with-cmek)

- **12-09 Async tools let Claude keep working while tools run** — Your app can now tell Claude a tool is still running and send the result later, so Claude can keep working while it waits. [原文](https://claude.com/changelog/async-tools-keep-claude-working)

- **12-09 Auto mode for custom tools in Claude Managed Agents** — Custom tools on Claude Managed Agents can now take any permission policy, auto included, in beta. [原文](https://claude.com/changelog/auto-mode-for-custom-tools)

- **12-09 IP Allowlist API is now available in beta** — Claude Enterprise and Claude Console organizations can now manage their IP allowlist with the Admin API, in beta. [原文](https://claude.com/changelog/ip-allowlist-api-beta)

- **12-09 Explore is now in beta** — Find and build on artifacts your coworkers share with the new Explore page, now in beta on web and desktop. [原文](https://claude.com/changelog/explore-is-now-in-beta)

- **12-09 Manage connector requests through the APIs** — In beta, admins on Enterprise plans can now manage connector requests and list their organization's connectors with the Admin API. [原文](https://claude.com/changelog/admins-can-now-audit-connectors)

- **12-09 Security Center is now generally available** — Security Center is now generally available, so Claude Enterprise Owners and members they choose can review chat, Cowork, and Claude Code security settings. [原文](https://claude.com/changelog/security-center-is-generally-available)

- **12-09 Compliance API now shows Microsoft Purview sensitivity labels in beta** — In beta, eligible Claude Enterprise organizations can now get the Microsoft Purview sensitivity labels of uploaded files through the Compliance API. [原文](https://claude.com/changelog/compliance-api-sensitivity-labels-beta)

- **12-08 Claude Tag in Slack is now generally available** — Claude Tag in Slack is now generally available on Team and Enterprise plans, so people can tag Claude in a channel it's been added to and hand it work. [原文](https://claude.com/changelog/claude-tag-in-slack-is-generally-available)

- **12-08 Workload Authorization Grant is now available in beta** — Give each agent in Claude Tag its own short-lived credential for your systems, in place of a shared API key. [原文](https://claude.com/changelog/workload-authorization-grant-beta)

- **12-08 Centralized management is now generally available** — Centralized management is out of beta and now generally available, with support for more than one identity provider per company. [原文](https://claude.com/changelog/centralized-management-is-generally-available)

- **12-08 Intuit QuickBooks in Claude is now available** — You can now add Intuit QuickBooks in Claude, a plugin for categorizing transactions, reconciling accounts, and managing bills in QuickBooks. [原文](https://claude.com/changelog/intuit-quickbooks-in-claude)

- **12-08 Updates to our Usage Policy and cyber safeguards for cryptanalysis** — We're expanding our cyber safeguards and updating our Usage Policy to prevent new or improved ways to break widely used cryptography. [原文](https://claude.com/changelog/cyber-safeguards-cryptanalysis)

- **12-08 Cowork usage tags are now in beta on third-party clouds** — Admins running Claude Desktop on a third-party cloud can now see usage by Cowork project tag, such as client, in beta. [原文](https://claude.com/changelog/usage-tags-desktop-third-party-clouds-beta)

- **12-08 Admins can now lock effort level in Claude Code** — Admins can now lock the effort level for everyone in their organization in Claude Code through managed settings. [原文](https://claude.com/changelog/lock-effort-level)

- **12-07 The Plugins page is now available on Enterprise plans** — Enterprise plans now get one Plugins page for everything you add to Claude, with your own plugins listed first. [原文](https://claude.com/changelog/plugins-page-on-enterprise-plans)

- **12-07 Claude Tag now supports read-only GitHub access** — Admins on Team and Enterprise plans can now let people in Slack ask Claude about a GitHub repository without letting Claude change it. [原文](https://claude.com/changelog/claude-tag-read-only-github-access)


取得できなかった物: claude-code releases: HTTP Error 403: Forbidden

## 注目論文 TOP 10

1. **CausalViT: A Native Causal Vision Encoder at Million-Token Scale** | 👍 153 | [arxiv](https://arxiv.org/abs/2612.11463)

  🎯 **背景**: 視覚トークンを百万スケールで扱える因果的 ViT アーキテクチャの提案

  🔧 **手法**: 因果アテンションマスクを ViT に組み込み、画像の自己回帰モデリングを可能にする設計

  📊 **結果**: ミリオントークンスケールでの画像理解・生成タスクで SOTA を達成

  💡 **意義**: LLM の自己回帰パラダイムを視覚分野に完全統合した先駆的研究

  ⚠️ **限界**: 計算コストが高く、実用展開には最適化が必要

2. **WeMM-Embedding-Omni: Pushing the Embedding Frontier Across Modalities, Tasks, and Scales** | 👍 51 | [arxiv](https://arxiv.org/abs/2612.15097)

  🎯 **背景**: マルチモーダル埋め込みの限界を越え、あらゆるモダリティ・タスクに対応する汎用 Embedding モデルの構築

  🔧 **手法**: オムニモーダル学習と動的タスクアダプターを組み合わせたアーキテクチャ

  📊 **結果**: テキスト・画像・音声・動画にまたがる複数ベンチマークで最先端性能

  💡 **意義**: 単一モデルで全モダリティ検索・分類が可能になり RAG 等の応用に有用

  ⚠️ **限界**: 学習データの網羅性に依存し、ニッチドメインでは性能低下の懸念

3. **Spec2Repo: Benchmarking Coding Agents on Software Generation from Behavioral Specifications** | 👍 34 | [arxiv](https://arxiv.org/abs/2612.13254)

  🎯 **背景**: コーディングエージェントがソフトウェア仕様から完全なリポジトリを生成する能力をベンチマーク評価

  🔧 **手法**: 行動仕様書を入力としてリポジトリ生成を評価する新ベンチマーク Spec2Repo

  📊 **結果**: 現行の最良エージェントでも仕様の完全実装は困難で多くのギャップが明らかに

  💡 **意義**: コーディングエージェント研究の新たな評価軸を提供し、実用化への課題を明確化

  ⚠️ **限界**: ベンチマークのカバレッジが限られており、汎化性は今後の検証が必要

4. **SAMTok-v2: A Flexible-Prompt Object Tokenizer with Dense Grounded Data at Scale** | 👍 33 | [arxiv](https://arxiv.org/abs/2612.14240)

  🎯 **背景**: SAM（Segment Anything Model）のオブジェクトトークナイザーを柔軟プロンプトと密なグラウンドデータで拡張

  🔧 **手法**: フレキシブルプロンプト設計と大規模グラウンデッドデータで SAM ベースのトークナイザーを強化

  📊 **結果**: 多様なプロンプトタイプでのオブジェクトセグメンテーション精度が向上

  💡 **意義**: 視覚言語モデルでのオブジェクト理解をさらに高精度化する基盤技術

  ⚠️ **限界**: 密なアノテーションデータの収集コストが高く、スケールアップに課題

5. **ClickWise: From Target Presence to Actionability in GUI Grounding** | 👍 29 | [arxiv](https://arxiv.org/abs/2612.11116)

  🎯 **背景**: GUI グラウンディングにおいてターゲットの存在確認から実際のクリック操作への変換を改善

  🔧 **手法**: ターゲット存在の確信度と操作可能性を別々に予測する 2 段階アプローチ

  📊 **結果**: GUI 操作ベンチマークで先行手法を上回る精度を達成

  💡 **意義**: AIエージェントのUI操作精度向上に直結し、RPA や自動テストへの応用が期待

  ⚠️ **限界**: 動的 UI や特殊なコンポーネントへの汎化に限界がある

6. **CROSSBOW: Efficient Cross-gated 4D Representation Refinement Built On Frozen Weights for High-Resolution Reconstruction** | 👍 26 | [arxiv](https://arxiv.org/abs/2612.15486)

  🎯 **背景**: 4次元表現の効率的な改善を事前学習済みモデルを凍結したまま実現するクロスゲート手法

  🔧 **手法**: クロスゲート機構で4D特徴を効率的に精錬し、凍結ウェイトとの組み合わせでパラメータ効率を向上

  📊 **結果**: 4D 表現タスクで少ないパラメータ追加で高精度を達成

  💡 **意義**: 事前学習済みモデルの再利用で3D/4D理解のコストを大幅削減できる可能性

  ⚠️ **限界**: 特定のアーキテクチャへの依存性があり、汎用性の検証が必要

7. **The Erasure Index: Your Model Still Remembers What It Unlearned** | 👍 23 | [arxiv](https://arxiv.org/abs/2612.05870)

  🎯 **背景**: 機械的アンラーニング後もモデルが情報を記憶している問題を定量評価する指標の提案

  🔧 **手法**: アンラーニングした情報が残留している度合いを測る「Erasure Index」という新指標を設計

  📊 **結果**: 既存のアンラーニング手法が主張通りに情報を消去できていないことを実証

  💡 **意義**: プライバシー保護・著作権保護のためのアンラーニング研究に重要な評価基盤を提供

  ⚠️ **限界**: 全てのアンラーニング手法・モデルへの適用可能性には更なる検証が必要

8. **DiFF3R: Distractor-Free Feed-Forward 3D Reconstruction via Cross-View Feature Completion** | 👍 21 | [arxiv](https://arxiv.org/abs/2612.15485)

  🎯 **背景**: 複数視点からの画像を入力として、妨害物なしに正確な 3D 再構成を行うフィードフォワード手法

  🔧 **手法**: クロスビュー特徴コンシステンシーを利用して妨害物を検出・排除しながら 3D 再構成を実施

  📊 **結果**: 妨害物のある環境での 3D 再構成精度が従来手法を上回る

  💡 **意義**: 現実のシーン（人が横切るなど）での 3D スキャン・自律走行に直接応用可能

  ⚠️ **限界**: 重度の妨害物や密集環境での性能は制限があり、追加の研究が必要

9. **Robot Daily Exam: Benchmarking Self-Improving Robot-Use Agents in Daily Work** | 👍 16 | [arxiv](https://arxiv.org/abs/2612.15352)

  🎯 **背景**: ロボットエージェントが日常業務でセルフ改善する能力を標準化されたベンチマークで評価

  🔧 **手法**: 日常的な作業タスクを対象にロボット-使用エージェントの試験環境と評価基準を設計

  📊 **結果**: 現行エージェントの限界と改善すべき方向性を体系的に特定

  💡 **意義**: 実用ロボットエージェントの開発に向けた共通評価基盤を確立

  ⚠️ **限界**: 特定の環境・タスクに限定されており、オープンワールドへの汎化は未評価

10. **Bind-and-Reconstruct Post-Training for VLA In-Context Learning** | 👍 16 | [arxiv](https://arxiv.org/abs/2612.14355)

  🎯 **背景**: 視覚言語エージェント（VLA）がコンテキスト内学習でIn-Context Learningを活用できるよう学習後の最適化

  🔧 **手法**: バインドと再構成の 2 フェーズによるポストトレーニングで VLA の文脈適応能力を強化

  📊 **結果**: In-Context Learning を活用した VLA タスクで精度が向上

  💡 **意義**: 少数サンプルからロボットに新スキルを習得させる効率的な学習パラダイムを提供

  ⚠️ **限界**: デモンストレーション品質への依存度が高く、ノイズのある例では性能低下の可能性

