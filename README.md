<p align="center"><img src="screens/icon_2026-12-18.png" alt="高明建筑 · 高明WiFi检测仪 V1.1" width="106"></p>

<h1 align="center">高明WiFi检测仪</h1>

<p align="center"><strong>V1.1　·　Android 10 及以上　·　简体中文</strong><br>测网速，查网站响应，找出房间里的 Wi-Fi 弱信号区。</p>

<p align="center"><a href="https://github.com/chinayuli888-hash/gaoming-wifi-meter/releases/download/v1.1/Gaoming-WiFi-Meter-1.1_2026-12-18.apk"><strong>下载 V1.1 安装包（618 KiB）</strong></a>　·　<a href="https://github.com/chinayuli888-hash/gaoming-wifi-meter/releases/tag/v1.1">发行说明与校验值</a>　·　<a href="#screens">完整界面图册</a></p>

| 概览与测速入口 | 实时下载速度 | 国际网站与首响 |
| :---: | :---: | :---: |
| [<img src="screens/01-overview_2026-12-18.png" alt="概览与测速入口" width="260">](screens/01-overview_2026-12-18.png) | [<img src="screens/02-download_2026-12-18.png" alt="实时下载速度" width="260">](screens/02-download_2026-12-18.png) | [<img src="screens/03-international_2026-12-18.png" alt="国际网站与首响" width="260">](screens/03-international_2026-12-18.png) |


**网速慢时，先判断问题出在哪一段。** 在「概览」看当前信号，点「一键测速」测到节点的上传和下载速度，再看哪些网站有响应。只想知道某个服务能否打开，选「只测网站」就能省去宽带测试流量。

## 安装与首次使用

