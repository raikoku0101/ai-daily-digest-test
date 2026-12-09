# AI Daily Digest — 2026-12-10

## Claude Code / Anthropic アップデート

### v2.1.341（2026-12-09）
**主要機能**
- `customHeadersHelper` 設定を追加：モデルリクエストに HTTP ヘッダーを付加するコマンドを設定可能。短命トークンが必要なゲートウェイ向け。

**バグ修正**
- 管理/ユーザー設定のトップレベルに `"defaultMode": "default"` がある場合に auto モードで起動していた問題を修正（手動モードで起動するよう修正）。
- `DISABLE_TELEMETRY` / `DO_NOT_TRACK` 設定時やエディタのテレメトリが無効な場合に、claude.ai アカウントのプラグイン・スキルが同期されなかった問題を修正。
- 複数セッションで同時利用した際にリモート MCP サーバーへの再サインインを求められた問題を修正。

**ユーザーへの影響**: ゲートウェイ利用者は認証周りが改善される。セキュリティポリシーでテレメトリ無効化している環境でもスキル同期が復活。

---

### v2.1.340（2026-12-08）
**主要機能**
- `lockedEffortLevel` を管理設定に追加：組織の管理者がエフォートレベルをロック可能。
- Vertex AI + Anthropic Enterprise Admin Console 環境向けに `/login` で Google サインインをサポート（gcloud 資格情報の代替）。

**バグ修正**
- 組織設定のプラグインがインストール不可な場合の警告を追加。
- `claude -p` でトランスクリプト保存不可の場合の警告を追加。

**ユーザーへの影響**: 大規模組織での一元管理が強化。Vertex AI ユーザーは SSO 経由でよりシームレスに認証できるように。

---

### v2.1.339（2026-12-07）
**主要機能**
- Bedrock・Vertex・Foundry の `/model` に Haiku 5.5 を追加。
- 別アカウント/組織でセッション継続を試みる際の確認プロンプトを追加（終了/ログイン変更/コピーで続行の選択肢）。
- Remote Control・`/background`・`/fork` を Code Mode に追加。

**バグ修正**
- 「This session belongs to another account」ダイアログへ「次回から表示しない」選択肢を追加。`CLAUDE_CODE_DISABLE_ACCOUNT_DIALOG=1` で非表示化も可能。

**ユーザーへの影響**: Haiku 5.5 が主要クラウド全対応。マルチアカウント環境での誤操作リスクが低減。

