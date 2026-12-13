# HackiOS / Ace 5 · 工作目录说明 + 技术栈 + 工作习惯

> 生成时间：2026-12-12　工作目录：`/storage/emulated/0/DeepSeek/ios`
> 配套文档：[STATUS-2026-11-28.md](STATUS-2026-11-28.md)（当前进度与待办，每次跑完更新）

---

# 一、工作目录说明

工作目录不是单一仓库，而是"资料 + 源码 + 构建 + 下载"混在一起的工作区。按作用分五层：

## 1. `HackiOS-Ace5/` — 真正的源码仓库（33 MB，已推 GitHub）

仓库 `shian5207891/HackiOS-Ace5`，所有改动都提交到这里。

| 目录 | 作用 |
|---|---|
| `xnu/` | XNU 内核源码 + 补丁。`files/bsd/dev/` 是移植驱动层：`redwood_wifi.c`（WiFi + ADSP 两套流程）、`redwood_adreno.c`（GPU）、`giulia_s3910.c`（触摸）、`redwood_haptic.c` / `redwood_mic.c` / `redwood_sound.c`（振动/麦克风/音频）、`redwood_camera.c`（相机，同时是 RPMh 投票的参考实现） |
| `uefi/` | Mu-Silicium 派生 UEFI |
| `xnuloader/` | 自制 loader：USB fastboot 设备形态（`product: xnuloader`），接载荷、点火、把日志带回主机（`loader.c` 环形缓冲 + `oem log`） |
| `userland/` | 跑在 iOS 用户态的 72 个组件 + init。`src/init.c` 是 PID 1；`src/inject_*.c` 是注入器（`inject_tweaks.c` 是 tweak loader，`inject_sb.c` 是 SpringBoard 的 island / 窗口服务钩子）；`build.sh` 组装小 root |
| `ios165/` | iOS 16.5 IPSW 抽取（`fetch.sh` 拉 dmg、`select-system.py` 裁剪系统树、`mkjobs.py` 生成 launchd job） |
| `tools/ace5/` | 32 个设备工具：`prepare-gpu-root.py`（小 root + 必选 job 清单）、`prepare-gpu-system.py`、`phone.py`（ADB/fastboot 编排）、`rc.jobs.*`（开机 rc 脚本） |
| `tools/mk-tweaks.sh`、`tools/mk-jb.sh` | 打 tweak 包、拉越狱前缀（Procursus rootless + Sileo + ElleKit） |
| `xnu-deps/`、`xnu-build.sh` | 工具链与内核编译脚本（CI 与本机共用） |
| `docs/`、`STATUS-*.md`、`BUILD-ACE5-本机构建清单.md` | 文档 |

## 2. `ace5/` — 从本机 Android 提取的原始材料（4.8 GB）

| 路径 | 内容 |
|---|---|
| `ace5/usb/` | **实战目录**：`system.apfs`（2.6 GB 系统镜像）、`run-payload-*.bin`（16 个载荷）、`hackios-giulia-kernel.img`（UEFI，`fastboot boot` 用）、`run-ios.sh` / `fetch.sh` / `getlog.sh` / `repack.py` / `install-image.sh` |
| `ace5/wifi/` | WCN7850 全套：`kiwi/`（`amss.bin` DSP 固件、`bdwlan.*` 板数据、`phy_ucode.elf`）、`fw/`、`cnss2.ko` / `qca_cld3_kiwi_v2.ko`（Android 驱动二进制）、`WCNSS_qcom_cfg.ini` |
| `ace5/audio/` | WCD9378 codec、`CDP_cliffs_acdb_cal.acdb`、SIPA 模块、mixer 配置 |
| `ace5/bluetooth/` | 蓝牙固件与配置 |
| `ace5/dtb/device.dtb` | 本机设备树（配 `fdt.py` / `fdtparse.py` 解析器，**最常用的取证工具**） |
| `ace5/ath12k/` | mainline ath12k 部分头文件（WCN7850 参考驱动） |
| `ace5/gcc-sm8650.c` | mainline SM8650 时钟驱动（时钟/投票寄存器的事实来源） |
| `ace5/vendor-kernel/`、`ace5/ipsw152/`、`ace5/build/`、`ace5/导出/` | 厂商内核片段、另一 IPSW、构建中间物、源码汇总 zip |
| `ace5/*.md` | `操作指南.md`（三条命令流程）、`网吧操作手册.md`、`按键调试记录.md`、`WIFI-GIULIA-MAP.md`、`AUDIO-ADSP-PLAN.md`、`资料总览.md` |

## 3. `tmpwork/` — 构建/下载临时区（504 MB）

`install-image.sh`（装系统镜像）、`dl.sh` / `dl32.sh`（断点续传、32 线程分块下载）、
`k2/ k7/ k8/`（各版内核解包）、`r2/ r3/`（各版 root 镜像解包）、`imgsys/`。纯可清理。

