# Visual Studio SDK 18.12 の設定と検索

[English](https://github.com/kkamegawa/vsextensionforcodex/wiki/vs-sdk-18-12-settings-search)

## 概要

会話履歴とトランスクリプトの検索に、Visual Studio 18.12 の SearchBox 共通コントロールを採用します。Experimental API とローカル Windows サンドボックスの設定は、承認済みのユーザー／プロファイル単位のスコープ条件を満たす場合に限り Unified Settings へ移行します。この拡張機能の対象は Visual Studio 2026 と .NET 10 のため、複数ペイロード対応は対象外です。

## 追跡

| 種別 | Issue |
|---|---|
| 親 | [Issue #369](https://github.com/kkamegawa/vsextensionforcodex/issues/369) |
| 子Issue | [Issue #370](https://github.com/kkamegawa/vsextensionforcodex/issues/370) |
| 子Issue | [Issue #371](https://github.com/kkamegawa/vsextensionforcodex/issues/371) |
| 子Issue | [Issue #372](https://github.com/kkamegawa/vsextensionforcodex/issues/372) |

## 背景

Visual Studio 18.12 では Unified Settings と共通コントロールが SDK から利用可能になりました。互換性モデルの告知には SDK ごとの複数 VSIX ペイロードも記載されていますが、この拡張機能のサポート対象には該当しません。

Visual Studio の設定はユーザー単位またはソリューション単位にできます。VisualStudio.Extensibility の設定 API は保存されたスコープのうち最も関連性の高い有効値を読み取り、安定版 API にはユーザー単位の書き込みを強制したり、スコープを識別したりする手段がありません。承認済み設計では Experimental API とローカルサンドボックスの設定をユーザー／プロファイル単位に保つ必要があります。そのため、SDK が必要なスコープを保証または確実に識別できるまで、既存のツールウィンドウ内コントロールと JSON 保存を維持します。重複する Unified Settings 項目は追加しません。

## 設計

### 履歴とトランスクリプトの検索

既存の検索欄を Visual Studio Shell.Styles の SearchBox に置き換えます。Searching と Cleared イベントを Remote UI のコマンドバインディング経由で処理し、現在のクエリをコマンドパラメーターとして渡します。これにより、遅延する双方向プロパティ同期にコマンド実行が依存しません。

会話の検索語をコントロールに保持しないよう、最近の検索項目を無効にします。検索結果、キャンセル、クリア、履歴ページング、トランスクリプトの移動動作は維持します。検索実行、クリア、トランスクリプト検索の終了、ラベル、状態通知を含むキーボード操作とアクセシビリティも維持します。

### 拡張機能の設定

Experimental API のチェックボックスとローカル Windows サンドボックスの選択欄は、現在の ExtensionSettings JSON 保存を維持します。ソリューション単位の上書きが可能で、安定版設定 API にユーザー単位のスコープ指定や識別機能がないため、Unified Settings には移行しません。承認済みのスコープ契約を保てる API が利用でき、2つのソリューションで受け入れ確認を通過した場合に移行を再検討します。

### 互換性の範囲

複数 SDK ターゲット、VS 2022 ペイロード、.NET 8 ターゲット、Marketplace の複数ペイロード公開は追加しません。Visual Studio 2026 と .NET 10 の既存サポート範囲を維持します。

## 実装フェーズ

1. Unified Settings のスコープ条件を確認して記録し、条件を満たさない場合は既存の設定保存を維持します。（Issue #370）
2. 履歴とトランスクリプトの検索欄を SearchBox に置き換え、現在の検索動作を維持します。（Issue #371）
3. 回帰テストを追加し、判断を記録してサポート対象 Visual Studio での受け入れ確認を行います。（Issue #372）

## 検証

- SearchBox の18.12公開プロパティと Searching／Cleared イベントを確認し、Remote UI コマンドバインディングを検証します。
- UI 回帰テストと、警告をエラーとして扱う Release ビルドおよびテストスイートを実行します。
- Visual Studio Experimental Instance でフォーカス、キーボード操作、アクセシビリティ、狭い幅での表示を確認します。
- Visual Studio 18.12 で必要なUI受け入れ確認を実行します。より新しいSDKマイナーバージョンでの結果は18.12の受け入れ条件を満たしません。


## 参考資料

- [Visual Studio 拡張機能の互換性モデルに関する告知](https://devblogs.microsoft.com/visualstudio/a-new-compatibility-model-for-visual-studio-extensions/)
- [Visual Studio 2026 18.12 の共通コントロール](https://learn.microsoft.com/en-us/visualstudio/extensibility/visualstudio-extensibility/advanced/common-controls?view=visualstudio)
- [VisualStudio.Extensibility の設定とオプション](https://learn.microsoft.com/en-us/visualstudio/extensibility/visualstudio-extensibility/recipes/settings?view=visualstudio)
- [Visual Studio のユーザー単位・ソリューション単位の設定](https://learn.microsoft.com/en-us/visualstudio/ide/visual-studio-settings?view=visualstudio)
- [Remote UI](https://learn.microsoft.com/en-us/visualstudio/extensibility/visualstudio-extensibility/how-it-works/remote-ui?view=visualstudio)
