# 会話履歴と承認状態のスレッド別復元

[English](https://github.com/kkamegawa/vsextensionforcodex/wiki/thread-history-and-approval-state)

## 概要

履歴に架空のエラーを表示せず、承認モードの選択を所有する会話ごとに復元します。

## 追跡

| 種別 | Issue |
|---|---|
| 親 | [#419](https://github.com/kkamegawa/vsextensionforcodex/issues/419) |
| 履歴 | [#420](https://github.com/kkamegawa/vsextensionforcodex/issues/420) |
| 承認設計 | [#421](https://github.com/kkamegawa/vsextensionforcodex/issues/421) |
| 承認実装 | [#422](https://github.com/kkamegawa/vsextensionforcodex/issues/422) |

### PR スタック

| 順序 | 層 | ブランチ | ベース | 関連 Issue | 依存 |
|---:|---|---|---|---|---|
| 1 | 履歴の実装とテスト | codex/420-history-turn-errors | codex/417-status-composer | [#420](https://github.com/kkamegawa/vsextensionforcodex/issues/420) | PR #418 |
| 2 | 承認設計 | codex/421-thread-approval-design | codex/420-history-turn-errors | [#421](https://github.com/kkamegawa/vsextensionforcodex/issues/421) | 第1層 |
| 3 | 承認の実装とテスト | codex/422-thread-approval-selection | codex/421-thread-approval-design | [#422](https://github.com/kkamegawa/vsextensionforcodex/issues/422) | 第2層 |

## 背景

成功したターンの履歴復元時に未知のエラー行が生成されます。承認モードも全体で一つの選択を共有するため、会話の切り替えで表示と次ターンの権限が変わります。

## 設計

失敗したターンか実際のエラーオブジェクトがあるターンにエラー文を生成します。エラーを伴わない中断は中断状態を表示し、エラー行を追加しません。秘匿化と長さ制限、未知の失敗時の代替文言を維持します。

既存の承認設定は新規会話の既定値として保持します。記録のない既存スレッドは既定値から開始し、サーバーが報告した実効権限は別に表示します。明示的な選択は確認済みのアカウント識別、接続先、正規化したワークスペースで区切ってスレッドごとに保存します。既存の非秘密の所有者識別と接続識別を使用します。資格情報の生値やプロセス固有の識別値は永続キーに使いません。Windows のパスは大文字小文字と区切りを正規化し、シンボリックリンクは解決しません。所有者を識別できない場合は現所有者のセッション内だけで保持し、所有者が変われば破棄します。切り替え後の古い読込や確認は適用しません。

表示と送信には同じスレッドの選択を使用します。保存済みの Full access の復元時は再確認します。Custom へ戻す際に既存の上書きを解除できない場合は、確認後に新しいスレッドを作ります。作成成功後に限り新しいスレッドへ Custom を適用します。他のスレッドやインスタンスを上書きせず、各選択を原子的に保存します。アーカイブ時は記録を保持し、永久削除が確認されたときに削除します。時刻による自動削除は行いません。各記録のサイズを制限し、破損した記録や将来の版の記録は適用せず上書きもしません。

## 実装段階

1. 履歴の投影を修正し、Core 回帰テストを追加します。
2. 承認の設計と所有者の規則を更新します。
3. スレッド別の選択、永続化、安全な切り替えを実装し、UI と保存のテストを追加します。

## 検証

Release ビルドと Core/UI テストを実行します。成功・進行中・失敗・中断の履歴、双方向の切り替え、送信権限、再接続と再起動、所有者・接続先の変更、アーカイブと削除、パス正規化、破損・将来版の記録、複数インスタンス、古い確認、新規作成失敗、Full access の確認を検証します。Visual Studio で会話を切り替え、過去ターンへ戻って表示と権限を確認します。