## 4. `源码/` — 厂商内核源码（665 MB）

三个 zip：`android_kernel_oneplus_sm8650…`（内核）、`…modules_and_devicetree…`（模块 + DTS）、
`android_kernel_common_…`。只在需要精确对照厂商实现时才查。

## 5. 其它

`upstream/`（Apple 开源/上游摘的 `MiniIOMobileFramebuffer.cpp`、`inject_sb.c`）、
`linuxref/`（`spmi-pmic-arb.c` 等 Linux 参考实现）、`hackios/`、`umi/`、`umi2/`、`镜像/`（现只剩哈希文件），
以及根目录几十个 `_*.json` / `_*.txt`（抓 GitHub API、DTB 列表、固件清单的临时转储，**可以全删**）。

---

# 二、技术栈

## 自下而上五层

### ① 固件层（不改，只用）

OnePlus Ace 5 / SM8650 / `giulia`。bootloader 只接受 `fastboot boot`（不 flash）。
Mu-Silicium 派生的 UEFI 负责时钟、内存、显示初始化，然后把控制权交给 XNU。

### ② XNU 内核（Darwin 22.5.0 / xnu-8796.121.2，arm64）

- 面向 ARM64，基于 **bcm2837 "xsmall" 配置**改造（vnode 上限调到 32768、串口换成 USB CDC）
- 关键改造：`kern.exec_inject`（按程序名注入 `DYLD_INSERT_LIBRARIES`，即"无越狱注入"）、
  AMFI 替代实现（不校验签名）、`MiniVFS`（挂 APFS 系统卷 + 小 root ramdisk）、一整套 `redwood_*` 驱动
- 驱动模型是"裸寄存器 + 最小抽象"：`ml_io_map()` 映射、`rd`/`wr` 直接读写，没有 IOKit 设备树 —— 移植优先点亮

### ③ 用户态（iOS 16.5，iPhone X `iPhone10,3`）

- 真正的 iOS 用户态：`launchd`（PID 1 由我们的 init 拉起）、`SpringBoard`（窗口服务）、
  `backboardd`、`wifid`、`mediaremoted` 等
- `libredwood*.dylib` 靠 `DYLD_INSERT_LIBRARIES` 注入：`libredwood`（基础）、`-sb`（窗口/island）、
  `-media`、`-app`、`-tweaks`（tweak loader）
- 越狱前缀 rootless：`/jb` → `/var/jb`，Sileo + ElleKit，tweak 放 `/var/jb/usr/lib/TweakInject/`
- 显示栈：`MiniIOMobileFramebuffer`（自研，直连 s3910 DSI + Adreno 显示层）、`MiniIOSurface`、
  自研 Mesa（`libOSMesa.8.dylib` + `libredwood-gl.dylib`）、Metal 走 `libredwoodmetal.dylib` + AIR 解释层

### ④ 构建 / 分发

GitHub Actions（`ubuntu-24.04-arm`）三条工作流：

| 工作流 | 产物 | 耗时 |
|---|---|---|
| `build-ace5-xnu.yml` | `ace5-xnu-kernel`（5.7 MB zip） | ~5 min |
| `build-ace5-system.yml` | `ace5-system`（2.6 GB）+ `ace5-root-daily`（9 MB） | ~20 min |
| `build-ace5-uefi.yml` | loader（`hackios-giulia-kernel.img`） | — |

产物用 Actions artifact 分发；本机下载用 `curl -C -` 分块续传（网络抖动严重）。

### ⑤ 与设备通信

`fastboot`（`stage` 传 2.6 GB 镜像、`get_staged` / `oem log` 取日志、`fastboot reboot` 回 Android）。
设备形态是自制的 `xnuloader`。日志走 loader 的环形缓冲；截图 14 MB，与日志共用同一个传输槽（踩过多次）。

## 关键硬件事实（本机实测，不是猜的）

