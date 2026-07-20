# 空のSLNX Scaffold

日付: 2026-07-20  
追跡: Issue #88、sub-issue #102、#103、#104  
状態: PR #92での実装を承認済み

## 修正版設計

- `ScaffoldChoice.SolutionAndProject`を`EmptySolution`へ変更し、`Create an empty solution`と表示する。
- `ROOT/<Name>.slnx`だけを生成し、この選択では`src`、project、`Program.cs`を作らない。
- `<Solution>`と`</Solution>`だけをCRLF、UTF-8 BOMで書き込む。
- 非上書き、既存solution検出、folder name sanitize、別のfile-based app選択肢を維持する。

## 検証

- 正確なpathとbyte列、BOM、CRLF、XML妥当性、`dotnet sln`互換、非上書き、project fileが生成されないことを検証する。

