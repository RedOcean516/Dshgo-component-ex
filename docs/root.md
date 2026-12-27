# DSH Go 总控（dshgo-control-widget）

一个 4×2 桌面组件：左边是 3×2 的「伙伴小屋」美化区（实时读取 DSH Go 的伙伴快照），右边是 1×2 的总开关。总开关是整个 DSH Go 的唯一电源控制，优先级高于保活守护 / KillGuard。保活模块（原 OriginGuard 守护 + KillGuard Xposed）已与这个组件合并为一个 KernelSU 模块包。

## 安装

- **推荐：只刷一个合并包** [DSHGo-Control-AllInOne-v0.4.0.zip](../downloads/DSHGo-Control-AllInOne-v0.4.0.zip)（KernelSU/Magisk 模块格式；模块 id 仍为 `dshgo-origin-core`）。它包含：
  - 总控 APK `com.dshgo.controlwidget` v1.1.0（versionCode 2），模块安装时由 `customize.sh` 自动 `pm install -r`；
  - 保活守护 `origind` / `originsuper` / `originctl`；
  - KillGuard Xposed `dev.originguard.killguard` v0.1.1（随包安装并注册到 Vector/LSPosed）；
  - `install-controlwidget.sh`（开机兜底更新组件）、`module` 的 action 按钮重装脚本。
  旧的模块 WebUI 总开关已移除、`state.conf` 会保留。刷入后在 KernelSU 管理器里重启一次；桌面添加 4×2「DSH Go 总控」组件、打开 app 授予 root。
- 也可以只装 APK：downloads/root-module.zip（内含总控 APK）（包名 `com.dshgo.controlwidget`，v1.1.0 / versionCode 2，minSdk 26 / targetSdk 31）。**但只装 APK 就没有保活守护和 KillGuard 系统层拦截**，只有完整总控（ON/OFF、实时状态）。推荐用上面的合并模块。
- 依赖：DSH Go（`io.github.ccch1mneyyy.dsh_app`）已安装；KernelSU / Magisk root；KillGuard 需要 Vector / LSPosed（模块安装时自动注册）。合并后 `/data/adb/modules/dshgo-origin-core` 同时是保活与总控的唯一模块目录。
- 模块刷入时 `customize.sh` 会安装/更新总控 APK、安装 KillGuard 并完成 Vector 注册（已测试）；APK 安装/组件更新不需要重启，重启用于让新模块的开机脚本和 Xposed 注入完成加载。
- 安装后打开「DSH Go 总控」，授予 root。配置页会自动把本应用加入 Doze 白名单和后台运行 appops。
- **必须**在系统 设置 → 电池 → 后台耗电管理 里把「DSH Go 总控」设为「允许后台耗电」。默认的「智能控制」不够：实测 vivo 的 `fast_freezer` 会在几秒内冻结前台服务，冻结期间监视停摆。（本机已设置）
- 桌面空白处 → 编辑/组件 → 找到「DSH Go 总控」→ 添加 4×2 组件 → 完成。

## 总开关做什么

**ON（从关闭或未完全启动时点击）**

1. 如果真实状态是 PARTIAL（例如主进程还在、引擎已死）：先走一遍完整停止流程（关守护、解除系统绑定、force-stop 并等进程清零），再从冷状态启动，因为界面入口只能操作现存界面，不会重新拉起已死的 node 引擎。
2. 启动保活守护：`originctl on`（守护 + KillGuard 门控 1）；恢复 DSH Go 的 `NoticeListener` 通知监听、`PhoneA11yService` 无障碍。ON 期间总控会持续确认守护/门控仍在：被手动 `originctl off` 或守护消失时，会在几秒内重新拉起（新行为）。
3. 用 DSH Go 当前的桌面入口（`MAIN`/`LAUNCHER`，运行时解析当前启用的 launcher alias，本机是 `.LauncherFrost`）启动，最多两次，分别等待 12s / 18s，直到真实 UID 进程 + 3080 端口就绪。因为 ON 之前 DSH Go 必为 OFF（无进程）或先被完整停止的 PARTIAL（无缓存 Flutter 引擎），所以冷启动落在工作首页，不会进入「手机操控」页；也不再用「新对话」快捷入口去聚焦输入框，不会主动拉起输入法。
4. 成功后再次确认通知监听恢复，记录真实状态。

