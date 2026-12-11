<div align="center">

<img src="../../../assets/images/ghacker-logo.svg" width="176" height="176" alt="ghacker ASCII octopus logo">

# ghacker

**多个 GitHub 账号，一个终端入口。**

面向需要切换 GitHub 身份的开发者：保存账号别名、查询仓库状态，并指定账号执行仓库操作。

[![CI](https://github.com/SSBun/GithubHacker/actions/workflows/ci.yml/badge.svg)](https://github.com/SSBun/GithubHacker/actions/workflows/ci.yml) [![PyPI](https://img.shields.io/pypi/v/github-hacker?color=8b5cf6)](https://pypi.org/project/github-hacker/) [![Python 3.10+](https://img.shields.io/badge/Python-3.10%2B-38bdf8)](#install) [![MIT](https://img.shields.io/badge/License-MIT-38bdf8)](../../../LICENSE) [![README views](https://komarev.com/ghpvc/?username=SSBun-GithubHacker&label=README+views&color=0891b2&style=flat)](https://github.com/antonkomarev/github-profile-views-counter)

[安装](#install) · [快速开始](#quick-start) · [命令](#commands) · [反馈问题](https://github.com/SSBun/GithubHacker/issues)

[English](../../../README.md) · [简体中文](README.md) · [繁體中文](../zh-TW/README.md) · [日本語](../ja/README.md) · [한국어](../ko/README.md) · [Deutsch](../de/README.md) · [Français](../fr/README.md) · [Español](../es/README.md) · [Português (Brasil)](../pt-BR/README.md) · [Русский](../ru/README.md)

</div>

<p align="center">
  <img src="../../../assets/images/account-demo.svg" width="880" alt="本地账号演示">
</p>

<a id="install"></a>

## 安装

当前源码需要 Git 和 Python 3.10 或更高版本。建议安装到虚拟环境；此流程不会修改 Shell 启动文件。

### 源码安装

```bash
git clone https://github.com/SSBun/GithubHacker.git
cd GithubHacker
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
ghacker --help
```

Windows PowerShell 使用 `python -m venv .venv` 创建环境，再用 `.venv\Scripts\Activate.ps1` 激活。

### 已发布包

```bash
python -m pip install github-hacker==0.3.0
github-hacker --help
```

包名仍是 `github-hacker`。PyPI 已发布的 0.3.0 提供 `github-hacker` 命令，当前源码提供 `ghacker`。旧 Homebrew 配方和安装脚本仍面向旧命令，不用于安装当前源码。
<a id="quick-start"></a>

## 快速开始

自行创建 GitHub 个人访问令牌，仅授予目标操作和仓库需要的权限。登录会先验证令牌再保存。别名只是本地名称，不会创建 GitHub 账号。

[GitHub personal access tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)

```bash
ghacker login personal YOUR_GITHUB_TOKEN
ghacker config list
ghacker status owner/repo
ghacker star owner/repo --account personal
```

`config list` 只读取本地别名，不访问 GitHub。`status` 查询全部已保存账号。Star、Unstar、Watch 和 Unwatch 会修改 GitHub 状态；只有确实希望遍历全部账号时才省略 `--account`。
<a id="demo"></a>

## 本地账号演示

这是真实 CLI 在隔离的示例账号数据上运行的输出：先列出两个别名，移除一个本地别名，再列出剩余账号。没有访问 GitHub API、使用真实凭据或撤销令牌；另有可访问的纯文本记录。

[纯文本记录](../../../assets/images/account-demo.txt) · [ghacker --help](../../../assets/images/terminal-help.svg)

<a id="commands"></a>

## 命令

仓库参数支持 `owner/repo` 或 GitHub 仓库 URL。`-a` 是 `--account` 的缩写。使用 `ghacker <command> --help` 查看选项。

| 命令 | 行为 |
| --- | --- |
| `ghacker / ghacker --help` | 顶层帮助与 ASCII 章鱼；支持 `NO_COLOR=1` |
| `ghacker --version` | 已安装版本 |
| `ghacker login <name> <token>` | 验证并添加或覆盖本地别名 |
| `ghacker logout <name>` | 删除本地别名，不撤销令牌 |
| `ghacker config list` | 列出本地别名，不访问 API |
| `ghacker config whoami` | 查询全部已保存账号 |
| `ghacker config validate` | 检查全部令牌的认证 |
| `ghacker config import <file>` | 导入 JSON；已有别名仅在 `--force` 时覆盖 |
| `ghacker config export <file>` | 导出全部记录和令牌，覆盖目标文件 |
| `ghacker star <repo> [-a <name>]` | Star，默认全部账号 |
| `ghacker unstar <repo> [-a <name>]` | 取消 Star，默认全部账号 |
| `ghacker watch <repo> [-a <name>]` | 订阅通知，默认全部账号 |
| `ghacker unwatch <repo> [-a <name>]` | 取消订阅，默认全部账号 |
| `ghacker status <repo>` | 查询全部账号的 Star 与 Watch 状态 |
| `ghacker fork <repo>` | 为全部账号创建 Fork；单账号选项有问题 |
| `ghacker info <repo> [-a <name>]` | 仓库概要，默认首个已保存账号 |

```bash
ghacker config import --help
ghacker star --help
```

<a id="configuration"></a>

## 配置与令牌

账号保存在 `~/.githubhacker/accounts.json`，包含明文令牌。目前没有钥匙串集成、加密或显式严格文件权限。导出包含全部令牌并覆盖已有目标文件；导入会验证令牌，默认跳过已有别名，仅用 `--force` 时覆盖。

命令行参数中的令牌可能出现在 Shell 历史和进程列表。不要提交配置或导出文件。`logout` 只删除本地记录，撤销令牌需要在 GitHub 设置中操作。下方 JSON 使用占位符，不是真实凭据。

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

## 限制与发布状态

- 批量操作按顺序执行，不具备事务保证。检查逐账号结果，不能仅凭退出码判断全部成功。
- `fork --account` 存在参数不匹配的已知问题，暂不可用。只有希望全部账号都创建 Fork 时才使用不带此选项的 `fork`。
- 认证通过不代表仓库操作权限充足。私有仓库、组织策略和 API 限流仍可能阻止操作。当前源码要求 Python 3.10+，PyPI 0.3.0 元数据仍声明 3.9+。
- CLI 消息仍为英文，README 翻译不代表应用已本地化。包版本和 CI 徽章反映各自远端状态，不代表本次检出已发布或通过完整功能验证。

<a id="documentation"></a>

## 文档导航

- [当前源码文档](../../../README.md)
- [品牌素材](../../../assets/images/README.md)
- [项目网站](https://ssbun.github.io/GithubHacker/)
- [反馈问题](https://github.com/SSBun/GithubHacker/issues)
- [CI](../../../.github/workflows/ci.yml)

排查问题：先检查已安装命令和版本，用 `config validate` 检查认证，再查看操作结果中的权限或限流错误。问题报告不得包含令牌。

README views 统计图片请求，不是独立访客数；缓存和重复请求会影响数值。
<a id="development"></a>

## 开发与验证

按上方步骤从源码安装。提交问题时附 Python 版本、命令、脱敏输出和复现步骤，不附令牌、邮箱或私人路径。

```bash
python -m pip install -e .
ghacker --help
ghacker --version
ghacker config --help
git diff --check
```

本次文档更新在 macOS / Python 3.14 上检查了本地帮助、隔离示例账号管理、链接、素材及渲染预览。没有运行单元测试或远端 Star、Watch、Fork；不宣称其他平台已验证。CI 当前仅安装并运行帮助，不是完整功能测试。
<a id="license"></a>

## 许可证与品牌

[MIT](../../../LICENSE)

已有 MIT 声明现提供完整 LICENSE 正文。仓库自行制作的章鱼素材与文档采用相同许可；第三方字体、图标及服务遵循各自条款，不表示背书或授予独占商标权。
