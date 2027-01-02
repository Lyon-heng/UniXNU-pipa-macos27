# 状态快照（2027-01-02，dpu41 真机抓取）

> 目标设备：小米平板 6（`pipa`，SM8250-AC / 骁龙 870 / Adreno 650，UFS 3.1）
> 目标系统：**macOS 27.3（26C5035r，`Mac17,11`，`xnu-12377.121.6`，`arm64e` + 软件 PAC）**
> 本文只记录**在本机真机上实测到的结果**；标「上游声明」的条目来自 UniXNU 上游 README，本机未逐条复验。
> 最近一次真机日志：`captured-macos27-dpu41`（进入用户态，`launchctl`/`bash`/`unixnu-wpa_supplicant` 在跑）。

---

## 一、已完成并真机验证

| # | 能力 | 证据 / 关键实现 |
| --- | --- | --- |
| 1 | 完整启动链：Mu-Silicium `uefi-pipa` → UniXNU payload → 自建 XNU 12377 → 用户态 → 桌面（Setup Assistant） | `fastboot boot boot.img` 后可见 macOS 27.3 桌面；`board.toml` 的 `payload.size_mib = 224`、`kernel_args` 已在设备上跑通 |
| 2 | 三层软件 PAC（SM8250 只有 ARMv8.2-A，无硬件 `FEAT_PAuth`） | Tier-1 离线 Mach-O/kext/dyld 共享缓存重写（`scripts/rewrite-arm64e-pac.py`）；Tier-2 陷阱一次原地打补丁（`PipaSwPacPatcher.cpp`）；Tier-3 EL0/EL1 模拟 + 13+ 个 XNU 补丁（`patches/xnu-12377/`）；设备上 `sw-pac=canonical` 稳定运行 |
| 3 | UFS 3.1 原生 root + macOS Data 分区 | `native-ufs-root=1`、`sheng-data-persist=2`；60 GiB Data 由 `DBRDISK1` 种子（`runtime/data.dbr`）生成，APFS 可跨重启保留 |
| 4 | 启动日志通道 | `package/BootRamoops.c` 把 XNU 控制台写入 pstore；`reader.img` + `scripts/read-pipa-log.py` 在主机侧取回 `console-ramoops-0`（`PIPALOG`/`LOG.BIN`） |
| 5 | 时基校正 | DTS/ADT 保持 19.2 MHz，`timebase-hz=24000000` + `timebase-user=1` 按精确 5/4 缩放，macOS 侧时钟/音频不漂移 |
| 6 | 竖屏面板横屏输出（1800×2880） | `drivers/GopFramebuffer/NativeLegacyDisplay.cpp` 的 `offline-legacy-*` 路径做整帧转置；`offline-legacy-validate=1` 后 `validateSwap accepted=1`，不再被拒帧 |
| 7 | 触摸 / 侧键 / 磁吸键盘输入 | Novatek NT36532 轮询（`pipa-touch=5`，`irqArg=0` 默认）、`PipaMacHidInput.cpp`、`offline-key-events=1`；真机可点按、可打字 |
| 8 | GPU 内核侧（Adreno 650 KMD） | `drivers/Adreno650` + `package/GpuProbe.cpp`：GMU 冷启动、DCVS 三窗口、`SubmitManifestFlex`、busy 计数可读；dpu41 实测 GPU userspace 插件 `opens=2`、busy 活跃，仍走 legacy/CPU 转置兜底路径，扫描出帧 `fps 0/0/6` |
| 9 | 电池 / 温控遥测 | `NativeBattery`（PM8150B，8840 mAh，EMA 估算 + `Watts`）、`PipaThermal`（三档温度上限）随镜像编译进 payload；dpu41 实测 `soc 77%`、`-34 mA`、`4168 mV`、`25 °C`，EPSS turbo 档，cpu/gpu/soc 温度均正常上报 |

## 二、部分可用 / 正在推进