1. 在 Android 手机上 [下载 APK](https://github.com/chinayuli888-hash/gaoming-wifi-meter/releases/download/v1.1/Gaoming-WiFi-Meter-1.1_2026-12-18.apk)，打开文件并按系统提示安装。部分系统会要求允许当前浏览器或文件管理器安装应用。安装完成后可关闭该权限。
2. 进入「概览」。只测网站或网速可以直接操作。要查看附近的 Wi-Fi 名称与信道，点「授权并刷新」，允许使用期间的精确位置并打开系统定位。
3. 点击「一键测速」。下载、上传完成后会自动检测三个分组。点站名查看三次响应，打开「仅异常」可集中复测。切换网络或离开前台会停止本轮检测。
4. 到不同房间点「添加测点」，输入位置名。需要留档时，在右上角选择「检测报告与历史」，勾选所需栏目并导出 PDF 或 HTML。

> 本仓库只发布安装包、截图和使用说明，应用源码不公开。请下载扩展名为 **.apk** 的文件。GitHub 自动附带的 Source code 压缩包仅含本页文档和图片。

## V1.1 能查哪些网站

| 分组 | 预置检测对象 |
| :--- | :--- |
| 国内网站 | 百度、微信、淘宝、哔哩哔哩、抖音、知乎、微博、腾讯视频 |
| 国际网站 | Google、YouTube、X、GitHub、维基百科、Instagram、Netflix、Telegram |
| AI 应用 | ChatGPT、Gemini、Claude、Grok、DeepSeek、豆包、通义千问、Kimi |

| 国内网站 | AI 应用 | YouTube 受限详情 |
| :---: | :---: | :---: |
| [<img src="screens/04-domestic_2026-12-18.png" alt="国内网站" width="260">](screens/04-domestic_2026-12-18.png) | [<img src="screens/05-ai_2026-12-18.png" alt="AI 应用" width="260">](screens/05-ai_2026-12-18.png) | [<img src="screens/06-youtube_2026-12-18.png" alt="YouTube 受限详情" width="260">](screens/06-youtube_2026-12-18.png) |

| ChatGPT 三次响应 | 仅异常 | 集中复测异常项 |
| :---: | :---: | :---: |
| [<img src="screens/07-chatgpt_2026-12-18.png" alt="ChatGPT 三次响应" width="260">](screens/07-chatgpt_2026-12-18.png) | [<img src="screens/08-problems_2026-12-18.png" alt="仅异常" width="260">](screens/08-problems_2026-12-18.png) | [<img src="screens/09-retry-batch_2026-12-18.png" alt="集中复测异常项" width="260">](screens/09-retry-batch_2026-12-18.png) |


### 怎么读结果

| 屏幕读数 | 使用时看什么 |
| :--- | :--- |
| 信号强度 · dBm | 负数越接近 0，信号越强。比较房间时，尽量连接同一接入点、同一频段，保持手机方向一致。 |
| 接收速率 · Mbps | 手机和无线路由器协商出的链路速率。实际外网速度请看测速页的下载和上传。 |
| 下载与上传 · Mbps | 本次与 Cloudflare 测速节点间实际传输的有效数据量除以耗时。短时采样会受节点距离、网络负载和连接建立时间影响。 |
| 延迟与抖动 · ms | 延迟取节点 HTTPS 请求有效响应耗时的中位数。抖动取相邻有效耗时差值的绝对值平均数。 |
| 网站首响 · ms | 从发起 HTTPS 请求到收到响应头的耗时，包含必要的建连和允许的跳转。每个站点测三次。至少两次成功，才计为「可访问」，取成功耗时的中位数。 |
| 不稳定、访问受限、跳转待核 | 仅一次成功会标为不稳定。拒绝、限流或验证页面可能返回耗时。未确认的跳转会单列。超时、解析失败等没有收到响应时显示横线。 |

**为什么 YouTube 有毫秒数，却显示「访问受限」？** 图中三次请求都收到了要求使用受支持浏览器的跳转，耗时分别为 2,197、404 和 412 ms。中位数是 412 ms，成功访问次数是 0。此处检查网页响应，视频播放、登录和 AI 对话仍需在相应应用中验证。

<a id="screens"></a>

## 完整界面图册

全页共 **63 张应用运行截图**。上方展示概览、测速和三个网站分组。下方按使用场景展开，点任意图片查看原图。截图来自 Android 10 与 Android 17 模拟器，多轮测试的数值可能不同。AndroidWifi、虚拟设备地址和当次网速均为演示环境读数。

<details>
<summary><strong>测速过程与记录</strong>　·　9 张</summary>

选择「只测网站」会跳过上下行传输。测速页右上角的时钟可查看最近 20 条记录，点开一条即可回看各站状态。

| 节点延迟 | 实时上传速度 | 自动转入网站检测 |
| :---: | :---: | :---: |
| [<img src="screens/10-latency_2026-12-18.png" alt="节点延迟" width="260">](screens/10-latency_2026-12-18.png) | [<img src="screens/11-upload_2026-12-18.png" alt="实时上传速度" width="260">](screens/11-upload_2026-12-18.png) | [<img src="screens/12-progress_2026-12-18.png" alt="自动转入网站检测" width="260">](screens/12-progress_2026-12-18.png) |

| 只测网站 | 单站复测 | 中止后保留结果 |
| :---: | :---: | :---: |
| [<img src="screens/13-web-only_2026-12-18.png" alt="只测网站" width="260">](screens/13-web-only_2026-12-18.png) | [<img src="screens/14-single_2026-12-18.png" alt="单站复测" width="260">](screens/14-single_2026-12-18.png) | [<img src="screens/15-stopped_2026-12-18.png" alt="中止后保留结果" width="260">](screens/15-stopped_2026-12-18.png) |

| 返回上次结果 | 测速记录 | 单次检测摘要 |
| :---: | :---: | :---: |
| [<img src="screens/16-recent_2026-12-18.png" alt="返回上次结果" width="260">](screens/16-recent_2026-12-18.png) | [<img src="screens/17-history_2026-12-18.png" alt="测速记录" width="260">](screens/17-history_2026-12-18.png) | [<img src="screens/18-run_2026-12-18.png" alt="单次检测摘要" width="260">](screens/18-run_2026-12-18.png) |

</details>

<details>
<summary><strong>网络切换与用量</strong>　·　3 张</summary>

测速使用开始时的网络。切换网络后请返回概览重新开始。移动网络、计费网络或 VPN 连接会先提示确认。

| 检测中切换网络 | 移动流量确认 | 测速说明 |
| :---: | :---: | :---: |
| [<img src="screens/19-changed_2026-12-18.png" alt="检测中切换网络" width="260">](screens/19-changed_2026-12-18.png) | [<img src="screens/20-mobile_2026-12-18.png" alt="移动流量确认" width="260">](screens/20-mobile_2026-12-18.png) | [<img src="screens/21-method_2026-12-18.png" alt="测速说明" width="260">](screens/21-method_2026-12-18.png) |

</details>

<details>
<summary><strong>连接与附近网络</strong>　·　9 张</summary>

在「网络」中按频段、名称、地址、厂商或加密类型筛选。点按接入点，可查看广播的频率、带宽、制式及测距条件。

| 连接与网络参数 | 网络接口与能力 | 本机硬件能力 |
| :---: | :---: | :---: |
| [<img src="screens/22-address_2026-12-18.png" alt="连接与网络参数" width="260">](screens/22-address_2026-12-18.png) | [<img src="screens/23-parameters_2026-12-18.png" alt="网络接口与能力" width="260">](screens/23-parameters_2026-12-18.png) | [<img src="screens/24-hardware_2026-12-18.png" alt="本机硬件能力" width="260">](screens/24-hardware_2026-12-18.png) |

| 附近网络 | 搜索与筛选 | 接入点详情 |
| :---: | :---: | :---: |
| [<img src="screens/25-networks_2026-12-18.png" alt="附近网络" width="260">](screens/25-networks_2026-12-18.png) | [<img src="screens/26-find_2026-12-18.png" alt="搜索与筛选" width="260">](screens/26-find_2026-12-18.png) | [<img src="screens/27-access-point_2026-12-18.png" alt="接入点详情" width="260">](screens/27-access-point_2026-12-18.png) |

| RTT 条件检查 | 离线查询厂商 | 公网 IP 查询确认 |
| :---: | :---: | :---: |
| [<img src="screens/28-rtt_2026-12-18.png" alt="RTT 条件检查" width="260">](screens/28-rtt_2026-12-18.png) | [<img src="screens/29-vendor_2026-12-18.png" alt="离线查询厂商" width="260">](screens/29-vendor_2026-12-18.png) | [<img src="screens/30-ip_2026-12-18.png" alt="公网 IP 查询确认" width="260">](screens/30-ip_2026-12-18.png) |

</details>

<details>
<summary><strong>信道与实时趋势</strong>　·　9 张</summary>

「信道」可切换带宽及中心频率，支持暂停、缩放和全屏。「趋势」记录前台约两分钟的信号与流量。空图表示系统没有返回对应频段的接入点。

| 2.4 GHz 信道带宽 | 中心频率 | 切换图表模式 |
| :---: | :---: | :---: |
| [<img src="screens/31-spectrum_2026-12-18.png" alt="2.4 GHz 信道带宽" width="260">](screens/31-spectrum_2026-12-18.png) | [<img src="screens/32-center_2026-12-18.png" alt="中心频率" width="260">](screens/32-center_2026-12-18.png) | [<img src="screens/33-mode_2026-12-18.png" alt="切换图表模式" width="260">](screens/33-mode_2026-12-18.png) |

| 5 GHz 频段 | 6 GHz 频段 | 全屏信道图 |
| :---: | :---: | :---: |
| [<img src="screens/34-5ghz_2026-12-18.png" alt="5 GHz 频段" width="260">](screens/34-5ghz_2026-12-18.png) | [<img src="screens/35-6ghz_2026-12-18.png" alt="6 GHz 频段" width="260">](screens/35-6ghz_2026-12-18.png) | [<img src="screens/36-fullscreen_2026-12-18.png" alt="全屏信道图" width="260">](screens/36-fullscreen_2026-12-18.png) |

| 信号强度趋势 | 接收与发送流量 | 暂停图表 |
| :---: | :---: | :---: |
| [<img src="screens/37-trend_2026-12-18.png" alt="信号强度趋势" width="260">](screens/37-trend_2026-12-18.png) | [<img src="screens/38-traffic_2026-12-18.png" alt="接收与发送流量" width="260">](screens/38-traffic_2026-12-18.png) | [<img src="screens/39-pause_2026-12-18.png" alt="暂停图表" width="260">](screens/39-pause_2026-12-18.png) |

</details>

<details>
<summary><strong>设备与路由器清单</strong>　·　6 张</summary>

在已获授权的网络中，按需发现主动公告的服务和 Wi-Fi Direct 设备。也可以粘贴自有路由器导出的 DHCP 租约，离线检查设备及厂商。

| 局域网服务 | 正在发现服务 | Wi-Fi Direct |
| :---: | :---: | :---: |
| [<img src="screens/40-devices_2026-12-18.png" alt="局域网服务" width="260">](screens/40-devices_2026-12-18.png) | [<img src="screens/41-discover_2026-12-18.png" alt="正在发现服务" width="260">](screens/41-discover_2026-12-18.png) | [<img src="screens/42-direct_2026-12-18.png" alt="Wi-Fi Direct" width="260">](screens/42-direct_2026-12-18.png) |

| 选择发现时长 | 导入租约 | Wi-Fi 关闭时的提示 |
| :---: | :---: | :---: |
| [<img src="screens/43-timer_2026-12-18.png" alt="选择发现时长" width="260">](screens/43-timer_2026-12-18.png) | [<img src="screens/44-leases_2026-12-18.png" alt="导入租约" width="260">](screens/44-leases_2026-12-18.png) | [<img src="screens/45-offline_2026-12-18.png" alt="Wi-Fi 关闭时的提示" width="260">](screens/45-offline_2026-12-18.png) |

</details>

<details>
<summary><strong>现场测点与检测报告</strong>　·　9 张</summary>

在每个测点保持手机位置和方向，约 12 秒采样 6 次。重复测量不同地点，就可以按平均信号强度比较。测点最多保留 100 条。

| 添加现场测点 | 采样进度 | 测点结果 |
| :---: | :---: | :---: |
| [<img src="screens/46-new-point_2026-12-18.png" alt="添加现场测点" width="260">](screens/46-new-point_2026-12-18.png) | [<img src="screens/47-sample_2026-12-18.png" alt="采样进度" width="260">](screens/47-sample_2026-12-18.png) | [<img src="screens/48-result_2026-12-18.png" alt="测点结果" width="260">](screens/48-result_2026-12-18.png) |

| 测点强弱排序 | 选择报告内容 | PDF 或 HTML |
| :---: | :---: | :---: |
| [<img src="screens/49-points_2026-12-18.png" alt="测点强弱排序" width="260">](screens/49-points_2026-12-18.png) | [<img src="screens/50-report_2026-12-18.png" alt="选择报告内容" width="260">](screens/50-report_2026-12-18.png) | [<img src="screens/51-format_2026-12-18.png" alt="PDF 或 HTML" width="260">](screens/51-format_2026-12-18.png) |

| 地址隐藏选项 | 打开、另存与分享 | 历史报告 |
| :---: | :---: | :---: |
| [<img src="screens/52-redact_2026-12-18.png" alt="地址隐藏选项" width="260">](screens/52-redact_2026-12-18.png) | [<img src="screens/53-actions_2026-12-18.png" alt="打开、另存与分享" width="260">](screens/53-actions_2026-12-18.png) | [<img src="screens/54-reports_2026-12-18.png" alt="历史报告" width="260">](screens/54-reports_2026-12-18.png) |

</details>

<details>
<summary><strong>菜单、主题与帮助</strong>　·　9 张</summary>

右上角的更多菜单可更换主题、调整纵轴、查看权限说明和版本信息。

| 更多选项 | 信号图刻度 | 选择界面外观 |
| :---: | :---: | :---: |
| [<img src="screens/55-menu_2026-12-18.png" alt="更多选项" width="260">](screens/55-menu_2026-12-18.png) | [<img src="screens/56-scale_2026-12-18.png" alt="信号图刻度" width="260">](screens/56-scale_2026-12-18.png) | [<img src="screens/57-theme_2026-12-18.png" alt="选择界面外观" width="260">](screens/57-theme_2026-12-18.png) |

| 高明深灰 | 浅色 | 纯黑 |
| :---: | :---: | :---: |
| [<img src="screens/58-dark_2026-12-18.png" alt="高明深灰" width="260">](screens/58-dark_2026-12-18.png) | [<img src="screens/59-light_2026-12-18.png" alt="浅色" width="260">](screens/59-light_2026-12-18.png) | [<img src="screens/60-black_2026-12-18.png" alt="纯黑" width="260">](screens/60-black_2026-12-18.png) |

| 权限与使用帮助 | 关于 V1.1 | 第三方声明 |
| :---: | :---: | :---: |
| [<img src="screens/61-help_2026-12-18.png" alt="权限与使用帮助" width="260">](screens/61-help_2026-12-18.png) | [<img src="screens/62-about_2026-12-18.png" alt="关于 V1.1" width="260">](screens/62-about_2026-12-18.png) | [<img src="screens/63-notices_2026-12-18.png" alt="第三方声明" width="260">](screens/63-notices_2026-12-18.png) |

</details>

## 硬件、网络与隐私

- **兼容范围**　最低 Android 10（API 29），目标 Android 17（API 37）。同一 APK 不依赖特定 CPU 架构。已在两个端点系统的 x86_64 模拟器上安装验证，未逐款验证中间版本、厂商系统或真机。
- **无线能力**　可查看系统提供的 Wi-Fi 6、6 GHz、Wi-Fi 7、多链路及 320 MHz 信息。频段、测距与链路数据取决于手机、接入点和系统。附近网络可能是系统缓存。RTT 需要手机和接入点共同支持。
- **设备发现**　按需申请附近设备或本地网络权限。服务发现仅列出主动公告的服务，DHCP 租约仅说明曾分配地址。它们都不能保证列出每一台在线设备。请仅用于有权管理的网络。
- **流量与联网**　点「一键测速」后向 [Cloudflare 测速节点](https://github.com/cloudflare/speedtest) 分段下载最多 8 MiB、上传最多 4 MiB 测试数据。网站请求、重定向、协议和重传另耗流量。只测网站会跳过上述两项大流量传输。测速目标和网站可见常规请求与出口 IP。查询公网 IP 需要另行确认，使用 api64.ipify.org。
- **本机记录**　应用无广告、无需账号。测速摘要最近 20 条保存在本机，支持清空。测点和报告保存在本机。应用不会自动上传扫描清单、测点或报告。导出默认隐藏 IP 与 MAC 地址，仍可能含网络名、设备名和房间名，请在分享前检查。
- **标识说明**　站点名称与标识仅用于识别检测对象，归各自权利人所有。图标来源包括 [Simple Icons](https://github.com/simple-icons/simple-icons/blob/develop/DISCLAIMER.md) 与 [Lobe Icons](https://github.com/lobehub/lobe-icons/blob/master/LICENSE)，相关声明见「关于高明WiFi检测仪」。厂商匹配采用本地 IEEE MA-L 登记表，随机地址可能无法匹配。

## 安装包核验

| 项目 | 内容 |
| :--- | :--- |
| 发行版本 | [V1.1 · 2026-12-18](https://github.com/chinayuli888-hash/gaoming-wifi-meter/releases/tag/v1.1) |
| 文件 | [Gaoming-WiFi-Meter-1.1_2026-12-18.apk](https://github.com/chinayuli888-hash/gaoming-wifi-meter/releases/download/v1.1/Gaoming-WiFi-Meter-1.1_2026-12-18.apk) |
| 包名 | `cn.gaoming.wifimeter` |
| 版本码 | 11 |
| 大小 | 633,068 字节 |
| SHA-256 | `810c1050bb9f8070700396835e65de6bf358f74d863be1f674d0990df92335db` |
| 签名证书 SHA-256 | `47257884054a145c92221d37790397cb63a5b8c5a2c2a7c0a3c51663cf7857eb` |

如遇安装或显示问题，可在 [问题反馈](https://github.com/chinayuli888-hash/gaoming-wifi-meter/issues) 中提供机型、Android 版本和操作步骤。请先遮挡网络名称、地址、设备标识与个人信息。
