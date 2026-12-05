# Codex CLI 0.174.0 対応計画

[English](https://github.com/kkamegawa/vsextensionforcodex/wiki/codex-cli-0-172-support)

## 概要

0.174.0 を推奨版・配布版・app-server 契約のターゲットとする。最低サポート版を 0.171.0 とし、安定版の 0.170 系は既存の機能ゲートで接続を許可する。承認済みの会話移動、スラッシュコマンド入力、プロバイダーエラー表示の改善を取り込む。プロバイダーの既定値、Bedrock の認証情報、MCP の承認ポリシーは app-server が管理する。 [公式 0.174.0 リリース](https://github.com/openai/codex/releases/tag/rust-v0.174.0)

## 追跡

| 種別 | Issue |
|---|---|
| 親 Issue | [Issue #357](https://github.com/kkamegawa/vsextensionforcodex/issues/357) |
| 契約と配布 | [Issue #358](https://github.com/kkamegawa/vsextensionforcodex/issues/358) |
| 利用上限と再試行 UX | [Issue #359](https://github.com/kkamegawa/vsextensionforcodex/issues/359) |
| 会話リンク | [Issue #360](https://github.com/kkamegawa/vsextensionforcodex/issues/360) |
| スラッシュ引数補完 | [Issue #361](https://github.com/kkamegawa/vsextensionforcodex/issues/361) |
| OS 間パス、Bedrock、MCP | [Issue #362](https://github.com/kkamegawa/vsextensionforcodex/issues/362) |
| 統合受け入れ確認 | [Issue #363](https://github.com/kkamegawa/vsextensionforcodex/issues/363) |

## 背景

拡張機能の app-server ターゲットは 0.171.0 であり、この計画で推奨するターゲットは 0.174.0 とする。0.172 ではストリーム中のプロバイダーエラー報告、保存済み・ネストした会話へのリンク、スラッシュコマンド引数補完、リモート作業ディレクトリの保持、app-server クライアントによる Bedrock プロバイダー選択、任意 MCP サーバーの遅延起動が改善された。拡張機能には会話履歴、スラッシュ候補、設定済みプロバイダーの表示、ローカル・サーバー間の明示的なパス対応付けがすでにある。CLI 設定や認証情報の所有権を重複させずに、既存の流れの不足を補う。 0.173.0 の契約確認では、MCP 接続共有、承認ポリシーの更新、リモート要求の再送など、上記の操作に影響する変更を確認する。 [機能追加の出典となる 0.172.0 リリース](https://github.com/openai/codex/releases/tag/rust-v0.172.0)

## 設計

| 領域 | 拡張機能の動作 |
|---|---|
| バージョン契約 | ローカル・リモートともターゲットを 0.174.0、最低サポート版を 0.171.0 とし、0.171.0・0.172.0・0.173.0 を回帰対象とする。公式 Windows x64 版から stable・experimental のスキーマと利用メソッド表を生成する。安定版の 0.170 系は既存の機能ゲートで接続を許可し、0.170.0 を別途検証する。必須操作の非互換を確認した場合に限り、影響を受ける 0.170 系を拒否する。0.169 系以下と 0.170.0-alpha.1 は `initialize` 後、`initialized` の送信前に拒否する。ビルドメタデータは接続判定に影響しない。バージョン依存機能は接続先の版とネゴシエート済み `experimentalApi` で制御する。 |
| プロバイダーエラーと利用上限 | ストリーム中のプロバイダーエラーを速やかに表示し、情報がある場合は該当する利用上限の種類を示す。再試行はユーザーが行い、サーバーが返していないリセット時刻を推測しない。未加工のプロバイダーテキストをログに書かない。 |
| 会話リンク | トランスクリプトと検索結果内の対応する保存済みスレッドリンクを認識し、既存の履歴選択に渡す。移動先が利用できない場合は安全な状態を表示する。無関係なリンクは通常の Markdown リンク処理を維持する。 |
| スラッシュ引数 | 既存のスラッシュ候補 UI を拡張し、Tab でコマンド名に加えて対応する引数も補完する。候補は拡張機能の型付きコマンド定義から生成し、未対応または利用できない引数は選択不可にする。 |
| OS 間パスとプロバイダー状態 | 既存のパスマッパーを使い、Windows クライアントと異なる OS のリモートサーバー間で app-server の作業ディレクトリと workspace root を保持する。Bedrock を含む新規会話の有効な設定済みプロバイダーを表示する。認証情報入力を追加せず、プロバイダー既定値の書き込み RPC も送信しない。 |
| MCP とスキーマのみの変更 | 任意 MCP の起動とアプリのツール別承認は CLI が管理する。Daybreak、`thread/sample.model`、Realtime の `sessionInputSaved` はスキーマに記録する。任意の `imageMetadata` が未知・不正でも画像の表示を保つ。 |

## Enterprise 向けの起動とモデル一覧

ローカル CLI 0.174.0 で `--print-startup-config` が `configServerLogin` を返した場合は、専用の `app-server --startup-oauth` でサインインする。明示操作で検証済みの認証先をブラウザーで開き、キャンセルとタイムアウトを設ける。認証後に必須設定を再取得してから通常の初期化へ進む。リモートではサーバー側が起動認証を管理する。Vertex AI と HTTPS ゲートウェイは CLI の設定とモデル一覧を利用する。資格情報とポリシーは CLI が管理する。[起動時 OAuth](https://github.com/openai/codex/pull/62867)

## 0.174.0 で追加を推奨する UI

以下は追加提案。採用した項目を実装・受入確認に含める。

- #359 — `/status` に現在の会話でサーバーが確認した権限・承認担当と、プロバイダー別の使用量・制限を表示する。コピー時は機密情報を除去する。
- #360 — `file.cs:42-44` や `file.cs#L42-L44` を開く際にパス境界と行範囲を検証し、Visual Studio エディターで該当行全体を選択する。
- #361 — 新規会話の推論要約を推論強度と独立して Auto・Concise・Detailed・None から選べるようにする。未指定時は CLI の既定値を使う。
- #362 — 測定値 `durationMs` がある場合に限り、会話・環境・サーバーを照合して MCP 起動所要時間を表示する。

## 実装フェーズ

1. 0.174.0 の契約、生成スキーマ基準、バージョン pin、配布メタデータを更新する。最低サポート版と 0.170 系の互換接続条件を適用する。[#358](https://github.com/kkamegawa/vsextensionforcodex/issues/358)
2. 上限を設けて秘匿情報を除去したプロバイダーエラー・利用上限表示と、ユーザーが判断する復旧操作を追加する。[#359](https://github.com/kkamegawa/vsextensionforcodex/issues/359)
3. トランスクリプトと検索結果から対応する保存済みスレッドリンクを開けるようにする。[#360](https://github.com/kkamegawa/vsextensionforcodex/issues/360)
4. 既存のスラッシュメニューとキーボード操作に引数補完を追加する。[#361](https://github.com/kkamegawa/vsextensionforcodex/issues/361)
5. OS 間のリモートパスを検証する。管理環境のサインインと、Bedrock を含む設定済みプロバイダー・既定モデルへの対応を実装する。任意 MCP の起動と接続済みアプリの承認ポリシーはサーバー所有とする。[#362](https://github.com/kkamegawa/vsextensionforcodex/issues/362)
6. Fake と実 CLI を使った統合受け入れ確認を実施し、根拠を分けて記録する。UI 変更は Visual Studio のライト・ダークテーマで確認する。[#363](https://github.com/kkamegawa/vsextensionforcodex/issues/363)

## 検証

- CLI 0.174.0 で両方のスキーマを生成し、0.171.0・0.172.0・0.173.0 との差分と契約 manifest、利用メソッドを検証する。0.170.0 の互換接続もスモークテストする。
- 0.171.0、0.172.0、0.173.0、0.174.0 の実 app-server 初期化を確認する。互換接続として 0.170.0 と 0.170.0+build、サポート境界として 0.171.0+build を検証する。0.170.0-alpha.1、0.169.1、0.169.0、0.168.0 は `initialized` の送信前に拒否されることを確認する。ローカル・リモート判定と新版通知も確認する。Visual Studio 2026 の受入確認は 0.174.0 で行う。
- Fake server で支出上限、再試行、会話リンク、引数補完、未知フィールドへの対応を確認する。読取り専用会話を繰り返し再開しても権限を維持する。再接続後は履歴を照合してから待機中の入力を送り、受理済みターンの再送を防ぐ。複数行の貼付けで改行・字下げを保ち、誤送信を防ぐ。
- 実リモート接続での OS 間パスの検証結果を Fake server の確認と分けて記録する。Bedrock は環境がないため動作を未検証と記録し、実装完了を受入条件とする。任意 MCP の起動と接続済みアプリのサーバー所有承認を確認し、未検証環境を検証済みとして扱わない。 Enterprise 専用機能も実装完了を受入条件とし、実環境評価は免除、動作は未検証と記録する。
- Visual Studio 2026 のライト・ダークテーマで変更 UI を確認し、会話リンクとスラッシュ補完のキーボードおよびアクセシビリティ動作を確認する。
