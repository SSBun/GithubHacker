# ghacker 品牌与展示素材

本轮素材沿用命令行中已选定的 ASCII 黑客章鱼：紫色头部、青色终端眼镜和蓝青色腕足。章鱼 Logo 下方不附加项目名；分享封面单独排版项目名和定位。

| 资源 | 用途 | 尺寸与来源 |
| --- | --- | --- |
| [ghacker-logo.svg](ghacker-logo.svg) | README 首屏 Logo，可编辑源文件 | 512 × 512；原生 SVG 字符排版 |
| [ghacker-logo.png](ghacker-logo.png) | Logo 位图副本 | 512 × 512；从 SVG 栅格化 |
| [terminal-help.svg](terminal-help.svg) | README 的真实终端展示 | 1238 × 978；记录本机 `ghacker --help`，由 Rich 导出 |
| [terminal-help.png](terminal-help.png) | 终端展示位图副本 | 1238 × 978；从 SVG 栅格化 |
| [social-preview.svg](social-preview.svg) | 社交分享封面的可编辑源文件 | 1280 × 640；独立设计的章鱼、项目名与定位排版 |
| [social-preview.png](social-preview.png) | 上传到 GitHub 的分享封面 | 1280 × 640；PNG，小于 1 MB |

## 核对记录

- README 使用 SVG，展示文字为可读字符；Logo 使用固定深蓝底板以适配深浅背景。
- 终端展示来自本机安装的 `ghacker --help`，包含真实选项与命令列表，没有账号数据或令牌。导出使用 Rich，不代表新增 GUI。
- 封面保持关键内容远离边缘；检查了原尺寸和 640 × 320 缩略图。
- PNG 为浏览器栅格化导出，SVG 为权威源文件。ASCII 排版必须保留 `white-space:pre`，否则浏览器可能折叠字符间空格。
- 现有 `icon*.png`、`favicon*.png` 和 `og-image.png` 是历史网站资源，本轮保留，不把它们当作新章鱼 Logo 或分享封面。

## GitHub Social preview：待配置

已制作上传文件，但本轮没有修改远端仓库设置。

核对时，GitHub 仓库页面的 `og:image` 与 `twitter:image` 均指向 GitHub 自动生成的仓库卡片；已查看返回图片，仍为默认预览。因此，素材完成不等于 GitHub Social preview 已生效。

获得远端设置授权后，在仓库 **Settings → General → Social preview** 上传 [social-preview.png](social-preview.png)。保存后需要重新检查仓库页面元数据与返回图片；第三方平台可能继续使用缓存。

本地 [网站首页](../../index.html) 的 `og:image` 和 `twitter:image` 已改为新封面的绝对地址，尺寸为 1280 × 640。只有提交并部署这些资源后，公开网站地址才会返回新图片；这也不会自动更改 GitHub 仓库自身的 Social preview。

GitHub 官方当前建议 1280 × 640，支持 PNG、JPG、GIF，文件小于 1 MB。参见[官方说明](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/customizing-your-repositorys-social-media-preview)。

## 维护与许可

修改品牌时同步更新 SVG、PNG 和 README；重新捕获真实命令输出时，不要加入私人账号、令牌或路径。

当前仓库元数据声明 MIT，但未提供许可证正文。本轮没有另行指定这些素材的许可条款。
