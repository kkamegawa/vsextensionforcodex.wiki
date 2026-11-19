# Codex CLI 0.170 対応計画

[English](https://github.com/kkamegawa/vsextensionforcodex/wiki/codex-cli-0-170-support)

## 背景

Visual Studio 拡張機能では [#272](https://github.com/kkamegawa/vsextensionforcodex/issues/272) で Codex CLI 0.169 の機能を取り込んでいる。最低対応を 0.168.0 に引き上げ、0.170.0 に必要な変更を追加する。推奨は 0.170.0 とし、0.169 の機能対応は既存 Issue で進める。

[Codex CLI 0.170.0 リリース](https://github.com/openai/codex/releases/tag/rust-v0.170.0)

## 対応範囲と実装順序

### 1. バージョン方針とプロトコル

ローカルとリモートの最低対応を 0.168.0 にする。0.167.x 以下は initialize の後、initialized の前に拒否する。0.168 をベースラインとし、0.169 の機能条件を維持する。0.170 固有機能は該当する契約とネゴシエーション済みの機能に基づいて有効化する。

- バージョン方針の ADR、英日設計書、対応バージョン情報、利用者向け案内、CI を更新する。
- Windows 用 0.170.0 配布物とハッシュを固定し、stable・experimental スキーマを 0.168.0 と 0.169.0 の両方と比較する。影響を受けるメッセージの解析と Worker 契約の方針を記録する。
- バージョン境界、プレリリースの優先順位、ビルドメタデータ、将来バージョンを確認する。[#270](https://github.com/kkamegawa/vsextensionforcodex/issues/270) と [#272](https://github.com/kkamegawa/vsextensionforcodex/issues/272) の作業に合わせる。

### 2. アシスタント回答の表示

0.170 の v1 回答表示契約を採用し、0.169 の設計判断からの変更を記録する。show は本文と対応する注記、hide は指定の代替表示、block は理由に応じた安全な表示とする。moderated が true で表示指示が欠落・無効・未対応の場合は本文を伏せる。moderation のない通常回答と、0.168・0.169 の表示処理を維持する。

履歴・再開・fork は初回描画前に指示を適用する。ライブターンではストリーミングを続け、完了通知で判定が届いた時点で表示とコピー対象を置換または抑制する。それ以前の差分は表示されている場合がある。診断には抑制済みの生データを含めない。既存のサニタイズ、秘匿化、リンク処理を使う。

各モード、未対応バージョン・モード、メタデータ欠落、ストリーミング完了、履歴・再開・fork、コピー、診断を確認する。

[上流 #60904](https://github.com/openai/codex/pull/60904)

### 3. MCP サーバーの識別

実験機能 multi_environment_mcp が有効な場合に同名サーバーを区別する。Worker と UI の契約変更に先立ち、一覧、リソース、承認で利用できる 0.170 の公開 app-server フィールドを確認する。操作を通してサーバーが返した識別情報を維持する。複数候補があり宛先を決められない場合、その操作だけを無効にする。単一環境の操作と [#305](https://github.com/kkamegawa/vsextensionforcodex/issues/305) の診断を維持する。

契約で識別可能な同名サーバーの操作先、曖昧な操作の抑制、既定の単一環境を確認する。

[上流 #60905](https://github.com/openai/codex/pull/60905)

### 4. Enterprise MCP と OTLP

公開 app-server 契約が提供する状態、操作、エラーを使い、Enterprise 管理下の MCP サインインに対応する。アカウントとサインイン状態を対象サーバーに結び付け、管理ポリシーに従う。表示メッセージをサニタイズし、ログの機密情報を秘匿化する。

明示的に構成した OTLP HTTP exporter 向けに otel.headers_helper と otel.headers_helper_refresh_interval_ms の設定を案内する。ヘルパーの実行と資格情報の更新は CLI が担う。管理要件で指定された exporter はヘルパーの適用外とする。資格情報とヘッダー値は画面・ログに含めない。

Enterprise 専用の検証は免除する。実装 Issue とリリースノートに「実装済み・Enterprise 環境未検証」と記録する。通常のビルド・回帰チェックは適用する。

[Enterprise MCP #60905](https://github.com/openai/codex/pull/60905)・[OTLP #61028](https://github.com/openai/codex/pull/61028)

### 5. 受け入れ確認

0.168.0、0.169.0、0.170.0 で契約・スモークチェックを実施する。実 CLI 0.167.2 の拒否、ローカル・リモートのバージョン判定、プレリリース、ビルドメタデータ、将来バージョンを確認する。

Fake app-server で回答表示と同名 MCP の操作先を確認する。MCP OAuth のキャンセルと再試行、再接続時の会話表示、空白を含む会話検索を確認する。UI 変更は Visual Studio 2026 のライト・ダークテーマでスクリーンショットを取得する。Release ビルドは警告ゼロ、Core・UI テストは全件成功とし、実装の追跡文書に結果を記録する。Enterprise 専用の検証は免除する。

## 上流の変更

実験的な応答フィールド biometricType をスキーマ差分に記録する。WebRTC の通話開始は TUI の変更である。Cloud 接続、リアルタイム音声 UI、Windows 生体認証は今回の範囲外とする。大きな WebSocket リクエストの HTTP フォールバックと Windows ファイル置換の修正は CLI 更新で取り込む。

[生体認証応答 #60948](https://github.com/openai/codex/pull/60948)・[WebRTC #61172](https://github.com/openai/codex/pull/61172)

## 追跡 Issue

- [#326 Codex CLI 0.170 対応](https://github.com/kkamegawa/vsextensionforcodex/issues/326)
- [#327 最低対応 0.168.0 と 0.170.0 対応](https://github.com/kkamegawa/vsextensionforcodex/issues/327)
- [#328 アシスタント回答の表示](https://github.com/kkamegawa/vsextensionforcodex/issues/328)
- [#329 環境ごとの MCP サーバー識別](https://github.com/kkamegawa/vsextensionforcodex/issues/329)
- [#330 Enterprise MCP サインインと OTLP 案内](https://github.com/kkamegawa/vsextensionforcodex/issues/330)
- [#331 0.168–0.170 の互換性確認](https://github.com/kkamegawa/vsextensionforcodex/issues/331)
