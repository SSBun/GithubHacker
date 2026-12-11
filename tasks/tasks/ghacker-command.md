# ghacker 命令与彩色章鱼帮助

| Field | Value |
| --- | --- |
| Status | Completed (2026-12-09 16:43) |
| Kind | Task |

## Target
- [x] T1: 主命令改为 ghacker，同步命令示例，保留本地账号；直接运行 ghacker 或顶层帮助时显示彩色字符章鱼与帮助信息

## Scope

更新源码命令入口、终端帮助、中英文命令示例、网站和 CI，并更新本机 pipx 安装。保留 Python 包名 github-hacker 和现有账号存储，不发布远端版本。

## Plan

1. 在根 TyperGroup 中绘制参考图的 ASCII 章鱼，并处理无参数帮助。
2. 同步命令入口与示例，安装到本机。
3. 通过真实命令检查帮助、颜色、子命令和账号列表，然后完成验收。

## Decisions

采用用户截图中的空心 ASCII 黑客章鱼。紫色头部、青色眼镜与蓝青腕足；使用现有 Rich 库。只在顶层帮助显示。用户已确认整体改名目标并选择参考图。

## Execution Log

### 001 — 入口与展示

项目脚本指向 githubhacker.cli:app，账号由独立 storage 模块读取。新增根 GhackerGroup，仅处理空参数帮助和帮助图案，不改变账号或仓库操作逻辑。命令示例、版本输出与 CI 已同步。

### 002 — 安装与检查

pipx 已从当前项目安装 ghacker。真实命令无参数、版本、账号列表与子命令帮助均成功；本地 10 个账号可读取。颜色帮助有 ANSI，NO_COLOR 配合 TERM=dumb 无 ANSI，子命令帮助无章鱼。没有执行单元测试或远端操作。Homebrew 配方仍固定旧版 v0.1.0，保留其旧命令检查，待发布新版本再更新。pipx 更新后本机仍保留旧命令入口。

## Task Summary

**命令行**：[githubhacker](../../githubhacker) 通过现有 Rich 和 Typer 增加彩色 ASCII 章鱼及无参数帮助，并显示 ghacker 名称。

**打包与示例**：[项目根目录](../../) 将 console script 改为 ghacker，同步中英文 README、网站示例和 CI 帮助命令；本机 pipx 安装已更新。

## Self Assessment

| Dimension | Grade | Basis and evidence | Limitations |
| --- | --- | --- | --- |
| Simplicity | S | 复用 Rich 与 Typer，仅添加根帮助类，无新依赖，账号模块未改。 | 无已知实质缺口。 |
| Stability | A | 真实命令检查顶层帮助、版本、账号读取、子命令帮助及颜色开关。 | 未运行测试套件或远端操作；不证明远端 API 行为。 |
| Completeness | S | ghacker 已安装，参考图 ASCII 造型和彩色帮助生效，10 个账号可读取，示例已同步。 | 未发布 PyPI 或更新旧版 Homebrew 包，属于范围之外。 |

## Result

- T1: 本机 pipx 从当前项目安装成功；ghacker 无参数及 --help 显示参考图 ASCII 章鱼，强制颜色有 ANSI，NO_COLOR 与 TERM=dumb 无 ANSI；版本、config list、config --help、star --help 均退出 0，账号仍为原有 10 个；入口和 README、网站、CI 示例已更新。
- Review gate: Skipped — See Review Assessment for the recorded exemption
## Review Assessment

- Schema: task-review-assessment/v1
- Level: R1
- State: Current
- Reason: 命令改名及根帮助展示，变化局限于入口和终端输出。
- Snapshot: sha256:64bbec09080e3b8ba8fb0b9ab96cc5cc2d47252b2c665400f914a4ce707f2735，覆盖 pyproject.toml、githubhacker/cli.py、README.md、README_CN.md、index.html、.github/workflows/ci.yml 的路径与内容
- Evidence: Execution Log 002 及真实本机 ghacker 命令检查。
- Result clarity: 用户已确认命令名及截图 ASCII 章鱼，主命令和顶层帮助结果明确。
- Bounded impact: 仅根 TyperGroup、console script 与示例；storage 和 API 调用未改。
- Low risk: 终端展示和可重新安装的本地入口，未修改账号数据或执行远端操作。
- Sufficient verification: 真实已安装命令覆盖空参数、帮助、颜色开关、版本、账号列表、子命令帮助，git diff --check 通过。
- Task fingerprint: 9a858c226fccadfd4c1cc4e6e31d85f80b4e06dcbcc60108513ac2ef0f43998d

## Verification

- Passed: 最终安装版本 ghacker、--help、--version、config list、config --help、star --help 全部退出 0；仅顶层帮助包含章鱼；最终六个文件内容 SHA256 已记录；未运行单元测试。
