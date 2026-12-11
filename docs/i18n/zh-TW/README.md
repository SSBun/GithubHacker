<div align="center">

<img src="../../../assets/images/ghacker-logo.svg" width="176" height="176" alt="ghacker ASCII octopus logo">

# ghacker

**多個 GitHub 帳號，一個終端入口。**

適合需要切換 GitHub 身分的開發者：儲存帳號別名、查詢儲存庫狀態，並指定帳號執行操作。

[![CI](https://github.com/SSBun/GithubHacker/actions/workflows/ci.yml/badge.svg)](https://github.com/SSBun/GithubHacker/actions/workflows/ci.yml) [![PyPI](https://img.shields.io/pypi/v/github-hacker?color=8b5cf6)](https://pypi.org/project/github-hacker/) [![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-38bdf8)](#install) [![MIT](https://img.shields.io/badge/License-MIT-38bdf8)](../../../LICENSE) [![README views](https://komarev.com/ghpvc/?username=SSBun-GithubHacker&label=README+views&color=0891b2&style=flat)](https://github.com/antonkomarev/github-profile-views-counter)

[安裝](#install) · [快速開始](#quick-start) · [指令](#commands) · [回報問題](https://github.com/SSBun/GithubHacker/issues)

[English](../../../README.md) · [简体中文](../zh-CN/README.md) · [繁體中文](README.md) · [日本語](../ja/README.md) · [한국어](../ko/README.md) · [Deutsch](../de/README.md) · [Français](../fr/README.md) · [Español](../es/README.md) · [Português (Brasil)](../pt-BR/README.md) · [Русский](../ru/README.md)

</div>

<p align="center">
  <img src="../../../assets/images/account-demo.svg" width="880" alt="本機帳號示範">
</p>

<a id="install"></a>

## 安裝

目前原始碼需要 Git 與 Python 3.10 以上版本。建議安裝至虛擬環境；不會修改 Shell 啟動檔。

### 原始碼安裝

```bash
git clone https://github.com/SSBun/GithubHacker.git
cd GithubHacker
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
ghacker --help
```

Windows PowerShell 使用 `python -m venv .venv` 建立環境，再以 `.venv\Scripts\Activate.ps1` 啟用。

### 已發佈套件

```bash
python -m pip install github-hacker==0.3.0
github-hacker --help
```

套件名稱仍是 `github-hacker`。PyPI 已發佈的 0.3.0 提供 `github-hacker` 指令，目前原始碼提供 `ghacker`。舊 Homebrew 配方與安裝腳本仍使用舊指令，不適用於目前原始碼。
<a id="quick-start"></a>

## 快速開始

請自行建立 GitHub 個人存取權杖，只授予目標操作及儲存庫所需權限。登入會先驗證再儲存。別名是本機名稱，不會建立 GitHub 帳號。

[GitHub personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)

```bash
ghacker login personal YOUR_GITHUB_TOKEN
ghacker config list
ghacker status owner/repo
ghacker star owner/repo --account personal
```

`config list` 僅讀取本機別名，不連線至 GitHub。`status` 查詢全部已儲存帳號。Star、Unstar、Watch、Unwatch 會變更 GitHub 狀態；只有要操作全部帳號時才省略 `--account`。
<a id="demo"></a>

## 本機帳號示範

這是真實 CLI 使用隔離範例資料的輸出：列出兩個別名、移除其中一個，再列出剩餘帳號。沒有呼叫 GitHub API、使用真實憑證或撤銷權杖；另提供純文字記錄。

[純文字記錄](../../../assets/images/account-demo.txt) · [ghacker --help](../../../assets/images/terminal-help.svg)

<a id="commands"></a>

## 指令

接受 `owner/repo` 或 GitHub 儲存庫 URL。`-a` 是 `--account` 的縮寫。以 `ghacker <command> --help` 查看選項。

| 指令 | 行為 |
| --- | --- |
| `ghacker / ghacker --help` | 頂層說明與 ASCII 章魚；支援 `NO_COLOR=1` |
| `ghacker --version` | 已安裝版本 |
| `ghacker login <name> <token>` | 驗證並新增或覆寫本機別名 |
| `ghacker logout <name>` | 刪除本機別名，不撤銷權杖 |
| `ghacker config list` | 列出本機別名，不呼叫 API |
| `ghacker config whoami` | 查詢全部帳號 |
| `ghacker config validate` | 驗證全部權杖認證 |
| `ghacker config import <file>` | 匯入 JSON；`--force` 才覆寫既有別名 |
| `ghacker config export <file>` | 匯出全部記錄與權杖，覆寫目的檔案 |
| `ghacker star <repo> [-a <name>]` | Star，預設全部帳號 |
| `ghacker unstar <repo> [-a <name>]` | 取消 Star，預設全部帳號 |
| `ghacker watch <repo> [-a <name>]` | 訂閱通知，預設全部帳號 |
| `ghacker unwatch <repo> [-a <name>]` | 取消訂閱，預設全部帳號 |
| `ghacker status <repo>` | 查詢全部帳號的 Star 與 Watch 狀態 |
| `ghacker fork <repo>` | 全部帳號建立 Fork；單帳號選項有問題 |
| `ghacker info <repo> [-a <name>]` | 儲存庫摘要，預設第一個帳號 |

```bash
ghacker config import --help
ghacker star --help
```

<a id="configuration"></a>

## 設定與權杖

帳號存於 `~/.githubhacker/accounts.json`，包含明文權杖。沒有鑰匙圈整合、加密或明確的嚴格檔案權限。匯出包含全部權杖並覆寫目的檔案；匯入會驗證權杖，預設跳過既有別名，僅在 `--force` 時覆寫。

指令參數中的權杖可能出現在 Shell 歷程與程序清單。請勿提交設定或匯出檔。`logout` 僅移除本機記錄；撤銷權杖需至 GitHub 設定。以下 JSON 使用佔位值。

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

## 限制與發佈狀態

- 批次操作循序執行，沒有交易保證。請查看各帳號結果，不可只依結束碼判斷全部成功。
- `fork --account` 有已知參數不符問題，暫不可用。只有要以全部帳號建立 Fork 時，才使用不帶此選項的 `fork`。
- 認證成功不代表操作權限足夠。私人儲存庫、組織政策及 API 速率限制仍可能阻擋操作。目前原始碼要求 Python 3.10+，PyPI 0.3.0 中繼資料仍宣告 3.9+。
- CLI 訊息仍為英文，README 翻譯不表示程式已本地化。套件及 CI 徽章反映各自遠端狀態，不代表本次原始碼已發佈或經完整功能驗證。

<a id="documentation"></a>

## 文件導覽

- [目前原始碼文件](../../../README.md)
- [品牌素材](../../../assets/images/README.md)
- [專案網站](https://ssbun.github.io/GithubHacker/)
- [回報問題](https://github.com/SSBun/GithubHacker/issues)
- [CI](../../../.github/workflows/ci.yml)

疑難排解：先確認指令及版本，以 `config validate` 檢查認證，再查看權限或速率限制錯誤。回報不得包含權杖。

README views 計算圖片請求，並非不重複訪客；快取與重複請求會影響數值。
<a id="development"></a>

## 開發與驗證

依上方步驟從原始碼安裝。回報問題請附 Python 版本、指令、去識別化輸出及重現步驟，不附權杖、電子郵件或私人路徑。

```bash
python -m pip install -e .
ghacker --help
ghacker --version
ghacker config --help
git diff --check
```

本次文件更新以 macOS / Python 3.14 檢查本機說明、隔離範例帳號管理、連結、素材及渲染預覽。未執行單元測試或遠端 Star、Watch、Fork，不宣稱已驗證其他平台。CI 僅安裝並執行說明，不是完整功能測試。
<a id="license"></a>

## 授權與品牌

[MIT](../../../LICENSE)

既有 MIT 聲明現附完整 LICENSE。儲存庫自行製作的章魚素材與文件使用相同授權；第三方字型、圖示及服務保留各自條款，不表示背書或獨占商標權。
