# 正常影视 + 4K 采集源订阅（FongMi / 影视TV）

由 SikROo/huangguo-spider 与 SikROo/tv18-4k-sources 两库去重整合、按内容重新分类；v3 起把 4K 拆成「直连」与「网盘」两个独立订阅。

## 订阅地址（v3，全新版本）

| 用途 | 地址 |
|---|---|
| 正常影视采集（46 站） | `https://cdn.jsdelivr.net/gh/SikROo/movie-sources@v3/movie.json` |
| **4K 直连**（2 个实测采集 + 3 个直连蜘蛛，共 5 站） | `https://cdn.jsdelivr.net/gh/SikROo/movie-sources@v3/4k_direct.json` |
| **4K 网盘**（16 个网盘蜘蛛） | `https://cdn.jsdelivr.net/gh/SikROo/movie-sources@v3/4k_pan.json` |
| 全都要（46 + 2 + 19 = 67 站） | `https://cdn.jsdelivr.net/gh/SikROo/movie-sources@v3/all.json` |

> 旧的 `@v1` / `@v2` 链接已废弃（对应 tag 已删除），请统一改用 `@v3`。

## 4K 直连 / 网盘怎么分

- **4k_direct.json（免网盘）**
  - `⭐巨量4K专区`、`⭐淘片资源(含4K)`：2026-12-19 实测直连，播放地址为 m3u8 直链，无需网盘登录。
  - `❤立播`、`❤Emby`、`❤Emby001`：旧库标注为直连蜘蛛；其中 Emby / Emby001 需自备 Emby 服务器（未配置时列表为空），立播为直连 HLS（蜘蛛另挂网盘 Tab）。蜘蛛为加固 jar，播放形态建议在 App 内实测。
- **4k_pan.json（网盘）**
  - 花卷、玩偶、观影、七味、盘库、虎斑、木偶、多多、快影、蜡笔、闪电、剧透、原盘、蜗牛、盘迷、逸动（16 站）：播放走夸克 / UC / 115 等网盘，需扫码登录，夸克一般需 88VIP/SVIP。

## 标注规则

- 普通采集站名带 **⭐** = 2026-12-19 本机直连返回正常 JSON / 播放直链；不带 ⭐ = 需挂代理或直连波动。
- **❤** = 4K 蜘蛛标注为直连播放、不经网盘；**☁** = 4K 蜘蛛走网盘。
- 4K 蜘蛛的 ❤/☁ 分类沿用旧库公开资料，jar 加固无法静态验证每个 csp 实现，App 实测若有出入可反馈调整。

## 说明

- ⭐ 为 2026-12-19 北京联通直连探测结果，含运营商波动，客户端实测可能不同。
- 4K 蜘蛛 jar 与 md5 沿用 tv18-4k-sources@v2 已校验版本。
- 黄果短剧 spider（huangguo_web_spider.js）属旧库 huangguo-spider 专属脚本，仍在旧库维护，未迁入本库。
- 旧仓库 huangguo-spider、tv18-4k-sources 保留不删。
