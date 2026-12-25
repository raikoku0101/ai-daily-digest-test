# AI Daily Digest — 2026-12-26

## 今日のハイライト
- **自己改善ハーネスが 4 本**: RSIBench、Multivac-RSI、RSI-Galaxy、Organizational AGI が上位に並んだ。重みでなくハーネスの改善が当面の自己改善の主戦場になっていることを示す。
- **評価の見直し**: 3DGameAgentBench は、要件が変わる対話ではまだ有効な過去要件を検証すると順位が入れ替わると報告。最終ターンだけの評価では退行を見逃す。
- **取得の不備**: Claude Code の版情報は GitHub が 403 を返したため今回は取得できず。次回に持ち越される。


## Claude Code / Anthropic アップデート

- Claude Code の新しい版: 取得できず(GitHub の releases API と Atom フィードがどちらも 403)。
- claude.com/changelog: 前回から新しい項目なし。
- 取得できなかった物: claude-code releases API: HTTP 403 / claude-code releases: HTTP 403

## 注目論文 TOP 10

1. RSIBench: Can AI Agents Improve Their Own Harnesses? | 👍100 | https://arxiv.org/abs/2612.41450
🎯背景: エージェントのハーネス(文脈・ツール・フィードバックの扱い)を進化させることが再帰的自己改善の近道になるか、という問い。
🔧手法: モデルの重みは固定し、エージェントが実行軌跡から自分のハーネス(オープンソースの Pi)を改訂。訓練タスクで改善した版だけが採用される。
📊結果: 未見タスクへの汎化など最終ハーネスの評価を行う(詳細な数値は取得した要旨に含まれず)。
💡意義: 自己改善能力を測る共通ベンチマークになりうる。
⚠️限界: 要旨のみで確認。ハーネス改善が重み更新型の改善に及ぶかは不明。

2. 3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements | 👍95 | https://arxiv.org/abs/2612.41291
🎯背景: 対話の中で要件が追加・変更・撤回される状況で、コーディングエージェントを正しく評価するのは難しい。
🔧手法: ブラウザ上の 3D ゲーム 65 本・ユーザー要求 529 件を追い、要求履歴から各ビルドで検証すべき挙動を決める。
📊結果: 25 構成を評価。まだ有効な過去要件のテストを加えると上位 2 構成の順位が入れ替わった。1,525 ビルドを検証。
💡意義: 最終ターンだけのテストでは見逃す退行を測れる。
⚠️限界: 対象はブラウザ 3D ゲームに限られる。

3. Organizational AGI: From Autonomous Agents to Self-Evolving Organizations | 👍77 | https://arxiv.org/abs/2612.31967
🎯背景: 固定役割の静的なパイプラインは、長期ではセッション間の文脈消失や共有ファイルの無検証編集による連鎖エラーで破綻する。
🔧手法: 汎用知能の単位を単体モデルから、永続し自己進化するエージェント組織へ移す枠組みを提案。
📊結果: 要旨の範囲では定量結果は不明。
💡意義: マルチエージェント設計を組織論の観点で整理する。
⚠️限界: 概念・立場論文の色が強く、実証は未確認。

4. ReSink: Why Retaining Recurrent State Breaks Attention Sinks in Hybrid LLM | 👍72 | https://arxiv.org/abs/2612.32186
🎯背景: ハイブリッド LLM で KV を追い出しつつ再帰状態を残すと、激しい繰り返しループが起きる。
🔧手法: 原因を境界トークンのシンク鍵・値の消失と診断し、境界トークンだけをゼロ状態から評価する訓練不要のルール ReSink を提案。
📊結果: 9 つのハイブリッド系列で現象を確認(改善幅の数値は未確認)。
💡意義: 長文脈サービングのメモリ削減を安定化できる。
⚠️限界: 要旨のみで確認。効果の大きさは本文を要確認。