**OFF**

1. `originctl off` + `setprop persist.originguard.killguard 0`（总开关高于守护；之后监视服务若发现守护被重新打开，会再次关掉）。
2. `su 2000 -c 'cmd notification disallow_listener …'`，让 NotificationManagerService 真正解绑 `NoticeListener`（只改 secure 设置不够）。
3. 从 `enabled_accessibility_services` 移除 DSH Go 的 `PhoneA11yService`；若列表为空则删除该设置并把 `accessibility_enabled` 置 0。
4. `am force-stop`，等待 UID 10284 的进程与 3080 端口清零；超时后再补一次完整停止。**从不直接 kill 进程**：实测直接 kill 会让 AMS 把 DSH Go 的粘性服务当作崩溃而反复拉起。
5. 确认完全关闭后才显示「已关闭」；否则显示「终止中…」并由监视服务继续清理。

ON 失败时自动回退到 OFF（`desired_on=false`），不会留下“开关显示开启、实际没开”的假象。

## 外观

- 右侧 1×2 总开关尺寸未变。ON 是干净的静态绿色电源按钮（原来 12 帧轮播/跑马灯和深色切边已删除）；OFF/过渡/未完全启动沿用红色按钮或旋转指示。
- 伙伴小屋的像素鲸鱼从 70dp 放大到 96dp；中间文字列相应变窄（允许挤压）。消息框最多 3 行、随内容自动增高。
- 卡片、开关底板、状态胶囊、消息框均为半透明玻璃底色（alpha 约 0.72–0.80），壁纸可透出；浅色模式用白色玻璃 + 深色文字，深色模式用深蓝玻璃 + 浅色文字，系统深浅色切换后约 1–2 秒组件自动重绘。
- 这是透明玻璃质感，不是真正的背景模糊：Android 桌面小组件的 RemoteViews 没有对壁纸做实时 backdrop blur 的 API，小组件也没有自己的窗口；没有、也不会用“截壁纸”之类的方式伪装。只有未来系统/桌面暴露该能力时才能接入。

## 实时状态检测

- 常驻前台服务每 **1.5 秒**探测一次：root 读取 `ps -A` 中 UID 10284 的存活进程（忽略 Z/X 僵尸）、连接 `127.0.0.1:3080`、读取 `persist.originguard.killguard`。
- 判定：**ON** = 主进程在 + 引擎端口通；**OFF** = 无 UID 进程且端口关闭；其他为 **PARTIAL**；root 读取失败为 **UNKNOWN**。
- 组件显示严格跟随真实状态：

| 真实状态 | 组件显示 |
| --- | --- |
| 主进程 + 引擎都在 | 静态绿色电源图标 +「已开启」 |
| 无进程、端口关闭 | 红色电源图标 +「已关闭」 |
| 主进程或引擎缺一个 | 旋转指示 +「未完全启动」 |
| 正在切换 | 旋转指示 +「启动中…」/「终止中…」 |
| 暂时读不到状态 | 旋转指示 +「同步中…」（保留上一次真实状态，不再误报缺 root） |
| root 不可用 | 「需要 root」 |

- 已处于 OFF 时，如果 OriginGuard/KillGuard 被别的入口重新打开，或者 DSH Go 被系统拉起，监视服务会把守护再次关掉并 force-stop，保持 OFF。
- 伙伴小屋每 12 秒读取一次 DSH Go 的快照 `shared_prefs/companion_widget.xml`（只读）。应用自身的挂载命名空间看不到别的应用私有目录，所以这一步用 `su -M`（KernelSU/Magisk 的全局挂载命名空间）。快照缺失时显示占位内容。
- 启动落点：ON 先保证进程全新（OFF 无进程；PARTIAL 先 force-stop 完全停止），再用 DSH Go 当前启用的桌面 alias 正常冷启动，落在工作界面且不主动拉起输入法。DSH Go 的 Flutter 引擎会由守护服务保活并在划掉最近任务后保留页面栈；开启后工作界面就是引擎当前页面，因此随后划掉 DSH Go 再从图标进入仍是工作界面。若之后自己手动进了别的页面，DSH Go 会保留那个页面（引擎设计）；总开关 OFF→ON 会重新冷启动回工作界面。
- 前台服务带常驻通知「DSH Go 总控 · 状态」，点击打开配置页。移除组件后服务会自动停止。

