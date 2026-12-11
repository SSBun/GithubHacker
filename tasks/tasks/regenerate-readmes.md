# 按 SOP 重写 README 与章鱼品牌素材

| Field | Value |
| --- | --- |
| Status | Completed (2026-12-10 10:40) |
| Kind | Task |

## Target
- [x] T1: 按 README SOP 重写项目 README，准确说明 ghacker 与已发布版本的区别，同步适用语言导航、徽章和真实终端展示。
- [x] T2: 沿用已选章鱼品牌，制作专属 Logo 和社交分享封面，核对图片尺寸、链接和显示效果；明确远端 Social preview 的实际配置状态。

## Scope

重写 README.md 与 README_CN.md，均使用中文；保留明确的两入口导航，不生成不允许的外语文档。制作可编辑的章鱼 SVG、终端展示和分享封面 PNG，并核对相关网站分享元数据。保留已有源码修改，不发布、不推送、不修改远端仓库设置。

## Plan

1. 核对 CLI、存储、已发布分发包和徽章资源。
2. 用现有 ASCII 章鱼制作本地品牌素材、真实帮助展示、专门排版的分享封面。
3. 重写中文文档，检查相对链接、GitHub Markdown 渲染、徽章和深浅背景。
4. 记录证据、已知限制与远端 Social preview 待配置状态并验收。

## Decisions

用户已确认上轮完整目标。受项目中文规则约束，本轮不交付十种语言。采用原有 ASCII 黑客章鱼，不改变 CLI 功能。Logo 与封面使用 SVG 原生绘制，无需 AI 位图生成。

## Execution Log

### 001 — 事实核对

PyPI 0.3.0 sdist 的 entry_points.txt 仍为 github-hacker；本地 pyproject.toml 提供 ghacker。GitHub API 返回仓库公开、默认 main，无 latest release、无 LICENSE。项目元数据标记 MIT，但不等于已存在许可文件。原 og-image.png 是 630 × 630 单图标，和网页声称的 1200 × 630 不符。存储明文写入 ~/.githubhacker/accounts.json；批量操作按账号顺序执行。fork -a 的 CLI 调用与管理函数签名不匹配，应在文档提示而不修改本轮代码。

### 002 — 文档与素材

README.md 为中文权威入口，README_CN.md 保留中文导航，原 HEAD 英文全文保存到 docs/i18n/en/README.md 并加历史版本提示，避免新增翻译或两份中文正文竞争。已交付章鱼 Logo、真实帮助展示和专门排版的社交封面，分别有 SVG 与 PNG；封面 1280 × 640、340755 字节。网站源码仅同步分享图片元数据，未部署。

### 003 — 渲染与边界检查

GitHub Markdown API 对主 README、中文导航与素材说明均返回 200。使用返回 HTML 和 GitHub Markdown CSS 在 ego-browser 查看深浅色与 390px 移动宽度；四枚徽章经 GitHub Camo 代理均可加载，布局无水平溢出。修正 SVG ASCII 空格折叠和徽章竖排。29 个相对引用和标题锚点均有效；三份 SVG 能解析，三份 PNG 能解码，封面 640 × 320 缩略后项目名与定位可读。README views 明示是图片请求计数。

GitHub 仓库当前 og:image 和 twitter:image 均指向默认仓库卡片，返回图像已查看；本轮未上传新封面。十语言因已接受中文约束未实施。没有运行单元测试或任何账号远端写操作。

## Task Summary

**项目文档**：[项目根目录](../../) 重写中文 README 首屏、安装、命令、配置、限制和许可状态，保留 README_CN.md 导航；[历史英文文档](../../docs/i18n/en) 保存原 HEAD 版本并明确未同步。

**品牌与演示**：[图片资源](../../assets/images) 新增 ASCII 章鱼 Logo、真实 CLI 帮助展示、1280 × 640 分享封面的 SVG 与 PNG，以及素材来源和远端配置状态说明。

**网站分享信息**：[网站首页](../../index.html) 更新本地源码的绝对分享图地址、实际尺寸、图片替代文字与 Twitter 卡片信息，保留原有非本任务改动。

## Self Assessment

| Dimension | Grade | Basis and evidence | Limitations |
| --- | --- | --- | --- |
| Simplicity | S | 采用一份中文权威正文与兼容导航，SVG 原生字符排版，未新增项目依赖或修改业务代码。 | 无已知实质结构缺口。 |
| Stability | A | GitHub Markdown API、深浅色与移动宽度预览、四枚徽章实际加载、29 个本地引用、SVG/PNG 解码及 diff 检查均成功。 | 未推送，不能声称公开仓库最终页面或网站部署已验证；外部徽章状态会变化。 |
| Completeness | S | 已接受的中文文档范围、历史英文保留、专属章鱼、真实展示、分享封面和远端状态说明均已交付。 | 十语言和 GitHub 封面上传明确不在本轮授权范围；没有声称全套 SOP 已上线。 |

## Result

- T1: README.md 已重写为中文权威入口，README_CN.md 为兼容导航，原 HEAD 英文文档保存在 docs/i18n/en/README.md。PyPI 0.3.0 的旧命令由 sdist entry_points.txt 核实。GitHub Markdown API 对三份新正文返回 200；四枚徽章通过真实渲染与 Camo 加载，29 个本地引用和标题锚点有效；真实 CLI 帮助及版本已检查。
- T2: 交付 ASCII 章鱼 Logo、真实终端展示、社交封面的 SVG 与 PNG；封面 1280x640、340755 字节，640x320 缩略可读，深浅色及 390px 预览无横向溢出。网站本地 OG/Twitter 元数据已同步；已查看 GitHub 当前默认卡片并明确远端 Social preview 未配置。
- Review gate: Skipped — See Review Assessment for the recorded exemption
## Review Assessment

- Schema: task-review-assessment/v1
- Level: R1
- State: Current
- Reason: 文档、静态 SVG/PNG 与网站分享元数据变更，无业务逻辑和远端写入。
- Snapshot: sha256:e257cc707e0e5ac94ae8a45419a8b1f56e87f59cd268162b8ac819269283ab6f；按 README.md、README_CN.md、docs/i18n/en/README.md、assets/images/README.md、ghacker-logo.svg/png、terminal-help.svg/png、social-preview.svg/png、index.html 的路径及内容计算。
- Evidence: Execution Log 001-003，GitHub Markdown API 渲染及 ego-browser 预览、29 个本地引用检查、图片解析及 CLI 只读命令观察。
- Result clarity: 中文范围与远端设置边界经用户确认，章鱼品牌延续既有选择。
- Bounded impact: 只改文档、独立静态素材和首页分享 meta；已有 CLI 与打包改动保持原样。
- Low risk: 本地可回退，无发布、权限、账号状态和许可证变更；已说明历史内容与已知限制。
- Sufficient verification: 核对实际源码和 PyPI 包入口，徽章加载、Markdown 渲染、深浅色和移动宽度、图片尺寸与引用均有直接观察。
- Task fingerprint: ce5766764ee89b35e6cd52723398a9ab49967f349c8d901700012e9c8fb65b3c

## Verification

- Passed: 最终 11 个文件 SHA256 已冻结，git diff --check 与 task check 通过；SVG/PNG 可解析，封面小于 1MB；未运行单元测试，未发布、部署或上传远端封面。
