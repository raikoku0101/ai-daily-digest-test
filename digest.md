# AI Daily Digest — 2026-12-22

## 今日のハイライト
- **Claude Opus 5.6 / Sonnet 5.6 が登場**: 日常のコーディングや業務向けの新モデル。切り替え時は thinking 常時オン(Sonnet)や、thinking 要約のストリーム廃止など挙動の変更点を確認したい。
- **要確認の変更が複数**: Opus 5.6 はデータ保持が既定で必須(ZDR 利用者は要確認)、Structured outputs はスキーマ一致が保証されなくなった。API 利用アプリは切り替え前の見直しが必要。
- **エージェント評価が活発**: ARC-AGI-3D、FEAL、TwinEnv-Bench、PrimePCB など、エージェントの実環境での能力を測る論文が上位に並んだ。

## Claude Code / Anthropic アップデート

### Claude 製品の更新(claude.com/changelog)

- **要確認 12/21 Claude Opus 5.6 はデータ保持が既定で必須に** — ZDR(ゼロデータ保持)を利用中の場合、切り替える前に継続できる条件か確認が必要。 [原文](https://claude.com/changelog/claude-opus-5-6-data-retention)
- **要確認 12/21 Opus 5.6 / Sonnet 5.6 で Structured outputs の仕様変更** — スキーマへの一致が保証されなくなったため、モデルを切り替える前にアプリ側の対応が必要。 [原文](https://claude.com/changelog/structured-outputs-v2)
- **要確認 12/21 Opus 5.6 / Sonnet 5.6 で thinking の要約がストリームされなくなった** — 要約は 1 件ずつまとめて一度に届く。 [原文](https://claude.com/changelog/thinking-summaries-no-longer-stream)
- **12/21 Claude Opus 5.6 と Sonnet 5.6 が登場** — 日常のコーディングや業務向けにより賢くなった新モデルが利用可能に。 [原文](https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6)
- **12/21 Sonnet 5.6 は thinking が常時オン** — 事前の thinking を省略しているリクエストは、切り替え前に見直しが必要。 [原文](https://claude.com/changelog/claude-sonnet-5-6-thinking-always-on)
- **12/21 Opus 5.6 / Sonnet 5.6 の時間見積もりが改善** — 自分の作業にかかる時間をより現実的に見積もるようになった。 [原文](https://claude.com/changelog/better-time-estimates)
- **12/21 Claude 3D Builds をベータ公開** — 作りたい物を説明すると、Claude が 3D モデルを設計し、改良・テスト・製作まで進められる。 [原文](https://claude.com/changelog/design-3d-parts-in-claude)
- **12/21 Claude Duet でモデルと effort を選択可能に** — Pro / Max / Ultra プラン、および組織が許可する Team プランで選べる。 [原文](https://claude.com/changelog/choose-claude-duet-model-on-more-plans)
- **12/21 Admin API で Claude Academy の受講状況を取得可能に** — 対象の Enterprise 組織は、メンバーの受講状況・ステータス・修了日を読み取れる。 [原文](https://claude.com/changelog/academy-enrollments-in-the-admin-api)

取得できなかった物: Claude Code のリリース情報(GitHub API と Atom フィードがどちらも 403)

## 注目論文 TOP 10

1. **Demystifying Thinking With Images** | 👍132 | https://arxiv.org/abs/2612.12272
🎯背景: 領域を特定し、切り出した画像を見て、後続の推論でその画像を参照する「Thinking With Images(TWI)」がマルチモーダル知能の標準的な部品になっている。
🔧手法: TWI の仕組みを分解して調べる研究(取得できた要旨は冒頭のみ)。
📊結果: 取得した要旨には記載なし。
💡意義: TWI のどの要素が効いているかが分かれば、設計の指針になる。
⚠️限界: 要旨が冒頭 200 文字のため詳細は原論文で要確認。

2. **ARC-AGI-3D: Benchmarking Task Execution from Abstract Goals in Simulated 3D Environments** | 👍89 | https://arxiv.org/abs/2612.28817
🎯背景: 抽象的な目標から、視覚的な操作を通じてタスクを実行できるかが問われている。
🔧手法: 12 シーン・5 分野・48 タスクからなる物理ベースのベンチマークを提案。
📊結果: 取得した要旨には記載なし。
💡意義: 3D 環境でのエージェントの目標達成能力を測る物差しになる。
⚠️限界: 評価結果は未確認。

3. **Delta3R: Delta Memory for Streaming 3D Reconstruction** | 👍81 | https://arxiv.org/abs/2612.31363
🎯背景: ストリーミング 3D 再構成では、有限のメモリで長距離・短距離の幾何情報を保持することが課題。
🔧手法: 「Delta Memory」により、メモリを抑えつつ幾何情報を保持する方式。
📊結果: 取得した要旨には記載なし。
💡意義: 動画ストリームからオンラインでカメラ姿勢とシーン形状を復元する用途に関わる。
⚠️限界: 詳細な性能は未確認。

4. **Recursive Task Evolution: Learner-Guided Task Construction for Terminal Agents** | 👍68 | https://arxiv.org/abs/2612.10994
🎯背景: ターミナルエージェントの訓練では、実行可能なタスク環境を増やす「環境スケーリング」が求められる。
🔧手法: Recursive Task Evolution(RTE)。モデルの既存タスクでの試行結果を使い、次に作るタスクを決める。
📊結果: 取得した要旨には記載なし。
💡意義: 学習者の状態に合わせてタスクを作ることで、訓練データを効率よく広げられる可能性がある。
⚠️限界: 効果の大きさは未確認。

5. **FEAL: The First Exam for Agentic Laboratories** | 👍54 | https://arxiv.org/abs/2612.25628
🎯背景: AI エージェントが仮説生成・実験設計・データ解釈を支援し、実験機器を操作する研究室も出てきた。
🔧手法: エージェント型ラボ向けの試験(ベンチマーク)FEAL を提案。
📊結果: 取得した要旨には記載なし。
💡意義: 科学の現場で使うエージェントの能力と安全性を評価する土台になる。
⚠️限界: 詳細は原論文で要確認。

6. **Can Video Generation Models Really Learn to Reason?** | 👍53 | https://arxiv.org/abs/2612.19990
🎯背景: 事前学習済みの動画生成モデルには視覚的推論の素地があるとされ、事後学習で汎化する推論を伸ばす研究がある。
🔧手法: 動画生成モデルが本当に推論を学べるのかという問いを検証する研究。
📊結果: 取得した要旨には記載なし。
💡意義: 動画モデルの推論能力への期待を検証する。
⚠️限界: 結論は未確認。

7. **TwinEnv-Bench: Beyond Greenhouse Sandboxes via Counterfactual Evaluation of Reactive and Proactive Environment Adaptation in Software Agents** | 👍45 | https://arxiv.org/abs/2612.28863
🎯背景: ソフトウェア/ターミナルエージェントは、均一で許容的な「温室」コンテナで訓練・評価されがちで、環境のずれが見えにくい。
🔧手法: 反事実的な評価で、環境への受動的・能動的な適応を測るベンチマーク。
📊結果: 取得した要旨には記載なし。
💡意義: 実環境に近い条件でのエージェント評価につながる。
⚠️限界: 詳細は未確認。

8. **Web2LongTraj: Scaling Long-Horizon Agent Trajectories from Natural Web Corpora for Mid-Training** | 👍35 | https://arxiv.org/abs/2612.29491
🎯背景: 長期のエージェント軌跡は、手作業で作る実行環境に頼る従来手法では高コスト。
🔧手法: ウェブコーパスを起点に軌跡を作るパイプライン(corpus-first)。
📊結果: 取得した要旨には記載なし。
💡意義: ミッドトレーニング用の長期軌跡を安く増やせる可能性がある。
⚠️限界: 品質や効果は未確認。

9. **PrimePCB: Can Autonomous Agents Achieve Physical Design Closure for Circuit Boards?** | 👍31 | https://arxiv.org/abs/2612.31262
🎯背景: エージェントはコードや記号推論では進歩したが、実際のプリント基板(PCB)の物理設計は未踏の領域。
🔧手法: 自律エージェントが PCB の物理設計を完了できるかを測るベンチマーク。
📊結果: 取得した要旨には記載なし。
💡意義: ハードウェア設計へのエージェント適用を測る基準になる。
⚠️限界: 詳細は未確認。

10. **WorldMirror 3: Scalable Feed-Forward 3D Reconstruction with Geometry-Aware Sparse Attention** | 👍21 | https://arxiv.org/abs/2612.30758
🎯背景: VGGT のようなフィードフォワード再構成は、大規模シーンで精度・効率が落ち、原因は全体注意にあるとされる。
🔧手法: 幾何を考慮したスパース注意を使い、大規模シーンに対応させる。
📊結果: 取得した要旨には記載なし。
💡意義: 大規模シーンでの 3D 再構成のスケールに寄与する。
⚠️限界: 詳細は未確認。

