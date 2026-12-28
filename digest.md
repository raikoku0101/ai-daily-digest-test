# AI Daily Digest — 2026-12-29

## 今日のハイライト
- **harness の自己改善が主題に**: RSIBench と RSI-Galaxy が上位に並び、重み固定でエージェントの足場を進化させる流れが強まっている。自己改善が未見タスクに効くかの検証基盤として重要。
- **マルチターン評価の見直し**: 3DGameAgentBench は過去要件のテストを加えるだけで上位 2 構成の順位が入れ替わった。最新要求だけの評価は誤解を生みうる。
- **推論コスト削減**: 2KB Token は KV cache を 64〜72 倍圧縮しつつ LongBench で bf16 の約 99% を維持。小型 GPU での長文脈運用に効く。
- **Claude 関連**: 新着の changelog はなし。Claude Code のリリース取得は 403 で失敗(次回まとめて取得)。


## Claude Code / Anthropic アップデート

新着の Claude Code の版と claude.com の changelog の項目はありませんでした(changelog は既読以降の新着なし)。

取得できなかった物: Claude Code のリリース情報(GitHub API と Atom フィード代用の両方が 403 Forbidden で拒否された。次回実行時に前回の版から先をまとめて拾う)。

## 注目論文 TOP 10

1. **3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements** | 👍240 | https://arxiv.org/abs/2612.41291
   - 🎯背景: コーディングエージェントは自然言語から 3D ゲームを作れるが、対話の途中で要件が追加・変更・撤回される。
   - 🔧手法: 65 本のブラウザ 3D ゲームと 529 件の要求を追い、要求履歴からテスト内容と期待値を決めて各ビルドを評価。過去ビルドへテストを再適用し、失敗がいつ現れたかも調べる。
   - 📊結果: 25 構成の比較で、過去要件のテストを加えると上位 2 つの順位が入れ替わった。
   - 💡意義: 最新要求だけの評価では見逃す、機能の壊れや変更の維持を測れる。
   - ⚠️限界: ブラウザ 3D ゲームという領域に限られる(要約からの判断)。

2. **RSIBench: Can AI Agents Improve Their Own Harnesses?** | 👍192 | https://arxiv.org/abs/2612.41450
   - 🎯背景: 再帰的自己改善の現実的な形として、モデル重みは固定しエージェントの harness を進化させる方式が注目されている。
   - 🔧手法: エージェントが実行軌跡から自分の Pi harness を改訂し、訓練タスクで改善すれば採用、を繰り返すベンチマーク。
   - 📊結果: 要約の範囲では数値結果は未確認(未見のタスクへの汎化も評価対象)。
   - 💡意義: 自己改善が未見タスクに効くか、どの変更が効くかを検証する土台になる。
   - ⚠️限界: 単一の open-source harness が対象で、他の構成への一般化は不明。

3. **One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction (Uspace)** | 👍84 | https://arxiv.org/abs/2612.41456
   - 🎯背景: 3D 再構成モデルは推論できず、MLLM は幾何を出さないか外部 3D モジュールに頼る。
   - 🔧手法: 1 回の因果パスで MLLM の隠れ状態から各フレームの深度とカメラ姿勢を復号し、同じ状態で質問応答と応答タイミングも決める。
   - 📊結果: 要約の範囲では数値は未確認。
   - 💡意義: 外部幾何モジュール不要で、MLLM 自体がオンライン 3D 再構成器になる。
   - ⚠️限界: フレーム間対応が必要なため通常の ViT 処理との整合が課題(要約より)。

4. **Angle-Scheduled Muon: Replacing Implicit Step Decay with an Explicit Schedule** | 👍52 | https://arxiv.org/abs/2612.34357
   - 🎯背景: Muon では重みノルムが増え続ける一方で更新ノルムはほぼ一定なため、学習率が一定でも相対的な更新幅が暗黙に縮む。
   - 🔧手法: 更新方向は Muon のままで、更新の長さを現在の重みノルムの規定割合に設定し、全行列で同じ角度ステップのスケジュールに従わせる(ASM)。
   - 📊結果: 要約の範囲では数値は未確認。
   - 💡意義: Muon への drop-in な変更で、暗黙の減衰を明示的に制御できる。
   - ⚠️限界: 大規模モデルでの効果は要確認。

