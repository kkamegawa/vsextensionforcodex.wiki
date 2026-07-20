# スキャフォールドの「プロジェクトを作る」を .slnx のみ生成に変更

日付: 2026-07-20
トラッキング: Issue #88
ステータス: 計画済み(実装未着手)

## 概要

ソリューション/プロジェクトのないフォルダーを開いてセットアッププロンプトで
「プロジェクトを作る」を選択したとき、拡張機能が **`.slnx`(XMLソリューション)
ファイルのみ**を作成するよう `ProjectScaffolder` を変更します。`.csproj` も
`Program.cs` もプロジェクトディレクトリも作りません。「単一ファイル
(file-based app)」の選択肢は無変更です。

現状 `CreateSolutionAndProject` は `ROOT/src/` 配下に3ファイル —
`<Name>.slnx`(`<Name>/<Name>.csproj` を参照)、`<Name>/<Name>.csproj`、
`<Name>/Program.cs` — を書き込みます。

## 設計判断

- `.slnx` の内容は空ソリューション(`<Solution>` の開閉タグ、UTF-8 BOM付き、
  CRLF、既存の `WriteFileIfMissing` 経由)。プロジェクトゼロの `.slnx` を
  VS 2022が開けることを実装時に手動検証し、空要素が拒否される場合は
  `<Folder Name="/src/" />` ノードを含める代替案にフォールバックします。
  テストは最終的に採用した形を検証します。
- 配置は `ROOT/src/` ではなく `ROOT/<Name>.slnx`(フォルダールート直下)に変更:
  `src/` はもう作成されないプロジェクトフォルダーを収める目的しかなく、ルート
  直下のソリューションが慣例的なレイアウトです。`HasExistingSolutionOrProject`
  はルートも走査済みなので再プロンプト抑止は維持されます。`ROOT/src` の走査は
  旧レイアウトで生成済みのフォルダーとの互換のため残します。
- 実態に合わせたリネーム: `ScaffoldChoice.SolutionAndProject` →
  `ScaffoldChoice.SolutionOnly`、`CreateSolutionAndProject` →
  `CreateSolutionFile`。プロンプトの選択肢文言は
  "Create a solution file (.slnx)" に変更。このenumはリポジトリ内でのみ
  使用されています。
- `.csproj`/`Program.cs` を作らない理由: プロジェクトの内容はその後の会話で
  Codex自身が作成すべきであり、スキャフォールダーの役割はVisual Studioが開ける
  ソリューションの保証のみです。「すぐ動くコードが欲しい」ケースは引き続き
  file-based appの選択肢がカバーします。この決定は `doc/adr.md` に記録します。
- `CreateSolutionFile` を `internal static` にして直接テスト可能にします
  (拡張機能アセンブリはUIテストプロジェクトへの `InternalsVisibleTo` 設定済み)。

## コントラクト / プロトコルへの影響

なし。拡張機能ローカルの動作のみ。Worker/Contractsの変更なし。
`ContractVersions.Current` は12のまま。Fake app-serverの変更も不要
(スキャフォールドはapp-server接続前に実行されるため)。

## 変更・新規ファイル

- `src/Codex.VisualStudio.Extension/ProjectScaffolder.cs`: enumメンバーと
  メソッドのリネーム、`EnsureScaffoldAsync` のswitchとプロンプト文言の更新、
  `CreateSolutionFile` が `ROOT/<Name>.slnx` のみを書き込むよう変更、
  `Directory.CreateDirectory(projectDirectory)` と `.csproj`/`Program.cs` の
  書き込みを削除、クラス/メンバーのXMLドキュメントコメント更新。
- `tests/Codex.VisualStudio.Ui.Tests/ViewModelTests.cs`: 既存の `GetProjectName`
  テストは維持。`CreateSolutionFile` がちょうど1ファイル(ルートの
  `<Name>.slnx`、正しい内容、UTF-8 BOM + CRLF、`src/` なし、`.csproj` なし、
  `Program.cs` なし)を書くこと、既存ファイルを上書きしないこと、実行後に
  `HasExistingSolutionOrProject` がtrueを返すこと(再プロンプトループなし)の
  テストを追加。

## ドキュメント

`doc/design.md`(スキャフォールド選択肢の動作)、`doc/implementation.md`
(`ProjectScaffolder` 節: 新レイアウト・空slnx内容・リネーム)、`doc/task.md`、
`doc/adr.md`(**必須** — 仕様/動作変更のため)。

## 検証

1. `dotnet build` と `dotnet test tests/Codex.VisualStudio.Ui.Tests`。
2. 手動(VS実験インスタンス): 空フォルダーを開いてCodexツールウィンドウを開き、
   "Create a solution file (.slnx)" を選択。フォルダールートに `<Name>.slnx`
   のみが存在すること。VSで開くと空ソリューションがエラーなく読み込まれること。
   ツールウィンドウを再度開いても再プロンプトが出ないこと。
3. リグレッション: file-based appの選択肢は引き続き `Program.cs` のみを書く
   こと。既に `.sln`/`.slnx`/`.csproj` があるフォルダーではプロンプトが出ない
   こと。
