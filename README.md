# tML Pocket 渲染器插件

在 Android ARM64 设备上安装所需的 APK。可以同时安装多个插件，然后在 tML Pocket 启动器的「设置 → 游戏渲染」选择 SDL3 和对应的渲染模式。MobileGL 和 DXVK 需要支持对应后端的启动器版本。

[插件打包源码](https://github.com/FireworkSky/tML-Pocket-Renderer-Plugins) · [Gradle 模块清单](https://github.com/FireworkSky/tML-Pocket-Renderer-Plugins/blob/main/settings.gradle.kts) · [构建说明](https://github.com/FireworkSky/tML-Pocket-Renderer-Plugins#readme)

| 渲染器 | 渲染路径 | 下载 |
| --- | --- | --- |
| GL4ES 1.1.7 | 桌面 OpenGL → OpenGL ES | [ARM64 APK](https://github.com/FireworkSky/tML-Pocket-Renderers/releases/latest/download/tml-gl4es-arm64.apk) |
| DXVK Native 3.2.1 | D3D11 → Vulkan 1.3 | [ARM64 APK](https://github.com/FireworkSky/tML-Pocket-Renderers/releases/latest/download/tml-dxvk-arm64.apk) |
| ANGLE 2f91cb5f（Android 9+, Vulkan） | OpenGL ES → ANGLE | [ARM64 APK](https://github.com/FireworkSky/tML-Pocket-Renderers/releases/latest/download/tml-angle-arm64.apk) |
| MobileGL 26.11-alpha.2 | 桌面 OpenGL → DirectGLES（实验性） | [ARM64 APK](https://github.com/FireworkSky/tML-Pocket-Renderers/releases/latest/download/tml-mobilegl-arm64.apk) |
| MobileGlues 2.0.1.1 | 桌面 OpenGL → OpenGL ES 3.2 | [ARM64 APK](https://github.com/FireworkSky/tML-Pocket-Renderers/releases/latest/download/tml-mobileglues-arm64.apk) |

v1.0.0 的测试记录：在 Adreno 740 上，DXVK 搭配 Turnip 已通过 tModLoader 首帧测试。该设备使用系统驱动测试 DXVK 时，Vulkan 图形管线创建失败。

每个插件的库清单记录在仓库根目录的 JSON 文件中。安装包校验值见 [SHA256SUMS](SHA256SUMS)，上游项目和授权文本见 [licenses](licenses)。
