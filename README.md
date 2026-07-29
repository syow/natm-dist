# NovelAI Tag Manager

NovelAI のプロンプト（タグ）を管理するための Windows 向けデスクトップアプリです。

**このリポジトリは配布専用です。** 実行に必要なファイルだけを Release として置いています。
ソースコードは含まれません。

- 製品ページ・使い方: https://app.ats-project.net/novelai-tag-manager/
- お知らせ: https://app.ats-project.net/novelai-tag-manager/announce/

## ダウンロード

**[最新版をダウンロード](https://github.com/syow/natm-dist/releases/latest/download/NovelAITagManager-win-Setup.exe)**

## インストール

ダウンロードした `NovelAITagManager-win-Setup.exe` を実行してください。
インストール先を聞かれることはなく、そのままインストールされて起動します。

- インストール先: `%LocalAppData%\NovelAITagManager`
- 管理者権限は不要です
- デスクトップとスタートメニューにショートカットが作られます

### インストール先を変えたい場合

コマンドプロンプトまたは PowerShell から、`--installto` に任意のフォルダを指定してください。

```
NovelAITagManager-win-Setup.exe --installto "D:\Apps\NovelAITagManager"
```

`Program Files` などの管理者権限が必要な場所には対応していません。
自動更新の際に権限昇格が必要になり、更新が行えなくなるためです。

## 自動更新について

起動時に自動で最新版を確認し、新しいバージョンがあれば取得して再起動します。
操作は不要です。

- 更新の確認に時間がかかる場合のみ、進捗を示す小さなウィンドウが表示されます
- インターネットに接続できない場合は、更新を諦めてそのまま起動します
- 2 回目以降の更新は差分のみを取得するため、通常は数 MB で完了します

## Windows の警告について

このアプリはコード署名証明書を使用していないため、初回のインストール時に
「Windows によって PC が保護されました」という警告が表示されることがあります。

**［詳細情報］→［実行］** を選択すると続行できます。
2 回目以降の自動更新では、この警告は表示されません。

## 設定とデータの保存場所

設定ファイルとタグデータベースは、アプリのインストール先ではなく以下に保存されます。

```
%AppData%\NovelAITagManager
```

このため、アップデートやアンインストールを行ってもデータは保持されます。
完全に削除したい場合は、アンインストール後にこのフォルダを手動で削除してください。

## 旧バージョン（zip 版）をお使いの方へ

以前 zip で配布していたバージョンとは、インストール先が異なります。
上記のインストーラで新しくインストールしたあと、旧バージョンのフォルダ
（例: `C:\uty\NovelAITagManager_Release`）を手動で削除してください。

設定とタグデータベースは `%AppData%` に保存されているため、そのまま引き継がれます。

## 動作環境

- Windows 10 / 11 (64bit)
- .NET ランタイムの事前インストールは不要です（アプリに同梱されています）

## 不具合の報告・ご要望

製品ページのコメント欄、または [Issues](https://github.com/syow/natm-dist/issues) へお願いします。
