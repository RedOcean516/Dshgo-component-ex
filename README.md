<div align="center">

<img src="images/hero.png" alt="DSH Go 总控 — 浅色与深色模式" width="880">

# DSH Go 总控

**一个 4×2 桌面小组件，控制 DSH Go 的完整启停。**

左边 3×2 伙伴小屋，右边 1×2 总开关 —— 两种实现：
**KernelSU Root 模块（完整能力）** 或 **Shizuku 无 Root（能力上限）**。

[![Android](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)](#)
[![Root](https://img.shields.io/badge/root-KernelSU%20module-FF6F00)](#-下载)
[![Rootless](https://img.shields.io/badge/rootless-Shizuku-4C8BF5)](#-下载)
[![Widget](https://img.shields.io/badge/widget-4%C3%972-6C5CE7)](#)

</div>

An Android 4×2 home-screen widget that fully starts and stops **DSH Go** with one master switch. Ships in two flavours: a full-featured **KernelSU root module** (keep-alive daemon + KillGuard Xposed) and a best-effort **rootless Shizuku edition** that works with only ADB-shell privilege.

---

## ✨ 亮点

- **一个总开关**：右侧 1×2 开关是整个 DSH Go 的唯一电源控制；左侧 3×2 是实时伙伴小屋。
- **完整启动 / 完整终止**：ON 恢复系统绑定并启动 DSH Go（工作界面 + 本机引擎 :3080）；OFF 先解除通知监听与无障碍绑定，再 `am force-stop` 并验证零进程。
- **实时状态，不假装成功**：约 1.5 秒探测一次真实 UID 进程 + 引擎端口；`已开启 / 已关闭 / 未完全启动 / 启动中 / 终止中 / 同步中 / 需要 Shizuku(root)` 严格跟随真实状态。
- **Root 模块高于保活**：OFF 会先关守护与 KillGuard 门控；ON 期间总控持续确认守护存在，被外部停掉会在几秒内重新拉起。
- **干净的外观**：静态绿色电源按钮（无跑马灯/深色切边）、96dp 像素鲸鱼、最多 3 行自动增高的消息框；右侧开关尺寸不变。
- **透明玻璃 + 深浅色自适应**：卡片/开关/胶囊均为半透明玻璃，浅色白玻璃、深色深蓝玻璃，系统切换后约 1–2 秒自动重绘。**不使用壁纸截图**；真正的背景模糊在 RemoteViews 里不可实现，这里做到的是透明玻璃质感。
- **冷启动不弹输入法**：总开关从完全关闭/半启动 ON 时用普通桌面入口冷启动，落在工作界面，不主动拉起 IME。

---

## 📦 下载

| 方案 | 唯一交付包 | 版本 | 内容 |
| --- | --- | --- | --- |
| 🟠 **Root · 完整能力** | [DSHGo-Control-AllInOne-v0.4.0.zip](downloads/DSHGo-Control-AllInOne-v0.4.0.zip) | 模块 v0.4.0 / 7 · 组件 v1.1.0 / 2 | **一个 KernelSU/Magisk 模块包**：总控 APK + 保活守护 + KillGuard Xposed + 安装脚本。总控 APK 随模块自动安装，不再单独发 APK。 |
| 🔵 **Shizuku · 无 Root** | [DSHGo-Shizuku-v1.0.0.zip](downloads/DSHGo-Shizuku-v1.0.0.zip) | v1.0.0 / 1 | APK + 说明 + 校验文件。无需 root / KernelSU / Xposed；需要 Shizuku 应用运行并授权。 |

```text
770c5f2e6b54ab40cf5f0784764aeb49c2038fddb21d52ab488468271bc0da81  DSHGo-Control-AllInOne-v0.4.0.zip
88df93571c775acdc53e99a9b518e2eec395c3f0d5787fa64f6610cec141627a  DSHGo-Shizuku-v1.0.0.zip
```

> 所有下载都在本仓库的 [`downloads/`](downloads/)。校验和也见 [`downloads/SHA256SUMS.txt`](downloads/SHA256SUMS.txt)。

---

## 🧭 选哪个？

| 你的情况 | 推荐 |
| --- | --- |
| 手机有 KernelSU / Magisk，并且愿意装 Vector / LSPosed | **Root 模块包**：完整保活、KillGuard、实时台词、开机持久 |
| 不想/不能用 root，但能启动 Shizuku（无线调试或电脑 ADB） | **Shizuku 包**：总开关完整可用；保活只到“维持系统绑定”，无 OOM 保护/强停拦截/开机自启 |
| 只要一个可安装的包，不想管多个 APK | **Root 模块包**（总控 APK 已内含） |

---

## 🧩 架构

### Root 方案 · 一个模块

```mermaid
flowchart TB
    W["4×2 总控组件<br/>1×2 总开关"] --> S["ControlService 前台服务<br/>约 1.5s 轮询"]
    S -->|"ON/OFF · originctl"| D["保活守护 origind / originsuper"]
    S -->|"am start / force-stop<br/>通知监听 / 无障碍"| G["DSH Go 主进程 + 引擎 :3080"]
    D -->|"oom_score_adj=-1000<br/>无障碍维护"| G
    K["KillGuard Xposed<br/>system_server"] -.->|"force-stop / kill / 厂商 RMS 拦截"| G
    M["KernelSU 模块 dshgo-origin-core"] --- W
    M --- D
    M --- K
```

### Shizuku 方案 · 无 Root

```mermaid
flowchart TB
    W["4×2 总控组件<br/>1×2 总开关"] --> S["ControlService 前台服务<br/>约 1.5s 轮询"]
    S -->|"Shizuku.newProcess(sh)"| Z["Shizuku 服务<br/>ADB shell · uid 2000"]
    Z -->|"am / settings / cmd notification / ps"| G["DSH Go 主进程 + 引擎 :3080"]
    S -.->|"每约 10s：维持通知监听 / 无障碍绑定"| Z
```

---

## 📲 安装

### 🟠 Root 模块（推荐，完整能力）

1. 需要：DSH Go 已安装、KernelSU（或 Magisk）root、Vector / LSPosed（KillGuard 需要；不装 Vector 时总开关仍可用，但没有强停拦截）。
2. 打开 KernelSU 管理器 → 模块 → 从存储安装，选择 `DSHGo-Control-AllInOne-v0.4.0.zip`（在已开机系统中安装）。`customize.sh` 会自动安装/更新总控 APK、安装并注册 KillGuard，并**保留原来的总开关状态**。
3. 安装完成后重启一次，让新的开机保活脚本与 Xposed 注入生效。
4. 打开「DSH Go 总控」授予 root；把电池策略设为 **允许后台耗电**（设置 → 电池 → 后台耗电管理）。
5. 桌面添加 4×2「DSH Go 总控」组件。之后只使用组件右侧的 1×2 总开关。
6. 旧的 OriginGuard WebUI 总开关已移除；模块 id 仍是 `dshgo-origin-core`，模块的「操作」按钮只用于重装 KillGuard / 组件 APK，不切换总开关。

### 🔵 Shizuku 无 Root 版

1. 安装 [Shizuku](https://shizuku.rikka.app/) 应用，用**无线调试**或电脑 ADB 启动它（不要用 root 模式；本方案以 ADB shell 身份为上限）。
2. 安装 Shizuku 包里的 APK（`com.dshgo.controlwidget.shizuku`，可与 Root 版共存）。
3. 打开「DSH Go 总控 Shizuku」→ 点 **授权 / 重新检测** → 在 Shizuku 弹窗允许本应用访问；授权成功后「完成」才可用。
4. 设置 **允许后台耗电**（部分系统会冻结前台服务）。
5. 桌面添加 4×2「DSH Go 总控 Shizuku」组件；未授权时点开关会回到授权界面。
6. 重启手机后 Shizuku 不会自启（没有 root），请**再次启动 Shizuku**；之前授予本应用的权限通常会被 Shizuku 保留，总控会在几秒内自动恢复可用。

> 两版包名不同可同时安装，但**不要同时启用两套总控/保活**。Root 模块的 KillGuard 门控为 1 时会挡住 Shizuku 版的 `force-stop`；切换方案前先让另一套处于 OFF。

---

## 🎛 使用与状态

| 真实状态 | 组件显示 |
| --- | --- |
| DSH Go 主进程 + 引擎 :3080 都在 | 静态绿色电源图标 +「已开启」 |
| UID 无进程、引擎端口关闭 | 红色图标 +「已关闭」 |
| 主进程或引擎缺一 | 旋转指示 +「未完全启动」 |
| 正在切换 | 旋转指示 +「启动中…」/「终止中…」 |
| 状态暂时读不到（保留上次真实状态） | 旋转指示 +「同步中…」 |
| Root 未授予 / Shizuku 未运行或未授权 | 「需要 root」/「需要 Shizuku」 |

- **ON（Root）**：PARTIAL 时先完整停止再冷启动；`originctl on`；恢复 `NoticeListener` 与 `PhoneA11yService`；普通桌面入口冷启动到工作界面；等待主进程 + 引擎。
- **OFF（Root）**：`originctl off` + KillGuard 门控 0；`cmd notification disallow_listener`；移除 DSH 无障碍；`am force-stop`；验证零进程。**OFF 高于保活**。
- **Shizuku 版**：同样流程，但命令由 Shizuku shell 执行；没有守护 / KillGuard 可关。ON 期间每约 10 秒重新确认一次通知监听 + 无障碍绑定（绑定级保活）。

---

## 🛡 保活能力对比

| 能力 | Root 模块 | Shizuku 无 Root |
| --- | :---: | :---: |
| 完整启动 / 完整终止 DSH Go | ✅ | ✅ |
| 通知监听、无障碍切换 | ✅ | ✅ |
| 1.5s 真实状态探测与显示 | ✅ | ✅ |
| 维持绑定（通知监听 / 无障碍）以促使系统重新拉起 | ✅（守护 + 总控周期确认） | ✅（每约 10s re-assert） |
| OOM 优先级 `oom_score_adj=-1000` | ✅ | ❌ 需要 root |
| 拦截 system_server 强停 / kill / vivo RMS 清理（KillGuard） | ✅ | ❌ 需要 root + Xposed |
| 开机自动恢复保活 | ✅ | ❌ Shizuku 需手动启动 |
| 读取 DSH Go 私有快照（伙伴实时台词） | ✅ | ❌ 静态默认伙伴 |
| 设备重启后总开关仍可用 | ✅ | ⚠️ 重新启动 Shizuku 后可用（授权保留） |
| 不修改 root / 不装 Xposed | ❌ | ✅ |

> Shizuku 版是**能力上限版**：shell 能做的控制、状态和绑定保活都做了；root 专属的 OOM 保护、KillGuard 和开机自启无法用 Shizuku 实现。完整解释见 [Shizuku 说明](docs/shizuku.md)。

---

## 📸 组件外观

| 浅色模式 | 深色模式 |
| :---: | :---: |
| <img src="images/widget-light.png" alt="浅色模式的 4×2 组件" width="430"> | <img src="images/widget-dark.png" alt="深色模式的 4×2 组件" width="430"> |

<p align="center"><sub>只展示 4×2 组件本体（左侧 3×2 伙伴小屋 + 右侧 1×2 总开关），不包含手机界面。</sub></p>

---

## 🔐 权限、安全与限制

- **Root 模块**：以 root 身份读取进程、启停保活守护、执行 `am force-stop`、修改通知监听/无障碍设置、读取 DSH Go 快照。它不修改 DSH Go 的数据文件。KillGuard 只拦截针对 DSH Go 的系统层 kill / force-stop / 厂商 RMS 清理；不碰其它应用。找不到 ROM 方法时 fail-open。需要 KernelSU / Magisk 与 Vector / LSPosed（KillGuard 注册用）。
- **Shizuku 版**：只拥有 Shizuku 授予的 ADB shell 权限（无线调试/ADB 启动时是 uid 2000，不是 root）；不申请 root、不安装 Xposed、不修改系统分区。可以随时在 Shizuku 管理器中撤销本应用权限或停止 Shizuku。
- **数据**：全部在本机处理，不联网收集或上传。本组件不读取/修改 DSH Go 的聊天内容（Root 版只读 DSH Go 为它自己的桌面组件写的快照缓存）。
- **外观**：没有用截壁纸之类的方式伪造模糊；真正的背景模糊在 AppWidget 的 `RemoteViews` 上没有 API（也没有自己的窗口），所以实现为**半透明玻璃 + 日/夜自适应**，壁纸能直接透出来。
- **Shizuku 的固有限制**：`am start` 在锁屏/后台可能被系统拦截；不同 ROM 赋给 shell 的权限不同；Shizuku 停止后总控不可用；Shizuku 无 root 时不能自启。本包按“无线调试/ADB（uid 2000）”设计，不要用 root 模式启动 Shizuku 来期待同样行为。
- **Root 模块的边界**：KillGuard 仍必须以模块内附带的 Xposed APK 形式存在（Xposed 机制决定，模块自动安装/注册）；它不管内核 LMK、root 直接 `kill -9`、`am freeze`。保活守护维持 OOM 与无障碍，不会主动打开 DSH Go 界面或拉起已退出的 node 引擎。

---

## 🗂 仓库结构

```text
.
├── README.md                      # 本文件
├── downloads/
│   ├── DSHGo-Control-AllInOne-v0.4.0.zip
│   ├── DSHGo-Shizuku-v1.0.0.zip
│   └── SHA256SUMS.txt
├── images/
│   ├── hero.png
│   └── widget-light.png / widget-dark.png
└── docs/
    ├── root.md                    # Root 模块完整说明（含验证记录）
    └── shizuku.md                 # Shizuku 版完整说明（含边界与构建）
```

---

## 🛠 构建

两个 APK 都用同一套最小 Android 构建链（aapt2 → javac → d8 → zipalign → apksigner）在 DSH Go 自带的 rootfs chroot 中编译，minSdk 26 / targetSdk 31。

- Root 组件：v1.1.0 / versionCode 2；与合并模块 v0.4.0 一起打包。
- Shizuku 组件：v1.0.0 / versionCode 1；`libs/shizuku-sdk.jar` 由 Shizuku API **13.0.0**（api + aidl + shared + provider）与 androidx.annotation 1.3.0 合并；该版本仍带 `Shizuku.newProcess`（13.1.4 客户端已移除该方法）。本机 Shizuku 管理端是 13.2.1，服务端仍保留 `newProcess`。
- 命令与细节见 [docs/root.md](docs/root.md) 和 [docs/shizuku.md](docs/shizuku.md)。

---

## 🧪 验证状态

| 项目 | 状态 |
| --- | --- |
| Root 模块 | **已在真机验证**（vivo X Fold2 V2266A / OriginOS 16.0 / Android 16 / KernelSU 4.2.0-rc3） |
| Root 模块安装 | `ksud module install` 成功（`Module installed successfully!`）；保留原状态；KillGuard 注册；组件 APK v1.1.0/2 安装成功 |
| 总开关 ON/OFF | 多次通过；OFF 后进程/端口清零；ON 恢复守护、通知监听、无障碍、引擎 |
| 守护自愈 | 手动 `originctl off` 后，ON 期间总控数秒内自动重新 `originctl on`（`enabled=1, daemon=12134, killGuard=1`） |
| 实时状态 | 只杀 node 引擎 →「未完全启动」+ 点开关冷重启恢复；ON 时杀主进程由守护/系统拉起则保持「已开启」 |
| 外观 | 静态绿色按钮；96dp 鲸鱼；3 行消息框；深浅色自动切换；Android 玻璃透明效果 |
| 冷启动不弹输入法 | 完全关闭 ON：落地工作界面，`mInputShown=false`；半启动重试同样 `mInputShown=false` |
| 划掉后重进 | 从最近任务划掉 DSH Go 再从桌面图标进入：仍为工作界面，`mInputShown=false` |
| Shizuku 版 | **编译验证，未上机测试**（按用户指定不做真机测试）：APK 结构、Provider、权限、SDK 类、dex 检查通过 |

---

## ❓ FAQ

<details>
<summary><b>为什么 Shizuku 版读不到伙伴台词？</b></summary>

`companion_widget.xml` 在 DSH Go 的私有存储里。Shizuku 用 ADB shell 身份运行，读不到别的应用私有目录；`run-as` 只对 debuggable 应用有效，而 DSH Go release 不是 debuggable。所以 Shizuku 版显示静态默认伙伴；需要实时台词请用 Root 版。
</details>

<details>
<summary><b>为什么 Root 模块里还有 KillGuard APK？说好一个包？</b></summary>

KillGuard 是 Xposed 模块，必须作为 APK 安装并注入 `system_server`，这是 Android 的 Xposed 机制决定的。它已经**包含在同一个 zip 里**，由模块安装脚本自动安装并注册到 Vector，你不需要单独操作它。对使用者来说只有一个 Root 模块包、一个总开关。
</details>

<details>
<summary><b>没有 Vector / LSPosed 能用 Root 版吗？</b></summary>

能。总开关、守护、无障碍、通知监听、OOM 保护都不依赖 Xposed；没有 Vector 时 KillGuard 不会被加载，因而**没有** force-stop / kill 拦截这一层。
</details>

<details>
<summary><b>为什么 OFF 不直接 kill -9？</b></summary>

直接杀掉正在 `am force-stop` 的粘性服务进程，会让 AMS 以为它崩溃并安排重启，导致进程反复复活。正确顺序是：先关守护/门控，再解除通知监听与无障碍绑定，最后 `am force-stop` 并等系统自然清零。
</details>

<details>
<summary><b>Shizuku 版重启后怎么办？能自动保活吗？</b></summary>

不能自动。无 root 时 Shizuku 不能开机自启；重启后请重新用无线调试/ADB 启动 Shizuku。本应用会每 2 秒检测到 Shizuku 可用并恢复；权限通常保留。总控前台服务可以在开机后启动（受系统后台限制），但在 Shizuku 运行之前会显示「需要 Shizuku」。
</details>

<details>
<summary><b>两版能一起装吗？</b></summary>

包名不同（`com.dshgo.controlwidget` vs `com.dshgo.controlwidget.shizuku`），能共存。但不要同时启用两个总控/保活；Root 模块门控开启时会拦截 Shizuku 版的 force-stop。建议只选一个方案。
</details>

<details>
<summary><b>为什么没有真正的毛玻璃模糊？</b></summary>

Android 桌面小组件只支持 `RemoteViews`，没有对组件背后壁纸做 backdrop blur 的 API，也没有自己的窗口；截壁纸是取巧且被排除的做法。这里用半透明渐变玻璃 + 顶光 + 边线 + 深浅色两套配色做到透明玻璃质感，壁纸真实透出。
</details>

---

## 🙏 致谢与第三方

- [Shizuku API](https://github.com/RikkaApps/Shizuku-API) © RikkaApps，MIT License（无 Root 版依赖；13.0.0）。

- 伙伴小屋的像素美术来自 **DSH Go**；本组件只做桌面展示，不修改 DSH Go 本体。DSH Go 及其名称/美术版权归其原作者。

- 本项目未声明独立开源许可证；转载或二次分发前请确认相关第三方许可与原作者的许可。

<div align="center"><sub>Made with one 4×2 widget, two privilege backends, and no fake wallpaper blur.</sub></div>
