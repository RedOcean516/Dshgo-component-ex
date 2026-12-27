# DSH Go 总控 · Shizuku 无 Root 版

同一套 4×2 外观（静态绿色电源按钮、96dp 像素鲸鱼、3 行自动增高消息框、半透明玻璃卡片与深/浅色自适应），但这次**不需要 root**：总开关通过 **Shizuku** 以 ADB shell 身份执行控制命令。

- 包名：`com.dshgo.controlwidget.shizuku`（与 Root 版 `com.dshgo.controlwidget` 不同，可共存）
- 版本：v1.0.0（versionCode 1），minSdk 26 / targetSdk 31
- APK：downloads/shizuku.zip（内含 APK）
- 依赖：Shizuku 应用（本机 13.2.1，任意较新的版本即可）已安装并处于运行状态；首次使用时在本应用里授予 Shizuku 权限。
- 构建状态：**编译通过，APK 结构与内容已校验；按用户要求未在真机安装/测试。**

## 能做什么（Shizuku / ADB shell 身份）

总开关每次点击都会通过 `Shizuku.newProcess` 启动一个 `/system/bin/sh` 进程，以 Shizuku 服务身份（用无线调试/ADB 启动时是 **uid 2000 shell**，不是 root）运行以下命令：

- **ON**：`cmd notification allow_listener` 恢复 DSH Go 的通知监听；`settings put secure enabled_accessibility_services` 把 `PhoneA11yService` 加回无障碍列表；用 `am start` 走 DSH Go 当前启用的桌面入口冷启动，落在工作界面，不主动弹输入法，等待主进程 + 本机引擎（端口 3080）就绪。
- **OFF**：`cmd notification disallow_listener` 真正解除通知监听绑定；从无障碍列表移除 DSH Go 的组件；`am force-stop` 后等待 UID 进程与 3080 端口归零，超时再补一次。**不直接 kill -9**。
- **实时状态**：每约 1.5 秒通过 Shizuku shell 读取 `ps -A -o PID,UID,STAT,NAME` 的 DSH Go UID 进程，加上应用自己的 TCP 3080 探测；显示规则与 Root 版一致（已开启 / 已关闭 / 未完全启动 / 启动中 / 终止中 / 同步中 / 需要 Shizuku）。
- **Shizuku 能做到的“保活”**：ON 期间约每 10 秒重新确认一次通知监听与无障碍绑定（re-assert）。Android 因此会倾向于继续保持/重新绑定 DSH Go 进程——这是 ADB shell 身份能拿到的主要保活杠杆。它无法设置别的应用的 `oom_score_adj=-1000`，无法拦截 `am force-stop` / 系统清理 / 厂商 RMS kill，也无法让 Shizuku 在重启后自动启动。
- **ON/OFF 优先级**：OFF 后监视服务会持续把任何重新出现的 DSH Go 进程压回关闭；但前提是 Shizuku 仍在运行且权限仍被授予。

## 做不到的（相对 Root 模块的差距）

| 能力 | Shizuku 无 Root 版 |
| --- | --- |
| 完整启动 / 完整终止 DSH Go（含引擎状态校验） | ✅ |
| 吊销/恢复通知监听，移除/恢复无障碍 | ✅ |
| 实时进程 + 引擎端口探测、准确状态显示 | ✅ |
| 维持通知监听/无障碍绑定以促使系统重新拉起（轻量保活） | ✅（每约 10 秒 re-assert） |
| 把 DSH Go 的 OOM 优先级设为 -1000 | ❌ 需要 root |
| KillGuard：拦截 system_server 的 force-stop / kill / 厂商 RMS 清理 | ❌ 需要 root + Xposed |
| 开机后自动恢复保活 | ❌ Shizuku 无 root 时重启后需手动启动（ADB/无线调试） |
| 读取 DSH Go 私有快照（伙伴实时台词） | ❌ shell 读不到；尝试 `run-as`，但 DSH Go release 不可调试。伙伴小屋显示静态默认内容 |
| 在 Shizuku 被关闭/杀死后继续工作 | ❌ 会显示「需要 Shizuku」，直到重新启动 Shizuku |
| 作为前台服务持续监视（需要系统“允许后台耗电”） | ✅ 应用自己的 FGS + 电池白名单 |