## 权限与系统影响

- 总开关通过 root 读取进程、启停保活守护 / KillGuard 门控、执行 `force-stop`、修改两条系统设置（通知监听、无障碍）并读取 DSH Go 快照。它不读取、不修改 DSH Go 的聊天数据或配置。
- 保活守护（原 OriginGuard）已并入同一模块：ON 时 root 守护每 0.5 秒把 DSH Go UID 进程的 `oom_score_adj` 设为 -1000，并在 DSH Go 自身启用了手机操控时维护无障碍（缺组件就补、未绑定就重绑）；它不会主动打开 DSH Go 界面或拉起已退出的引擎。KillGuard（内嵌 Xposed APK，模块自动安装并注册到 system/0）在门控为 1 时拦截 system_server 层对 DSH Go 的 force-stop / kill / vivo RMS 清理调用；不影响其它应用，找不到 ROM 方法时 fail-open。
- OFF 会临时吊销 DSH Go 的通知监听并移除其无障碍组件；ON 会**无条件恢复**这两项（即使之前未启用）。其他应用的通知监听/无障碍条目会保留。
- 如果系统杀掉了引擎而主进程还在，组件不会假装已开启：会显示「未完全启动」；点一下开关即执行上面的干净冷重启。
- 必须保留前台服务；系统电池设置里的「允许后台耗电」是本机持续监视能工作的前提。

## 构建

`build.sh` 在 DSH Go 自带的 rootfs chroot 里构建（aapt2 编译/链接 → javac → d8 → 打包 classes.dex → zipalign → apksigner），使用 platform31 的 `android.jar`，minSdk 26 / targetSdk 31。keystore 与旧 companion 组件一致（`keystore.jks`，alias/pass `dshgocompanion`），所以可覆盖升级。

在手机上重建时注意：先删除旧的 `/tmp/controlwidget` 再推整个工程，否则 `adb push` 会嵌套出第二层目录，编译的仍是旧源码。

```sh
# 路径以本机为例，见 build.sh 内的工具路径
adb shell "rm -rf /data/user/0/io.github.ccch1mneyyy.dsh_app/files/runtime/rootfs/tmp/controlwidget"
adb push dshgo-control-widget /data/user/0/io.github.ccch1mneyyy.dsh_app/files/runtime/rootfs/tmp/controlwidget
adb shell "chroot /data/user/0/io.github.ccch1mneyyy.dsh_app/files/runtime/rootfs /bin/sh /tmp/controlwidget/build.sh"
```

## 已验证（vivo X Fold2 V2266A / Android 16 / KernelSU）

