# TVBee 助手

电视装机工具，支持拼音首字母查找、四位口令装机、六位码远程推送和本地 APK 管理。

- 项目来源：[aitvbee/tvbee-sender](https://github.com/aitvbee/tvbee-sender)（MIT）
- 电视版：[下载 v1.1.0 原版 APK](https://github.com/aitvbee/tvbee-sender/releases/download/v1.1.0/TVBee-v1.1.0-tv.apk) · [版本说明](https://github.com/aitvbee/tvbee-sender/releases/tag/v1.1.0) · [后续版本](https://github.com/aitvbee/tvbee-sender/releases/latest)
- 包名：`app.tvbee.send` · versionCode 11 · 1.98 MiB
- 兼容性：Android 4.4 及以上（API 19），armeabi-v7a / arm64-v8a
- SHA-256：`acec06cbde63156a22f40afc92734c71f7c2ee08ea2f17d2509c911301580a9c`

只接收可信来源的安装包。远程推送需要网络，能否安装取决于电视系统的权限与限制。

## 测试记录

2026-12-24 14:11（北京时间），MuMu 模拟器，Android 12，横屏 1800 × 1080。通过电视启动入口打开 v1.1.0。从口令页用方向键切换到「查询」，选中拼音首字母 Y 后显示匹配的应用列表。

安装包取自上述 GitHub Release，未经修改。SHA-256 与发布文件的摘要一致，Microsoft Defender 扫描未发现威胁。检查范围限于本页所列 APK。

![拼音首字母查询结果，v1.1.0 测试截图](01-test.png)

## 补充界面

我的应用（TVBee 官网功能示例），界面可能随版本变化。

![我的应用（TVBee 官网功能示例）](02-feature.jpg)