> 结论：这是“Shizuku 的极限”——把非 root 能做的总开关、系统绑定切换、状态校正和绑定级保活做到位；OOM 优先级、KillGuard 强停拦截、开机自启保活是 root/Xposed 专属，无法用 Shizuku 替代。

## 安装与授权

1. 先安装并启动 **Shizuku**（推荐无线调试或电脑 ADB 启动；不 root）。确认 Shizuku 状态为「正在运行」。
2. 安装 `dshgo-control-widget-shizuku.apk`。它不请求 root，也不依赖 KernelSU / Magisk / Vector / LSPosed。
3. 打开「DSH Go 总控 Shizuku」：
   - 如果 Shizuku 未运行：状态显示「Shizuku 未运行」，请先启动 Shizuku，再点「授权 / 重新检测」。
   - 如果 Shizuku 正在运行但尚未授权：点「授权 / 重新检测」，在 Shizuku 弹窗中允许本应用访问（也可以用 Shizuku 管理器里的授权列表管理）。
   - 授权成功且 DSH Go 状态读到后，「完成」才会启用。
4. 按提示把本应用加入系统 **允许后台耗电**（vivo 等系统会冻结未加白的前台服务）。
5. 桌面添加 4×2 **DSH Go 总控 Shizuku** 组件。未获得 Shizuku 权限时点组件开关会跳回授权界面，不会假装成功。
6. 重启手机后：Shizuku 通常不会自启（没有 root），请重新启动 Shizuku；总控会在几秒内发现 Shizuku 就绪并恢复可用（授权状态由 Shizuku 保存）。

## 使用说明

- 只使用组件右侧 1×2 总开关；ON/OFF 行为如上。
- 状态展示：已开启（主进程 + 引擎）、已关闭（零进程/端口关闭）、未完全启动（缺主进程或引擎，旋转指示）、启动中/终止中（切换时）、同步中（Shizuku 就绪但探测暂时失败，保留上次真实状态）、需要 Shizuku（Shizuku 未运行/未授权）。
- 伙伴小屋显示静态默认鲸鱼与默认文案（动态伙伴快照需要 root 版）。
- 外观：ON 为静态绿色按钮；深色/浅色透明玻璃主题自动跟随系统；不使用壁纸截图，也没有真正的背景模糊（Android RemoteViews 限制，与 Root 版相同）。

## 与 Root 版共存/切换的注意事项

- 两个版本包名不同，可以同时安装；但**不要同时启用两个总控/保活**。
- Root 模块的 KillGuard 门控为 1 时，会拦截对 DSH Go 的 force-stop——本无 Root 版的 OFF 也会被它挡住。若你手机上同时装着 Root 模块，请先在 Root 版总控里 OFF（或停用该模块）再使用 Shizuku 版；反之以纯无 Root 设备使用本版。
- Shizuku 如果被以 root 模式启动，命令会以 Shizuku 的 root 身份执行，能力会超过本方案的设计前提；另外 `cmd notification` 在 uid 0 下可能反而因身份不是 shell 而失败。本方案按 **无线调试/ADB（shell）** 身份设计。
- 不同厂商 ROM 给 shell 的权限不完全相同；`am start` 在后台/锁屏时可能被系统拦截，建议亮屏解锁后操作 ON。`am force-stop`、`cmd notification`、`settings put secure` 在标准 Android shell 权限下应当可用，但本版未做真机遍历。

## Shizuku API 说明

