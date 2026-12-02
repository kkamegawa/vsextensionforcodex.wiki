# チャットヘッダーに有効なモデルプロバイダーを表示

[English](https://github.com/kkamegawa/vsextensionforcodex/wiki/provider-header-display)

## 概要

現在有効な model provider を Sign out の横に読み取り専用テキストで表示します。新しい会話ではproviderカタログで設定済みの既定値として示されたproviderを表示します。保存済み会話では記録済みのprovider名を使い、カタログ名またはローカライズ済みの不明なprovider名にフォールバックします。

## 追跡

| 種別 | Issue |
|---|---|
| 親 | [Issue #364](https://github.com/kkamegawa/vsextensionforcodex/issues/364) |
| サブ Issue | [Issue #365](https://github.com/kkamegawa/vsextensionforcodex/issues/365) |
| サブ Issue | [Issue #366](https://github.com/kkamegawa/vsextensionforcodex/issues/366) |
| サブ Issue | [Issue #367](https://github.com/kkamegawa/vsextensionforcodex/issues/367) |

## 背景

Issue #350 では、新しい会話が Codex app-server の設定に従うよう、Composer から provider 選択と既定 provider の変更を削除しました。保存済み会話の provider 表示は Composer に残りましたが、新しい会話では provider 名を確認できませんでした。アカウント操作の横にヘッダー表示を設け、有効な provider を確認できるようにします。

## 設計

- Remote UI の DataMember として provider 名および表示状態を追加します。新しい会話ではカタログの設定済み既定値を、保存済み会話では選択中のスレッドを使います。
- 保存済みスレッドのprovider名を優先し、ない場合はカタログから補完します。どちらにもない場合はローカライズ済みの不明なprovider名を表示します。
- providerカタログまたは選択中の会話が変わったときにヘッダーのバインディングを通知し、スレッド由来の名前を安全に表示します。
- Visual Studio のテーマに合わせた読み取り専用ラベルを、折り返し可能なチャットヘッダーの Sign out 横に配置します。長い名前は省略し、ツールチップに全文を表示します。Composer の重複ラベルは削除します。

## 実装フェーズ

1. ViewModel のシリアライズ可能な契約に有効 provider 名と表示状態を追加します。
2. 折り返し可能なチャットヘッダーに読み取り専用 provider ラベルを加えます。
3. 既定値、保存済み会話、不明な provider、owner 変更、バインディングを UI テストで確認し、英語・日本語の設計書と作業記録を更新します。

## 検証

- provider と Remote UI のバインディングに関するテスト、Release UI 全テスト、警告をエラーとして扱う Release ソリューションビルドを実行します。
- Visual Studio Experimental Instance で、通常幅・狭い幅およびライト・ダークテーマの Sign out 横にラベルが表示されることを確認します。
