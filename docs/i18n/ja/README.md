<div align="center">

<img src="../../../assets/images/ghacker-logo.svg" width="176" height="176" alt="ghacker ASCII octopus logo">

# ghacker

**複数の GitHub アカウントを、一つのターミナルで。**

複数の GitHub ID を使う開発者向けの CLI です。アカウントの別名を保存し、リポジトリの状態を調べ、操作するアカウントを選べます。

[![CI](https://github.com/SSBun/GithubHacker/actions/workflows/ci.yml/badge.svg)](https://github.com/SSBun/GithubHacker/actions/workflows/ci.yml) [![PyPI](https://img.shields.io/pypi/v/github-hacker?color=8b5cf6)](https://pypi.org/project/github-hacker/) [![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-38bdf8)](#install) [![MIT](https://img.shields.io/badge/License-MIT-38bdf8)](../../../LICENSE) [![README views](https://komarev.com/ghpvc/?username=SSBun-GithubHacker&label=README+views&color=0891b2&style=flat)](https://github.com/antonkomarev/github-profile-views-counter)

[インストール](#install) · [クイックスタート](#quick-start) · [コマンド](#commands) · [問題を報告](https://github.com/SSBun/GithubHacker/issues)

[English](../../../README.md) · [简体中文](../zh-CN/README.md) · [繁體中文](../zh-TW/README.md) · [日本語](README.md) · [한국어](../ko/README.md) · [Deutsch](../de/README.md) · [Français](../fr/README.md) · [Español](../es/README.md) · [Português (Brasil)](../pt-BR/README.md) · [Русский](../ru/README.md)

</div>

<p align="center">
  <img src="../../../assets/images/account-demo.svg" width="880" alt="ローカルアカウントのデモ">
</p>

<a id="install"></a>

## インストール

現在のソースには Git と Python 3.10 以降が必要です。仮想環境にインストールしてください。シェルの起動ファイルは変更しません。

### ソースから

```bash
git clone https://github.com/SSBun/GithubHacker.git
cd GithubHacker
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
ghacker --help
```

Windows PowerShell では `python -m venv .venv` で環境を作成し、`.venv\Scripts\Activate.ps1` で有効にします。

### 公開パッケージ

```bash
python -m pip install github-hacker==0.3.0
github-hacker --help
```

パッケージ名は `github-hacker` のままです。公開済み PyPI 0.3.0 のコマンドは `github-hacker`、現在のソースでは `ghacker` です。古い Homebrew 定義とインストールスクリプトは旧コマンド用で、現在のソースには使えません。
<a id="quick-start"></a>

## クイックスタート

操作とリポジトリに必要な最小権限で GitHub 個人用アクセストークンを作成してください。ログイン時に検証して保存します。別名はローカルの名前であり、新しい GitHub アカウントは作成しません。

[GitHub personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)

```bash
ghacker login personal YOUR_GITHUB_TOKEN
ghacker config list
ghacker status owner/repo
ghacker star owner/repo --account personal
```

`config list` は GitHub に接続せずローカルの別名を読みます。`status` は保存した全アカウントを照会します。Star、Unstar、Watch、Unwatch は GitHub の状態を変更します。全アカウントを使う場合だけ `--account` を省略してください。
<a id="demo"></a>

## ローカルアカウントのデモ

隔離したサンプルデータで実際の CLI を実行した出力です。別名を二つ表示し、一つをローカルから削除して、残りを表示します。GitHub API、実際の認証情報、トークンの失効操作は使いません。テキスト版もあります。

[テキスト版](../../../assets/images/account-demo.txt) · [ghacker --help](../../../assets/images/terminal-help.svg)

<a id="commands"></a>

## コマンド

`owner/repo` または GitHub リポジトリ URL を指定できます。`-a` は `--account` の短縮形です。`ghacker <command> --help` でオプションを確認できます。

| コマンド | 動作 |
| --- | --- |
| `ghacker / ghacker --help` | トップレベルのヘルプと ASCII タコ。`NO_COLOR=1` 対応 |
| `ghacker --version` | インストール済みバージョン |
| `ghacker login <name> <token>` | 検証して別名を追加または上書き |
| `ghacker logout <name>` | ローカルの別名を削除。トークンは失効しない |
| `ghacker config list` | ローカルの別名一覧。API 通信なし |
| `ghacker config whoami` | 全アカウントを照会 |
| `ghacker config validate` | 全トークンの認証を確認 |
| `ghacker config import <file>` | JSON をインポート。上書きは `--force` のみ |
| `ghacker config export <file>` | 全記録とトークンをエクスポート。既存ファイルを上書き |
| `ghacker star <repo> [-a <name>]` | Star。既定は全アカウント |
| `ghacker unstar <repo> [-a <name>]` | Star を解除。既定は全アカウント |
| `ghacker watch <repo> [-a <name>]` | 通知を購読。既定は全アカウント |
| `ghacker unwatch <repo> [-a <name>]` | 購読解除。既定は全アカウント |
| `ghacker status <repo>` | 全アカウントの Star と Watch を照会 |
| `ghacker fork <repo>` | 全アカウントで Fork。単一アカウント指定は不具合あり |
| `ghacker info <repo> [-a <name>]` | リポジトリ概要。既定は最初のアカウント |

```bash
ghacker config import --help
ghacker star --help
```

<a id="configuration"></a>

## 設定とトークン

アカウントは `~/.githubhacker/accounts.json` に平文トークンとともに保存します。キーチェーン連携、暗号化、厳格なファイル権限の明示設定はありません。エクスポートは全トークンを含み既存ファイルを上書きします。インポートはトークンを検証し、既存の別名は `--force` 指定時のみ上書きします。

引数のトークンはシェル履歴やプロセス一覧に残る場合があります。設定やエクスポートをコミットしないでください。`logout` はローカル記録だけを削除し、失効は GitHub 設定で行います。次の JSON はプレースホルダーです。

```json
{
  "personal": {
    "token": "YOUR_GITHUB_TOKEN",
    "username": "YOUR_GITHUB_USERNAME"
  }
}
```

```bash
ghacker config export accounts.json
ghacker config import accounts.json
```

<a id="limits"></a>

## 制限とリリース状況

- 一括操作は順次実行し、トランザクションではありません。終了コードだけでなくアカウントごとの結果を確認してください。
- `fork --account` には引数の不一致があり利用できません。全アカウントで Fork する場合だけ、オプションなしの `fork` を使ってください。
- 認証成功は十分なリポジトリ権限を保証しません。非公開リポジトリ、組織ポリシー、API 制限で失敗する場合があります。現在のソースは Python 3.10+、PyPI 0.3.0 のメタデータは 3.9+ です。
- CLI の表示は英語です。README の翻訳はアプリの翻訳を意味しません。パッケージと CI のバッジはそれぞれの公開状態を示し、このソースのリリースや完全な機能検証を示しません。

<a id="documentation"></a>

## ドキュメント

- [現在のソースのドキュメント](../../../README.md)
- [ブランド素材](../../../assets/images/README.md)
- [プロジェクトサイト](https://ssbun.github.io/GithubHacker/)
- [問題を報告](https://github.com/SSBun/GithubHacker/issues)
- [CI](../../../.github/workflows/ci.yml)

問題調査ではコマンドとバージョンを確認し、`config validate` で認証を調べ、操作結果の権限や API 制限を確認します。Issue にトークンを含めないでください。

README views は画像リクエスト数で、ユニーク訪問者数ではありません。キャッシュや再取得の影響を受けます。
<a id="development"></a>

## 開発と検証

上記の手順でソースからインストールします。報告には Python バージョン、コマンド、機密情報を除いた出力、再現手順を添付します。トークン、メール、私的なパスは除いてください。

```bash
python -m pip install -e .
ghacker --help
ghacker --version
ghacker config --help
git diff --check
```

今回の文書更新は macOS / Python 3.14 でヘルプ、隔離サンプルのアカウント管理、リンク、素材、表示プレビューを確認しました。単体テストやリモートの Star、Watch、Fork は実行していません。他の環境の動作は未検証です。CI はインストールとヘルプの実行のみです。
<a id="license"></a>

## ライセンスとブランド

[MIT](../../../LICENSE)

既存の MIT 宣言に対応する LICENSE 全文を提供します。独自のタコ画像と文書も同じライセンスです。外部のフォント、アイコン、サービスには個別の条件が適用され、推奨や独占商標権は意味しません。