5. Multivac-RSI: Enabling General Recursive Self-Improvement with a Unified Loop and Gate | 👍47 | https://arxiv.org/abs/2612.39353
🎯背景: 進化的アルゴリズムと実験環境をつなぐ汎用の自己改善基盤が求められている。
🔧手法: アルゴリズムを組み替え入れ子にできる Unified Loop と、多様なデバイス・環境へ安全にアクセスさせる Unified Gate を組み合わせる。
📊結果: テキスト・画像・動画・音声や CPU/GPU/KVM デスクトップ/コンテナ/3D シミュレータで検証、科学的発見などを実験。
💡意義: 改善手法自体を改善させる枠組みを提供する。
⚠️限界: 個別の性能値は未確認。

6. WorldVerse: Any Views To Compose, One World To Traverse | 👍36 | https://arxiv.org/abs/2612.39578
🎯背景: ビュー単位のモデルは軌跡の滑らかさを保証せず、軌跡型の動画モデルは遷移フレームに計算を浪費し再訪時の一貫性が弱い。
🔧手法: フレーム単位の VAE 潜在と双方向結合注意でビューを逐次クリップから切り離し、姿勢順位を使う RankRoPE を導入。
📊結果: 要旨の範囲では数値は不明。
💡意義: 疎なビューから連続的に移動できる 3D 世界を一貫して生成できる。
⚠️限界: 要旨のみで確認。

7. Omni-Agent: Harnessing Agents for Any Modality | 👍31 | https://arxiv.org/abs/2612.35524
🎯背景: ネイティブなオムニモーダルモデルが扱えるのは、整理された 126 モダリティのうち 15 のみ。
🔧手法: 訓練不要のオープンソースのハーネス。Sense 層が 11 種のデータ形式に知覚演算子を付け、Mind 層が独立した軌跡で解いて不一致時は再計測する。
📊結果: 知覚を採点して評価(数値は未確認)。
💡意義: 任意の LLM に医療ボリュームや地震信号なども扱わせられる。
⚠️限界: 要旨のみで確認。

8. RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents | 👍30 | https://arxiv.org/abs/2612.41368
🎯背景: 長期のツール利用エージェントの信頼性はハーネスに大きく左右される。
🔧手法: Prompt・Plan・Tool・Memory・Compact の 5 モジュールをタスクごとに進化(Evolve)、1,000 超の MCP サービスから 1 万超のタスクを構築(Scale)、成功軌跡を訓練時に蒸留(Internalize)。
📊結果: 要旨の範囲では数値は不明。
💡意義: ハーネス改善を学習へ取り込む流れを示す。
⚠️限界: 要旨のみで確認。

9. LLaVA-OneVision-2.5: Towards Codec-Native Full-Frame-Rate Streaming Intelligence | 👍29 | https://arxiv.org/abs/2612.38897
🎯背景: コンピュータ操作エージェントや身体性 AI には高フレームレートの視覚知覚が重要。
🔧手法: 4B/9B モデル。動画ビットストリームの符号化コストで有効なブロックを選ぶ Adaptive Peak-Canvas と、fork-and-commit の二重推論で最大 30 fps のストリーミングに対応。
📊結果: オフラインとストリーミングを同一の重みで扱う(数値は未確認)。
💡意義: 小型モデルでも連続的な映像知覚が可能になる。
⚠️限界: 要旨のみで確認。

10. PixRenderer: VAE-Free Streaming Generative Reference Rendering | 👍24 | https://arxiv.org/abs/2612.41443
🎯背景: 既存の生成レンダラーは 3D VAE が遅延と色の転写を招く。
🔧手法: 推論時に VAE を使わない 5B モデル。色をランダムに変えた参照から構造を学び、符号化した構造を再利用し、追従度を指定できる。
📊結果: 要旨の範囲では数値は不明。
💡意義: ゲームエンジン出力を低遅延で写実映像に変えられる。
⚠️限界: 要旨のみで確認。