- ON/OFF 多次循环：`allow_listener` / `disallow_listener` 均为 `code=0`，NMS 日志有 Allowing/Disallowing；守护、KillGuard、无障碍、通知监听、引擎按预期启停。
- OFF 后 UID 10284 进程约 1–2 秒清零并稳定保持（10 秒以上采样），不直接 kill 进程。
- 手动重新打开 OriginGuard 后，OFF 状态下监视服务约 1 秒内再次关掉守护，组件保持「已关闭」。
- ON 时强杀主进程：守护约 1 秒内把它拉起，组件保持「已开启」。
- ON 时只杀 node 引擎：约 2–3 秒内组件变为「未完全启动」；点开关后日志出现 `partial state before ON; clean restart`，约 7.5 秒恢复完整 ON（监听/无障碍/守护/引擎齐全）。
- 未设置「允许后台耗电」时组件进程约 5 秒被 `fast_freezer` 冻结、监视停摆（表现为状态不更新）；设为「允许后台耗电」后静置 40 秒以上保持 `cgroup.freeze=0`，快照心跳与 1.5 秒轮询持续运行。
- 伙伴小屋正确显示 DSH Go 当前快照（Deepseek / 在小屋里等你 / 实时台词）。
- 从完全关闭点 ON：日志 `start attempt 0: Starting: Intent { act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER] cmp=io.github.ccch1mneyyy.dsh_app/.LauncherFrost }`；约 7 秒后 busy=false，落地为工作界面（“新对话 / 下午好，今天想做点什么？”），`dumpsys input_method` 的 `mInputShown=false`（没有自动拉起输入法）；主进程、引擎、守护、通知监听、无障碍全部恢复。
- 引擎被杀 → 组件「未完全启动」→ 点总开关：日志 `partial state before ON; clean restart`，随后仍用 `.LauncherFrost` 冷启动，约 10 秒恢复完整 ON，同样 `mInputShown=false`。
- ON 后从最近任务划掉 DSH Go（任务被移除，进程仍由守护服务保活）→ 从桌面图标重新进入：仍是工作界面，`mInputShown=false`。
- 外观：ON 使用静态绿色按钮（`ViewFlipper`/12 帧已删），无深色切边；鲸鱼 96dp、消息框最多 3 行自动增高；开关 tile 尺寸未变。
- 深浅色：`cmd uimode night yes` 后约 1–2 秒自动变深蓝玻璃/浅色文字，恢复 `custom_schedule` 后自动变回白色玻璃/深色文字（未重装、未手动刷新）。
- 合并模块：`ksud module install DSHGo-Control-AllInOne-v0.4.0.zip` 输出 `Module installed successfully!`；`customize.sh` 保留了原总开关 `state.conf`、重新注册 KillGuard（scope system/0）、识别到总控 APK 已装 versionCode 2；`install-controlwidget.sh --force-install` 实测 `pm install rc=0: Success`，装后 v1.1.0 / versionCode 2。
- 活动模块目录已同步为 v0.4.0：`module.prop`、守护脚本、`controlwidget/dshgo-control-widget.apk`（哈希 `e67ecfcd…`，与主机 APK 一致）和 `killguard/KillGuard-v0.1.1.apk`；旧 `webroot` 总开关已删除，暂存更新目录已清理。**本轮未重启手机**，所以重启后的完整开机链路（新 service.sh 自启守护、KillGuard 注入、开机兜底安装）只做了脚本语法检查，未实机走查；建议重启一次确认。
- ON 期间守护自愈：手动执行 `originctl off`（enabled=0、daemon=0、killGuard=0）后，总控在几秒内自动重新执行 `originctl on`，恢复 `enabled=1 / daemon=12134 / killGuard=1`，DSH Go 保持运行、组件仍显示已开启。

## 已知限制

- 开关依赖系统允许的后台执行能力；在 vivo 上必须保留「允许后台耗电」。
- 当 DSH Go 处于 PARTIAL 时，组件只如实显示「未完全启动」，不会自动反复重启 DSH Go；点开关才会执行冷重启修复。
- OFF/ON 会切换 DSH Go 的通知监听与无障碍绑定，这是把粘性服务彻底停住所必需的。
- ON 使用普通桌面冷启动，不主动弹输入法；实测冷启动落在工作界面。若之后手动进了其它页面，DSH Go 的缓存引擎会保留那个页面（此时总开关 OFF→ON 会回工作界面）。
- 真正的背景模糊（毛玻璃）在 Android 桌面小组件里不可实现（RemoteViews 无法模糊壁纸、也没有独立窗口）；当前是半透明玻璃 + 日/夜自适应的替代，不使用壁纸截图。
- 合并包内 KillGuard 必须是独立的 Xposed APK（随模块自动安装并注册到 Vector/LSPosed），这是 Xposed 机制决定的；总控 APK 也由同一个模块安装。对使用者来说只有一个模块包、一个总开关；这两个 APK 都不需要单独操作。
- 合并模块的安装已完成、活动模块内容与 zip 一致，但手机在本轮没有重启；下次重启会运行新的合并版 `service.sh`/`install-*`。若重启后 KernelSU 模块页仍缓存旧名称，刷新/重启一次即可。
