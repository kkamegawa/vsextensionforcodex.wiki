# パス対応付けと所有者状態の分離 — Issue #152

[English](https://github.com/kkamegawa/vsextensionforcodex/wiki/path-state-isolation)

## 追跡

[Issue #149](https://github.com/kkamegawa/vsextensionforcodex/issues/149) / [Issue #152](https://github.com/kkamegawa/vsextensionforcodex/issues/152) / [PR #162](https://github.com/kkamegawa/vsextensionforcodex/pull/162) / [Issue #153](https://github.com/kkamegawa/vsextensionforcodex/issues/153) / [Issue #155](https://github.com/kkamegawa/vsextensionforcodex/issues/155)

## 目的と範囲

Issue #152 を PR #162 でマージ済みの実装と照合し、残作業を完了します。正本は [Codex App Server 更新とリモート接続](https://github.com/kkamegawa/vsextensionforcodex/wiki/codex-app-server-update-and-remote-connection_ja) の Phase 3 です。リポジトリ内の設計は `doc/path-state-isolation-design_ja.md` と ADR-013 です。

## 現状（2026-10-04）

PR #162 で提供済み:

- `LocalPath`／`ServerPath` の型分離、Windows ドライブ／UNC と POSIX ルートのパス要素単位の対応付け、symlink／junction の物理的包含検証（`LocalPathBoundary`）。
- 作業ディレクトリ、IDE コンテキスト、添付、`localImage`、承認パスで共通のマッパーを使用。対応付けできない添付は `turn/start` 前に拒否。
- リモートスキルのパスはサーバーの不透明な識別子として扱い、ホストのファイルシステムを参照しない。
- 揮発的な所有者パーティション（接続種別、プロファイル、エンドポイント、ルート、資格情報ダイジェスト、Worker インスタンス、所有者世代）、契約 v18 の所有者スタンプ、所有者付き要求、Worker と Extension の両方での古い結果の破棄。
- 所有者の置換で、選択中会話、会話表示、入力欄、添付、スキル、モデル、使用量、承認をクリアする。アカウントの継続を証明できない間はスキルのディスクキャッシュを無効化する。

## スコープの修正

| 元の Issue の項目 | 担当 |
|---|---|
| 変更ファイルリンク、型付きファイル成果物、画像プレビュー、ローカルで開く／表示 | [Issue #155](https://github.com/kkamegawa/vsextensionforcodex/issues/155)（#152 のマッパーと境界を使用） |
| 保存済み添付、復元履歴、保持した下書き | [Issue #153](https://github.com/kkamegawa/vsextensionforcodex/issues/153)（表示と操作は [Issue #155](https://github.com/kkamegawa/vsextensionforcodex/issues/155)、#152 の所有者パーティションを使用） |

これらの機能はまだ存在しないため、#152 はそれらが使う共通サービスだけを提供します。

## #152 の残作業

1. **アカウント変更のライフサイクル。** この所有者が要求したログアウト、またはこの所有者が開始したサインインと `loginId` が一致する `account/login/completed` では、旧所有者を無効化してから新しい所有者へ自動接続します（接続手順のみで再送なし）。それ以外のアカウント通知ではアカウントを再読み込みし、Worker 内部のアカウント指紋（種別、メール、プラン）が変わった場合だけ所有者を無効化します。所有者自身のログアウト中に扱う通知はそのログアウトとして扱います。CLI 0.159.1 はアカウントが変わらなくても起動直後に `account/updated` を送るため、すべての通知を境界にしていた従来の実装では新しい接続がすべて Degraded になっていました。
2. **添付を一部だけ送らない。** 存在しない、読み取れない、保護された添付も、対応付けできない添付と同じく `turn/start` 全体を拒否します。
3. **スレッド一覧の作業ディレクトリ。** サーバーパスをそのまま表示せず、対応付けたローカルパスか固定のリモートディレクトリ表示にします。
4. **使用量通知のフィルター。** 承認監査と同じく、退役した所有者の rate limit 通知を Worker で破棄します。
5. **テスト。** 作業ディレクトリ、権限プロファイルの作業ディレクトリ、`localImage`、IDE コンテキスト、承認時の対応付け不能パス、読み取れない添付、スレッドの作業ディレクトリの remote モード結合テスト、junction の自動テスト、アカウント変更のライフサイクルのテスト。
6. **受け入れ。** サインイン／サインアウト後の再接続、リモートプロファイルの切り替え、選択状態のクリア、添付の拒否、リモートスキルの選択を Experimental Instance のスクリーンショットで確認します。

## Preview

リモートモードは [Issue #153](https://github.com/kkamegawa/vsextensionforcodex/issues/153) が完了し、上流の WebSocket 転送が実験的でなくなるまで Preview を維持します。

## 検証

警告ゼロの Debug／Release ビルド、Release の Core／UI 全テスト、固定 CLI 0.159.1 のスキーマキャッシュとスモーク確認、`git diff --check`、上記の Experimental Instance スクリーンショット。実行できない確認は明示的に未完了として残します。
