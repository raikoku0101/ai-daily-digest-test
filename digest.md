# AI Daily Digest — 2026-12-30

## 今日のハイライト
- **全二重音声モデルが2本ランクイン**: LLaDA3.0-Live と Skydive Duo。リアルタイム音声対話が研究の主流になりつつあることを示す。
- **ストリーミング空間推論+再構成の統合**: 1位のネイティブMLLMは、推論と幾何復元を一体化する方向性を示す。
- **リアルタイムCUAと拡散LM**: 低遅延なComputer-use agentや1B拡散推論モデルなど、小型・高速化の流れが目立つ。
- **注意**: Claude Code の版情報は GitHub が403のため今回取得できなかった。


## Claude Code / Anthropic アップデート

新しい更新はありません(claude.com/changelog は前回以降の新着なし)。

取得できなかった物: Claude Code のリリース情報(GitHub API / Atom フィードが 403 で取得不可)

## 注目論文 TOP 10

1. One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction | 👍96 | https://arxiv.org/abs/2612.41456
   - 🎯背景: 動画ストリームの空間質問応答には幾何理解が必要だが、3D再構成モデルは幾何しか復元できない。
   - 🔧手法: 空間推論と再構成(深度・カメラ姿勢)を1つのネイティブMLLMで統合する。
   - 📊結果: 要旨からは詳細な数値は不明(取得した要旨は冒頭のみ)。
   - 💡意義: 推論と明示的な幾何復元を単一モデルで扱える可能性。
   - ⚠️限界: 要旨の一部のみ参照のため評価範囲は未確認。

2. LLaDA3.0-Live: Listening, Speaking, and Delegating in Real-Time Full Duplex | 👍62 | https://arxiv.org/abs/2612.44721
   - 🎯背景: リアルタイムの全二重音声対話モデルの需要。
   - 🔧手法: ストリーミング音声エンコーダ+7.9B MoE(active 1.3B)のThinker+表現力ある音声生成を統合したオープンソースモデル。
   - 📊結果: 要旨冒頭のため数値は未確認。
   - 💡意義: 聞く・話す・タスク委任を同時にこなす音声エージェントの基盤。
   - ⚠️限界: 詳細な評価は原論文の確認が必要。

3. Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent | 👍33 | https://arxiv.org/abs/2612.37610
   - 🎯背景: ユーザーが発話でタスクを修正する際、ロボットは直前の行動後の状態から計画し直す必要がある。
   - 🔧手法: 意図変更に対応するベンチマークと対話型エージェントハーネスを提案。
   - 📊結果: 要旨冒頭のため数値は未確認。
   - 💡意義: 既存のVLAタスク切替評価の不足を補う。
   - ⚠️限界: 実機での検証範囲は不明。

4. Look Ahead Together, Act Locally: Learning a Shared Predictive Brain for Multi-Robot Manipulation | 👍31 | https://arxiv.org/abs/2612.45387
   - 🎯背景: 多ロボット操作では協調と個別動作の信頼性がトレードオフになる。
   - 🔧手法: 共有の予測モデル(Predictive Brain)で先読みしつつ各ロボットは局所的に行動。
   - 📊結果: 要旨冒頭のため数値は未確認。
   - 💡意義: 分散方策と集中方策の中間を狙う設計。
   - ⚠️限界: 通信・スケールの条件は未確認。

5. TerraWeld: Persistent 3D Worlds from Imperfect Generated Views | 👍25 | https://arxiv.org/abs/2612.42213
   - 🎯背景: ワールド生成には高品質な新規視点と、構造・テクスチャを保つ永続的3D再構成が必要。
   - 🔧手法: 不完全な生成ビューから永続3Dシーンを再構成するTerraWeldを提案。
   - 📊結果: 要旨冒頭のため数値は未確認。
   - 💡意義: 生成ビューの欠陥に頑健な3Dワールド構築。
   - ⚠️限界: 詳細は原論文参照。

6. Real-Time Computer Use Agents with Asymmetric Self-Play | 👍18 | https://arxiv.org/abs/2612.41976
   - 🎯背景: Computer-use agentは推論遅延のためリアルタイム環境で使いにくい。
   - 🔧手法: 非対称セルフプレイで小型モデルを訓練し低遅延化を狙う。
   - 📊結果: 要旨冒頭のため数値は未確認。
   - 💡意義: 変化し続ける環境で動くCUAの実用化に寄与。
   - ⚠️限界: 小型モデルの能力上限は未確認。

7. Basil 1B: Building a Reasoning Diffusion Language Model with Resource-Efficient Training | 👍18 | https://arxiv.org/abs/2612.37545
   - 🎯背景: 数学・コード・科学の推論を扱う拡散言語モデルを低コストで作りたい。
   - 🔧手法: 1Bパラメータのブロック拡散LMをゼロから約89Bトークンで事前学習・微調整。
   - 📊結果: 少ない計算資源で推論特化モデルを構築(詳細数値は未確認)。
   - 💡意義: 拡散LMの推論研究の参入障壁を下げる。
   - ⚠️限界: 1B規模ゆえ大型モデルとの差は残る可能性。

8. NumericBridge: Mitigating Numerical Discrepancies in Existing GPU and NPU Stacks at Scale | 👍18 | https://arxiv.org/abs/2612.41334
   - 🎯背景: LLMをGPUとNPU間で移すと予測やパラメータ更新が変わることがある。
   - 🔧手法: 数値差異の再現・診断・修正を支援する手法/ツールを提案。
   - 📊結果: 要旨冒頭のため数値は未確認。
   - 💡意義: 異種ハードウェア間の再現性向上。
   - ⚠️限界: 対象スタックの範囲は未確認。

9. FileMem: Remembering Personal Files at the Right Level of Detail | 👍17 | https://arxiv.org/abs/2612.42665
   - 🎯背景: 個人ファイルアシスタントは文書・画像・音声・動画を横断して根拠を探す必要がある。
   - 🔧手法: 再利用可能な表現を、適切な詳細度で記憶するFileMemを提案。
   - 📊結果: 要旨冒頭のため数値は未確認。
   - 💡意義: 繰り返し処理を減らしつつ検索と解釈を両立。
   - ⚠️限界: プライバシー面や規模は未確認。

10. Skydive Duo: Bridge, Don't Swallow -- Differentiable Latent Bridging for Drift-Free Multimodality and Full-Duplex Speech | 👍16 | https://arxiv.org/abs/2612.27098
   - 🎯背景: LLMが連続的な感覚ストリームを扱う際、事後学習で得た知能を損ないがち。
   - 🔧手法: 微分可能な潜在ブリッジングでモダリティを接続。
   - 📊結果: 要旨冒頭のため数値は未確認。
   - 💡意義: ドリフトのないマルチモーダル・全二重音声。
   - ⚠️限界: 詳細は原論文参照。

