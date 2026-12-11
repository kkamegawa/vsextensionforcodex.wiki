# Codex CLI 0.175.0 対応計画

[English](https://github.com/kkamegawa/vsextensionforcodex/wiki/codex-cli-0-175-support)

## 概要

Visual Studio 拡張機能の Codex app-server 対象を安定版 0.175.0 に更新し、既存の画面に適合するリリース機能として、プロバイダー別の利用状況、worktree 全体の変更確認、管理対象ローカル実行ポリシーの診断を追加します。この計画は #357 と PR #383 で進行中の 0.174 実装を基盤とします。

## 追跡

| 種別 | Issue |
|---|---|
| 親 | [Issue #384](https://github.com/kkamegawa/vsextensionforcodex/issues/384) |
| サブ Issue | [Issue #385](https://github.com/kkamegawa/vsextensionforcodex/issues/385) |
| サブ Issue | [Issue #386](https://github.com/kkamegawa/vsextensionforcodex/issues/386) |
| サブ Issue | [Issue #387](https://github.com/kkamegawa/vsextensionforcodex/issues/387) |
| サブ Issue | [Issue #388](https://github.com/kkamegawa/vsextensionforcodex/issues/388) |
| サブ Issue | [Issue #389](https://github.com/kkamegawa/vsextensionforcodex/issues/389) |

## 背景

Codex CLI 0.175.0 では、カスタムプロバイダーのレート制限表示、`account/rateLimits/read` によるスレッド別の Gateway 使用額、サブディレクトリからの worktree 全体の `/diff`、管理対象の `requirements.allowLocal` ポリシーが追加されました。また、一般的な CLI 設定に対する `-c` は非推奨になりましたが、`app-server` コマンドでは新しいレガシーキー検査がスキップされます。拡張機能にはプロバイダー対応の利用状況表示と worktree のパス検出がすでにあるため、既存の UI と Worker の境界を使って追加できます。[0.175.0 リリースノート](https://github.com/openai/codex/releases/tag/rust-v0.175.0)、[カスタムプロバイダーのレート制限更新](https://github.com/openai/codex/pull/65091)、[Gateway 利用状況 API](https://github.com/openai/codex/pull/65193)、[管理対象 `allowLocal` の変更](https://github.com/openai/codex/pull/65353)を参照してください。

Issue #357 と Draft PR #383 は 0.174 の基盤であり、それぞれの統合受け入れを引き続き担当します。新しい実装はこのコードに積み重ね、基盤の準備後に統合します。Bedrock とエンタープライズの実環境は利用できないため、実装を受け入れ、実環境評価は免除・未検証として記録します。

## 設計

### バージョン契約

推奨対象を安定版 0.175.0 とし、最低要件は 0.171.0 に維持します。必要な app-server 操作との非互換が実証されない限り、安定版 0.170.x も引き続き許容します。0.171.0、0.172.0、0.173.0、0.174.0 を回帰確認対象として固定し、0.170.0 は個別に確認します。Stable／Experimental スキーマ、パッケージ情報とハッシュ、CI、日英のセットアップ案内を更新します。起動引数を変更する前に、既存の `-c` 上書きが 0.175 の `app-server` コマンドで使えることを確認します。

### プロバイダー別の利用状況

可能な場合はアクティブな会話の `threadId` を `account/rateLimits/read` に渡し、app-server がそのスレッドのプロバイダーを対象に利用状況を読み取るようにします。既存の Usage ポップアップに、カスタムプロバイダーのレート期間、月次使用額、任意の上限、リセット時刻、`usd` または `credit` の単位を表示します。表示まで正確な小数値を保持します。部分スナップショットはプロバイダーと limit ID ごとにマージし、省略された期間情報と、期間が一致して有効なリセット時刻を保持します。プロバイダーまたはスレッドの切り替え時にキャッシュ値を消去します。プロバイダーが `usageUnavailable` を返すか読み取りに失敗した場合は、そのプロバイダーの状態として表示し、ChatGPT の利用状況で代替しません。プロバイダーの認証情報と設定済み利用状況エンドポイントは app-server に保持し、拡張機能からプロバイダー URL を直接呼び出しません。

### 管理対象ローカル実行ポリシー

`configRequirements/read` から有効な `requirements.allowLocal` を読み、既存の実行診断に表示します。管理要件がない場合、または古いサーバーがフィールドを省略する場合は、フィールド省略を許可として扱います。読み取り失敗や不正値の場合は不明と表示します。`false` は情報表示のみとし、実行をブロックまたは変更しません。生の設定情報や未加工のエラーは表示しません。エンタープライズ実環境での評価は免除し、未検証として記録します。

### Worktree の変更

Chat ツールウィンドウのツールバーに「Worktree changes」コマンドを追加します。会話の作業ディレクトリがネストした場所でも、現在の Git worktree 全体の staged、unstaged、untracked の変更を表示します。ファイルを変更区分ごとにまとめ、選択したファイルの差分を表示します。アクティブなセッションの作業ディレクトリを所有するホスト上で、上限時間を設けた読み取り専用 Git 操作を実行します。Windows と POSIX のパス意味を維持し、リモートパスをローカルパスとして解釈しません。所有ホストまたは Git データを取得できない場合は推測せず、その状態を表示します。この画面から変更を stage、破棄、適用する操作は提供しません。

### Worker 契約と安全性

レート制限 Worker リクエストに `ThreadId` を追加し、月次使用額と利用状態の型を定義します。相対ファイルパス、変更区分、差分テキスト、明示的な空・取得不可状態を返す owner-scoped worktree 変更要求／結果を追加します。管理対象実行診断の結果に有効なローカルポリシー値を追加します。呼び出しは owner-scoped かつキャンセル可能にします。app-server の出力は信頼できない入力として扱い、プロバイダー情報とログを秘匿化し、URL、認証情報、リモートの絶対パス、生のサービスエラーをログに出しません。

## 実装フェーズ

1. [app-server 契約と配布を更新する (#385)](https://github.com/kkamegawa/vsextensionforcodex/issues/385): 0.170.x の合意済み互換ポリシーを保ち、対象とパッケージ検証を 0.175.0 に進めます。
2. [プロバイダー別のレート制限と使用額を表示する (#386)](https://github.com/kkamegawa/vsextensionforcodex/issues/386): スレッド別読み取り、表示、部分更新処理、回帰テストを追加します。
3. [管理対象ローカル実行ポリシーを表示する (#387)](https://github.com/kkamegawa/vsextensionforcodex/issues/387): `requirements.allowLocal` を強制せずに解析・表示します。
4. [worktree 全体の変更を表示する (#388)](https://github.com/kkamegawa/vsextensionforcodex/issues/388): ツールバービューと所有ホスト上の読み取り専用 Git 取得を追加します。
5. [統合受け入れを完了する (#389)](https://github.com/kkamegawa/vsextensionforcodex/issues/389): #385〜#388 の完了後に実施し、互換性、リモートパス、UI、環境の証跡を記録します。

## 検証

Release を警告エラー扱いでビルドし、対象の Core／UI テストと契約検証を実行します。Windows x64／Arm64 の完全な 0.175.0 パッケージ、最低要件の 0.171.0、安定版 0.170.0 の互換性を smoke test し、0.170.0〜0.175.0 の Stable／Experimental メソッド一覧を確認します。プロバイダーの上限、単位、部分更新、利用不可、スレッド／プロバイダー切替を Fake app-server 応答で確認します。`allowLocal` の true、false、省略、不正値、読み取り失敗を網羅します。worktree のルートとネストしたディレクトリから、staged、unstaged、untracked、rename、delete、Windows／POSIX パス、リモート所有者、キャンセル、Git 利用不可を確認します。Visual Studio Experimental Instance で Chat ツールウィンドウ、Usage、ポリシー表示を確認し、Light／Dark のスクリーンショット、キーボード操作、アクセシビリティも検証します。Bedrock とエンタープライズの実環境評価は免除・未検証とし、通常のリモートパスおよび Visual Studio の受け入れ確認は必須とします。