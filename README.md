# LynkDesk

> 为领克 820A / E03 车机打造的第三方 Android 桌面 —— 把车控、导航、音乐歌词、壁纸和系统工具收进一套顺手的中控界面。

![Platform](https://img.shields.io/badge/platform-Android%209%20%2F%20API%2028-3ddc84?style=flat-square)
![Kotlin](https://img.shields.io/badge/Kotlin-1.9.24-7f52ff?style=flat-square&logo=kotlin&logoColor=white)
![License](https://img.shields.io/badge/license-PolyForm%20Noncommercial%201.0.0-orange?style=flat-square)
![Release](https://img.shields.io/github/v/release/gugugagaLynk/LynkDesk?style=flat-square)

LynkDesk 是一个基于 Kotlin 的第三方车机桌面，主要面向领克 820A / E03 车机（Android 9 / API 28）。

界面按 1920×1080 设计坐标系布局，支持日间 / 夜间模式与自定义壁纸；车控能力通过反射调用 ECARX `AdaptAPI` 与 AOSP `Car` 属性通道，读取不到真车数据时会自动降级为模拟数据，因此普通 Android 设备也能完整体验界面。

---

## 主要特性

### 桌面与视觉

- **场景化首页**：时间、区县天气、车辆状态、音乐歌词、导航引导卡等信息一屏展示
- **多页面布局**：场景页、导航页、音乐页、车辆页、应用抽屉、设置面板
- **自定义壁纸**：支持本地图片、视频、纯色与渐变壁纸，可设置轮播与遮罩
- **日夜模式**：支持手动切换，并可跟随车灯 / 系统模式自动切换
- **毛玻璃视觉**：统一的磨砂卡片与弹窗体系，透明度可调
- **动效反馈**：翻页过渡、按压回弹、开关滑块、弹窗进退场、列表错峰入场
- **卡片自定义**：卡片顺序、显隐、尺寸和样式均可配置

### 天气与信息

- **首页天气**：优先使用高德区域信息定位到区县，支持手动修正区县
- **天气详情**：显示天气、温度区间、体感温度、湿度、降水概率、风向风力、海拔
- **天气源**：Open-Meteo，支持本地缓存与断网展示
- **状态栏**：位置、区县天气、蓝牙、Wi‑Fi、信号、油量、时钟
- **油价与海拔**：油价信息、GPS / 气压海拔小卡片

### 车控与车辆状态

- **空调控制**：主 / 副驾温度、风量、模式、除霜、内外循环、A/C、AUTO
- **空调 HUD**：空调调节浮层与分区温度显示
- **车窗 / 车门**：逐扇开度、四门与尾门状态、开门提醒动画
- **胎压**：四轮胎压与胶囊式状态呈现
- **续航 / 油量**：传感器直读
- **里程与油耗**：总里程、行程里程、行程时长、平均油耗
- **车况面板**：俯视车模、车门状态、360 环影入口
- **车辆控制**：发动机启停、驾驶模式切换与状态显示、VIN 读取
- **快捷车控**：空调、胎压、车窗等快捷控制卡片

### 媒体与歌词

- **多音乐源接入**：QQ 音乐、网易云音乐、汽水音乐、爱趣听
- **媒体会话接管**：播放 / 暂停、上下曲、进度同步、封面显示
- **方向盘方控**：方控按键映射与媒体按键桥接
- **歌词能力**：行级歌词、逐字歌词（KRC）、在线歌词匹配、逐字擦除
- **首页桌面歌词**：多套歌词样式、单字入场、换句余韵动效、总开关
- **歌词舞台**：大屏歌词展示与动效渲染
- **仪表歌词投射**：将歌词投射到副屏 / 仪表区域，可选配色
- **首曲歌词校正**：针对爱趣听首曲接管做了稳定等待、小范围匹配与下一句确认，避免歌词错位
- **收藏 / 播放模式**：音乐卡支持收藏、播放模式切换与状态回报

### 导航与投屏

- **高德导航联动**：导航引导卡、车道箭头、剩余距离与时间
- **巡航红绿灯**：灯态与读秒显示，无信号时自动隐藏
- **画中画**：单画中画 / 双画中画，支持黑屏分级自愈
- **地图投屏**：高德地图画面投射与窗口管理
- **悬浮导航**：原车电子眼、限速等浮窗避让与位置适配

### Dock 与导航栏

- **底部一体化 Dock**：主页、应用、分屏、360、媒体控制与空调入口
- **全局 Dock**：前台服务 + 跨应用覆盖窗，可显示在其他应用之上
- **导航预留带**：通过 RRO 覆盖系统导航栏高度
- **Dock 让位**：沉浸式播放器前台时自动收起，探测不可信时优先保留
- **增强导航栏**：槽位条形态，槽位可自由配置
- **原车栏位控制**：可隐藏原车 Dock / 状态栏，支持 `policy_control`

### 系统与工具

- **应用抽屉**：应用列表、图标缓存、应用禁用 / 启用、最近任务
- **在线更新**：从 GitHub Releases 检查更新、下载并安装
- **壁纸库**：图片 / 视频壁纸导入、预览、删除、轮播
- **局域网传输**：车机端 HTTP 服务，手机浏览器直接上传文件
- **按键增强**：方控按键映射、按键手势与协议适配
- **计划任务**：定时 / 周期任务，可下发到应用执行
- **ADB 调试**：App 内开启 ADB 通道与调试开关
- **自动热点**：按需自动开启热点
- **系统入口**：原厂设置、Android 系统设置直达
- **诊断日志**：一键导出诊断包，包含原始值与排障证据链
- **重启车机**：设置面板内直接重启

---

## 下载与安装

最新版本请前往 **[GitHub Releases](https://github.com/gugugagaLynk/LynkDesk/releases)** 下载。

Release 中的 APK 为 `system` 变体：

- 包名：`com.lynkdesk`
- 使用平台签名，并声明 `sharedUserId=android.uid.system`
- 需要安装到系统分区（例如 `/system/priv-app/`）并重启车机后生效
- 仓库不包含平台签名私钥；如需自行构建系统包，请自备对应平台签名

后续版本可以直接在 App 内使用 **设置 → 在线更新** 检查更新。

在线更新清单地址：

```text
https://github.com/gugugagaLynk/LynkDesk/releases/latest/download/latest.json
```

> 提示：首次安装和升级前建议备份当前主题、壁纸与设置数据；修改车机系统分区存在风险，请确认自己了解刷机与恢复方式后再操作。

---

## 构建环境

| 项目 | 版本 / 说明 |
| --- | --- |
| 语言 | Kotlin 1.9.24（JVM Target 1.8） |
| Android Gradle Plugin | 8.5.2 |
| Gradle | 8.7 |
| JDK | 17 |
| compileSdk / targetSdk | 29 / 29 |
| minSdk | 26 |
| build-tools | 34.0.0 |
| 运行时依赖 | 零第三方运行时依赖，仅 Android Framework API + Kotlin stdlib |
| 测试依赖 | JUnit 4、Robolectric 4.12.2、AndroidX Test Runner |

### 为什么 targetSdk 停在 29

部分车机私有类与隐藏 API 的分级限制与 `targetSdk` 相关，`targetSdk 29` 才能正常反射访问车机天气 SDK、`ServiceManager` 等系统接口。

### 构建命令

```bash
# 设置 JDK 17 与 Android SDK 路径
export JAVA_HOME=/path/to/jdk-17
export ANDROID_HOME=/path/to/android-sdk

# 运行 JVM 单元测试
gradle :app:testSystemUnitTest

# 构建平台签名系统包
gradle :app:assembleSystem
```

Windows PowerShell 示例：

```powershell
$env:JAVA_HOME = "D:\Android\jdk-17"
$env:ANDROID_HOME = "D:\Android\Sdk"

gradle.bat :app:testSystemUnitTest
gradle.bat :app:assembleSystem
```

构建产物位于：

```text
app/build/outputs/apk/system/app-system.apk
```

版本号统一维护在 [`version.properties`](version.properties) 中，`versionCode` 与 `versionName` 会写入 APK。仓库不包含 `platform-key/` 签名私钥；如果没有平台签名文件，构建会自动退回 debug 签名，仅适合本地调试，不能直接覆盖安装到使用平台签名的车机上。

---

## 目录结构

```text
LynkDesk/
├── app/                                Android 主模块
│   └── src/main/java/com/lynkdesk/launcher/
│       ├── MainActivity.kt             主 Activity
│       ├── BootReceiver.kt             开机广播
│       ├── core/                       基础能力：偏好、天气、壁纸、媒体、更新、
│       │                               车控通道、导航、日志、应用管理
│       ├── vehicle/                    车控层：AdaptAPI / AOSP Car 属性通道
│       ├── ui/                         界面层：页面、卡片、Dock、状态栏、弹窗、动效
│       └── cluster/                    副屏 / 仪表歌词投射
├── app/src/test/                       JVM 单元测试与离屏渲染测试
├── design/                             设计板与视觉素材
├── insets/                             导航预留区 RRO 覆盖包
├── system-patch/                       system 变体补丁
├── tools/                              构建、发布、诊断与对比脚本
├── dist/                               发布清单与交付产物（APK 不入库）
├── version.properties                  版本号唯一来源
├── CHANGELOG.md                        逐轮开发记录
└── LICENSE                             许可协议
```

---

## 更新日志

完整开发记录见 [`CHANGELOG.md`](CHANGELOG.md)，版本发布说明见 GitHub Releases。

---
`

3D 车模相关资产来自领克官方线上展厅（hall.lynkco.com.cn）公开素材，仅用于本项目非商业展示；车模资产不得单独提取再分发或用于商业用途，官方未单独声明授权。

---

## 免责声明

本项目是第三方个人开发项目，与领克汽车、亿咖通科技及相关官方应用无关，也未获得官方授权或认可。

车机系统修改、系统分区安装、ADB 调试及在线更新均存在风险，使用前请自行评估并做好备份；因使用本项目造成的车辆功能异常、数据丢失或其他损失，由使用者自行承担。

---

## 许可协议

本仓库采用 **[PolyForm Noncommercial License 1.0.0](LICENSE)**，并附加署名与来源声明要求。完整条款见 [`LICENSE`](LICENSE)。

| 使用场景 | 是否允许 |
| --- | --- |
| 个人使用、学习、研究、改装自己的车机、非商业开源项目 | ✅ 免费使用、修改、分发 |
| 学校、公益、公共研究机构等非商业组织 | ✅ 免费使用 |
| 商业产品、商业服务、以营利为目的分发 | ❌ 需作者书面授权 |

分发本软件或其衍生作品时，请保留版权声明、`Required Notice` 行，并在文档中注明来源。