5. **PixRenderer: VAE-Free Streaming Generative Reference Rendering** | 👍36 | https://arxiv.org/abs/2612.41443
   - 🎯背景: ゲームエンジン等の粗い出力を写実的な映像にする生成レンダラーは、3D VAE が遅延と色かぶりの原因になる。
   - 🔧手法: 推論時に VAE を使わない 5B のストリーミングレンダラー。色をランダムに変えた参照から幾何を学び、参照への追従度をユーザーが指定できる。
   - 📊結果: 要約の範囲では数値は未確認。
   - 💡意義: 対話利用に必要な低遅延と制御性を両立する狙い。
   - ⚠️限界: 実時間性能の詳細は本文確認が必要。

6. **RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents** | 👍34 | https://arxiv.org/abs/2612.41368
   - 🎯背景: 長期のツール利用エージェントの信頼性は、プロンプト・計画・ツール・記憶などの harness に左右される。
   - 🔧手法: Evolve(5 モジュールをタスクごとに最適化)、Scale(1,000 以上の MCP サービスから 10,000 以上のタスクを構築)、Internalize(成功軌跡を訓練時に蒸留)の 3 段階。
   - 📊結果: 要約の範囲では数値は未確認。
   - 💡意義: harness の進化を学習済みモデルへ取り込む一貫した枠組み。
   - ⚠️限界: 実環境での汎化は要確認。

7. **Speak, Plan, Switch: A Benchmark and Interactive Agent Harness for Acting on Evolving User Intent** | 👍30 | https://arxiv.org/abs/2612.37610
   - 🎯背景: ロボットは音声で途中変更された指示に、環境をリセットせず対応する必要があるが、既存手法は音声対話や履歴を扱えない。
   - 🔧手法: ベンチマーク Talk2Switch(LIBERO-Goal-Switch と Audio-Switch)と、対話型 harness SHINE を提案。
   - 📊結果: 要約の範囲では数値は未確認。
   - 💡意義: 音声での指示変更と物理制約を同時に評価できる。
   - ⚠️限界: シミュレーション中心と思われる(要約からの推測)。

8. **SteerGen: Steering LLM agents with data-temporal policies** | 👍15 | https://arxiv.org/abs/2612.39241
   - 🎯背景: 既存ガードレールは行動の将来の帰結を見逃し、拒否後の指針も乏しいためエージェントが放棄や繰り返しミスに陥る。
   - 🔧手法: 行動の順序とデータ値の関係を書く宣言的ポリシー言語 WO-TDL を設計し、違反時に修正のための フィードバックを返す。
   - 📊結果: 要約の範囲では数値は未確認。
   - 💡意義: 拒否するだけでなく進む道を示す制御。
   - ⚠️限界: ポリシーを人が書く必要がある。

9. **The 2KB Token: Attending Directly to a Shared Cross-Layer KV Cache** | 👍15 | https://arxiv.org/abs/2612.40502
   - 🎯背景: 長文脈推論は KV cache が律速で、Qwen3-4B では 1 トークン 147 KB(bf16)。
   - 🔧手法: 全層の K/V を 64〜72 倍の 2 KB int4 コードに圧縮し、融合 Triton カーネルで直接 attend。重みは固定で、エンコーダ/デコーダのみ 1 GPU で数時間学習。
   - 📊結果: LongBench 8 タスクで bf16 の 98.8〜99.3% を維持し、32k RULER の needle 検索は bf16 と同等。
   - 💡意義: 24GB GPU で同時に扱える長文脈系列数を大きく増やせる。
   - ⚠️限界: 対象は Qwen3-4B と Llama-3.1-8B のみ。

10. **Can Video Models Retake Dynamic Scenes from Extreme Viewpoints? (RetakeBench)** | 👍15 | https://arxiv.org/abs/2612.41441
   - 🎯背景: カメラ再指定の動画生成は軌跡の無視や被写体の歪みが起きるが、実動画では参照がなく評価が難しい。
   - 🔧手法: 元動画を再構成して疑似 4D の正解を作る、学習不要のパイプラインによる物体中心ベンチマーク。
   - 📊結果: 要約の範囲では数値は未確認。
   - 💡意義: カメラ追従と被写体保持を実動画で測れる。
   - ⚠️限界: 疑似 4D 正解は再構成の精度に依存する。

