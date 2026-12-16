# Changelog

## 0.7.8

- 适配 DSH **0.3.0-rc.2** 的前端壳：`app/src/main/assets/dsh-web/` 同步为
  0.3 的 `index-*.js` / `index-*.css` 与字体（12 个文件，0.8 MB；原 0.2.2-rc.1 为
  88 个文件 / 5.1 MB）。0.3 把界面主体拆成 `/plugins/*` 客户端模块由桌面端下发，
  入口壳仍从 APK 读；旧哈希文件缺失时本来就会回落到隧道，0.2.x 桌面照常工作。
- `LocalProxy` 的静态白名单补上 0.3 `index.html` 直接引用的 `/apple-touch-icon.png`、
  `/icon-192.png`、`/icon-512.png`、`/icon-maskable-512.png`；未内置时仍回落到隧道。
- `tools/sync-web-assets.mjs` 一并导出这些根图标。Desktop 0.3 的 `/plugins/*` 已自带
  `Cache-Control: immutable`，无需 App 改动缓存逻辑。

代码与资源瘦身，**行为无变化**：

- 删除未引用代码：`LocalProxy.kt` 的 `ByteArrayOutputStream` import 与 `MAX_HEAD_BYTES` 常量。
- 删除 9 个零引用 drawable（`bg_group`、`bg_handle`、`bg_sheet`、`ic_check_circle`、`ic_close`、
  `ic_dsh_offline`、`ic_key_expired`、`ic_lock`、`ic_paste`）与 `dimens.xml` 里 10 个零引用尺寸
  （`icon_size_app_bar` + 整套 `spacing_*`）。
- `TunnelStream.reset()` 复用 `abort()` 的清理逻辑（保留 `aborted` 守卫与随后的 RST）。
- 四张与普通图标**字节相同**的 `ic_launcher_round.png` 删除，`roundIcon` 改指 `@mipmap/ic_launcher`。

受跟踪内容 280,428 → 265,026 字节。构建通过，雷电 14 上装包验证：首页、会话顶栏、WebView 正常。

## 0.7.7

- 顶栏：设备名称过长时不再把刷新/断开/设置挤出屏幕 —— 名称与状态胶囊放进一个可伸缩的行里，
  名称单行省略，胶囊最多 128dp 后省略。

## 0.7.6

- 「断开连接」从网页里的悬浮按钮移到 App 顶栏，紧挨刷新按钮；点击仍走确认框。
- 配套插件 0.2.5：去掉网页侧两颗悬浮按钮（会话栏、断开），并把 token 用量/速度放回输入框下方。

## 0.7.5

- **重连不再整页重载**：旧逻辑在任何「非 READY → READY」时清掉 `loadedPort`，于是隧道每次重拨
  都会 `loadUrl` 一次（先露 App 画布再重绘页面，看起来就是在两个界面之间跳）。现在只有真正的
  传输切换（中转 ↔ 直连）才重载。实测三次重拨 = 一次真实加载 + 零重载。
- **重连不再盖住已渲染的页面**：连接中/断开面板只在屏幕上没有可用内容时整屏显示。
- **白屏会说明原因**：WebView 低于 Chrome 119 时页面抛 `Promise.withResolvers is not a function`，
  `#root` 恒空。现在检测后提示实际版本与更新方式，而不是留一张白屏。
- debug 构建启用 WebView 远程调试（`chrome://inspect`）。

## 0.7.4

- 内置壳资源同步到 DSH 0.2.2-rc.1（`index-BgUyXZcc.js` 等，88 个文件 / 5.1 MB）。App 代码零改动。
- 新增 `tools/bootstrap-toolchain.sh` 与 `tools/build-apk.sh`：工具链可放在仓库外，一条命令出包。
- 首次给出签名 release 包（RSA 4096，`CN=DSH Remote`）。

## 0.7.3

- 内置壳资源改为同时携带 0.2.1-rc.3 的前端，供仍是旧壳的桌面端使用。

## 0.7.2

- 中转连接后展示中转观察到的公网地址。

## 0.7.1

- 直连候选并行探测；跳过虚拟网卡与不属于本机网段的外网地址。

## 0.7.0

- **直连传输**：经中转建立连接后，探测局域网 / IPv6 候选地址，可达则切换过去，让中转退出数据通路；
  直连失效时自动回落到中转。
- 首屏加载遮罩：侧栏数据到位前显示进度，避免半渲染的框架闪现。

## 0.6.2

- 会话页全屏化；页面底部 dock 抬到导航栏之上（安全区）。
- 真正可用的深色配色。

## 0.6.1

- 导航栏内衬颜色跟随页面背景，消除接缝。

## 0.6.0

- 全局设置（日志、关于）、按电脑分别维护连接。

## 0.5.2

- 修复 `ERR_EMPTY_RESPONSE`：隧道对每个 DATA 帧先解密并推进计数器，流已关闭只丢明文；
  解密失败才整条重连。在真机上确认。

## 0.5.1

- 首页 `/` 永远走隧道（避免个别 Android 版本把目录当空文件用 0 字节 200 回应）；
  隧道未连通返回 503、代理异常返回 502，不再空响应断开。
- 连接串行化、本地代理同步绑定一次并在重连时复用；WebView 主框架被拒时自动重试两次。
- 诊断日志：`adb logcat -s DshProxy` 能看到请求方法/路径、隧道状态与异常栈。

## 0.5.0

- 心跳重连（20 秒 PING / 45 秒判死）、静音通知、通知内「断开」。
- 上传/下载走 `FileProvider`，修复相册与云盘 provider 的授权问题。
- 顶栏内衬修复。

## 0.4.0

- 手机版 DSH 设置布局（导航变横向标签页）；WebView 文件/相册选择器。

## 0.3.0

- gzip 转发 + 不可变缓存，显著加快首屏。
- 原生文件打开；设置弹层重做。

## 0.2.0

- 内置 DSH 前端壳资源，由回环代理直接回放。
- 侧栏改为覆盖式抽屉；恢复 token 用量条。
- 明文流量限定在回环地址；配对信息排除在备份之外。

## 0.1.0

- 首个版本：参考式浅色 UI、前台保活服务、序列化的 AEAD 计数器。
