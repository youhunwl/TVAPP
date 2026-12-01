## 猫窝 Meow

猫窝 Meow 是一个**跨端影视客户端宿主**：手机、电脑、电视、NAS 同源同进度，支持弹幕、直播、片库与本地播放。它本身不提供影片，也不附带站点配置，解决的是「同一份内容源，怎么在各端都能跑」这件事。

TV 端基于 Android WebView + 端内 JVM 宿主，可直接导入 FongMi / TVBox / CatVod 生态的源包（站点清单 + 爬虫包），也支持 JS / PY 扩展源；站点配置由用户自行导入。

- 项目主页：https://github.com/upchr/meow
- 文档站：https://upchr.github.io/meow/
- 开源协议：Apache-2.0
- 作者：upchr

## 下载地址

> 当前版本 **v1.3.8**，到 Releases 页面下载 **MeowTV_02_tv_1.3.8.apk**（Android TV，需 Android 6.0+）：
> **https://github.com/upchr/meow/releases/tag/release-v1.3.8**

## 来源与安全性说明

- 项目完全开源，源码见 https://github.com/upchr/meow ，任何人均可审计。
- 应用不内置任何影视内容或站点数据；影视内容、站点配置与弹幕数据均来自第三方，由用户自行导入；本项目只提供播放与加载能力，用户自行承担合规责任。
- 运行时只申请 `MANAGE_EXTERNAL_STORAGE`（本地片库文件读取）与 AndroidX 自动生成的 `DYNAMIC_RECEIVER_NOT_EXPORTED_PERMISSION`，不含通讯录、短信、电话、定位、悬浮窗等敏感权限。
- Release 包由 GitHub Actions 从上述公开源码构建。

## 测试截图

| 首页 | 搜索（含结果） | 详情（选集） |
| --- | --- | --- |
| ![首页](screenshots/01-home.jpg) | ![搜索](screenshots/02-search.jpg) | ![详情](screenshots/03-detail.jpg) |

| 点播（含弹幕） | 我的收藏 | AI 助手（对话） |
| --- | --- | --- |
| ![点播](screenshots/04-play.jpg) | ![收藏](screenshots/06-favorites.jpg) | ![AI](screenshots/07-ai.jpg) |

| 设置 |
| --- |
| ![设置](screenshots/05-settings.jpg) |

## 测试信息

- 测试时间：2026-11-27（截图更新 2026-12-01）
- 截图说明：均为 Android TV 端实装运行截图（横屏，本机网关模式，55 个可用源）；AI 助手页为 Web 端同源界面。
- 测试内容：首页浏览、带结果的搜索（407 条）、影片详情与选集（36 集）、点播播放（弹幕渲染）、收藏列表、AI 助手对话、设置页；各页面正常渲染与交互。
