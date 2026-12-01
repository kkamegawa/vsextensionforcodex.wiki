# 新しい会話では config.toml の provider を既定として使う

[English](https://github.com/kkamegawa/vsextensionforcodex/wiki/config-default-provider)

## 概要

Visual Studio 拡張で新しい会話を始めるとき、Codex app-server の有効な設定を provider の基準にします。Composer にはモデルピッカーを残し、provider の上書き選択と既定 provider の変更操作を表示しません。既存の会話は保存済みの provider を引き続き使います。

## 追跡

| 種別 | Issue |
|---|---|
| 親 | [Issue #350](https://github.com/kkamegawa/vsextensionforcodex/issues/350) |
| サブ Issue | [Issue #351](https://github.com/kkamegawa/vsextensionforcodex/issues/351) |
| サブ Issue | [Issue #352](https://github.com/kkamegawa/vsextensionforcodex/issues/352) |
| サブ Issue | [Issue #353](https://github.com/kkamegawa/vsextensionforcodex/issues/353) |

## 背景

現在の Composer では、新しい会話ごとに provider を選択でき、設定済みの既定 provider も変更できます。provider の切り替えは一部の利用者には便利ですが、多くの会話では Codex に設定済みの provider を使います。頻度の低い操作が Composer に常時表示され、入力領域を圧迫しています。

## 設計

- Composer から provider 選択欄と既定 provider の変更操作を削除します。モデルピッカーとその他のターン設定は残します。
- 新しい会話では `model/list` と `thread/start` に `modelProvider` を指定せず、app-server が Codex の有効な設定から provider を決めます。
- 保存済みの会話は記録済み provider に紐付けます。既存会話の読み取り専用 provider 表示、モデル一覧、Gateway 認証、provider エラー案内は維持します。
- Visual Studio 独自の provider 設定やファイル監視は追加しません。外部で `config.toml` を変更した場合の反映時期を確認し、必要な app-server 再接続または再起動を記録します。

## 実装フェーズ

1. 0.169 と 0.171 の provider 設計書を英語・日本語の両方で更新し、設定の既定値に従う仕様を記述します。（#351）
2. Composer の provider 操作を削除し、新規会話のモデル一覧と開始要求を app-server の既定値に従わせます。保存済み会話の provider 動作を維持し、関連する UI・ViewModel テストを更新します。（#352）
3. ビルドと関連テストを実施し、Visual Studio 18.13 の Experimental Instance で確認します。設定反映の結果とスクリーンショットを `doc/task.md` に記録します。（#353）

## 検証

- 新規会話の `model/list` と `thread/start` に provider の上書きが含まれないことをテストします。
- 保存済み会話が記録済み provider を維持し、表示することをテストします。
- Release ソリューションを警告なしでビルドし、関連テストを通します。
- Visual Studio 18.13 のスクリーンショットで provider 操作がなく、モデルピッカーが残ることを確認します。
- 有効な provider と `config.toml` の反映条件を `doc/task.md` に記録します。