| 子系统 | 关键点 |
|---|---|
| **PCIe / WiFi** | 控制器 `qcom,pcie@1c00000`；端点 WCN7850 `17cb:1107`（`cnss_pci0`）；9 个 GCC 时钟投票在 `0x52008` / `0x52000`；GDSC collapse 在 **`0x5214c`**（bit0 PCIe0、bit3 PHY）；`hwcg_bit` 要先清 `0x010058` / `0x010064` 的 bit1 才能投；引脚：WLAN_EN=gpio16、PERST=gpio94、CLKREQ=gpio95（function 2 `pcie0_clk_req_n`）、WAKE=gpio96 |
| **WiFi 供电** | `qcom,cnss-kiwi` 七路 supply 全是 RPMh regulator：`smpi4` / `smpc2` / `smpc3` / `smpc6` / `smpc1` / `ldob15` / `ldoc3`。本机 **cmd-db 在 `0x81c60000`**（不是 POCO 的 `0x80860000`）、**RSC drv2 在 `0x17a20000`**（不是 `0x18220000`）；`RSC_DRV_ID` 3.2 → **layout 3.0**（命令步长 24，ctrl/status/enabled 在 `0x24`/`0x28`/`0x2c`） |
| **SPMI** | arbiter `0xc440000`，观察者通道 `0xe600000`，读 PMIC 走它（只读） |
| **GPU** | Adreno 750，GMU 走 a6xx 风格 HFI；`gpu_opp=1`（231 MHz）唯一被证明稳定，>1 静默黑屏 |
| **显示** | `fb_hz=120`，实际 56–60 fps，每次 swap 晚一个刷新 → CoreAnimation 落 60 Hz |
| **IPCC** | 客户端号是 **3**（不是 66，66 是 phandle），基址 `0x406000`；写错直接黑屏 |
| **RPMh** | 命令 = TCS 槽位（msgid / address / value / status），`TCS_ACTIVE_MODE 1<<16`、`TCS_TRIGGER 1<<24`；参考实现 `redwood_camera.c` 的 `rpmh_write()` |

## 工具链与技巧

- 编译：`xnu-clang` + iPhoneOS16.5 SDK（THEOS）；tweak 必须 `-Wl,-undefined,dynamic_lookup`
- 查 APFS 镜像：`apfs-tool`（Android ELF，用 `/system/bin/linker64` 跑；先复制到
  `/data/data/com.dsharnessmobile.shell/files/`，因为 `/storage` 是 noexec）。
  `ls` 只列 32 条 → 查文件用 `stat`；`cat` 能解 decmpfs；`write` 改不了 decmpfs 文件
- 解析 DTB：`ace5/dtb/fdtparse.py`
- 反查崩溃地址：从 `system.apfs` 抽 dyld 共享缓存
  （`/System/Cryptexes/OS/System/Library/Caches/com.apple.dyld/`），读 header 的 `imagesText`
  （`0x15530`，2710 条，每条 `uuid + loadAddress + textSize`）和 image 表（`0x270`），
  把"地址 − slide"映射到库名。11 个 app 崩溃就是这样定位到 MediaPlayer 的

---

# 三、工作习惯与做法

## 沟通

- **只说中文，极短**："继续"、"行了没"、"ok"、"跑了"、"给直链"、"快点"
- **讨厌绕弯**：先讲原理再给命令会被打断（"不是你快点啊"）。**正确顺序：结论 → 命令/链接 → 需要时才讲原理**
- 会直接催进度（"行了没"、"跑完了啊"），这是在催交付，不是在提问
- 接受"不知道"，但不接受装懂：宁可说"这个必须实测才能定，先跑这条"

## 自己动手的部分

- **设备操作全在自己手上**：Termux 里 `adb` / `fastboot`。AI 侧看不到设备
  （`fastboot devices` 永远空），所以只能产出**能直接粘贴到终端**的命令
- **习惯自己下大文件**："我来下载"。只有明确说"你来下"才由 AI 接手（那次用了 32 线程分块）
- **跑完只回一句"跑完了"**，不贴日志 —— 默认 AI 会去读盘上的 `run-combo3.log`

## 偏好

- **一次只改一处，跑一次，看一个指标**（step 2 → 4 → 5 → 6 这样逐级验证）
- **要绝对路径、可直接复制的命令**，不接受"去那个目录执行"
- **先看现象**：日志、截图、寄存器读数优先，不要先写设计文档
- **会自己清盘**（`run-combo3.log`、`system.apfs`、`镜像/` 都是手动删的），
  所以重要结论必须落到文件，不能只留在对话里
- **关注"能不能用"而不是"完美"**：Sileo / TrollStore / 灵动岛 / 某个 app 能不能开，先能跑再说
- **对失败容忍度高，对空转容忍度低**：构建挂三次可以接受，"在跑没结果"不行

## 交付时必须守的规矩（从踩坑里来）

1. 每次 bash 都带 `workdir`，否则 `spawn bash ENOENT`
2. 下载的 zip 一律 `unzip -t` 验 CRC；2.6 GB 要 `curl -C -` 循环到字节数对上；CRC 不过的内核绝不打包
3. 重要结论立刻落地（本地多份 + 推 GitHub），因为盘上的东西会消失
4. 报进度带数字（多少 MB、还剩多久、第几步），不要"正在进行中"
5. 不确定就写"不确定"，并给出验证方法（跑哪条命令、看哪一行）
6. 风险操作（RPMh 写、DBI 读、`gpu_opp>1`）先只读、先打印、再写
