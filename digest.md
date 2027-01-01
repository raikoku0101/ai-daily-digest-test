# AI Daily Digest — 2027-01-02

## 今日のハイライト
- **VLM によるロボット制御**: WoRV-0 が 116 票で首位。テキスト操作だけで記憶・推論つきの制御を行う流れが注目されている。
- **Computer-use の高速化・軽量化**: SkyCUA と Youtu-VL-GUI が上位。遅延と model size が実用化の壁になっている。
- **取得の抜け**: Claude Code のリリース情報は 403 で取れなかった。claude.com の changelog は新着なし。


## Claude Code / Anthropic アップデート

- claude.com/changelog は前回以降の新着なし。Claude Code の新版は取得できず、有無は不明。
- 取得できなかった物: Claude Code のリリース情報(GitHub API と Atom フィードがどちらも 403)

## 注目論文 TOP 10

1. WoRV-0: Native Robot Control with Memory and Reasoning from Simulated Demonstrations | 👍116 | https://arxiv.org/abs/2612.47164
   🎯背景: VLM はテキスト操作だけでロボットを制御できるが、記憶と推論が要る課題が難しい。
   🔧手法: シミュレーションのデモから、記憶・推論つきのネイティブなロボット制御を学習する。
   📊結果: RoboMME でゼロショット成功率が GPT-6 系で 92.1%(要約の冒頭のみ確認)。
   💡意義: 汎用 VLM がそのままロボットを動かせる流れを示す。
   ⚠️限界: 要約だけの確認で、実機での検証範囲は未確認。

2. SkyCUA: Towards Real-Time Computer-Use Agents | 👍69 | https://arxiv.org/abs/2612.48821
   🎯背景: 操作のたびに推論を生成すると、Computer-use エージェントの実行が遅れる。
   🔧手法: 二つの速度で動く dual-speed 構成で、即応と熟考を分ける。
   📊結果: 要約の範囲では数値を確認できていない。
   💡意義: GUI エージェントの実用化で課題になる遅延を減らす。
   ⚠️限界: 詳細な評価結果は未確認。

3. Youtu-VL-GUI: A Compact GUI-Only Agent Toward High-Performance Computer Use | 👍46 | https://arxiv.org/abs/2612.48633
   🎯背景: 大規模モデルに頼らない、軽量な Computer-use エージェントが求められている。
   🔧手法: 小型モデルが画面・マウス・キーボードだけで macOS、Windows、Ubuntu を操作する。
   📊結果: 要約の範囲では数値を確認できていない。
   💡意義: オープンで小型な GUI エージェントの選択肢になる。
   ⚠️限界: 性能の詳細は未確認。

4. DreamOne: Video-Only Dreaming Enables Self-Improving Unified World-Action Models | 👍33 | https://arxiv.org/abs/2612.51192
   🎯背景: World-action model に、動画が持つ物理相互作用の知識を行動へ移したい。
   🔧手法: 動画だけで「夢見る」ことで自己改善する統合モデル。
   📊結果: 要約の範囲では数値を確認できていない。
   💡意義: 行動データが少なくても、ロボット学習を進められる可能性がある。
   ⚠️限界: 詳細は未確認。

5. R-DiT: Recursive Diffusion Transformers | 👍27 | https://arxiv.org/abs/2612.48479
   🎯背景: 拡散モデルの拡大は、サンプリング回数の増加も、denoiser の大型化も収穫が逓減している。
   🔧手法: Diffusion Transformer を再帰的に使う構成。
   📊結果: 要約の範囲では数値を確認できていない。
   💡意義: 第三のスケーリング軸になりうる。
   ⚠️限界: 詳細は未確認。

6. webProgramBench: Can Coding Agents Reconstruct Live Applications from Scratch via Black-Box Interaction? | 👍22 | https://arxiv.org/abs/2612.44359
   🎯背景: コーディングエージェントは既存リポジトリの修正は進んだが、アプリを一から作る力は未検証。
   🔧手法: 動作中のアプリをブラックボックスで操作して再構築させるベンチマーク。
   📊結果: 要約の範囲では数値を確認できていない。
   💡意義: 一から作る能力を測る物差しになる。
   ⚠️限界: 詳細は未確認。

7. It Takes Two: Learning from Replayed Robot Failures via Proactive and Reactive Takeovers | 👍20 | https://arxiv.org/abs/2612.51119
   🎯背景: 失敗した試行は弱点を示すが、より良い行動の例にはならない。
   🔧手法: RoboITT。失敗を二つの時点で再生し、人の介入で VLA を後学習する。
   📊結果: 要約の範囲では数値を確認できていない。
   💡意義: 失敗データを学習に使える。
   ⚠️限界: 詳細は未確認。

8. Learning Motion Correspondence for Generative Line-Art Inbetweening | 👍19 | https://arxiv.org/abs/2612.47616
   🎯背景: 手描きアニメの中割りは手間が大きく、線をきれいに保つ必要がある。
   🔧手法: 動きの対応を学習して、キーフレーム間の線画を生成する。
   📊結果: 要約の範囲では数値を確認できていない。
   💡意義: アニメ制作の省力化につながる。
   ⚠️限界: 詳細は未確認。

9. MetaEnv: Learning to Build an Agent-Native World | 👍14 | https://arxiv.org/abs/2612.39189
   🎯背景: 研究の多くは、エージェントを現実世界に合わせようとする。
   🔧手法: 逆に、世界のほうをエージェント向けに作り替える立場を提案する。
   📊結果: 要約の範囲では数値を確認できていない。
   💡意義: エージェント中心の環境設計という見方を示す。
   ⚠️限界: 詳細は未確認。

10. Reflex-RUA: Fast and Cost-Effective Robot Use Agents via Co-Evolved Wrappers and Mixture-of-Policies | 👍13 | https://arxiv.org/abs/2612.47935
   🎯背景: 制御の一歩ごとに大型 VLM を呼ぶと、遅くて高くつく。
   🔧手法: wrapper と複数ポリシーの混合を共進化させる。
   📊結果: 要約の範囲では数値を確認できていない。
   💡意義: ロボット用エージェントの速度とコストを下げる。
   ⚠️限界: 詳細は未確認。

