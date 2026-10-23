# Codex App Server 0.163.0 対応、既読状態、MXC 使用禁止

[English](https://github.com/kkamegawa/vsextensionforcodex/wiki/codex-cli-0-163-support)

## 概要

Visual Studio 拡張機能を Codex App Server 0.163.0 に対応させ、0.162.1 と 0.159.1 を独立した回帰基準として維持します。実験的 API に限定した明示的な会話の既読状態操作、失敗に強い履歴取得、JSON-RPC 競合情報の保持、正確なローカル MXC 使用禁止設定を追加します。

## 追跡

| 種別 | Issue |
|---|---|
| 親 | [Issue #217](https://github.com/kkamegawa/vsextensionforcodex/issues/217) |
| 子 Issue | [Issue #218 — 契約一覧と複数回帰基準のスキーマ検証](https://github.com/kkamegawa/vsextensionforcodex/issues/218) |
| 子 Issue | [Issue #219 — JSON-RPC error.data の上限付き保持](https://github.com/kkamegawa/vsextensionforcodex/issues/219) |
| 子 Issue | [Issue #220 — 実験的な会話既読状態の同期](https://github.com/kkamegawa/vsextensionforcodex/issues/220) |
| 子 Issue | [Issue #221 — 既読 UI と安全な履歴取得](https://github.com/kkamegawa/vsextensionforcodex/issues/221) |
| 子 Issue | [Issue #222 — MXC 診断とローカル使用禁止](https://github.com/kkamegawa/vsextensionforcodex/issues/222) |
| 子 Issue | [Issue #223 — 統合検証と日英ドキュメント](https://github.com/kkamegawa/vsextensionforcodex/issues/223) |

## 背景

0.163.0 では実験的な既読状態フィールドと操作が追加されます。接続で実験的 API を有効にしない限り利用できず、既定値は無効のままです。表示中・対話中の会話も、新しい応答が完了したら未読にします。既読状態を変更できるのはユーザーが明示操作した場合だけです。

前回の計画レビューでは Protocol と互換性にも不足が見つかりました。更新が競合すると JSON-RPC の error.data に最新の既読状態が含まれるため、Protocol 層は上限を設けてそのデータを両 transport で保持する必要があります。また allowedWindowsSandboxImplementations は legacy sandbox backend を示す一覧であり、MXC の許可可否は判定できません。使用禁止を追加する前に、この誤った推測を取り除きます。

## 設計

契約マニフェストを schema version 2 にし、対象版、2つの回帰版、各版のリリースアセットとハッシュ、stable と experimental の完全な利用メソッド集合、回帰版ごとの差分を記録します。0.162.1 と 0.163.0 の stable／experimental スキーマは各公式アセットから生成します。既存の 0.159.1 基準は維持し、版メタデータのないルート直下のスキーマを特定の版と見なして移動しません。キャッシュメタデータと検証証跡の形式版は、契約マニフェスト版とは独立して管理します。

Protocol 例外に Exception.Data とは別の、省略可能な ErrorData を追加します。JSON 値を複製して最大16 KiBまで保持し、stdio と WebSocket の応答処理で渡します。生の error.data はログに記録せず、UI や Worker 契約にも渡しません。Worker は code が -32600 かつ reason が readStateConflict の場合だけ競合と判定します。埋め込み状態を検証し、欠落または不正なら thread/read で再取得します。

Worker 契約 v25 に既読状態、owner-scoped な更新要求と結果、世代付き通知を追加します。UI は次の5状態を区別します。

| 状態 | UI の扱い |
|---|---|
| 既読 | 未読マーカーを表示せず、明示的な未読化操作を利用できます。 |
| 未読 | 未読マーカーを表示し、明示的な既読化操作を利用できます。 |
| 対象外 | 有効な一覧マップにない行にはマーカーも操作も表示しません。 |
| 利用不可 | マーカーを表示せず、接続または状態が機能に対応しないことを説明します。 |
| 不正値 | マーカーを表示せず、その行の操作を無効にします。選択時には状態の説明を表示します。 |

開始・再開・fork の後に既読状態を取得します。履歴を開いた時と明示更新時には thread/list で状態を取得します。全会話をポーリングしたり購読したりしません。更新要求にはユーザーに表示していた revision を送り、revision を不透明値として扱い、同じ会話への更新を直列化して自動再送しません。競合時は最新状態を取得し直して、ユーザーに再操作を案内します。owner、接続、要求、選択の世代を照合し、A→B→A の選択切替でも古い結果を破棄します。応答と通知が競合した場合は revision を大小比較せず再取得します。

履歴行は Remote UI 対応の変更通知を持つ ViewModel にします。行を更新・置換してもスレッド ID で選択を維持し、既読状態だけの変更では会話履歴を再読み込みしません。完全な一覧取得に成功した場合だけ既存の一覧を置き換えます。追加ページでは現在 owner と応答 owner の両方を検証し、重複要求を抑止し、スレッド ID で重複を除去します。失敗時は現在の一覧、選択、カーソルを維持します。同じ owner で完全な一覧取得が成功した場合だけ、一覧から消えたスレッドの作業をキャンセルします。

MXC 使用禁止はローカル専用設定とし、CLI 起動時に -c windows.allow_mxc=false を渡します。既存の initialize userAgent 解析で initialized 送信前に CLI 版を確認し、別の --version プロセスは起動しません。使用禁止が選択され、ローカル CLI が 0.163.0 未満または版不明なら Ready 前に接続を終了します。config/read.windows.allow_mxc は省略可能な診断値で、欠落は不明として扱います。windows.require_mxc や個別コマンドが使った sandbox backend を推測しません。明示的な MXC 指定との矛盾は、CLI のサニタイズ済みエラーで説明します。

上流契約は[会話既読状態の仕様](https://github.com/openai/codex/blob/rust-v0.163.0/codex-rs/app-server/README.md#thread-read-state-experimental)と[Windows sandbox の仕様](https://github.com/openai/codex/blob/rust-v0.163.0/codex-rs/app-server/README.md)に記載されています。

## 実装フェーズ

1. 版別の契約マニフェスト、スキーマ資産、キャッシュツール、複数回帰版の検証を更新します。0.162.1 と 0.159.1 の差分を個別に維持します。
2. 両 transport で上限付き JSON-RPC error.data を保持し、競合だけを厳密に識別します。
3. Worker 契約と既読状態同期を更新し、owner と世代の検証を追加します。
4. 変更通知を持つ履歴行、明示的な既読／未読操作、失敗に強い一覧更新とページングを追加します。
5. MXC 診断を是正し、ローカル使用禁止を追加して initialize の版確認後・Ready 前に判定します。
6. 統合検証と Experimental Instance の UI 確認を行い、英語・日本語の設計、計画、実装、作業記録を仕上げます。

## 検証

- 0.159.1、0.162.1、0.163.0 の stable／experimental 契約について、生成、キャッシュ、比較、利用メソッド検証を行います。各回帰基準との差分と証跡を個別に識別します。
- stdio と WebSocket の両方で Protocol の error.data を検証し、汎用 -32600、不正 payload、16 KiB 超過を確認します。
- 5状態、experimental API 無効、旧サーバー、競合、不正値、応答／通知競合、owner 変更、A→B→A、表示中会話が応答後に未読になる動作を検証します。
- 一覧取得の失敗時に既存の行・選択・カーソルが残ること、古い owner の応答を破棄すること、不完全な一覧で作業をキャンセルしないことを確認します。
- MXC 使用禁止と明示指定、版や診断値が不明な場合、mxc を含まない legacy allow-list を検証します。
- Core、UI、Fake 試験、Debug と Release のビルドを警告ゼロで通します。steer と turn 完了の競合、cold resume 後の権限復元も確認します。
- MCP の解決は既存の serverRequest/resolved 経路で試験します。新しい core abandonment event が App Server クライアントへ届くことは要求せず、実機通知の制約を記録し、既存の timeout と切断時の回収を維持します。
- Experimental Instance の複数テーマと狭い幅のスクリーンショットを確認し、キーボードと読み上げの操作性を確認します。