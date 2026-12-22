# 拾光影殿 · Public Domain Cinema

[English](README.md)

🌐 **在线演示：** https://videos.loc.cc/
一座永不落幕的公共领域电影院：在线欣赏诺斯费拉图、大都会、将军号等公版经典，内容自动同步 Internet Archive，每次造访皆有新意。单文件、零后端。

> 📸 界面截图待补充（screenshot placeholder）——部署后将首页截图放入 `docs/screenshots/` 并在此引用。

## 功能

- 今日放映自动策展 + 每日自动生长的公版片库
- 影史上的今天、世纪长廊（电影第一百年）、冷知识放映机
- 公版年份计算器：判断作品版权是否届满
- 键盘快捷键、单文件 index.html，零构建、零后端

## 一键部署

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/clouddrive-code/public-domain-cinema)

点击按钮，Cloudflare 会把仓库复制到你的 GitHub 账号并部署为静态站点（`wrangler.jsonc` 已配置 Workers 静态资源）。部署完成后在 Cloudflare 控制台绑定自己的域名即可。

## 手动部署（Cloudflare Pages）

1. Fork / 下载本仓库；
2. Cloudflare 控制台 → Workers & Pages → 创建 Pages 项目 → 连接 Git 仓库（或直接上传）；
3. 构建命令留空，输出目录填 `/`（根目录即 `index.html`）；
4. 部署完成，绑定自定义域名（可选）。

本地预览：`npx wrangler dev` 或任意静态服务器打开 `index.html`。

## 数据与致谢

内容来源：[Internet Archive](https://archive.org) 公共领域影像典藏。影片为公共领域作品，版权状态可能因地区而异，商用前请自行核对。

感谢 Cloudflare Pages / Workers 提供静态托管。

## 联系与赞助

- **联系开发者**：[alexkunde2001@outlook.com](mailto:alexkunde2001@outlook.com)

| 网络 | 地址 |
| --- | --- |
| Ethereum | `0xab6a74B217D0F1A35c46dcfa5298cE0edB8676dD` |
| Polygon | `0xab6a74B217D0F1A35c46dcfa5298cE0edB8676dD` |
| Bitcoin | `bc1qhn4m5674pkrapty3m9euycf63vvrc25828wdk0` |
| Solana | `37zrfoYkB6RLjmKHdvgHhZmRQs62NCiTq6gnHdPhCGy6` |
| Tron | `TUgimJHWz7bpVF9J8wha7n6QtQD3TsioY1` |

## 许可证

MIT，见 [LICENSE](LICENSE)。第三方内容版权见上文数据来源说明。
