# 正常影视 + 4K 采集源订阅（FongMi / 影视TV）

由 SikROo/huangguo-spider 与 SikROo/tv18-4k-sources 两库去重整合、按内容重新分类而来。

## 订阅地址（v1）

| 用途 | 地址 |
|---|---|
| 正常影视采集（46 站） | `https://cdn.jsdelivr.net/gh/SikROo/movie-sources@v1/movie.json` |
| 纯 4K 蜘蛛（19 站） | `https://cdn.jsdelivr.net/gh/SikROo/movie-sources@v1/4k.json` |
| 全都要（正常影视 + 4K，65 站） | `https://cdn.jsdelivr.net/gh/SikROo/movie-sources@v1/all.json` |

## 标注规则

- 普通采集站名带 **⭐** = 直连返回正常 JSON；不带 ⭐ = 需挂代理/VPN。
- **❤** = 4K 直连播放、不经网盘（立播、Emby、Emby001）。
- **☁** = 4K 走网盘（夸克/UC/115 等），需扫码登录、部分需会员。
- 正常影视 46 站中 **18** 个直连可用（⭐）；4K 共 19 站（❤3 / ☁16）。

## 说明

- 4K 蜘蛛 jar 与 md5 沿用 tv18-4k-sources@v2 已校验版本；❤/☁ 分类依据站点定位与公开资料，App 内实测若有出入可反馈调整。
- 黄果短剧 spider（huangguo_web_spider.js）属旧库 huangguo-spider 专属脚本，仍在旧库维护，未迁入本库。