- 客户端固定使用 **Shizuku API 13.0.0**（该版本仍提供 `newProcess`；13.1.4 客户端已不再提供该方法，官方建议迁移到 UserService）。手机上的 Shizuku 管理端 13.2.1 服务端仍包含 `newProcess` 实现，因此可与 13.0.0 客户端配合。若未来 Shizuku 移除该服务端方法，需要改用 UserService 重写执行层（本版未实现）。
- 打包的 SDK 由 `dev.rikka.shizuku:api:13.0.0` + `aidl:13.0.0` + `shared:13.0.0` + `provider:13.0.0` + `androidx.annotation:1.3.0` 合并为一个 jar；Manifest 已加入 `ShizukuProvider`（authority `com.dshgo.controlwidget.shizuku.shizuku`，权限 `android.permission.INTERACT_ACROSS_USERS_FULL`）、`moe.shizuku.manager.permission.API_V23` 与 `moe.shizuku.client.V3_SUPPORT` meta-data。
- 授权流程：配置页注册了 `Shizuku.addRequestPermissionResultListener`；按「授权 / 重新检测」时调用 `Shizuku.requestPermission()`；结果回调后重新检测。Shizuku 未运行或权限被拒时「完成」保持不可用。

## 构建

APK 在 DSH Go 自带的 rootfs chroot 中用与 Root 版相同的 `build.sh` 构建（aapt2 → javac → d8 → zipalign → apksigner），额外把 `libs/shizuku-sdk.jar` 解包进 `build/classes` 一起打进 `classes.dex`。

```sh
# 手机 rootfs 路径以本机为例
adb shell "rm -rf /data/user/0/io.github.ccch1mneyyy.dsh_app/files/runtime/rootfs/tmp/controlwidget-shizuku"
adb push dshgo-control-widget-shizuku /data/user/0/io.github.ccch1mneyyy.dsh_app/files/runtime/rootfs/tmp/controlwidget-shizuku
adb shell "chroot /data/user/0/io.github.ccch1mneyyy.dsh_app/files/runtime/rootfs /bin/sh /tmp/controlwidget-shizuku/build.sh"
adb pull /data/user/0/io.github.ccch1mneyyy.dsh_app/files/runtime/rootfs/tmp/controlwidget-shizuku/build/dshgo-control-widget-shizuku.apk
```

APK：1,092,730 字节，SHA-256 `cd82c5655d2705c4939e8ffcbfee87f9518d135928b68920b73f58f89dc00a51`。

## 已验证（仅编译级/静态校验，无真机测试）

- `aapt2 dump badging`：`com.dshgo.controlwidget.shizuku`，versionName `1.0.0` / versionCode `1`，minSdk 26 / targetSdk 31；申请了 `moe.shizuku.manager.permission.API_V23`。
- Manifest 二进制解析确认 `rikka.shizuku.ShizukuProvider`、authority、权限、`moe.shizuku.client.V3_SUPPORT` 元数据。
- dex 包含 `rikka/shizuku/Shizuku`、`ShizukuProvider`、`newProcess` 及 Shizuku Shell 代码；不包含 `su 2000`、`originctl on`。
- 未安装到手机；未实际启动 Shizuku 授权、ON/OFF、保活循环等运行时流程。按你的要求不做上机测试，以上运行时行为基于代码路径与 Shizuku API 语义推断。

## 风险与安全

- 这是无 root 方案：不修改系统分区，不装模块，不用 Xposed；可随时在 Shizuku 管理器中撤销本应用权限或停止 Shizuku 来收回能力。
- Shizuku 通过无线调试/ADB 启动后，本应用能做的事不会超过 ADB shell；不能读 DSH Go 私有数据（除非目标可调试），不能绕过 Android 的包权限。
- 不采集、不上传任何数据；所有设置都在本机。

## 第三方

- Shizuku API © RikkaApps，MIT License（https://github.com/RikkaApps/Shizuku-API）。
- 伙伴小屋美术/像素鲸鱼来自 DSH Go，版权归其原作者；本组件只做桌面展示，不修改 DSH Go。
- KillGuard / OriginGuard 仅属于 Root 模块包，本无 Root 版不包含它们。
