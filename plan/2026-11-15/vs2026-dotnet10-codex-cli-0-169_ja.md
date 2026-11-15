# Visual Studio 2026 / .NET 10 専用化と Codex CLI 0.167 最低対応・0.169 機能の取り込み

[English](https://github.com/kkamegawa/vsextensionforcodex/wiki/vs2026-dotnet10-codex-cli-0-169)

## 概要

拡張機能を Visual Studio 2026(18.12 以降)と .NET 10 専用にし、コードベースを .NET 10 と C# 14 の機能を前提に書き換えます。あわせて Codex CLI の最低対応バージョンを 0.167.0、ターゲットを 0.169.0 に引き上げ、0.167〜0.169 で app-server に追加された機能を 4 群取り込みます。

## 追跡

フェーズごとに親 issue を作り、各作業を sub-issue にしています。

| 種別 | Issue |
|---|---|
| 親 — Phase 0 | [#268 設計書の改訂](https://github.com/kkamegawa/vsextensionforcodex/issues/268) |
| Sub-issue | [#273](https://github.com/kkamegawa/vsextensionforcodex/issues/273)、[#274](https://github.com/kkamegawa/vsextensionforcodex/issues/274)、[#275](https://github.com/kkamegawa/vsextensionforcodex/issues/275)、[#276](https://github.com/kkamegawa/vsextensionforcodex/issues/276) |
| 親 — Phase 1 | [#269 Visual Studio 2026 と .NET 10 への移行](https://github.com/kkamegawa/vsextensionforcodex/issues/269) |
| Sub-issue | [#277](https://github.com/kkamegawa/vsextensionforcodex/issues/277)、[#278](https://github.com/kkamegawa/vsextensionforcodex/issues/278)、[#279](https://github.com/kkamegawa/vsextensionforcodex/issues/279)、[#280](https://github.com/kkamegawa/vsextensionforcodex/issues/280)、[#281](https://github.com/kkamegawa/vsextensionforcodex/issues/281)、[#282](https://github.com/kkamegawa/vsextensionforcodex/issues/282)、[#283](https://github.com/kkamegawa/vsextensionforcodex/issues/283)、[#284](https://github.com/kkamegawa/vsextensionforcodex/issues/284)、[#285](https://github.com/kkamegawa/vsextensionforcodex/issues/285)、[#286](https://github.com/kkamegawa/vsextensionforcodex/issues/286) |
| 親 — Phase 2 | [#271 .NET 10 と C# 14 の機能の採用](https://github.com/kkamegawa/vsextensionforcodex/issues/271) |
| Sub-issue | [#295](https://github.com/kkamegawa/vsextensionforcodex/issues/295)、[#296](https://github.com/kkamegawa/vsextensionforcodex/issues/296)、[#297](https://github.com/kkamegawa/vsextensionforcodex/issues/297)、[#298](https://github.com/kkamegawa/vsextensionforcodex/issues/298)、[#299](https://github.com/kkamegawa/vsextensionforcodex/issues/299)、[#300](https://github.com/kkamegawa/vsextensionforcodex/issues/300)、[#301](https://github.com/kkamegawa/vsextensionforcodex/issues/301) |
| 親 — Phase 3 | [#270 Codex CLI 最低 0.167.0・ターゲット 0.169.0 への引き上げ](https://github.com/kkamegawa/vsextensionforcodex/issues/270) |
| Sub-issue | [#287](https://github.com/kkamegawa/vsextensionforcodex/issues/287)、[#288](https://github.com/kkamegawa/vsextensionforcodex/issues/288)、[#289](https://github.com/kkamegawa/vsextensionforcodex/issues/289)、[#290](https://github.com/kkamegawa/vsextensionforcodex/issues/290)、[#291](https://github.com/kkamegawa/vsextensionforcodex/issues/291)、[#292](https://github.com/kkamegawa/vsextensionforcodex/issues/292)、[#293](https://github.com/kkamegawa/vsextensionforcodex/issues/293)、[#294](https://github.com/kkamegawa/vsextensionforcodex/issues/294) |
| 親 — Phase 4 | [#272 Codex CLI 0.167〜0.169 の機能の取り込み](https://github.com/kkamegawa/vsextensionforcodex/issues/272) |
| Sub-issue | [#302](https://github.com/kkamegawa/vsextensionforcodex/issues/302)、[#303](https://github.com/kkamegawa/vsextensionforcodex/issues/303)、[#304](https://github.com/kkamegawa/vsextensionforcodex/issues/304)、[#305](https://github.com/kkamegawa/vsextensionforcodex/issues/305) |

## 背景

Codex CLI 0.169.0 がリリースされました。これまでの拡張機能は、Visual Studio 2022 17.14 以降と .NET 8 の上で、最低 0.161.0・ターゲット 0.166.0 に対応していました。Visual Studio 2026 では、アウトプロセスの VisualStudio.Extensibility 拡張機能は .NET 10 で動作します。Visual Studio 2026 専用にすると、コードベース全体で .NET 10 を前提にでき、古い CLI のために残していたバージョン分岐も取り除けます。

決定事項:

- Visual Studio の下限は 18.12 です。Visual Studio 2022 と .NET 8 のサポートは終了します。
- net472 のプレースホルダープロジェクト `Codex.VisualStudio.Package` を削除します。`Codex.VisualStudio.Contracts` は netstandard2.0 から net10.0 に移します。
- .NET 10 と C# 14 の機能をコードベース全体に適用します。
- Codex CLI は最低 0.167.0、ターゲット 0.169.0 です。固定して検証するのは各マイナー系列の最新パッチだけで、回帰確認は 0.167.2 と 0.168.0、ターゲットは 0.169.0 です。0.167.x はすべて接続できます。作業中に新しいパッチやマイナーがリリースされた場合は、固定するバージョンをそちらへ移します。
- 機能は、モデルプロバイダー切り替え、承認 UI の強化、スレッド管理、診断・状態表示の 4 群すべてを取り込みます。

## 設計

設計先行で進めます。コードを変更する前に設計書と ADR を改訂します。機能の設計は、生成した 0.167〜0.169 のスキーマを根拠に確定し、承認を得てから機能フェーズに入ります。各フェーズは個別のプルリクエストにし、完了した sub-issue ごとにクローズキーワードを 1 つずつ書きます。

作業順は Phase 0、Phase 1、Phase 3、Phase 2、Phase 4 です。Phase 3 でバージョンゲートを削除する `CodexSessionService*.cs` は、Phase 2 のロック書き換えでも変更します。衝突を避けるため Phase 3 を先に行います。すべてのファイルは UTF-8(BOM 付き)と CRLF を維持します。

プラットフォーム:

- プロジェクト形式は `Microsoft.NET.Sdk` と明示的なパッケージ参照のままにします。
- VSIX マニフェストの Visual Studio 下限と .NET ターゲットは、Extensibility SDK パッケージのバージョンとターゲットフレームワークから決まります。生成されたマニフェストが `[18.12,)` と `net10.0` にならない場合に限り、明示的に指定します。
- Worker はフレームワーク依存で、Visual Studio が提供する `dotnet.exe` から起動します。そのため net10.0 をターゲットにする必要があります。ロールフォワードの方針は設計書で決めます。

Codex CLI 契約:

- app-server のペイロードは生成した型を使わず、JSON 要素として読み取ります。バージョン差は機能ティアで扱います。ティアを `Unsupported`、`Baseline`(0.167)、`Tier168`、`Tier169` に組み直し、0.163〜0.166 向けのゲートを削除します。
- 必須の追従項目は、`personality` の非推奨化、`thread/rollback` の削除、既定のスレッド権限が permission profile として返る変更、`features.multi_agent` の非推奨化、新しい終端エラーです。

機能。各群は、既存の要求ヘルパー、通知ディスパッチ、Worker 契約レコード、表示クラスを再利用します。動的な文字列は `SafeMarkdownService`、ログは `ISecretRedactor`、破壊的な操作は `IApprovalPolicyEngine` を通します。

| 群 | 内容 |
|---|---|
| モデルプロバイダー切り替え | `modelProvider/list`、`modelProvider/default/set`、`model/list` のプロバイダー指定。モデルピッカーの上にプロバイダー選択を置きます。プロバイダーの未設定やポリシー違反のエラーには案内を表示します。 |
| 承認 UI の強化 | MCP 承認にツール名と annotation hints を表示します。管理ポリシーによる `humanCommand` チェックポイントは、組織ポリシーが要求する承認として表示し、自動承認しません。 |
| スレッド管理 | `thread/archive`、`thread/delete`、`thread/search`、`thread/revert`、`thread/section/changed`。削除と巻き戻しには確認を必須にします。 |
| 診断・状態表示 | MCP の起動エラー、遅延起動、遅延出力。`budget_reached`、`tooManyDenials`、フック拒否には専用のメッセージを表示します。アシスタントのトークン数とアカウントのセキュリティリマインダーも表示します。 |

取り込まないもの: Cloud 接続、音声添付、ターミナル専用機能、Vertex AI と Bedrock のセットアップウィザード、message-board API、`userVerification/*`、アニメーション画像生成。

## 実装フェーズ

1. Phase 0 — `doc/plan.md` と `doc/design.md` を改訂し、ADR を追加し、0.167.2・0.168.0・0.169.0 のスキーマを生成して、`doc/app-server-0-169-design.md` を書きます。
2. Phase 1 — 全プロジェクトを net10.0 に変更し、net472 プレースホルダーを削除し、Visual Studio SDK パッケージを 18.12 に更新し、.NET 8 向けのバージョン固定を外し、パス・CI・テスト・文書を更新します。
3. Phase 3 — `app-server-contract.json`、スキーマのバージョン指定、バージョン定数とティアを更新し、古いゲートとフォールバックを削除し、必須のプロトコル変更に追従し、Fake app-server とテストを組み直します。
4. Phase 2 — オブジェクトに対する `lock` を `System.Threading.Lock` に置き換え、`GeneratedRegex`、`params ReadOnlySpan`、extension block、`field` キーワードに移行し、時刻の取得を `TimeProvider` に統一し、WebSocket のキープアライブタイムアウトを使い、ホットパスで frozen コレクションを使います。
5. Phase 4 — 機能 4 群を、群ごとに 1 つのプルリクエストで実装します。

## 検証

- 全フェーズ: Release ビルドが警告ゼロで通り、Core と UI のテストがすべて成功すること。
- Phase 1: `scripts/Test-VsixContents.ps1`、マニフェストの値 `[18.12,)` と `net10.0`。Visual Studio 2026 18.12 でツールウィンドウが開き、Worker が起動し、1 ターンが完了することをスクリーンショットで確認します。
- Phase 2: テストの期待値を変えずに成功すること。ロック書き換え後は並行処理のテストを繰り返し実行します。
- Phase 3: 実 CLI 0.167.2 と 0.169.0 で `scripts/validate-contract-manifest.ps1`、`scripts/verify-contract-surface.ps1`、`scripts/smoke-app-server.ps1` を実行します。CLI 0.166.0 の接続が拒否されることも確認します。
- Phase 4: Visual Studio 2026 と実 CLI 0.169.0 で各機能群を操作し、ライトテーマとダークテーマのスクリーンショットで確認します。
- 完了時: 作業内容と検証結果を、issue へのリンクとともに `doc/task.md` に記録します。
