# Router for Shadowrocket

Shadowrocket 黑名单模式路由规则（广告拦截 + 境外代理分流），开箱即用，支持订阅更新。

## 规则构成

| 类别 | 数量（约） | 说明 |
| ---- | ---- | ---- |
| REJECT | 16,000+ | 广告、追踪、统计域名，直接拦截 |
| PROXY | 5,600+ | 境外网站、AI 服务、Telegram 等常见被墙域名 |
| FINAL | 1 | 兜底规则为 `DIRECT`，未命中的流量全部直连 |

黑名单模式：**只对规则命中的域名生效**，其余流量不经代理，国内网络体验不受影响。

名单由 [gfwlist](https://github.com/gfwlist/gfwlist)（被禁网站清单）反向翻译而来：被禁网站收录进代理名单，仅命中才走代理，其余站点全部直连。不定期更新。

规则包含但不限于：

- Google / YouTube / Telegram / Twitter(X) / Instagram / TikTok / Reddit / Wikipedia 等境外服务
- ChatGPT / OpenAI / Meta AI / Claude / Gemini 等国内外 AI 服务
- 综合性反广告域名列表（含百度、新浪、爱奇艺等国内厂商的推广与统计域名）

## 订阅地址

| 线路 | 地址 |
| ---- | ---- |
| GitHub Raw（推荐） | `https://raw.githubusercontent.com/ZhaoEli/router-for-shadowrocket/main/router.conf` |
| jsDelivr CDN（国内可达性更好，有缓存延迟） | `https://cdn.jsdelivr.net/gh/ZhaoEli/router-for-shadowrocket@main/router.conf` |

## 使用方法

1. 打开 Shadowrocket，进入「配置」页
2. 点击右上角 `+`，选择「从 URL 下载」（或输入链接添加）
3. 粘贴上方任一订阅地址，下载后选中该配置即可生效

配置内已内置 `update-url`，后续在配置列表中长按该条目选择「更新」，即可拉取最新规则。

## 更新说明

- 仓库更新：规则不定期维护，Push 到 `main` 分支后订阅链接即为最新
- 用户更新：直接在 Shadowrocket 中更新配置即可获取最新版本

## 致谢

本仓库规则基于 [@h2y](https://github.com/h2y) 的开源项目 [Shadowrocket-ADBlock-Rules](https://github.com/h2y/Shadowrocket-ADBlock-Rules)（[sr_top500_banlist_ad.conf](https://h2y.github.io/Shadowrocket-ADBlock-Rules/sr_top500_banlist_ad.conf)）衍生，并在此基础上增补维护。感谢原作者的开源分享！

## 声明

- 规则文件本身不包含任何代理服务器信息（节点、密码等），安全性可自行审查
- 仅供学习与网络访问效率优化使用，请遵守所在地法律法规
- 如有规则误伤或建议，欢迎提 Issue / PR

## License

[MIT](./LICENSE)
