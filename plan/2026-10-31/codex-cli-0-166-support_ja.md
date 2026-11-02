# Codex App Server 0.166.0 対応と Stable・Experimental 機能の段階的追加

[English](https://github.com/kkamegawa/vsextensionforcodex/wiki/codex-cli-0-166-support)

## 概要

Visual Studio拡張機能をCodex App Server 0.166.0で検証し、0.165と0.166の機能のうちVisual Studioで役立つものを追加します。最低対応バージョンは0.161.0のままです。作業はそれぞれ単独で提供できる段階に分け、互換対応が機能追加を待つことはありません。

## 追跡

| 種別 | Issue |
|---|---|
| 親 | [Issue #240](https://github.com/kkamegawa/vsextensionforcodex/issues/240) |
| Sub-issue | [Issue #241 — 0.166.0の契約と互換対応](https://github.com/kkamegawa/vsextensionforcodex/issues/241) |
| Sub-issue | [Issue #242 — 別会話レビューとStable機能](https://github.com/kkamegawa/vsextensionforcodex/issues/242) |
| Sub-issue | [Issue #243 — Experimentalの関連分岐、記憶参照、ワークスペース切替](https://github.com/kkamegawa/vsextensionforcodex/issues/243) |
| Sub-issue | [Issue #244 — エンドツーエンド検証と証跡](https://github.com/kkamegawa/vsextensionforcodex/issues/244) |

## 背景

[0.164.0](https://github.com/openai/codex/releases/tag/rust-v0.164.0)、[0.165.0](https://github.com/openai/codex/releases/tag/rust-v0.165.0)、[0.166.0](https://github.com/openai/codex/releases/tag/rust-v0.166.0)は1週間のうちにリリースされました。拡張機能に関わる変更は次のとおりです。

- `detached` レビュー配信が削除されました。製品のUIでは使っていないため、互換対応は未使用コードの削除だけで済み、別会話レビューは新機能になります。
- スレッドのアンロード既定が60秒に短縮され、購読者のない会話は早く `thread/closed` を受けます。
- プロバイダーの拒否は、構造化されたJSON-RPCエラーの `data` で返ります。`thread/read` は使える一方で、`thread/resume` は拒否されることがあります。
- `accountSession/switch` は読み込み済みの会話を止めます。`account/updated` にワークスペースの識別情報はありません。
- 既存の `GetFeatureTier` は検証対象バージョンと比較するため、検証対象を上げるだけでは0.164と0.165の接続が0.163階層に下がります。

## 設計

設計は `doc/app-server-0-166-design_ja.md`、判断はADR-020と2026-10-31のADR-011追補にあります。

対応バージョン:

| 役割 | バージョン |
|---|---|
| 最低対応(ローカル、リモート) | 0.161.0 |
| 検証対象、推奨 | 0.166.0 |
| 回帰 | 0.165.0、0.164.0、0.163.0、0.162.1、0.161.0 |

主な判断:

- **階層:** 0.165と0.166の階層を追加し、各階層は自身の導入版と比較します。Experimental機能には交渉済みcapabilityも必須とします。
- **レビュー:** `/review --new-thread` は、すべての対応版で `thread/start` と `inline` の `review/start` を1つのWorker操作として実行します。権限は広げず、レビューが開始するまで元の会話を選択したままにします。
- **レビューの権限と履歴:** stable surfaceでは `sandbox` を送り、名前付きプロファイルはexperimentalを交渉済みの場合のみ `permissions` として送ります。サーバーがレビュー会話に名前を付けないため、履歴にはプレビューを表示します。
- **ネットワーク診断:** `/doctor` で確認を開始し、リモート接続ではサーバー上で実行する手順を表示します。
- **関連分岐:** 導入版を0.166とし、子の取得元は `attachedToThreadId` のみとします。
- **worktree範囲:** ローカル接続のみとし、上流の `repository_cwd_filter` に合わせます。
- **アカウント指紋:** ワークスペースIDを加え、同じメールとプランでの切替でも所有者境界を更新します。
- **会話テキスト:** 読み取り専用エディタータブに固定スナップショットを表示し、所有者分離の保存先に置き、閉じたときに削除します。
- **会話検索:** Search conversation ボタンでウィンドウ内検索を開き、キーボードで一致する会話内容へ移動できます。会話・生成された Plan 本文はツールウィンドウ内で直接文字を選択・コピーできます。
- **契約:** Worker契約v27とマニフェストschema v4で、完全なWindowsパッケージを固定します。補助実行ファイルは `codex-package.json` を正とします。

採用しないもの: 認証ウィザード、`account/gcp/setup`、`turn/moderationMetadata` の書き換え候補、メモリv2の既定とインポート、TUI固有の操作。

## 実装段階

1. **互換対応([#241](https://github.com/kkamegawa/vsextensionforcodex/issues/241)):** マニフェストv4、完全パッケージ、6版のスキーマ差分、階層、Worker v27、`Detached` 廃止、項目時刻、構造化プロバイダーエラー、プロバイダー拒否時の読み取り専用表示、アンロード回帰。
2. **Stable機能([#242](https://github.com/kkamegawa/vsextensionforcodex/issues/242)):** 別会話レビュー、履歴範囲、質問Markdown、会話テキスト、USD利用額、ネットワーク診断。
3. **Experimental機能([#243](https://github.com/kkamegawa/vsextensionforcodex/issues/243)):** 関連分岐、記憶参照、ワークスペース切替。
4. **統合と記録([#244](https://github.com/kkamegawa/vsextensionforcodex/issues/244)):** 段階ごとの実機・UI受入、VSIX検査、実装記録と作業記録。

## 検証

- 契約スクリプトで、全6版のstableとexperimentalのsurfaceを検証します。
- Core、UI、FakeのテストとDebug、Releaseのビルドを警告ゼロで完了し、VSIX検査に合格します。
- 0.165、0.166、既存版へ実CLIで接続します。
- 実際のExperimental Instanceで、Light、Dark、High Contrast、日本語、狭い幅、キーボード操作、Narratorを確認し、スクリーンショットと判定を記録します。

次の動作は、示した段階で実CLIにより確認します。設計と異なる場合は、実装を続ける前に設計を更新します。

| 段階 | 確認事項 |
|---|---|
| 1 | 0.162.1、0.163.0、0.165.0に完全パッケージがあるか |
| 2 | 別会話レビューが履歴一覧でどう表示されるか(タイトルを含む) |
| 2 | `review_model` が引き継いだモデルより優先されるか |
| 2 | 0.161.0の新しい空の会話で `review/start` が動作するか |
| 3 | `thread/list.attachedToThreadId` と `sourceKinds` を併用できるか |

段階1または段階2で未実施の確認が残っている場合は完了としません。SSO必須のワークスペース、同じメールとプランの複数ワークスペース、ネイティブUSDを返すプラン、Vertex AIまたはBedrockのみの環境は、Fakeテストに合格し、リリース記録に未検証と明記すれば完了とします。
