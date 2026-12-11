# 修复 README SOP 合规缺项并推送

| Field | Value |
| --- | --- |
| Status | In Progress (2026-12-11 15:52) |
| Kind | Task |

## Target

- [ ] T1: 英文默认 README 与九种完整译本、导航及品牌统一，补足真实核心使用展示并统一 Python 版本声明
- [ ] T2: 按既有许可声明补齐许可证与品牌说明，配置并验证 GitHub Social preview，核对实际渲染
- [ ] T3: 完成必要检查，提交并推送远端，准确记录无法完成的项目

## Scope

修复本会话列出的 README SOP 缺项，使用英文根入口及九种完整译本，保留旧链接、既有章鱼品牌与 MIT 声明；更新网站品牌、Python 元数据与实际安装所需依赖；配置 Social preview 并推送。不运行单元测试，不改账号业务逻辑，不发布 PyPI。

## Plan

1. 已生成十种完整版本、兼容入口、隔离示例数据上的真实 CLI 演示及统一网站品牌。
2. 已补齐 MIT 正文与 Python 3.10 声明，修复干净安装缺少 click 的根因并限定兼容 Typer 范围。
3. 已上传与核验远端 Social preview，并检查十语渲染及英文移动端深浅色。
4. 提交推送，检查 CI、公开仓库与 Pages，再写最终结果和评估。

## Decisions

用户明确要求修复上一轮全部缺项并推送；本轮英文及其他语言正文属于该明确要求。许可证沿用项目元数据和历史 README 的 MIT 声明。真实 CLI 演示只使用隔离临时 HOME 内的虚构账号与无效占位令牌，演示本地列举和删除，不执行远端写操作。

## Execution Log

### 001 — 文档与品牌

英文根 README 和九种完整译本已生成；每份九个正文章节、十语互链与16条命令，代码示例一致。旧 README_CN.md 与 docs/i18n/en/README.md 保留为兼容入口。网站改用章鱼 Logo、ghacker 名称、英文定位和正确的项目路径，修正并行执行等不准确描述。新增 account-demo 的 SVG、PNG 与文字记录。

### 002 — 许可证、构建与依赖

补齐既有 MIT 声明的 LICENSE 正文，pyproject 关联文件并统一 Python >=3.10。首次无隔离构建因旧 venv 缺 setuptools 失败，改用标准隔离构建成功。检查旧 CI 日志发现直接导入 click 但元数据未声明，且新 Typer 不再传递安装 click。补充 click>=8.1,<9 并限定 typer<0.25；全新临时 venv 安装成功，解析为 Typer 0.24.2、Click 8.5.1，帮助、版本、子命令帮助与 pip check 均成功。未改业务源码。

### 003 — 渲染与远端分享封面

十语 Markdown 经 GitHub API 渲染成功，浏览器检查每份九章节、一命令表和七张图片全部加载，无页面横向溢出。英文 390px 深浅色截图均已查看，网站桌面及390px截图、图片与品牌已检查。230处相对引用、锚点及图片路径通过检查，SVG 可解析；封面1280x640，演示1068x538。已通过仓库设置上传专属英文封面；公开 og:image 与 twitter:image 指向 repository-images 同一地址，返回图像已下载查看确认为预期封面。未运行单元测试或远端 Star、Watch、Fork。
