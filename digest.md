# AI Daily Digest — 2026-11-29

## Claude Code / Anthropic アップデート

### v2.1.332 (2025-11-25)
**主要機能**
- **MCP サーバーからのスキル（ベータ）**: MCP サーバーが提供するスキルを `server:skill` 形式で `/` メニューに表示。既存スキルの名前は変わらない。
- **PreSkillShellCommand フック**: スキルやコマンドのインラインシェルコマンドを実行前に拒否できる新しいフックイベント。
- **セッション間メッセージの「常に配信」**: 保留中メッセージへの新しい配信オプションを追加。

**ユーザーへの影響**: MCP スキル統合により、外部サーバーの機能を Claude Code のメニューから直接呼び出せるようになった。セキュリティ強化のため PreSkillShellCommand フックの活用が推奨される。

---

### v2.1.331 (2025-11-23)
**主要機能**
- **マルチクラウド Code Mode**: Amazon Bedrock、Google Cloud Agent Platform、Microsoft Foundry、Claude Platform on AWS のターミナルセッションで Code Mode をサポート。
- **OIDC グループ対応**: Claude apps ゲートウェイの `oidc.groups_jsonpath` で JSONPath によるグループ情報の読み取りが可能に。
- **`claude doctor` API 接続性確認**: API 到達可能性の診断セクションを追加。

**ユーザーへの影響**: エンタープライズ環境でのマルチクラウド対応が大幅に強化。

---

### v2.1.330 (2025-11-20)
**主要機能**
- **エンタープライズ Admin Console 対応**: 組織管理の Admin Console を通じたサインイン機能を追加。
- **easel（チャート自動描画 Mod）**: 質問への回答や MCP メトリクス結果でチャートを自動描画。Pro/Max/Team/Enterprise で利用可能（macOS/Linux）。
- **`--start-dir` オプション**: セルフホスト型ランナーで作業開始ディレクトリを指定可能に。

**ユーザーへの影響**: easel によりデータビジュアライゼーションが自動化され、コードを書かずにチャートが表示される。エンタープライズ管理機能も強化。

