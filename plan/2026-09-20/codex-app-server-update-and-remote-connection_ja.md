# Codex App Server 更新とリモート接続

[English](https://github.com/kkamegawa/vsextensionforcodex/wiki/Codex-App-Server-Update-and-Remote-Connection)

## 概要

ローカル stdio を既定のまま維持しながら、Visual Studio 拡張機能の Codex App Server 連携を更新する。起動済みサーバーへの明示的な安全な WebSocket 接続、再接続と履歴復元、サーバー要求の厳密な振り分け、質問・承認・MCP 対話、日常利用に必要な app-server 機能を追加する。

## トラッキング

| 種別 | Issue |
|---|---|
| 親 | [Issue #149](https://github.com/kkamegawa/vsextensionforcodex/issues/149) |
| Phase 1 | [Issue #150](https://github.com/kkamegawa/vsextensionforcodex/issues/150) |
| Phase 2 | [Issue #151](https://github.com/kkamegawa/vsextensionforcodex/issues/151) |
| Phase 3 | [Issue #152](https://github.com/kkamegawa/vsextensionforcodex/issues/152) |
| Phase 4 | [Issue #153](https://github.com/kkamegawa/vsextensionforcodex/issues/153) |
| Phase 5 | [Issue #154](https://github.com/kkamegawa/vsextensionforcodex/issues/154) |
| Phase 6 | [Issue #155](https://github.com/kkamegawa/vsextensionforcodex/issues/155) |
| Phase 7 | [Issue #156](https://github.com/kkamegawa/vsextensionforcodex/issues/156) |

## 背景

現在のクライアントはすでに `codex app-server` を利用しているが、ローカル stdio を前提とし、転送切断後の復旧が不完全で、未知のサーバー要求を汎用承認経路へ流す可能性がある。現在の App Server には質問、権限、MCP、履歴、モデル、shell の拡張 API があるため、明示的な契約と信頼境界が必要になる。

## 設計

- ローカル stdio と子プロセス所有を既定として維持する。
- 外部管理サーバーへ接続する明示的な認証付き `wss` を追加し、平文 `ws` は loopback に限定する。証明書検証を無効化しない。
- ローカル側とサーバー側のルートを別に表し、パス要素単位で対応付ける。ファイル同期は行わない。
- キャッシュとセッション状態を接続先、アカウント、作業ルート単位で分離する。
- 接続世代と thread・turn・item ID を追跡し、古い通知が完了済み処理を復活させないようにする。
- 未知のサーバー要求は承認として扱わず拒否する。質問、権限の部分許可、MCP のフォーム／URL 要求を別の対話型として扱う。

## 実装フェーズ

1. CLI 0.154.0 の契約基準、スキーマメタデータ、capability probe、要求振り分け、turn 状態を更新する。
2. 安全な WebSocket 転送、認証、health の区別、制限付き再接続を追加する。
3. ローカル／サーバールート対応付けと接続単位の状態分離を追加する。
4. メモリ内下書きを保持し、再接続と thread 履歴のページ取得を行う。配送が不明な変更操作は再送しない。
5. 非同期質問、範囲付き権限、MCP フォーム、ブラウザー認証を追加する。
6. plan・status・成果物表示、モデル能力、timeout 付き明示 shell 実行、ローカル Windows sandbox 初期設定状態を追加する。
7. 契約、競合、転送、パス、対話、UI アクセシビリティ、ビルド、VSIX、Experimental Instance を検証する。

## 検証

固定した CLI の標準／実験スキーマを照合し、通知と応答の競合、古い接続世代、認証付きローカル／リモート転送、Windows／POSIX ルート境界、対応不能な添付、対話ダイアログの秘密情報保護を検証する。Core/UI テスト、警告ゼロ Release ビルド、VSIX 検査、Light・Dark・High Contrast の表示確認も行う。

## 別計画

daemon と worktree のライフサイクル、会話の pin/archive/rename、音声・Realtime、dynamic tools、ExternalMessage、plugin/agent 設定取り込み、attestation は製品要件と信頼境界を定めた後の別計画とする。
