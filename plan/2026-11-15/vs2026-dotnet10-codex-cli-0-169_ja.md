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
- Codex CLI は最低 0.167.0、ターゲット 0.169.0 です。固定して検証するのは各マイナー系列の最新パッチだけで、回帰確認は 0.167.2 と 0.168.0、ターゲットは 0.169.0 です。0.167.x はすべて接続できます。検証しない 0.167.x がプロトコル互換であることの根拠として、0.167.0 のスキーマを一度だけ生成して 0.167.2 と比較し、結果を ADR に記録します。0.167.0 は固定しません。作業中に新しいパッチやマイナーがリリースされた場合は、固定するバージョンをそちらへ移します。
- 機能は、モデルプロバイダー切り替え、承認 UI の強化、スレッド管理、診断・状態表示の 4 群すべてを取り込みます。

## Codex CLI 0.170 への移行

Phase 4 では以下の4機能群を実装し、受け入れ確認には CLI 0.169.0 を使います。最低対応 0.168.0・推奨 0.170.0 への移行は [#326 と 0.170 対応計画](https://github.com/kkamegawa/vsextensionforcodex/wiki/codex-cli-0-170-support_ja) で追跡します。0.168 で利用可能な一般向け機能は [#331](https://github.com/kkamegawa/vsextensionforcodex/issues/331) の互換性確認に含めます。回答表示指示、環境ごとの MCP 識別、Enterprise MCP サインインと OTLP 案内は、それぞれ [#328](https://github.com/kkamegawa/vsextensionforcodex/issues/328)、[#329](https://github.com/kkamegawa/vsextensionforcodex/issues/329)、[#330](https://github.com/kkamegawa/vsextensionforcodex/issues/330) で追跡します。

組織のコマンド承認とポリシー関連の表示は Phase 4 で実装します。Enterprise 専用の受け入れ確認は免除し、通常の回帰チェックには、管理チェックポイントで利用者の判断を必須にするローカルの承認ポリシーを含めます。

## 設計

設計先行で進めます。コードを変更する前に設計書と ADR を改訂します。機能の設計は、生成した 0.167〜0.169 のスキーマを根拠に確定し、承認を得てから機能フェーズに入ります。各フェーズは個別のプルリクエストにし、完了した sub-issue ごとにクローズキーワードを 1 つずつ書きます。

作業順は Phase 0、Phase 1、Phase 3、Phase 2、Phase 4 です。Phase 3 でバージョンゲートを削除する `CodexSessionService*.cs` は、Phase 2 のロック書き換えでも変更します。衝突を避けるため Phase 3 を先に行います。すべてのファイルは UTF-8(BOM 付き)と CRLF を維持します。

プラットフォーム:

- プロジェクト形式は `Microsoft.NET.Sdk` と明示的なパッケージ参照のままにします。
- VSIX マニフェストの Visual Studio 下限と .NET ターゲットは、Extensibility SDK パッケージのバージョンとターゲットフレームワークから決まります。生成されたマニフェストが `[18.12,)` と `net10.0` にならない場合に限り、明示的に指定します。
- Worker はフレームワーク依存で、Visual Studio が提供する `dotnet.exe` から起動します。そのため net10.0 をターゲットにする必要があります。ロールフォワードの方針は設計書で決めます。

Codex CLI 契約:

- app-server のペイロードは生成した型を使わず、JSON 要素として読み取ります。バージョン差は機能ティアで扱います。ティアを `Unsupported`、`Baseline`(0.167)、`Tier168`、`Tier169` に組み直し、0.163〜0.166 向けのゲートを削除します。
- マニフェストでは、受け入れる最低バージョンと固定するバージョンを分けます。`scripts/validate-contract-manifest.ps1` は、最低バージョンが回帰確認バージョンのひとつであること、固定した最古のリリースと一致することを要求しなくなります。代わりに、最低バージョンは固定した最古のリリースと同じマイナー系列で、それを超えないことを要求します。
- 必須の追従項目は、`personality` の非推奨化、`thread/rollback` の削除、既定のスレッド権限が permission profile として返る変更、`features.multi_agent` の非推奨化、新しい終端エラーです。
- ペイロードを手で読み取るため、スキーマとメソッド名の検査だけではデコードの正しさを示せません。0.166.0 から 0.169.0 の間に形が変わった要求、応答、通知、サーバー要求のそれぞれについて、スキーマとパーサーの対応表を `doc/app-server-0-169-design.md` に記録し、レビューを受けます。

機能。各群は、既存の要求ヘルパー、通知ディスパッチ、Worker 契約レコード、表示クラスを再利用します。動的な文字列は `SafeMarkdownService`、ログは `ISecretRedactor`、破壊的な操作は `IApprovalPolicyEngine` を通します。各群で、これらの経路を迂回できないことを示すテストを追加します。

| 群 | 内容 |
|---|---|
| モデルプロバイダー切り替え | 0.169 以降で `modelProvider/list` とプロバイダー指定付きの `model/list`、`thread/start`、ゲートウェイ OAuth を使います。`canChangeDefault` が許可する場合、明示操作で `config/value/write` を使い `model_provider` を更新します。既存・再開した会話のプロバイダーを維持し、未設定・ポリシー違反・不一致を案内します。 |
| 承認 UI の強化 | MCP ツール名と、使用可能な読み取り専用・破壊的・冪等・外部アクセスのヒントを表示します。`experimentalApi` の下で `requiredHumanApproval` を宣言し、`humanCommand` では利用者の判断を必須にします。 |
| スレッド管理 | アーカイブと復元、削除・巻き戻しの確認と承認、履歴の再読み込み、実験的な `thread/search` とタイトル検索へのフォールバック、セクションの一覧・絞り込み・同期に対応します。 |
| 診断・状態表示 | MCP の起動失敗と遅延起動状態、`sessionBudgetExceeded`、`tooManyDenials`、0.169 以降の `inferenceHookDenied` を表示します。0.168 以降で `item/completed.contentTokenCount`、0.169 以降でアカウントのセキュリティリマインダーを表示します。承認済み設計では MCP の遅延起動を状態表示の対象とし、履歴のツール出力はインラインで表示します。 |

取り込まないもの: Cloud 接続、音声添付、ターミナル専用機能、Vertex AI と Bedrock のセットアップウィザード、message-board API、`userVerification/*`、アニメーション画像生成。

## 実装フェーズ

1. Phase 0 — `doc/plan.md` と `doc/design.md` を改訂し、ADR を追加し、0.167.2・0.168.0・0.169.0 のスキーマを生成し、比較用に一度だけ生成した 0.167.0 のスキーマを 0.167.2 と比較して、`doc/app-server-0-169-design.md` を書きます。
2. Phase 1 — 全プロジェクトを net10.0 に変更し、net472 プレースホルダーを削除し、Visual Studio SDK パッケージを 18.12 に更新し、.NET 8 向けのバージョン固定を外し、パス・CI・テスト・文書を更新します。パスには `scripts/Test-VsixContents.ps1` の Extension・Worker・Contracts の出力パスを含み、CI にはワークフロー内の 8.0 SDK に関するコメントを含みます。`ci.yml` にある最新 Codex CLI リリースの非ブロッキングのスモークテストは残します。
3. Phase 3 — app-server-contract.json と validator、schema pin、バージョン定数とtierを更新し、古いゲートと0.167.0 stable schemaが不要と証明するprotocol fallbackのみを削除し、schema-to-parser mappingを作りながら必須のprotocol変更に追従し、Fake app-serverとテストを組み直します。最低対応版schemaが定義するfilesystem permissionのread/write形状は維持します。
4. Phase 2 — オブジェクトに対する `lock` を `System.Threading.Lock` に置き換え、`GeneratedRegex`、`params ReadOnlySpan`、extension block、`field` キーワードに移行し、時刻の取得を `TimeProvider` に統一し、WebSocket のキープアライブタイムアウトを使い、ホットパスで frozen コレクションを使います。
5. Phase 4 — 機能 4 群を、群ごとに 1 つのプルリクエストで実装します。

## 検証

- 全フェーズ: Release ビルドが警告ゼロで通り、Core と UI のテストがすべて成功すること。
- Phase 1: `scripts/Test-VsixContents.ps1`、マニフェストの値 `[18.12,)` と `net10.0`。Visual Studio 2026 18.12 でツールウィンドウが開き、Worker が起動し、1 ターンが完了することをスクリーンショットで確認します。
- Phase 2: テストの期待値を変えずに成功すること。ロック書き換え後は並行処理のテストを繰り返し実行します。
- Phase 3: 実 CLI 0.167.2 と 0.169.0 で `scripts/validate-contract-manifest.ps1`、`scripts/verify-contract-surface.ps1`、`scripts/smoke-app-server.ps1` を実行します。CLI 0.166.0 の接続が拒否されることも確認します。対応表にある形の変更それぞれを、Fake app-server または実 CLI に対するテストで確認します。バージョン境界のテストは、0.166.x、0.167.0、0.167.2、0.168.0、0.169.0、プレリリースとビルドメタデータ付きのバージョン、ターゲットより新しいバージョンを対象にします。
- Phase 4: Visual Studio 2026 と実 CLI 0.169.0 で一般向け機能を操作し、ライト・ダークテーマのスクリーンショットを取得します。サニタイズ、秘匿化と承認ポリシーの適用を通常の回帰チェックで確認します。Enterprise 専用の受け入れ確認は免除します。
- 完了時: 作業内容と検証結果を、issue へのリンクとともに `doc/task.md` に記録します。