| 能力 | 现状 | 卡点 |
| --- | --- | --- |
| **GPU 图形栈（Metal → `metal2vulkan` → Mesa Turnip A650）** | 能出画面进桌面，但不是硬件流畅水平：dpu41 实测 GPU 插件加载、busy 活跃，扫描出帧仍在低位（`fps 0/0/6`），`offline-legacy-gop` 路径下由 CPU 转置兜底 | Adreno 650 上的 XR10（`b3a8`）10-bit 扫描输出、UBWC/对齐、blend 限制；`supportsExtendedXR10Formats` 仍为 0；部分 AppKit/Terminal 窗口仍可能空白，待 `gpuaddon` 重建后复验 |
| **内核 / SMP 启动** | 早期 `land36` 重建内核曾在 1 s 处 panic（`cpu 1 failed to boot @processor.c:1074`）；dpu41 实测 `arm_cpu_init(): cpu 1 online`，后续 dpu 系列内核可进入用户态，该回归未再复现 | 多核调度/降压稳定性仍需长时上机观察；旧 `land34` 基线镜像保留可回退 |
| **Wi-Fi（QCA6390 / ath11k）** | 固件已抽取加载（`amss.bin` 3,628,672 B、`m3.bin` 266,684 B），`stage5 RUNNING ath11k rdy=1 run=1`，vregs 7/7；`com.apple.wifip2pd` 自动关闭规避 `airportd` XPC 死锁 | dpu41 仍 `lnk=0 tx=0/0 rx=0`，链路未关联；`unixnu-wpa_supplicant` 反复以 `0xffffff00` 退出，系统设置里扫描/加入网络尚未打通；MHI EE 计数在推进（`ee=1→3 err=9`） |
| **蓝牙（QCA6390 H4）** | `IOBluetoothFamily` HIDShim 启动成功；dpu41 收到 QCA 版本响应（21 B HCI），控制器握手通过；本树含 `PipaBluetooth.cpp` / `PipaBluetoothTty.c` 与 `HW_CTRL` 时钟修复 | HID 键鼠与 A2DP 音频通路本轮未复验；需下次上机确认 |
| **音频（四路 AW88261 + CoreAudio HAL）** | `hal/PipaAudioPlugIn.c` 在树内，`adsp=4` 参数默认开启；dpu41 实测两只 AW88261 在 i2c `0x36/0x37` 探针成功（`id=0x2113`），LPASS codec vote 起来 | 本机未做听感复验；WCD9380 麦克风不在默认参数里（`wcd stg=1/4 err=-15`） |
| **iPadOS 27.0.1 / 26.5.2 两个 profile** | 配置、补丁序列（`series-ipados27`）、379 槽 `IOMobileFramebufferLegacy` ABI 适配都已落地，`boot-ipados27-r1.img` 已构建 | 真机启动即早期失败，尚未进桌面 |

## 三、尚未实现

| 项 | 说明 |
| --- | --- |
| **相机（CAMSS / OV13B10 / Hi-846）** | `PipaCamera.cpp` 只有框架，没有可用 ISP/管线；`pipa-extra=2` 才启用 |
| **视频硬件编解码（Venus Iris2）** | `PipaVenus.cpp` 停在实验态；macOS `VideoToolbox` / `AVFoundation` 期待 Apple Silicon 的媒体块，没有等价实现 |
| **DisplayPort Alt Mode 外接显示** | `PipaDisplayPortService` 的 `OSMetaClass::preModLoad()` 未修好；打开 `pipa-extra=1` 会在 `t=18.095s` 卡死，所以默认锁死 `pipa-extra=0` |
| **麦克风与模拟 USB-C 音频（WCD9380）** | `PipaWcd9380.cpp` opt-in，未纳入默认 `kernel_args` |
| **睡眠 / 深度掉电** | 只有 WFI 级（stage 2），深睡与唤醒一致性未做 |
| **快充（BQ2597x / SC8551 33 W）** | ADC + 30 s 看门狗在 stage 3，`CHG_EN=0`；33 W stage 4 未启用 |
| **指纹 / 硬件安全（SEP）** | SM8250 无 SEP；`userland-shims/sep/` + `AppleKeyStoreState` 只做 Darwin keystore 兼容，**不提供**密码学隔离 |
| **GPU 原生 Metal（`NativeMetal`，AIR→NIR→IR3→PM4）** | 只有迁移路线文档（`docs/NATIVE-METAL-A650-ROADMAP.md`）与 `AirNir` 组件占位；正式切过去需要 A650 的 IR3 target / PM4 生成器 |

## 四、上机与构建（最短路径）

```sh
# 目录约定：UniXNU（核心）与本仓库同级
export UNIXNU_CORE=$PWD/UniXNU
export UNIXNU_DEVICE=$PWD/UniXNU-pipa-macos27

# 1) 取 26C5035r 的 kernelcache / trustcache，并准备 tree
$UNIXNU_CORE/unixnu ipsw fetch --os macos-27 -D "$UNIXNU_DEVICE"
$UNIXNU_CORE/unixnu tree    --os macos-27 -D "$UNIXNU_DEVICE" -j6

# 2) 内核 + payload + boot.img（产物在 out/pipa/macos-27.3-26C5035r/）
$UNIXNU_CORE/unixnu defconfig pipa_macos_defconfig --os macos-27
$UNIXNU_CORE/unixnu build kernel payload --os macos-27 --init-data

# 3) 只临时启动，不写分区（保住 Android 的原数据）
fastboot boot boot.img
```

> `boot.img` 必须 ≤ 192 MiB（`201,326,592` B）；`kernel_args` 受 DarwinBoot 1000 B 命令行上限约束，加参数前先看长度。
> 详细的踩坑记录见 [`LESSONS-LEARNED.md`](LESSONS-LEARNED.md)，分区/多系统见 [`MULTIBOOT.md`](MULTIBOOT.md)。

## 五、安全边界（必读）

* `sw-pac=canonical` 是为了在 ARMv8.2-A 上跑得快，**不提供**密码学意义的指针认证。
* 没有 SEP：钥匙串、`AppleKeyStoreState`、`sep/` shim 都是兼容层，不能当作安全存储。
* 默认 `pipa-extra=0`：开 `pipa-extra=1` 会在 `t=18.095s` 卡死（`PipaDisplayPortService`）。
* 全程只用 `fastboot boot` 临时启动，**不要**在没备份 GPT / `persist` / `modemst` / `boot_a,b` 的情况下写分区。
