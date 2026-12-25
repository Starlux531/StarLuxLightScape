<p align="center">
  <a href="https://hk.starluxsim.com/sls/"><img src="media/cover.webp" width="100%" alt="StarLuxLightScape · X-Plane 12 全天候视景增强插件，客机着陆灯穿透夜雾"></a>
</p>

<p align="center">
  <a href="https://hk.starluxsim.com/sls/"><strong>官网</strong></a> ·
  <a href="https://hk.starluxsim.com/sls/#demo"><strong>在线演示</strong></a> ·
  <a href="https://hk.starluxsim.com/sls/#gallery">图集</a> ·
  <a href="https://hk.starluxsim.com/sls/#support">帮助</a> ·
  <a href="README.en.md">English</a>
</p>

> [!WARNING]
> **RTX 50 系列用户请跳过 1.1.4.0。** 使用 NVIDIA GeForce RTX 50 系列显卡时，1.1.4.0 可能导致大范围灯光丢失。**1.1.4.1 已修复此问题。** 建议所有用户[下载或升级至 1.1.4.1](https://hk.starluxsim.com/sls/#download)。

**StarLuxLightScape（SLS）是一款为 X-Plane 12 打造的全天候视景增强插件。** 从晴空下的白昼巡航，到乌云密布的夜间进近，同一条航线，也有截然不同的风景。

SLS 的光线重建技术结合城市夜光数据、地形与能见度，重现灯光在空气中散射的效果。我们既在意窗外的风景，也在意专业模拟飞行中的细节，比如低能见度进近时，机场灯光何时亮起、光束在雾中能照多远。

**1.1.4.1 正式版已发布。** 前往官网[下载 SLS](https://hk.starluxsim.com/sls/#download) 或[查看使用手册与双面速查表](https://hk.starluxsim.com/sls/#guides)。也可以先在浏览器里[体验控制面板](https://hk.starluxsim.com/sls/#demo)。

## 为什么选择 SLS？

<p align="center"><em>宣传图多数来自群友的实机截图</em></p>

[![X-Plane 12 白天与黄昏实机画面，晴空俯瞰、雨中停机坪、云端金光、暮色登机口、座舱晚霞和雨后机翼](media/daylight.webp)](https://hk.starluxsim.com/sls/#gallery)

[![X-Plane 12 实机画面，依次为舷窗城市夜景、驾驶舱穿云、城市灯光照亮低云、月夜停机坪](media/gallery.webp)](https://hk.starluxsim.com/sls/#gallery)

**从白天到夜晚，一款插件就够。** 天空与云层、地面与机载灯光、色调与曝光，都能在同一个面板里调节。想让几种效果彼此协调，不用再为每一项单独购买插件。

**细调到每盏灯，也能直接用预设。** 把灯组和独立灯位算在内，SLS 提供数百项可调参数。你可以用色盘、灯位图和 A/B 对比打磨自己的风格，也可以下载飞友分享的预设，导入后一键套用。

**为流畅飞行优化。** 我们针对 X-Plane 的渲染流程优化了城市光霭。先处理飞机附近的区域，再逐步补齐远景。调节光霭灵敏度时复用已有地形数据，尽量减少帧率波动。

**和飞友一起，把 SLS 做得更好。** StarLux 是一个飞友社区。你分享的一套预设，可能正是另一位飞友喜欢的夜色。一条关于着陆灯缺失的反馈，也能让所有飞这款机型的朋友受益。我们会持续跟进反馈、完善机模适配，让大家用得省心、飞得放心。

## 在浏览器里试一次调色

[![打开 SLS 在线交互演示，体验灯光、RGB 调色板和 A/B 对比](media/demo-zh.webp)](https://hk.starluxsim.com/sls/#demo)

打开 **色调** 页，向下滚动到 **RGB 调色板**。在 A 侧选一个偏暖的颜色，切换到 B 侧对比三条增益滑轨的数值。切回 A 侧，点一次 **撤销** 就能还原刚才的拖动。

演示使用模拟数据，实机截图不会随参数变化。关闭面板后，本次调整会重置。

## 版本与功能

| 功能 | 免费版 | 高级版 |
| --- | :---: | :---: |
| 城市灯光、氛围光、月光亮度与曝光 | ✓ | ✓ |
| RGB 调色板、冷暖与饱和度 | ✓ | ✓ |
| 机场天气自动点灯与亮度控制 | ✓ | ✓ |
| 预设管理、A/B 对比、历史记录与缺失灯光反馈 | ✓ | ✓ |
| 机载体积灯、穿云效果与雾气粒子 | — | ✓ |
| 大气散射、天空色彩与雾霾 | — | ✓ |
| 城市云光与随能见度变化的城市光霭 | — | ✓ |

**20 个预设槽位，每个槽位都有 A/B 两套设置。** 首次安装后，可以直接试用暖白、金属棕、高亮度和默认黄四套预设。可以导入完整预设，也可以只取其中的色调或云层设置。

## 使用前了解

<details>
<summary><strong>系统要求与显示模式</strong></summary>

支持 Windows 64 位上的 X-Plane 12，使用 Vulkan 和 Microsoft Edge WebView2。城市光霭目前适用于与窗口分辨率一致的单屏主视图，VR 或尺寸不匹配的缩放视口暂不显示该效果。

</details>

<details>
<summary><strong>哪些机型有专用灯光适配？</strong></summary>

已适配机型包括 Zibo 737-800X、ToLiss A319 / A320 / A321 / A330-900 / A340-600、FlightFactor 757 / 767 / 777、iniSimulations A300 货机、C172 和 AW139。适配按具体机模版本匹配，在 **体积灯** 页可以查看当前机型的识别结果。

</details>

<details>
<summary><strong>怎样反馈缺失的机模灯光？</strong></summary>

在插件的 **体积灯** 页点击机型旁的 **反馈缺失灯光**。插件会将机型 ACF、挂载的外部 OBJ 和可用的诊断信息打包到桌面 `SLS-Feedback` 文件夹。文件只保存在本机，由你决定是否私下发送给适配人员。请勿将机模文件贴到公开讨论区。

</details>

<details>
<summary><strong>高级版如何激活或换机？</strong></summary>

联网后，在插件内点击 **激活高级版** 并输入激活码。每个激活码同时只能绑定一台电脑。换机或重装系统前，请先保存激活码，在原设备的 **已激活** 面板中点击 **解除该设备绑定**。确认解绑成功后，即可在新设备上用原码激活。

</details>

---

<p align="center">
  <a href="https://hk.starluxsim.com/sls/#features">探索全部功能</a> ·
  <a href="https://hk.starluxsim.com/sls/#demo">打开在线演示</a>
</p>
