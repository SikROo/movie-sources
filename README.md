# 正常影视 + 4K 采集源订阅（FongMi / 影视TV）

由 SikROo/huangguo-spider 与 SikROo/tv18-4k-sources 两库去重整合、按内容重新分类而来；v2 起新增免网盘直连 4K 采集源。

## 订阅地址（v2）

| 用途 | 地址 |
|---|---|
| 正常影视采集（46 站） | `https://cdn.jsdelivr.net/gh/SikROo/movie-sources@v2/movie.json` |
| 直连 4K 采集（2 站，v2 新增） | `https://cdn.jsdelivr.net/gh/SikROo/movie-sources@v2/4k_direct.json` |
| 纯 4K 蜘蛛（19 站） | `https://cdn.jsdelivr.net/gh/SikROo/movie-sources@v2/4k.json` |
| 全都要（46+2+19=67 站） | `https://cdn.jsdelivr.net/gh/SikROo/movie-sources@v2/all.json` |

> v1 订阅（`@v1`）仍可使用，内容为 46+19=65 站；新增直连 4K 源请改用 `@v2`。

## 标注规则

- 普通采集站名带 **⭐** = 2026-12-19 本机直连返回正常 JSON / 播放直链；不带 ⭐ = 需挂代理或直连波动。
- **❤** = 4K 蜘蛛直连播放、不经网盘（立播、Emby、Emby001；其中 Emby 需自备服务器）。
- **☁** = 4K 蜘蛛走网盘（夸克/UC/115 等），需扫码登录、部分需会员。

## v2 更新（2026-12-19）

- 新增 `4k_direct.json`（type:1 采集站，播放地址为 m3u8 直链、免网盘）：
  - **⭐巨量4K专区**（api.juliang.live）：直连约 0.6s，4K 片库（多条 remarks 为 4K），播放走 jimaoys 直链 HLS。
  - **⭐淘片资源(含4K)**（taopianapi.com）：直连，主线路 m3u8 直链，含少量 4K 片（无独立 4K 分类，以普通高清为主）。
- 未纳入：星光4K（xkykmovie.com）首页有“4K超清”，但本机直连 SSL 超时、需代理；360zyzz / 大众采集 / 分享爬虫等检索命中的“4K”为剧名或年份误命中（如“24k”“2024KBS”），或直连不稳；牛牛 / 红牛 / 鸭鸭等与现有源重复。
- 4K 蜘蛛（`4k.json`）的 ❤/☁ 分类仍沿用旧库公开资料；jar 加固无法静态验证每个 csp 实现，建议在 App 内实测后反馈调整。

## 说明

- ⭐ 为 2026-12-19 北京联通直连探测结果，含运营商波动，客户端实测可能不同；代理可用但直连不通的源保留在普通库但不加星。
- 4K 蜘蛛 jar 与 md5 沿用 tv18-4k-sources@v2 已校验版本。
- 黄果短剧 spider（huangguo_web_spider.js）属旧库 huangguo-spider 专属脚本，仍在旧库维护，未迁入本库。
- 旧仓库 huangguo-spider、tv18-4k-sources 保留不删。
