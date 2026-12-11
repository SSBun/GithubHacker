# ghacker 品牌与展示素材

项目沿用紫色头部、青色终端眼镜与蓝青色腕足的 ASCII 章鱼。README、网站导航及分享封面使用同一品牌。

| 资源 | 用途 | 尺寸与来源 |
| --- | --- | --- |
| [ghacker-logo.svg](ghacker-logo.svg) | README 与网站 Logo；可编辑源文件 | 512 × 512，原生 SVG 字符排版 |
| [ghacker-logo.png](ghacker-logo.png) | Logo 位图副本 | 512 × 512 |
| [account-demo.svg](account-demo.svg) | 首屏真实 CLI 本地账号管理演示 | 1068 × 538，Rich 记录真实输出 |
| [account-demo.png](account-demo.png) | 演示位图副本 | 1068 × 538 |
| [account-demo.txt](account-demo.txt) | 可访问的演示文字记录 | 与图中输出对应 |
| [terminal-help.svg](terminal-help.svg) | 顶层帮助展示 | 1238 × 978，真实 `ghacker --help` 输出 |
| [terminal-help.png](terminal-help.png) | 帮助展示位图副本 | 1238 × 978 |
| [social-preview.svg](social-preview.svg) | 英文社交分享封面的可编辑源文件 | 1280 × 640，独立排版 |
| [social-preview.png](social-preview.png) | GitHub Social preview 上传文件 | 1280 × 640，PNG，小于 1 MB |

## 真实演示的范围

账号演示由当前源码在 macOS / Python 3.14 的隔离临时 HOME 中运行。预置两个虚构账号记录，令牌均为不可用的 `DEMO_NOT_A_TOKEN`，依次执行 `ghacker config list`、`ghacker logout work`、`ghacker config list`。

展示证明本地别名列举与删除的实际行为，不证明 GitHub 认证、远端状态或 API 写操作。演示未读取私人账号配置，也没有执行远端 Star、Watch 或 Fork。临时目录在捕获后删除。示例数据的身份不是实际账号。

SVG 为可编辑源文件，PNG 从 SVG 栅格化。字符排版需保留 `white-space: pre`。旧 `icon*.png`、`favicon*.png` 和 `og-image.png` 保留供历史链接使用，网站当前入口采用新章鱼素材。

## Social preview 已配置

本次已通过仓库 Settings → General → Social preview 上传英文封面。公开仓库的 `og:image` 与 `twitter:image` 均已指向同一张专属图片：

https://repository-images.githubusercontent.com/1175672516/78ffffc6-3c8f-431e-8e27-3216d03c65ff

已下载并查看返回图像，确认是章鱼、ghacker 名称和英文定位的 1280 × 640 封面。此处记录的是当前远端结果；重新上传后地址可能变化。第三方分享缓存的刷新时间不受仓库控制。

[网站首页](../../index.html) 使用仓库中的封面副本；GitHub Pages 部署与仓库 Social preview 是不同发布路径，应分别核对。

## 许可与维护

仓库自行制作的章鱼 Logo、封面和文档使用项目既有的 [MIT 许可](../../LICENSE)。第三方字体、图标和服务保留其各自条款，不表示第三方背书，也不授予独占商标权。品牌变更时同步 SVG、PNG、各语言 README 和网站。

参考：[GitHub Social preview 官方说明](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repositorys-social-media-preview)。
