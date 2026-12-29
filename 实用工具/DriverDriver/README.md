# Driver Driver

跟踪 GitHub 上的 GPU 驱动更新，按开发者整理 ZIP 文件，还可以记录每款游戏用哪个版本运行得好。驱动要在支持导入自定义 GPU 驱动的模拟器里选择，不会替换安卓系统驱动。

- 来源：[Chosen Man Studio / Driver Driver](https://github.com/chosen-man/driver-driver) · [APK 使用条款](https://github.com/chosen-man/driver-driver/blob/main/LICENSE)（免费使用，专有许可）
- [下载 v0.9.4 原版 APK](https://github.com/chosen-man/driver-driver/releases/download/v0.9.4/Driver-Driver-v0.9.4.apk) · [版本说明](https://github.com/chosen-man/driver-driver/releases/tag/v0.9.4) · [简体中文图文指南](https://github.com/chosen-man/driver-driver/blob/main/docs/start/zh-Hans.md)
- 包名：`com.ubercharged.driverdriver` · versionCode 14 · 3.93 MiB
- 系统要求：Android 8.0 及以上。具体驱动对 GPU 和系统版本另有要求。
- SHA-256：`171c5fc957ccdcc9fc05706e6d1715d8f876f7b5f201acd00df4ea164b001f8d`

## 在电视上使用

用遥控器方向键移动焦点，按确认键选择。首次使用可选「简易」模式，想自己关注开发者则选「高级」。如果没有合适的驱动，建议继续使用系统驱动。Turnip 适用于受支持的 Adreno GPU，不能用于 Mali。

## 测试记录

2026-12-30 07:10（北京时间），Android TV 14 模拟器，1920 × 1080。通过电视启动入口打开简体中文版，用方向键和确认键进入开发者列表。虚拟 GPU 没有匹配项，应用提示保留系统驱动。未在实体电视上测试游戏或驱动兼容性。

测试用 APK 来自上方官方 GitHub Release，签名及 SHA-256 校验通过。ClamAV 1.5.5 扫描该 APK 未发现威胁。检查范围仅限这个版本的 APK，不包括第三方驱动。

![高级模式显示虚拟 GPU 没有匹配的驱动](01-tv.png)

![用遥控器打开的开发者列表](02-creators.png)
