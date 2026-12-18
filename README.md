<p align="center"><img src="screens/v1.4/icon_2026-12-18.png" width="108" alt="高明建筑 · 高明WiFi检测仪 V1.4"></p>

<h1 align="center">高明WiFi检测仪</h1>

<p align="center"><strong>V1.4　·　Android 10 及以上　·　简体中文</strong><br>在家走一圈，找出 Wi-Fi 信号薄弱的位置。出门换用手机网络，照样能测网速和网站响应。</p>

<p align="center"><a href="https://github.com/chinayuli888-hash/gaoming-wifi-meter/releases/download/v1.4/Gaoming-WiFi-Meter-1.4_2026-12-18.apk"><strong>下载 V1.4 安卓安装包（1.47 MiB）</strong></a>　·　<a href="https://github.com/chinayuli888-hash/gaoming-wifi-meter/releases/tag/v1.4">发行说明</a>　·　<a href="#verify">安装包校验</a></p>

[<img src="screens/v1.4/overview_2026-12-18.png" width="1040" alt="无边界热力图与相机辅助走测">](screens/v1.4/overview_2026-12-18.png)

[第一次使用](#quick)　·　[自由走测](#walk)　·　[网络测速](#network)　·　[24 个网站](#sites)　·　[完整图册](#screens)　·　[权限与隐私](#privacy)

## V1.4 有哪些变化

- **走到哪里，热力图就画到哪里。** 从脚下开始，沿走廊转弯、穿过房间或走回原处，画布随路线展开。无需提前画房间，也不用上传图纸。
- **按当前网络显示一个测速按钮。** 在 Wi-Fi 和手机网络之间切换时，首页会更新按钮名称。使用移动数据前先确认流量。
- **测速时保持页面稳定。** 进度、仪表和曲线在原位置更新，减少读数变化时的页面跳动。
- **桌面图标增加 WiFi 字样。** 保留黑金配色、无线信号标志和「高明建筑」字标。

<a id="quick"></a>

## 安装与首次使用

1. 在安卓手机上[下载签名 APK](https://github.com/chinayuli888-hash/gaoming-wifi-meter/releases/download/v1.4/Gaoming-WiFi-Meter-1.4_2026-12-18.apk)，打开文件并按系统提示安装。如需为浏览器或文件管理器临时允许安装应用，安装结束后可关闭该权限。
2. 已有同签名旧版时，直接覆盖安装即可保留数据。V1.3 中保存的底图和测点可以从「Wi-Fi 热力图 → 记录」重新打开。
3. 进入「概览」。查网速可直接点当前网络的测速按钮。查看 Wi-Fi 名称、附近网络与信道时，按提示允许使用期间的精确位置并开启系统定位。
4. 想比较各房间的覆盖，连接家里的 Wi-Fi，点「Wi-Fi 热力图 → 开始走测」。只想比较两个固定位置，可以分别点「添加测点」并输入位置名。

> **下载时请选择 .apk 文件。** 这是闭源发行仓库，只公开使用说明、图标、界面图片和签名安装包。GitHub 自动生成的 Source code 压缩包只包含仓库中的公开文档和图片。

<a id="walk"></a>

## 不画户型图，怎样找出家里的弱信号区

在路由器旁或门口选择一个容易记住的起点。按页面提示拿好手机，经过客厅、书桌和床头，转弯时让手机随身体转向。到经常卡顿的位置停下，点「补测此处」。结束后可拖动、缩放、复位，或导出 PNG。

| 以脚下为起点 | 相机辅助走测 | 重新打开 29 个测点 |
| :---: | :---: | :---: |
| [<img src="screens/v1.4/start_2026-12-18.png" width="260" alt="以脚下为起点">](screens/v1.4/start_2026-12-18.png) | [<img src="screens/v1.4/camera-route_2026-12-18.png" width="260" alt="相机辅助走测">](screens/v1.4/camera-route_2026-12-18.png) | [<img src="screens/v1.4/resume_2026-12-18.png" width="260" alt="重新打开 29 个测点">](screens/v1.4/resume_2026-12-18.png) |

**读图时先看圆点。** 圆点表示手机在该处报告的 Wi-Fi 信号强度。绿色较强，黄色居中，红色较弱。−50 dBm 比 −80 dBm 更强。渐变由邻近读数估算，远处留白表示缺少数据。算法没有模拟墙体衰减，隔墙两侧应分别采点。

| 模拟读数与色阶示意 | 自动走测导出图 | 手动采点导出图 |
| :---: | :---: | :---: |
| [<img src="screens/v1.4/gradient_2026-12-18.png" width="260" alt="模拟读数与色阶示意">](screens/v1.4/gradient_2026-12-18.png) | [<img src="screens/v1.4/export-route_2026-12-18.png" width="260" alt="自动走测导出图">](screens/v1.4/export-route_2026-12-18.png) | [<img src="screens/v1.4/export-points_2026-12-18.png" width="260" alt="手动采点导出图">](screens/v1.4/export-points_2026-12-18.png) |

上方第一张是用模拟读数绘制的颜色示意，后两张由应用在模拟器中导出。单色区域反映模拟器返回的固定信号值。导出图不含相机取景画面。

### 按手机能力选择走测方式

点「测量方式」可切换模式。「自动选择」会优先使用设备上已就绪的 AR 定位，支持运动感应时也可按步长推算，条件不足时可以手动采点。相机辅助可单独选择。

| 方式 | 怎样拿手机 | 位置依据与局限 |
| --- | --- | --- |
| 传感器定位 | 平持，手机上沿朝前 | 通过方向、计步和步长推算相对位置。缺少计步器时可用加速度估步，长距离行走后可能有偏移。 |
| 相机辅助 | 竖持，后置镜头朝前 | 在小窗里看前方与转向角度，按机身方向和步长估算位置。此模式不识别墙体。 |
| AR 定位（试验） | 镜头朝前，缓慢移动 | 兼容手机可结合相机与运动传感器跟踪位置，尝试标出竖直平面。需要可用的 [Google Play AR 服务](https://developers.google.com/ar/develop/java/enable-arcore)。参考线不能用于建筑测绘或施工放样。 |
| 手动采点 | 走到要测的位置 | 在画布点选对应位置，记录当前读数。无需开启相机。 |

默认单步长为 0.7 米。若直走 10 步共 6.5 米，可在「更多 → 设备能力与步长 → 调整步长」填入 0.65 米。走测时请留意脚下。每份图最多 800 个点，本机最多保留 20 份图，重要记录建议及时导出。

已有平面图也可以使用。在「更多 → 导入图片或 PDF」选择本地图片或未加密 PDF 首页，点选已知尺寸线的两端，按米填写长度，再到相应位置采点。

<a id="network"></a>

## Wi-Fi 和手机网络测速

看「概览」中的网络名称和按钮即可确认本次使用的连接。系统默认网络是 Wi-Fi 时显示「Wi-Fi 一键测速」，换到移动数据后显示「手机网络测速」。双卡手机使用系统指定的上网卡。是否显示 4G 或 5G 取决于系统返回的信息。

| Wi-Fi 概览 | 手机网络概览 | 移动流量确认 |
| :---: | :---: | :---: |
| [<img src="screens/v1.4/wifi-home_2026-12-18.png" width="260" alt="Wi-Fi 概览">](screens/v1.4/wifi-home_2026-12-18.png) | [<img src="screens/v1.4/mobile-home_2026-12-18.png" width="260" alt="手机网络概览">](screens/v1.4/mobile-home_2026-12-18.png) | [<img src="screens/v1.4/mobile-confirm_2026-12-18.png" width="260" alt="移动流量确认">](screens/v1.4/mobile-confirm_2026-12-18.png) |

一键测速先测延迟、抖动、下载和上传，再检查 24 个网站。只想知道某个网页能否打开，选「只测网站」能省去大流量传输。切换网络或计费状态变化时会中止本轮测试，避免把两个网络的速度算在一起。VPN 和有线连接会标明当前路径。

| 实时下载速度 | 手机网络测速 | 网站检测进度 |
| :---: | :---: | :---: |
| [<img src="screens/v1.4/wifi-speed_2026-12-18.png" width="260" alt="实时下载速度">](screens/v1.4/wifi-speed_2026-12-18.png) | [<img src="screens/v1.4/mobile-speed_2026-12-18.png" width="260" alt="手机网络测速">](screens/v1.4/mobile-speed_2026-12-18.png) | [<img src="screens/v1.4/mobile-sites_2026-12-18.png" width="260" alt="网站检测进度">](screens/v1.4/mobile-sites_2026-12-18.png) |

图中的 Wi-Fi、5G 标识和测速读数来自 Android 模拟器，仅为操作示例。结果受测速节点、运营商线路和实时负载影响。这里测的是手机到互联网服务的连接表现。

<a id="sites"></a>

## 国内网站、国际网站和 AI 应用

| 分组 | 预置检测对象 |
| :--- | :--- |
| 国内网站 | 百度、微信、淘宝、哔哩哔哩、抖音、知乎、微博、腾讯视频 |
| 国际网站 | Google、YouTube、X、GitHub、维基百科、Instagram、Netflix、Telegram |
| AI 应用 | ChatGPT、Gemini、Claude、Grok、DeepSeek、豆包、通义千问、Kimi |

每个网站请求三次，点站名可看单次响应和失败原因。「仅异常」方便集中复测。测速页右上角的时钟可回看最近 20 条记录。

### 怎么读结果

| 屏幕读数 | 使用时看什么 |
| :--- | :--- |
| 信号强度 · dBm | 负数越接近 0，信号越强。比较房间时，尽量连接同一接入点、同一频段，保持手机方向一致。 |
| 接收速率 · Mbps | 手机和无线路由器协商出的链路速率。实际外网速度请看测速页的下载和上传。 |
| 下载与上传 · Mbps | 本次与 Cloudflare 测速节点间实际传输的有效数据量除以耗时。短时采样会受节点距离、网络负载和连接建立时间影响。 |
| 延迟与抖动 · ms | 延迟取节点 HTTPS 请求有效响应耗时的中位数。抖动取相邻有效耗时差值的绝对值平均数。 |
| 网站首响 · ms | 从发起 HTTPS 请求到收到响应头的耗时，包含必要的建连和允许的跳转。每个站点测三次。至少两次成功，才计为「可访问」，取成功耗时的中位数。 |
| 不稳定、访问受限、跳转待核 | 仅一次成功会标为不稳定。拒绝、限流或验证页面可能返回耗时。未确认的跳转会单列。超时、解析失败等没有收到响应时显示横线。 |

**有毫秒数，为什么还会显示「访问受限」？** 网站即使拒绝访问、要求验证或跳转，也可能返回响应头。毫秒数表示收到回应的耗时。能否登录、播放视频或完成一次 AI 对话，还要在对应服务中确认。

<a id="screens"></a>

## 完整界面图册

全页共 **91 张应用运行截图**，其中 V1.4 新增 28 张，V1.1 保留 63 张。图标、概览海报、色阶示意与导出样例另计。点图片可看原图，点各组标题可展开。截图取自 Android 10 和 Android 17 模拟器，包含虚拟后摄及模拟步伐。

### V1.4 · 走测与网络测速

[起点、相机辅助和完成图](#walk)与 [Wi-Fi、手机测速和流量确认](#network)已在上方展示。下方按操作步骤补充走测设置、相机、记录和帮助页。

<details>
<summary><strong>选择定位方式、查看设备能力与调整步长</strong></summary>

| 选择走测方式 | 查看走测能力 | 调整步长 |
| :---: | :---: | :---: |
| [<img src="screens/v1.4/mode_2026-12-18.png" width="260" alt="选择走测方式">](screens/v1.4/mode_2026-12-18.png) | [<img src="screens/v1.4/heat-device_2026-12-18.png" width="260" alt="查看走测能力">](screens/v1.4/heat-device_2026-12-18.png) | [<img src="screens/v1.4/heat-stride_2026-12-18.png" width="260" alt="调整步长">](screens/v1.4/heat-stride_2026-12-18.png) |

</details>

<details>
<summary><strong>相机开启提示、实时取景与转向</strong></summary>

| 相机开启提示 | 后置镜头取景 | 转弯与相对方向 |
| :---: | :---: | :---: |
| [<img src="screens/v1.4/camera-notice_2026-12-18.png" width="260" alt="相机开启提示">](screens/v1.4/camera-notice_2026-12-18.png) | [<img src="screens/v1.4/camera_2026-12-18.png" width="260" alt="后置镜头取景">](screens/v1.4/camera_2026-12-18.png) | [<img src="screens/v1.4/turn_2026-12-18.png" width="260" alt="转弯与相对方向">](screens/v1.4/turn_2026-12-18.png) |

</details>

<details>
<summary><strong>传感器自动采点、转弯与断网提示</strong></summary>

| 传感器自动采点 | 路线随行走延展 | 断开 Wi-Fi 后暂停采点 |
| :---: | :---: | :---: |
| [<img src="screens/v1.4/stride_2026-12-18.png" width="260" alt="传感器自动采点">](screens/v1.4/stride_2026-12-18.png) | [<img src="screens/v1.4/auto-fit_2026-12-18.png" width="260" alt="路线随行走延展">](screens/v1.4/auto-fit_2026-12-18.png) | [<img src="screens/v1.4/disconnect_2026-12-18.png" width="260" alt="断开 Wi-Fi 后暂停采点">](screens/v1.4/disconnect_2026-12-18.png) |

</details>

<details>
<summary><strong>手动采点、平移补点与复位</strong></summary>

| 手动采点 | 平移画布后补点 | 复位查看全图 |
| :---: | :---: | :---: |
| [<img src="screens/v1.4/manual_2026-12-18.png" width="260" alt="手动采点">](screens/v1.4/manual_2026-12-18.png) | [<img src="screens/v1.4/move_2026-12-18.png" width="260" alt="平移画布后补点">](screens/v1.4/move_2026-12-18.png) | [<img src="screens/v1.4/reset_2026-12-18.png" width="260" alt="复位查看全图">](screens/v1.4/reset_2026-12-18.png) |

</details>

<details>
<summary><strong>更多菜单、历史记录与旧版示例平面图</strong></summary>

| 热力图更多菜单 | 本机走测记录 | 打开旧版示例图纸 |
| :---: | :---: | :---: |
| [<img src="screens/v1.4/heat-menu_2026-12-18.png" width="260" alt="热力图更多菜单">](screens/v1.4/heat-menu_2026-12-18.png) | [<img src="screens/v1.4/heat-records_2026-12-18.png" width="260" alt="本机走测记录">](screens/v1.4/heat-records_2026-12-18.png) | [<img src="screens/v1.4/import_2026-12-18.png" width="260" alt="打开旧版示例图纸">](screens/v1.4/import_2026-12-18.png) |

</details>

<details>
<summary><strong>小屏与横屏适配、权限帮助和版本信息</strong></summary>

| 小屏显示 | 权限与使用帮助 | 关于 V1.4 |
| :---: | :---: | :---: |
| [<img src="screens/v1.4/compact_2026-12-18.png" width="260" alt="小屏显示">](screens/v1.4/compact_2026-12-18.png) | [<img src="screens/v1.4/permissions-help_2026-12-18.png" width="260" alt="权限与使用帮助">](screens/v1.4/permissions-help_2026-12-18.png) | [<img src="screens/v1.4/about_2026-12-18.png" width="260" alt="关于 V1.4">](screens/v1.4/about_2026-12-18.png) |

[<img src="screens/v1.4/landscape_2026-12-18.png" width="860" alt="横屏时并排查看地图和控制项">](screens/v1.4/landscape_2026-12-18.png)

</details>

### V1.1 · 经典功能与操作示例

以下保留 V1.1 完整图册，方便对照历史记录和常用功能。新版入口、测速按钮和热力图操作请以上方 V1.4 截图为准。各轮测试数据会随时间和网络状态变化。

<details>
<summary><strong>概览、网页响应、AI 应用及异常复测　·　9 张</strong></summary>

| 概览与测速入口 | 实时下载速度 | 国际网站与首响 |
| :---: | :---: | :---: |
| [<img src="screens/01-overview_2026-12-18.png" alt="概览与测速入口" width="260">](screens/01-overview_2026-12-18.png) | [<img src="screens/02-download_2026-12-18.png" alt="实时下载速度" width="260">](screens/02-download_2026-12-18.png) | [<img src="screens/03-international_2026-12-18.png" alt="国际网站与首响" width="260">](screens/03-international_2026-12-18.png) |

| 国内网站 | AI 应用 | YouTube 受限详情 |
| :---: | :---: | :---: |
| [<img src="screens/04-domestic_2026-12-18.png" alt="国内网站" width="260">](screens/04-domestic_2026-12-18.png) | [<img src="screens/05-ai_2026-12-18.png" alt="AI 应用" width="260">](screens/05-ai_2026-12-18.png) | [<img src="screens/06-youtube_2026-12-18.png" alt="YouTube 受限详情" width="260">](screens/06-youtube_2026-12-18.png) |

| ChatGPT 三次响应 | 仅异常 | 集中复测异常项 |
| :---: | :---: | :---: |
| [<img src="screens/07-chatgpt_2026-12-18.png" alt="ChatGPT 三次响应" width="260">](screens/07-chatgpt_2026-12-18.png) | [<img src="screens/08-problems_2026-12-18.png" alt="仅异常" width="260">](screens/08-problems_2026-12-18.png) | [<img src="screens/09-retry-batch_2026-12-18.png" alt="集中复测异常项" width="260">](screens/09-retry-batch_2026-12-18.png) |

**为什么 YouTube 有毫秒数，却显示「访问受限」？** 图中三次请求都收到了要求使用受支持浏览器的跳转，耗时分别为 2,197、404 和 412 ms。中位数是 412 ms，成功访问次数是 0。此处检查网页响应，视频播放、登录和 AI 对话仍需在相应应用中验证。

</details>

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

<a id="privacy"></a>

## 权限、数据与兼容性

- **支持范围**　最低 Android 10（API 29），目标 Android 17（API 37）。同一安装包支持 arm64-v8a、armeabi-v7a、x86 和 x86_64。已在 Android 10、Android 17 模拟器安装并启动。各品牌真机的传感器精度、实际室内路线偏差及 AR 参考墙线仍待实地验证。
- **相机与运动权限**　打开相机辅助或 AR 定位时才需要相机。使用硬件计步时按需申请身体活动权限。应用不录制、保存或上传相机画面。AR 模式使用的 Google Play AR 服务会独立处理传感器与设备数据，适用 [Google 隐私政策](https://policies.google.com/privacy)。其他模式无需安装该服务。
- **无线能力**　可查看系统提供的 Wi-Fi 6、6 GHz、Wi-Fi 7、多链路及 320 MHz 信息。频段、测距与链路数据取决于手机、接入点和系统。附近网络可能是系统缓存。RTT 需要手机和接入点共同支持。
- **设备发现**　按需申请附近设备或本地网络权限。服务发现仅列出主动公告的服务，DHCP 租约仅说明曾分配地址。它们都不能保证列出每一台在线设备。请仅用于有权管理的网络。
- **流量与联网**　完整测速会向 [Cloudflare 测速节点](https://github.com/cloudflare/speedtest) 分段下载最多 8 MiB、上传最多 4 MiB 测试数据。网站请求、重定向、协议和重传另耗流量。只测网站会跳过上述两项大流量传输。测速目标和网站可见常规请求与出口 IP。查询公网 IP 需要另行确认，使用 api64.ipify.org。
- **本机记录**　应用无广告、无需账号，最近 20 条测速摘要、现场测点、走测图和报告保存在本机。应用不会自动上传扫描清单、测点或报告。PDF 和 HTML 报告默认隐藏 IP 与 MAC 地址。图纸、网络名、设备名或房间名也可能涉及隐私，分享前请自行检查。
- **标识说明**　站点名称与标识仅用于识别检测对象，归各自权利人所有。图标来源包括 [Simple Icons](https://github.com/simple-icons/simple-icons/blob/develop/DISCLAIMER.md) 与 [Lobe Icons](https://github.com/lobehub/lobe-icons/blob/master/LICENSE)，相关声明见「关于高明WiFi检测仪」。厂商匹配采用本地 IEEE MA-L 登记表，随机地址可能无法匹配。

<a id="verify"></a>

## 安装包核验

| 项目 | 内容 |
| :--- | :--- |
| 发行版本 | [V1.4 · 2026-12-18](https://github.com/chinayuli888-hash/gaoming-wifi-meter/releases/tag/v1.4) |
| 文件 | [Gaoming-WiFi-Meter-1.4_2026-12-18.apk](https://github.com/chinayuli888-hash/gaoming-wifi-meter/releases/download/v1.4/Gaoming-WiFi-Meter-1.4_2026-12-18.apk) |
| 包名 | `cn.gaoming.wifimeter` |
| 版本码 | 14 |
| 大小 | 1,539,117 字节 |
| SHA-256 | `614abc598958e0b0ac6cb83cb3845c241c7773d2610cdf433c118b0fca3354fe` |
| 签名证书 SHA-256 | `47257884054a145c92221d37790397cb63a5b8c5a2c2a7c0a3c51663cf7857eb` |

[查看所有版本](https://github.com/chinayuli888-hash/gaoming-wifi-meter/releases)　·　[上一公开版 V1.1](https://github.com/chinayuli888-hash/gaoming-wifi-meter/releases/tag/v1.1)　·　[V1.1 原始说明与图册](https://github.com/chinayuli888-hash/gaoming-wifi-meter/tree/v1.1#readme)

如遇安装或显示问题，可在 [问题反馈](https://github.com/chinayuli888-hash/gaoming-wifi-meter/issues) 中提供机型、Android 版本和操作步骤。请先遮挡网络名称、地址、设备标识与个人信息。
