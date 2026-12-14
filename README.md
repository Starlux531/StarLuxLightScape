<p align="center">
  <a href="https://hk.starluxsim.com/"><img src="media/cover.webp" width="100%" alt="StarLuxLightScape · X-Plane 12 光影增强插件，客机着陆灯穿透夜雾"></a>
</p>

<p align="center">
  <a href="https://hk.starluxsim.com/"><strong>官网</strong></a> ·
  <a href="https://hk.starluxsim.com/#demo"><strong>在线演示</strong></a> ·
  <a href="https://hk.starluxsim.com/#gallery">图集</a> ·
  <a href="https://hk.starluxsim.com/#support">帮助</a> ·
  <a href="README.en.md">English</a>
</p>

**StarLuxLightScape（SLS）** 是一款面向 X-Plane 12 的光影增强插件。你可以在飞行中调整远处的城市灯火、机翼前的着陆光束和低云下的光霭，再把喜欢的色调与曝光一起存为预设。

**安装包暂未开放下载。** 现在可以直接在浏览器里[体验控制面板](https://hk.starluxsim.com/#demo)，无需安装插件。

## 从巡航到着陆

[![X-Plane 12 实机画面，依次为舷窗城市夜景、驾驶舱穿云、城市灯光照亮低云、月夜停机坪](media/gallery.webp)](https://hk.starluxsim.com/#gallery)

**巡航时，俯瞰城市路网。** 分别调节灯点大小、远处衰减与光晕。沿昼夜时间轴设置明暗平衡，让黄昏与深夜各有合适的亮度。

**下降时，看光线穿过云雾。** 城市夜光地图为光霭提供光源分布，能见度变化时可以自动调整光霭的强度和高度。机载体积灯支持按灯位调节光束长度、扩散角和冷暖，也能改变穿云时迎面雾气的密度与速度。

**进近时，让机场灯光随天气亮起。** 用能见度、降雨或降雪触发点灯，单独设定灯光亮度。天气转好后，机场灯光可以延时交回 X-Plane 控制。

## 在浏览器里试一次调色

[![打开 SLS 在线交互演示，体验灯光、RGB 调色板和 A/B 对比](media/demo-zh.webp)](https://hk.starluxsim.com/#demo)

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

**20 个预设槽位，每个槽位都有 A/B 两套设置。** 四套作者预设包括 XP 默认黄、暖白、散白和金属棕。可以导入完整预设，也可以只取其中的色调或云层设置。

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
<summary><strong>高级版支持离线飞行和更换电脑吗？</strong></summary>

每个激活码同时绑定一台电脑。上次联网验证成功后，可以在七天有效期内离线使用。换机或重装系统前，请保存激活码，并在原设备的 **已激活** 面板中解除绑定。

</details>

---

<p align="center">
  <a href="https://hk.starluxsim.com/#features">探索全部功能</a> ·
  <a href="https://hk.starluxsim.com/#demo">打开在线演示</a>
</p>
