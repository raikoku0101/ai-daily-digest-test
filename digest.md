# AI Daily Digest — 2026-12-28

## 今日のハイライト
- **ハーネスの自己改善が論文の主役**: RSIBench・Multivac-RSI・RSI-Galaxy と、エージェントが自分の足場(ハーネス)を改善する研究が TOP 10 に 3 本入りました。エージェント性能の鍵がモデルから周辺設計へ移っていることを示します。
- **変化する要件への追従を測る 3DGameAgentBench が首位(229 票)**: 多ターンで仕様が変わる現実的な開発対話を評価する流れで、コーディングエージェントの実用評価が進みます。
- **Claude 側は新着なし、Claude Code 版情報は取得失敗**: changelog に新規項目はなく、GitHub への 403 で Claude Code のリリースは確認できていません。


## Claude Code / Anthropic アップデート

新着なし。claude.com/changelog は前回以降の新しい項目がありませんでした。

取得できなかった物: Claude Code のリリース情報(GitHub API・Atom フィードとも HTTP 403)

## 注目論文 TOP 10

(注: 取得できたのは各論文の要旨の冒頭 200 文字のみのため、手法・結果・限界は要旨から読み取れる範囲に限っています。)

1. 3DGameAgentBench: Evaluating Coding Agents under Changing Game Requirements | 229 upvotes | https://arxiv.org/abs/2612.41291
   - 🎯背景: コーディングエージェントは自然言語から遊べる 3D ゲームを作れるが、実際の対話では要件の追加・修正・撤回が続く。
   - 🔧手法: 要件が変化し続ける状況で最新の要求への対応度を測るベンチマーク。
   - 📊結果: 要旨の冒頭部分には記載なし。
   - 💡意義: 一発生成ではなく多ターンの仕様変更への追従力を測れる。
   - ⚠️限界: 詳細な評価結果は未確認。

2. RSIBench: Can AI Agents Improve Their Own Harnesses? | 186 upvotes | https://arxiv.org/abs/2612.41450
   - 🎯背景: 再帰的自己改善(RSI)は、AI が自分を改善し更新版が同じ過程を繰り返す循環が前提。
   - 🔧手法: エージェントのハーネス(文脈の扱いなどを決める足場)を AI 自身が改善できるかを測るベンチマーク。
   - 📊結果: 要旨の冒頭部分には記載なし。
   - 💡意義: ハーネスの重要性が増す中、自己改善能力を定量化する土台になる。
   - ⚠️限界: 詳細は未確認。

3. ReSink: Why Retaining Recurrent State Breaks Attention Sinks in Hybrid LLM | 78 upvotes | https://arxiv.org/abs/2612.32186
   - 🎯背景: 線形再帰とソフトマックス注意を交互に重ねるハイブリッド LLM は、KV キャッシュを抑えて長文脈を扱う。
   - 🔧手法: 古い KV を捨てつつ再帰状態を保持すると何が起きるかを分析(attention sink への影響)。
   - 📊結果: 保持した再帰状態が attention sink を壊すことが題名で示唆されている。
   - 💡意義: ハイブリッドモデルの長文脈推論での KV 退避設計に関わる。
   - ⚠️限界: 詳細は未確認。

4. Omni-Agent: Harnessing Agents for Any Modality | 68 upvotes | https://arxiv.org/abs/2612.35524
   - 🎯背景: 医療ボリューム、生理・地震信号、レーダー、3D スキャンなど、テキスト・画像・音声・動画以外のデータが多い。
   - 🔧手法: エージェントを使って任意のモダリティを扱う枠組み。
   - 📊結果: 要旨の冒頭部分には記載なし。
   - 💡意義: ネイティブなオムニモデルが届かない領域へ広げる狙い。
   - ⚠️限界: 詳細は未確認。

5. Organizational AGI: From Autonomous Agents to Self-Evolving Organizations | 62 upvotes | https://arxiv.org/abs/2612.31967
   - 🎯背景: 大きな成果は個人ではなく、役割・共有記憶を持つ組織から生まれる、という問題意識。
   - 🔧手法: 自律エージェントから自己進化する組織へ発展させる構想の提示。
   - 📊結果: 要旨の冒頭部分には記載なし。
   - 💡意義: 単体エージェントから組織単位の AGI へ視点を移す。
   - ⚠️限界: 構想論文の可能性があり、実証は未確認。

6. Multivac-RSI: Enabling General Recursive Self-Improvement with a Unified Loop and Gate | 48 upvotes | https://arxiv.org/abs/2612.39353
   - 🎯背景: 任意の対象を多様な目的に向けて進化させたい。
   - 🔧手法: 改善アルゴリズムと対象を仲介する、統一ループとゲートを持つ RSI プラットフォーム。
   - 📊結果: 要旨の冒頭部分には記載なし。
   - 💡意義: 汎用的な自己改善の共通基盤を目指す。
   - ⚠️限界: 詳細は未確認。

7. WorldVerse: Any Views To Compose, One World To Traverse | 37 upvotes | https://arxiv.org/abs/2612.39578
   - 🎯背景: 限られた観測から整合的な 3D 世界を生成し、疎な視点・連続軌道・複数経路で移動したい。
   - 🔧手法: 視点ベースのモデルの課題を踏まえ、任意の視点から一つの世界を構成する生成世界モデル。
   - 📊結果: 要旨の冒頭部分には記載なし。
   - 💡意義: 視点間の整合性を保った世界生成に寄与しうる。
   - ⚠️限界: 詳細は未確認。

8. PixRenderer: VAE-Free Streaming Generative Reference Rendering | 35 upvotes | https://arxiv.org/abs/2612.41443
   - 🎯背景: ゲームエンジンやシミュレータの粗い出力を写実的な動画にする際、チャンクごとの低遅延が必要。
   - 🔧手法: VAE を使わないストリーミング型の生成レンダラー。
   - 📊結果: 要旨の冒頭部分には記載なし。
   - 💡意義: 対話的な用途での効率化が狙い。
   - ⚠️限界: 詳細は未確認。

9. RSI-Galaxy: Evolve, Scale and Internalize Harness for General Agents | 34 upvotes | https://arxiv.org/abs/2612.41368
   - 🎯背景: 長期のツール利用エージェントの信頼性は、プロンプト・計画・ツール・記憶を束ねるハーネスに大きく依存する。
   - 🔧手法: ハーネスを進化させ、拡大し、モデルへ内在化させる枠組み。
   - 📊結果: 要旨の冒頭部分には記載なし。
   - 💡意義: ハーネス設計を自動化・内在化する方向性。
   - ⚠️限界: 詳細は未確認。

10. LLaVA-OneVision-2.5: Towards Codec-Native Full-Frame-Rate Streaming Intelligence | 32 upvotes | https://arxiv.org/abs/2612.38897
   - 🎯背景: コンピュータ操作エージェントや身体性 AI には高フレームレートの視覚認識が重要。
   - 🔧手法: コーデックのネイティブ表現で全フレームレートのストリーミング動画を扱うモデル。
   - 📊結果: 要旨の冒頭部分には記載なし。
   - 💡意義: 動きの直接知覚で動画理解を強化する狙い。
   - ⚠️限界: 詳細は未確認。

