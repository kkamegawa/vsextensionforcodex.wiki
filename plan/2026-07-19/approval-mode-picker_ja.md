# Codex 承認モードピッカー

Date: 2026-07-19
Tracking: Issue #75、sub-issue #76・#77・#78

## 概要

ChatGPT デスクトップアプリと同等の承認方法選択 UI をチャットツールウィンドウに追加する。
組み込みプリセット（Ask for approval / Approve on my behalf / Full access）、
Custom (config.toml) 項目、および Codex の `config.toml` から読み取った名前付き
プロファイルを選択できるようにする。

## 背景

現在は Agent/Chat の 2 値 Mode コンボのみで、Chat は `approvalPolicy=never` +
`sandboxPolicy=readOnly` に固定マップ、Agent はオーバーライドなし。ChatGPT
デスクトップのように承認ポリシー / サンドボックスの組み合わせを選択できない。

ユーザー決定事項:

- スコープは組み込みプリセットと config.toml プロファイルの両方（sub-issue で段階実装）
- ピッカーは既存 Mode コンボと共存: Agent モード時のみ有効、Chat モードでは
  グレーアウトし従来の `never`/`readOnly` を維持
- 選択値は `ExtensionSettings` に永続化

## 検証済みプロトコル事実

同梱の `schemas/codex_app_server_protocol.v2.schemas.json` で確認:

- `approvalPolicy`: `untrusted` | `on-failure` | `on-request` | `never`
- `sandboxPolicy.type`: `readOnly` | `workspaceWrite` | `dangerFullAccess`
  （config.toml の `sandbox_mode` はケバブケースのため camelCase の wire 値へ変換）
- `turn/start` は既に `approvalPolicy` / `sandboxPolicy` を送信済み
  （`CodexSessionService.StartTurnAsync`）。Fake サーバーは任意文字列をエコーするため変更不要。

### プリセット → wire 値マッピング

| ピッカー項目 | approvalPolicy | sandboxPolicy | 永続化ID |
|---|---|---|---|
| Ask for approval | `untrusted` | `{type: workspaceWrite}` | `ask` |
| Approve on my behalf | `on-failure` | `{type: workspaceWrite}` | `auto` |
| Full access | `never` | `{type: dangerFullAccess}` | `full` |
| Custom (config.toml) — 既定値 | 省略 | 省略 | `custom` |
| Profile: `<name>` | プロファイルの `approval_policy` | `sandbox_mode`（ケバブ→camel 変換） | `profile:<name>` |
| （Chat モード: ピッカー無効） | `never` | `{type: readOnly}` | — 従来どおり |

セキュリティ不変条件: ピッカーは Codex 側ポリシーのみ変更する。Worker の
`IApprovalPolicyEngine`・`ProtectedDirectoryPolicy` ガードレールは Full access
でも無効化しない（ツールチップとドキュメントに明記）。

## Sub-issue A — 組み込みプリセット（エンドツーエンド）

- `ExtensionSettings.cs`: `ApprovalMode`（表示文字列ではなく安定 ID）を追加
- `ChatViewModel.cs`: `ApprovalModes` コレクション、`SelectedApprovalMode`
  （永続化 + `SelectedModel` と同じ stale-null write-back ガード）、
  `IsApprovalPickerEnabled`（precomputed bool）、internal static マッパー、
  `CreateStartTurnRequestAsync` の配線（Chat は従来どおり、Agent はピッカー値）
- `ChatToolWindowContent.xaml`: composer アクション行の Mode コンボの後に
  ComboBox を追加。`IsEnabled` は precomputed bool にバインド（コンバータ不使用、
  Remote UI 制約）。アクセシビリティ名 "Approval mode"
- `ViewModelTests.cs` にテスト: マッパー、Chat モード無視、有効/無効切替、永続化

Contracts/Worker の変更は不要（`StartTurnRequest` は任意文字列を透過）。

## Sub-issue B — config.toml プロファイル

- 手書きミニマル TOML リーダー（NuGet 依存追加なし）。Worker に
  `CodexConfigProfileReader.cs` を新規作成: `[profiles.<name>]` ヘッダ
  （引用符付きキー含む）と `approval_policy` / `sandbox_mode` / `model` の
  フラットな文字列キーのみ。fail-soft: IO/パースエラー時は空リスト + 診断ログ
- パス解決: `CODEX_HOME` があればそれを、なければユーザープロファイルの
  `.codex` フォルダを使用
- `WorkerContracts.cs`: `CodexProfileInfo`、`ListProfilesResult`、
  `worker/profiles/list` RPC、コントラクトバージョン 10 → 11
- `WorkerRpcService.cs` / `WorkerBridge.cs`: 一覧のパススルー（セッション非依存）
- `ChatViewModel.cs`: `PopulateProfilesAsync`（merge-not-clear、組み込みが先頭）、
  永続化 ID `profile:<name>`、プロファイル消失時は Custom へフォールバック
- プロファイルの `model` は適用しない（モデル選択は Model コンボが所有）。
  `network_access` / `writable_roots` は繰り延べ
- テスト: `CodexConfigProfileReaderTests.cs` 新規、RPC ラウンドトリップ、
  ViewModel のマージ / マッピング / フォールバック

## Sub-issue C — `/approve` スラッシュコマンドとドキュメント

- `SlashCommands.cs` の非表示 `/approve` プレースホルダを可視の setting
  コマンドに置換し、`ApprovalMode` 引数種別を追加
- `ChatViewModel.cs` に `ExecuteApproveAsync`（引数なし → 一覧、引数あり →
  ID / 表示名 / プロファイル名でマッチ）。引数サジェストは `ApprovalModes` から。
  Chat モード時は案内メッセージ
- ドキュメント: スラッシュコマンドリファレンス、design / implementation ドキュメント
  （ピッカー、マッピング表、ガードレール不変条件、プロファイルリーダー）
- テスト: スラッシュコマンドの可視化・フィルタ・サジェスト・実行

## リスク / エッジケース

- 旧 codex が新値を拒否 → 既存の turn 失敗パスで表面化。既知の問題バージョンが
  報告された場合のみバージョンゲートを追加
- config.toml 破損/欠損 → 空リスト、組み込みプリセットは動作継続
- 永続化されたプロファイルが消えた場合 → プロファイル取得後に Custom へフォールバック
- Remote UI の null write-back → `SelectedModel` と同じガードを再利用
- 「Full access = 拡張機能ガードレールも無効」という誤解 → 明示的に否定を文書化

## 検証

1. TreatWarningsAsErrors でのソリューションビルド（新規ファイルは UTF-8 BOM + CRLF）
2. 両テストプロジェクトの実行
3. VS 実験インスタンス + Fake app-server での手動確認: プリセットごとの wire 値、
   Custom は省略、Chat モードでグレーアウト、VS 再起動での永続化、
   `[profiles.dotnet-dev]` の表示とマッピング、引数あり/なしの `/approve`
4. 実 codex で各プリセット 1 ターンずつ実行。Full access でもサーバーが承認要求を
   出した場合は拡張機能の承認 UI が表示されること
