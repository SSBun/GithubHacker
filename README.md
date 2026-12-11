<div align="center">

<img src="assets/images/ghacker-logo.svg" width="176" height="176" alt="ghacker 彩色 ASCII 章鱼 Logo：戴终端眼镜的紫青色章鱼">

# ghacker

**多个 GitHub 账号，一个终端入口。**

面向需要切换 GitHub 身份的开发者：保存账号别名，查看仓库状态，并按账号执行 Star、Watch 等操作。

[![CI：远端默认分支的工作流状态](https://github.com/SSBun/GithubHacker/actions/workflows/ci.yml/badge.svg)](https://github.com/SSBun/GithubHacker/actions/workflows/ci.yml) [![PyPI：已发布的 github-hacker 包版本](https://img.shields.io/pypi/v/github-hacker?color=8b5cf6&label=PyPI)](https://pypi.org/project/github-hacker/) [![源码所需 Python：3.10 及以上](https://img.shields.io/badge/Python-3.10%2B-38bdf8)](#安装) [![README 图片访问计数](https://komarev.com/ghpvc/?username=SSBun-GithubHacker&label=README+views&color=0891b2&style=flat)](https://github.com/antonkomarev/github-profile-views-counter)

[快速开始](#快速开始) · [命令参考](#命令参考) · [使用限制](#使用限制) · [反馈问题](https://github.com/SSBun/GithubHacker/issues)

简体中文 · [English（历史版本，未同步）](docs/i18n/en/README.md)

</div>

<p align="center">
  <img src="assets/images/terminal-help.svg" width="880" alt="本机运行 ghacker --help 的真实终端输出，包含彩色 ASCII 章鱼、可用选项和命令列表">
</p>

> **版本提示**：本页介绍包含 `ghacker` 入口的当前源码。核对时，PyPI `0.3.0` 分发包仍提供 `github-hacker` 命令。两者的包名均为 `github-hacker`；不要把包名与命令名混用。

## 安装

### 使用当前源码中的 ghacker

需要 Git 和 Python **3.10 或更高版本**。项目元数据仍写作 Python 3.9，但源码使用了 `str | None` 等类型表达式，因此这里采用更严格的要求。

```bash
git clone https://github.com/SSBun/GithubHacker.git
cd GithubHacker
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
ghacker --help
```

Windows PowerShell 使用 `python -m venv .venv` 创建环境，再运行 `.venv\Scripts\Activate.ps1` 激活，后续安装命令相同。

以上命令适用于已经包含 `ghacker` 脚本入口的源码检出。如果所用分支尚未合入改名，请使用其原有命令，或检出包含改名的版本。虚拟环境安装不会修改 Shell 启动文件。

### 使用 PyPI 已发布版本

```bash
python -m pip install github-hacker
github-hacker --help
```

这组命令对应已核对的 PyPI `0.3.0`。更新发布后，以安装版本的脚本入口为准。旧 Homebrew 配方与一键安装脚本仍使用旧命令，本页不将它们作为当前源码的推荐安装方式。

## 快速开始

直接运行 `ghacker` 或 `ghacker --help` 查看彩色章鱼和帮助；子命令帮助不显示图案。终端支持颜色时自动配色，设置 `NO_COLOR=1` 可关闭颜色。

```bash
# 添加账号：名称是自定义别名；令牌通过 GitHub 验证后保存。
ghacker login personal YOUR_GITHUB_TOKEN

# 只读取本地别名和用户名，不验证令牌。
ghacker config list

# 查看某个仓库的 Star 和 Watch 状态，会请求 GitHub。
ghacker status owner/repo

# 为指定账号 Star 仓库，会修改该账号的 GitHub 状态。
ghacker star owner/repo --account personal
```

登录需要你自己创建的 [GitHub 个人访问令牌](https://github.com/settings/tokens)。按目标仓库和操作选择必要权限；工具不会为你创建或扩充令牌权限。GitHub 权限说明见 [个人访问令牌文档](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)。

## 适合做什么

- **管理多个身份**：用别名保存账号，列出本地配置，或查询 GitHub 账号信息。
- **按账号操作仓库**：Star、Unstar、Watch、Unwatch 可选择一个账号；省略 `--account` 时遍历全部已保存账号。
- **核对状态**：查看所有账号对同一仓库的 Star、Watch 状态，或查询仓库概要。
- **迁移本地配置**：导入、导出 JSON；导入会验证令牌，已存在的别名默认跳过。

批量操作按账号顺序执行。这里的“批量”不表示并发，也不保证所有账号同时成功。

## 命令参考

仓库参数支持 `owner/repo` 和 `https://github.com/owner/repo`。`-a` 是 `--account` 的缩写。

| 命令 | 行为与范围 |
| --- | --- |
| `ghacker`、`ghacker --help` | 显示顶层帮助与彩色 ASCII 章鱼 |
| `ghacker --version` | 显示当前安装版本 |
| `ghacker login <name> <token>` | 验证令牌，添加或覆盖该别名的本地账号 |
| `ghacker logout <name>` | 删除本地账号记录；不会撤销 GitHub 令牌 |
| `ghacker config list` | 列出本地账号，不访问 GitHub |
| `ghacker config whoami` | 通过 GitHub 查询所有已保存账号的资料 |
| `ghacker config validate` | 通过 GitHub 检查已保存令牌是否可认证 |
| `ghacker config import <file>` | 导入 JSON；已存在别名默认跳过，`--force` 会覆盖 |
| `ghacker config export <file>` | 导出全部账号和令牌；目标文件存在时会覆盖 |
| `ghacker star <repo> [-a <name>]` | Star 仓库；默认全部账号 |
| `ghacker unstar <repo> [-a <name>]` | 取消 Star；默认全部账号 |
| `ghacker watch <repo> [-a <name>]` | 订阅仓库通知；默认全部账号 |
| `ghacker unwatch <repo> [-a <name>]` | 取消订阅；默认全部账号 |
| `ghacker status <repo>` | 查询全部账号的 Star、Watch 状态 |
| `ghacker fork <repo>` | 为全部已保存账号创建 Fork；单账号选项存在已知问题 |
| `ghacker info <repo> [-a <name>]` | 查询仓库概要；默认使用第一个已保存账号 |

查看某条命令的参数：

```bash
ghacker config import --help
ghacker star --help
```

## 本地配置与令牌

账号保存在 `~/.githubhacker/accounts.json`，其中包含**明文令牌**。目前没有系统钥匙串集成或文件加密，也没有显式设置严格文件权限。

导入和导出使用相同结构，下面的令牌仅为占位符：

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

导出文件含有全部令牌，不要提交到版本库。`login` 的令牌参数也可能出现在 Shell 历史与进程参数中。`logout` 仅删除本地记录；需要撤销权限时，请在 GitHub 设置中撤销令牌。

## 使用限制

- **发布与源码存在差异**：PyPI 版本徽章表示已发布包版本，不代表本地改动已发布；CI 徽章反映远端工作流，不证明当前工作区已通过 CI。
- **Fork 单账号选项暂不可用**：帮助中虽然列出 `fork --account`，但当前 CLI 与管理函数的参数不匹配。暂时仅使用不带该选项的 `fork`，它会遍历全部账号。
- **批量操作没有事务保证**：部分账号可能成功、部分失败；不要仅凭命令退出码判断所有账号的操作结果，应查看逐账号结果和汇总。
- **认证成功不等于权限充足**：`config validate` 不能证明令牌具备每项仓库操作所需权限。私有仓库、组织策略和 GitHub API 限流仍可能阻止操作。
- **平台验证有限**：本轮确认了 macOS / Python 3.14 上的安装与只读帮助输出，没有验证所有系统或 Python 版本，也没有执行真实 Star、Watch 或 Fork。
- **界面没有多语言支持**：命令帮助仍为英文。本轮文档使用中文，保留的英文文档是未同步的历史版本。

## 项目与文档

- [源码与问题反馈](https://github.com/SSBun/GithubHacker)
- [项目网站](https://ssbun.github.io/GithubHacker/)：已部署网站可能落后于当前源码。
- [CI 工作流](.github/workflows/ci.yml)：安装项目并运行帮助命令；它不是完整的功能测试套件。
- [英文历史文档](docs/i18n/en/README.md)：只供参考，以本页的安装和限制说明为准。
- [品牌素材说明](assets/images/README.md)：Logo、终端展示及分享封面的来源、尺寸与配置状态。

`README views` 使用独立的 `SSBun-GithubHacker` 计数键。它表示徽章服务收到的图片请求，不是唯一访客数；GitHub 图片缓存和重复加载会影响数值。

## 开发与贡献

按源码安装步骤进入虚拟环境。提交问题时附上 Python 版本、命令、错误输出和复现步骤，并移除令牌、邮箱与私人路径。修改 CLI 后，可先运行以下不访问账号 API 的检查：

```bash
ghacker --help
ghacker --version
ghacker config --help
git diff --check
```

仓库目前没有完整的测试套件或单独的贡献指南。本轮文档检查没有运行单元测试，也没有代表任何账号执行远端写操作。

## 许可证与品牌

现有项目元数据将许可证标记为 MIT，但仓库尚未提供 `LICENSE` 正文，因此这里不展示 MIT 许可证徽章。分发或复用前，请向维护者确认许可条款。

章鱼 Logo 与分享封面由本项目的 ASCII 章鱼造型排版而成；本轮没有另行指定素材许可证，也没有使用 GitHub 的 Octocat 图形。
