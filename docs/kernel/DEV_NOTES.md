# dash 6.6.118 开发笔记合并包（给 LLM 的避坑包）

<!-- 由 dash/scripts/collect-notes.py 自动生成；不要手改本文件。 -->

> 生成时间（源文件最新 mtime）：2026-11-30 02:55:16 +0800
> 覆盖 22 个源，591717 字节；脚本版本 1。
> 重新生成：`make notes` 或 `python3 scripts/collect-notes.py`；
> 校验是否过期：`python3 scripts/collect-notes.py --check`。
> 源文件才是权威；本文件只做汇总，遇到冲突按下面的顺序判断。

## 0. LLM 速读（先看这里）

### 0.1 权威顺序

1. `docs/kernel/TEST_REPORT.md` + `dash/out/artifacts/BUILD_INFO` + 真机实测 = **当前运行事实**。
2. `docs/kernel/BOOT_PACKAGING.md` = **boot/AVB 封装硬规则**（违反会花屏 bootloop）。
3. `docs/kernel/OPEN_ISSUES.md` = **剩余缺口和风险**（不要重复声称已解决）。
4. `docs/kernel/DESIGN.md` = **实现路径与 stock 差异**。
5. `docs/project/NAVIGATION.md` / `GAP_RESEARCH.md` / `DEVICE_MODULES.md` = 上下文和检索台账，**状态行可能过时**。
6. `docs/handoff/TASK_BRIEF.md` = 历史交接输入，不是当前执行指令。
7. `third_party/**` 与通用指南 = 上游/外部参考，**本机实测优先**。

### 0.2 硬规则（踩过的坑）

1. **不要写 `lk`、`super` 或用户数据。** 只允许在所有者明确授权下写当前
   `boot` 槽位；每次刷入重启后先等所有者确认开机，不要继续自动操作。
2. **boot 镜像必须继承 stock 64MB 分区布局。** 保留 header v4、OEM 签名
   vbmeta、AVB footer，只替换 kernel；不要用 mkbootimg 生成紧凑镜像，不要清零
   AVB 尾部，不要改 `--disable-verity/--disable-verification` 的 flags。
3. **本机 `fastboot boot` 不可用**（返回 `unknown command`）。可回退路径是
   完整备份 + 写当前槽位 `boot_b`，不是 RAM 临时启动。
4. **hidden-unlock 不是普通 Orange State。** 它接受“OEM 签名元数据 + kernel
   hash 不匹配”，但拒绝缺失/损坏的 vbmeta；不要把本机结论套到别的设备。
5. **`init_boot` 已还原为 OS4 官方。** 2026-10-30 将 A/B 两个槽都写回
   OS4.0.3.0 payload 里的 `init_boot`（sha256 `3d2062ae…`）；设备启动、内置
   KSU root 正常。之前的 KernelSU patched 副本仅留作历史回滚，不要再把它
   当原厂镜像。
6. **厂商模块兼容不等于签名有效。** `CONFIG_VENDOR_KO_COMPAT` 跳过了签名、
   vermagic、CRC、namespace、protected-export 检查；只用于自有已解锁设备。
7. **13 个 `android_vh_*` hook 的 TP_PROTO 不能随意改。** KCFI 原型不匹配会在
   首次触发时 `brk #0x8228`；改后必须跑 `verify-os4-kcfi.py` 并再实机验证。
8. **`mmap_lock_init/free` 的 EXPORT 必须在 declaration-only TU**（本仓库
   `drivers/android/dash_os4_decl_exports.c`），否则 genksyms CRC 与 stock
   `os_cpu_qi.ko` 的 `__versions` 不一致，整条 QoS 链拒载。
9. **F2FS 增强 iostat 的开关语义**：只开 `en_iostat_enable=1` 即可记录 Xiaomi
   iostat；stock `io_lat` 仍由 `iostat_enable` 控制。布局仍是 5 类聚合，不是
   stock 的 20 槽/per-CPU，不要宣称逐字等价。
10. **stock 模块是否全部加载要看逐名对比**：不要用固定总数判断；当前计数和
    `hard_missing` 见 `docs/STATUS.md` 与 `check-vendor-modules.py` 的输出。
    stock `kernelsu` LKM 被内建驱动替代，没有双加载。
11. **SELinux 保持 Enforcing。** 不应为了读 sysfs 关闭 SELinux；root（KSU 域）
    已经能读 node_cache/QoS/F2FS/EROFS 数值。
12. **DroidSpaces 不是本交接内核的目标。** 上游加的 SYSVIPC/POSIX_MQUEUE/
    PID_NS/USER_NS/DEVTMPFS/IP_SET 等容器配置，本 stock-config 内核没有；要跑
    容器必须另建变体并单独验证。
13. **上游 dash-droidspaces 的“call site bootloop”不是本仓库的结论。** 本仓库
    完整 13-hook + 全调用点已实机启动；其 `exp/ksu-*` 分支更像是在查它自己的
    KSU/SUSFS early hang，不要据此删掉本仓库的调用点。
14. **不要相信旧状态行。** `docs/project/NAVIGATION.md` /
    `docs/project/GAP_RESEARCH.md` 保留了早期调研痕迹；当前构建/运行结论以
    `docs/STATUS.md`、`dash/out/artifacts/BUILD_INFO`、`SHA256SUMS` 为准。

### 0.3 当前状态快照（从文件自动生成，不靠旧 prose）

### 版本锁定

来源：`dash/versions.env`

```text
AOSP_REPO=https://android.googlesource.com/kernel/common
# Mainland-China mirror of the same googlesource repo.  Tried before the
# upstream when fetching; set AOSP_MIRROR_URL= to disable.
# TUNA and BFSU are reachable and TUNA tracks googlesource most closely;
# USTC is the fallback when TUNA is unavailable.
AOSP_MIRROR_URL="${AOSP_MIRROR_URL-https://mirrors.tuna.tsinghua.edu.cn/git/AOSP/kernel/common.git}"
AOSP_MIRROR_URL_FALLBACK="${AOSP_MIRROR_URL_FALLBACK-https://mirrors.ustc.edu.cn/aosp/kernel/common}"
# 2026-11-30: moved to the android15-6.6-lts branch (6.6.163) after the
# moving android15-6.6 development branch stalled at 6.6.144.  The lts branch
# carries the same KMI_GENERATION=8 / KMI android15-8 and the ACK AutoFDO
# profile.  AOSP_COMMIT is the branch tip captured by the last sync
# (reproducible pin); refresh it with: AOSP_UPDATE=1 make source
# (AOSP_PIN=1 forces the pinned commit even when AOSP_UPDATE=1).
AOSP_BRANCH=android15-6.6-lts
AOSP_COMMIT=75935bb82f02aecb14e6ff43ac03116b7a6a4242

CLANG_PREBUILT_REPO=https://android.googlesource.com/platform/prebuilts/clang/host/linux-x86
# Same repo on the USTC AOSP mirror; used first when the toolchain has to be
# cloned.  Set CLANG_PREBUILT_MIRROR_URL= to disable.
CLANG_PREBUILT_MIRROR_URL="${CLANG_PREBUILT_MIRROR_URL-https://mirrors.tuna.tsinghua.edu.cn/git/AOSP/platform/prebuilts/clang/host/linux-x86.git}"
CLANG_PREBUILT_MIRROR_URL_FALLBACK="${CLANG_PREBUILT_MIRROR_URL_FALLBACK-https://mirrors.ustc.edu.cn/aosp/platform/prebuilts/clang/host/linux-x86}"
CLANG_PREBUILT_BRANCH=main-kernel
CLANG_VERSION=r639965
# Unchanged on android15-6.6-lts (2026-11-30 verified): the 6.6.144-era
# profile blob is byte-identical at the 6.6.163 lts tip.
ACK_AUTOFDO_PROFILE_SHA256=2aa4fc6ef2ff1b886e646ed29fb53a524b77b9ed74ff862bed880a1832ff7d3f

# Submodules follow their upstream main/master heads at the last sync.
BAKASU_DIR=../BakaSU
BAKASU_BRANCH=main
BAKASU_COMMIT=6a9851e06ef5173af3f9b4c22231817bec5bb828

SUSFS_DIR=../third_party/susfs4ksu
SUSFS_REPO=https://gitlab.com/simonpunk/susfs4ksu.git
SUSFS_BRANCH=gki-android15-6.6
# Refreshed 2026-11-30 via direct gitlab.com fetch (ls-remote worked from this host).
SUSFS_COMMIT=27dd26e169d1ccec7b4d48bb2d157aaa90bb18a5

NOMOUNT_DIR=../third_party/nomount
NOMOUNT_REPO=https://github.com/maxsteeel/nomount.git
NOMOUNT_BRANCH=master
NOMOUNT_COMMIT=6849f00a342b80338fb4398765f75f014dbcd557

TCP_BRUTAL_DIR=../third_party/tcp-brutal
TCP_BRUTAL_BRANCH=master
TCP_BRUTAL_COMMIT=d2397ff8bca04a29fd2de01cf7d2d4b825224de8
# --- Xiaomi feature/source research submodules (read-only reference, not built) ---
# Pulled 2026-11-28.  All three are research material: nothing here is compiled
# into the kernel; patches are extracted by hand only after a decision.
DADA_MODULES_DIR=../third_party/xiaomi-dada-closed-modules
DADA_MODULES_REPO=https://github.com/klarnet2009/dada-closed-modules.git
DADA_MODULES_BRANCH=main
DADA_MODULES_COMMIT=3c6328d3485aa7a630fe39af99f5a7d3e6e4f58e

OPT_GKI_DIR=../third_party/xiaomi-opt_gki_kernel_android13-5.15
OPT_GKI_REPO=https://github.com/donothavename/opt_gki_kernel_android13-5.15.git
OPT_GKI_BRANCH=main
OPT_GKI_COMMIT=4662b82f6205119e8b26a0f7e83940350e4a2011

CHIRUNO_MODULES_DIR=../third_party/xiaomi-chirunoneko-gki-5.15-modules
CHIRUNO_MODULES_REPO=https://github.com/NikoRurQwQRuaaMeow/chirunoneko_gki_android13-5.15_kernel_module_opensource.git
CHIRUNO_MODULES_BRANCH=chirunoneko_5.15-lts_vendor_modules_opensource
CHIRUNO_MODULES_COMMIT=96dd2f7849a880cb693f371bc0fc8595645dda2f

# Not a submodule: MiCode/Xiaomi 6.6 OSS (bixi-v-oss, ~30 GB).  Fetch single files
# from the GitHub API instead, e.g. drivers/block/zram/zram_drv.c, drivers/staging/
# mi-perf/mi_wmark/.  Pin of the fetched snapshot:
XIAOMI_BIXI_OSS_COMMIT=56295df675b92553f83bbf333f88b0c6ee8fa7bc
# OneFeiFan 5.10 pad6max series (MFZ/ExtM patches 0047/0048), ~200 MB, API-only:
ONEFEI_PAD6MAX_REPO=https://github.com/OneFeiFan/gki-kernel-5.10-xiaomi-pad6max
ONEFEI_PAD6MAX_BRANCH=pad6max
ONEFEI_PAD6MAX_COMMIT=7737c7f646063a874016b6fc04828d89befff904

# dash 实际厂商 zram/内存后端源码（XRING zgroup/mctrl/xswapd/smart_cache）。
# 这是 dash 的 zgroup_enable / memory.mctrl.* / memory.xswapd.* 的真源码；
# stock dash ikconfig: MI_MEMORY_FREEZE=n，XRING_ZRAM_MEMCG(_WRITEBACK)/XSWAPD=y。
HIKARI_MTK_MODULES_DIR=../third_party/mtk-device-modules-hikari
HIKARI_MTK_MODULES_REPO=https://github.com/Project-Hikari-Liella/MTK_kernel_device_modules-50da8b3c19a331c676dcaa1334fa3b49e4b1a531.git
HIKARI_MTK_MODULES_BRANCH=main
HIKARI_MTK_MODULES_COMMIT=430688007431c0c69a3c5782c1766b3aee66c8cd

# Xiaomi Venus(memcg 策略)参考实现 + 官方 xiaomi-memcg 协议文档。
# 精确解释 dash 上的 memory.mctrl.* / memory.xswapd.* / zgroup_enable 语义
# (mctrl.score 0..1000、comp/refault/wb_ratio 0..100、xswapd.reclaim
#  "type target_MiB window_MiB"、watermark low/high 2500/3000 等)。
VENUS_MEMCG_DIR=../third_party/xiaomi-venus-memcg
VENUS_MEMCG_REPO=https://github.com/hushangda/android_kernel_xiaomi_sm8350_venus.git
VENUS_MEMCG_BRANCH=main
VENUS_MEMCG_COMMIT=412a1fcc196a289f9d733f9aff5f4162a82d9e6b
```

### 构建信息

<!-- dash:local-artifacts:start -->
`dash/out/artifacts/BUILD_INFO` 不存在（构建未完成或产物已清理）。
<!-- dash:local-artifacts:end -->

### 产物校验和

<!-- dash:local-artifacts:start -->
`dash/out/artifacts/SHA256SUMS` 不存在（构建未完成或产物已清理）。
<!-- dash:local-artifacts:end -->

### boot 校验和

<!-- dash:local-artifacts:start -->
来源：`dash/out/artifacts/boot.img.sha256`

```text
cacab8b4ce3cde098589e5c114dbcf6639e58401e4554ffedb363e0685c7241a  /home/nuofang/code/mikernel/dash/out/artifacts/boot.img
```
<!-- dash:local-artifacts:end -->

### 0.4 已知冲突 / 容易误读的地方

- **本机 AVB 特例**：hidden-unlock 接受保留 OEM vbmeta/footer、kernel hash 不匹配的 boot；拒绝缺 vbmeta/改 flags。通用指南里的“解锁后随便刷”不适用于此。
- **init_boot**：2026-10-30 已把 A/B 都还原为 OS4.0.3.0 官方（sha256 `3d2062ae…`）；之前的 KernelSU patched 副本只作历史回滚。
- **上游 call-site bootloop**：那是 `kernel_dash_droidspaces` 自己的组合；本仓库完整 13-hook 全调用点已开机。不要据此删调用点。
- **F2FS iostat**：2026-10-30 已修正为 stock 单开关语义：只开 `en_iostat_enable=1` 即记录；stock `io_lat` 仍由 `iostat_enable` 控制。
- **F2FS fault report**：`f2fs_fault_report` tracepoint 已补，只在同步 `f2fs_handle_error()` 触发；`/proc/fault_report` 已恢复。
- **DroidSpaces**：本内核没有 SYSVIPC/POSIX_MQUEUE/PID_NS/USER_NS/DEVTMPFS/IP_SET 等容器配置；容器目标要另建变体。
- **旧状态**：`docs/project/NAVIGATION.md`/`GAP_RESEARCH.md` 里有 6.6.144/6.6.118 时代文字；当前构建是 6.6.143 #8，见 `BUILD_INFO`。
- **MPTCP**：6.6.143 上 `CONFIG_MPTCP=y` + IPv6 + diag 实测启动失败（花屏/看门狗复位）；当前保持关闭，mihomo 必须 `inbound-mptcp: false`。
- **mihomo / TCP Brutal**：addrtype 已启用；TUN/GSO/auto-route/auto-redirect 实测通过；tcp-brutal 是外部模块，不并入内核源码。
- **未补齐**：stock 1860 个 traceiter 全部存在（6.6.143 另有 46 个上游新增，LZ4 已恢复）；剩余是 hybrid UFS、EROFS/F2FS 多桶 iostat、SCSI fastdiscard、UFS 37 文件源、VIP 原始策略等，见 OPEN_ISSUES。

## 源清单（Sources）

| # | 类别 | 标题 | 源文件 | 大小 | SHA256 | 状态/警告 |
|---|---|---|---|---:|---|---|
| 01 | 当前交付 | 当前状态：版本、产物哈希与实机结论 | [`docs/STATUS.md`](../STATUS.md) | 21922 | `f813d9aa76ff8baf` | 当前交付（优先相信） |
| 02 | 当前交付 | dash 构建与交付入口 | [`docs/kernel/README.md`](README.md) | 21031 | `36da72d49f8e13e1` | 当前交付（优先相信） |
| 03 | 当前交付 | boot / AVB 封装踩坑与硬规则 | [`docs/kernel/BOOT_PACKAGING.md`](BOOT_PACKAGING.md) | 9267 | `6dd251690dda2401` | 当前交付（优先相信） |
| 04 | 当前交付 | 测试报告：静态检查、真机证据与 AVB 复盘 | [`docs/kernel/TEST_REPORT.md`](TEST_REPORT.md) | 297587 | `f325674a0d3c32d0` | 当前交付（优先相信） |
| 05 | 当前交付 | 未完成项、风险与验证缺口 | [`docs/kernel/OPEN_ISSUES.md`](OPEN_ISSUES.md) | 33653 | `d3569fdcc644ab3a` | 当前交付（优先相信） |
| 06 | 当前交付 | 实现路径、与 stock 的差异和回退 | [`docs/kernel/DESIGN.md`](DESIGN.md) | 13062 | `3f8ce40ca73af67f` | 当前交付（优先相信） |
| 07 | 当前交付 | 实机 vs stock 特性核对 | [`docs/kernel/STOCK_PARITY_AUDIT.md`](STOCK_PARITY_AUDIT.md) | 10216 | `ac49cd8995bf8a3d` | 当前交付（优先相信） |
| 08 | 当前交付 | 参考仓库工作笔记核对 | [`docs/kernel/UPSTREAM_NOTES_REVIEW.md`](UPSTREAM_NOTES_REVIEW.md) | 21445 | `5490c60de070d859` | 当前交付（优先相信） |
| 09 | 当前交付 | UFS/hybrid/fastdiscard 缺口证据与安全边界 | [`docs/kernel/UFS_HYBRID_EVIDENCE.md`](UFS_HYBRID_EVIDENCE.md) | 5569 | `40b17b16dee1d3a2` | 当前交付（优先相信） |
| 10 | 当前交付 | node_cache 源码评估与 stock 6.6.118 二进制差异 | [`docs/kernel/NODE_CACHE_SOURCE.md`](NODE_CACHE_SOURCE.md) | 17045 | `2afc71c0117a4772` | 用户提供的源码是 6.12 API 重实现，不是 stock 6.6.118 原始源码；当前仍运行 stock 模块，不要原样编译/加载。 |
| 11 | 当前交付 | mihomo Alpha / TCP Brutal / MPTCP 实机结论 | [`docs/kernel/MIHOMO_ANDROID.md`](MIHOMO_ANDROID.md) | 20482 | `66cf8b49cf3b40a8` | MPTCP 实测启动失败未启用；tcp-brutal 是外部 GPL-3.0 模块；Android auto-redirect 仅本机 IPv4。 |
| 12 | 仓库上下文 | 仓库导航、子模块 pin 与资源索引 | [`docs/project/NAVIGATION.md`](../project/NAVIGATION.md) | 19434 | `7e1a69d00523f7fc` | 这是仓库地图，不是实时状态；若与 TEST_REPORT 冲突，以 TEST_REPORT 为准。 |
| 13 | 仓库上下文 | 缺口调研台账：公开源码/近似来源/结论 | [`docs/project/GAP_RESEARCH.md`](../project/GAP_RESEARCH.md) | 11213 | `a95c3f64dba715f0` | 这是检索台账，不是构建状态；2026-10-30 状态追加在文末，部分链接只记录未下载。 |
| 14 | 仓库上下文 | node_cache / os_cpu_qi 的 stock 行为调查 | [`docs/project/DEVICE_MODULES.md`](../project/DEVICE_MODULES.md) | 6425 | `be88517535c69138` | 数值是 stock 运行态历史值；当前自编内核的实测值见 TEST_REPORT §8。 |
| 15 | 需求 | 交接任务书与验收标准（历史输入） | [`docs/handoff/TASK_BRIEF.md`](../handoff/TASK_BRIEF.md) | 12697 | `6cc641eb2f82e514` | 任务书写于 2026-10-29 交接时（文中“当前 6.6.144/只生成 Image”是旧状态）；本仓库已完成 6.6.118 并实机启动。保留原文追溯，不作为当前执行指令。 |
| 16 | 上游参考 | dash-droidspaces 项目说明（上游参考） | [`third_party/dash-droidspaces/README.md`](../../third_party/dash-droidspaces/README.md) | 7089 | `8c505afdca430192` | 上游基线 commit 与本机 stock 不完全相同；其 DroidSpaces 配置不是本交接目标。 |
| 17 | 上游参考 | 树内 delta：kABI padding / OS4 vendor hooks / pid 钳制（上游参考） | [`third_party/dash-droidspaces/docs/in-tree-deltas.md`](../../third_party/dash-droidspaces/docs/in-tree-deltas.md) | 6041 | `b82ac066c2275946` | 上游 2026-10-30 起把补丁改成直接入库（原 patches/README.md 已删除，本条目替代它）；上游 full-call-site bootloop 与本仓库实测不同；详见 docs/kernel/TEST_REPORT.md §10。 |
| 18 | 上游参考 | vendor_boot v15 逐字节变更记录（上游参考） | [`third_party/dash-droidspaces/docs/vendor-boot-v15-changeset.md`](../../third_party/dash-droidspaces/docs/vendor-boot-v15-changeset.md) | 6261 | `53f41b1906fc4c56` | 上游参考（版本可能漂移） |
| 19 | 上游参考 | gz/Trusty 被擦除与 nvhe 启动变更（上游参考） | [`third_party/dash-droidspaces/docs/gz-erased-changeset.md`](../../third_party/dash-droidspaces/docs/gz-erased-changeset.md) | 6904 | `e7ac672a8380b90b` | 本仓库使用 stock cmdline（kvm-arm.mode=protected），未合入 trusty-rescue/nvhe。 |
| 20 | 通用参考 | GKI / LZ4KD 通用避坑指南（外部通用指南） | [`third_party/hyperos-lz4kd/Android_GKI_通用内核定制与LZ4KD实战避坑全指南.md`](../../third_party/hyperos-lz4kd/Android_GKI_通用内核定制与LZ4KD实战避坑全指南.md) | 19197 | `24a08fae5abc330b` | 通用指南的 AVB/解锁结论不适用于本机 hidden-unlock；boot 封装以 docs/kernel/BOOT_PACKAGING.md 为准。 |
| 21 | 上游参考 | hyperos-lz4kd 项目说明（上游参考） | [`third_party/hyperos-lz4kd/README.md`](../../third_party/hyperos-lz4kd/README.md) | 18119 | `02074aa9cd5a5d3f` | 该 README 在“七、开机”处截断，内容与完整避坑指南重复；保留仅用于记录上游现状。 源文件代码围栏未闭合，已在合并稿中补齐。 |
| 22 | 上游参考 | SUSFS 上游集成说明（上游参考） | [`third_party/susfs4ksu/README.md`](../../third_party/susfs4ksu/README.md) | 7058 | `e5b8c8a2cdeefb99` | 上游参考（版本可能漂移） |

快速跳转：[01](#src-01) · [02](#src-02) · [03](#src-03) · [04](#src-04) · [05](#src-05) · [06](#src-06) · [07](#src-07) · [08](#src-08) · [09](#src-09) · [10](#src-10) · [11](#src-11) · [12](#src-12) · [13](#src-13) · [14](#src-14) · [15](#src-15) · [16](#src-16) · [17](#src-17) · [18](#src-18) · [19](#src-19) · [20](#src-20) · [21](#src-21) · [22](#src-22)

---

<a id="src-01"></a>
## 1. 当前状态：版本、产物哈希与实机结论

> 来源：[`docs/STATUS.md`](../STATUS.md) · 21922 字节 · SHA256 `f813d9aa76ff8baf7c03111a71af1889d8a6395004482b801c14c87885c638bd`
> 类别：当前交付 · 状态：当前交付（优先相信）

> 本文件是“当前构建/运行状态”的**唯一事实源**。其他 README、导航和功能文档
> 只链接到这里，不再复制版本号、哈希、模块数和验证结论。
>
> 最后核对：2026-11-30。刷新方法见文末。

### 1. 版本与产物

| 项 | 值 |
|---|---|
| 设备 | `dash` / REDMI Turbo 5 Max / MT6991，4K 页 |
| 设备 stock | `6.6.118-android15-8-gb9cc6ec16bc8-abogki536571621-4k` |
| 当前内核 | `6.6.144-4k #3`（**2026-11-30 生产版**，`LTO_CLANG_FULL` + MLGO regalloc advisor + ACK AutoFDO（含此前被 opt-out 的 `mm/swap.c`）+ `cortex-a720` tune；`Image` 47,561,216 B / `Image.lz4` 22,674,040 B / `boot.img` `cacab8b4…`；零 warning、ABI 六项硬校验通过、`module check: no .ko built` 断言通过；含 lz4asm（dip 修复后）+ rtmutex clamp；四个字符串函数已还原标量；**已刷入 `boot_a` 并开机稳定**）。真实版本以 `/proc/version` 为准 |
| arm64 lib 性能（2026-11-29） | optimized-routines NEON 版 memcmp/memchr/strlen/strchr **全部回退**：真机隔离实验证实 strlen/memcmp SIMD 破坏用户态 FP 寄存器 → zygote/zygisk/system_server SIGSEGV 软重启循环（§66.7）；**永久约束：NEON 不再用于 arm64 lib 通用字符串/内存函数**；EROFS LZ4 解压接入 `lz4armv8` NEON 解码器（有 kernel_neon_begin 包装，合规；真机守页 18/18 + 820/820 字节级，§64） |
| AOSP 基线 | `android15-6.6-lts` 分支，tip `75935bb82f02aecb14e6ff43ac03116b7a6a4242`（2026-11-25，**6.6.163**）；2026-11-30 从停在 6.6.144 的 `android15-6.6` 开发分支切到 lts 分支，KMI 仍为 `android15-8`（`KMI_GENERATION=8`），ACK AutoFDO profile blob 与 6.6.144 字节一致 |
| 工具链 | clang **r639965**（24.0.1）/ LLD 24.0.1，2026-11-30 从 r614150（23.0.1）升级到 `main-kernel` 最新快照；生产发布版使用 `LTO_CLANG_FULL` + MLGO regalloc advisor + ACK 预制 AutoFDO profile `kernel.afdo`；当前实机为 NoLTO 验证版，未做 A/B |
| 本地生产构建（2026-11-24） | 基线 `a5c942b8c` + 34 补丁（含 `DASH-EXTM-COMPAT`）+ 原厂 ABI 对齐配置；`LTO_CLANG_FULL` + MLGO + AutoFDO + A720 tune；`Image` 47,626,752 B（`fdf3b294…`）/ `Image.lz4` 22,724,910 B（`206d66a3…`）/ `boot.img` 67,108,864 B（`7e36a974…`）；零 warning；ABI 六项硬校验通过（`kmem_cache` 240 为软偏差）、KCFI 13/13、638 模块 `unresolved_hard=0/unresolved_weak=0`；**已刷入 `boot_a`，正常开机，ExtM backing device 恢复 `/dev/block/dm-71`** |
| 6.6.163 升级验证构建（2026-11-30，FAST） | 基线 `android15-6.6-lts` tip `75935bb82`（6.6.163）+ 32 补丁 + clang r639965；`FAST=1` 全量构建零 warning，`/proc` 版本串为 `6.6.163-4k (dash@mikernel)` + `clang 24.0.1` + `LLD 24.0.1`；`LTO_NONE`（FAST）、无 BTF、无 AutoFDO；ABI 六项硬门禁全过（`task_struct` 4800 / vendor data 3008 / OEM data 3520 / `cgroup` 1920 / `bdi_writeback` 904 / `backing_dev_info` 1336，`kmem_cache` 240 软偏差）、`module check: no .ko built` 通过；`Image` 32,451,072 B / `Image.lz4` 15,445,216 B。**未刷机、未实机验证**；生产 Full LTO 构建走 CI |
| 运行时能力（2026-11-24） | Landlock（ABI v3）、HUGETLBFS、VXLAN、VHOST_NET、EVONIX_IO_PRIO `=y`；**ABI 硬约束：`CONFIG_RSEQ`/`SCHED_MM_CID`、`CONFIG_CGROUP_DEVICE`、`CONFIG_CGROUP_HUGETLB` 必须保持关闭**（前者改 `task_struct` 4800→4864、vendor data 3008→3064、OEM data 3520→3576；后两者改 `cgroup` 1920→1984 且使 `freezer`/`net_prio` 的 `cgroup_subsys_id` 后移，厂商预编译模块按 stock 常量内联访问会错位）。**按机主要求未引入 nftables，`NF_TABLES`/`BRIDGE_NETFILTER` 保持关闭**；默认 ADIOS / BBR3 / fq / zram lz4kd；`UBSAN`/`UBSAN_TRAP`/`INIT_ON_ALLOC_DEFAULT_ON`/`KFENCE`/`SLAB_FREELIST_HARDENED`/`SLUB_DEBUG` 按机主要求关闭；`CFS_BANDWIDTH`/`CGROUP_PIDS`/`MPTCP` 保持关闭；Scene/YC 依赖项保持开启。ABI 由 `scripts/check-abi.py` 在每次构建后硬校验；`DASH-EXTM-COMPAT` 补丁维持厂商 ExtM 的 dm 回写（移除条件见 OPEN_ISSUES §3/§6） |
| 发布 | **Release `dash-6.6.144-prod2`**（2026-11-30，tag `dash-6.6.144-prod2` @ `e1d6c0f`）：`Image` 47,561,216 B（`9cdddd9e…`）/ `Image.lz4` 22,674,040 B（`19634ffa…`）/ `dash-boot.img` 67,108,864 B（`cacab8b4…`）+ `dash_art_tune-AnyKernel3-v1.5.zip`（22,639,459 B）+ `dash_art_tune-v1.5.zip`（7,285 B）+ `SHA256SUMS`；发布页含刷入说明、本版新增（lz4asm/rtmutex clamp）与**重要回退**（NEON 字符串函数全部还原，附实验证据）。上一版 `dash-6.6.144-prod`（11-24，`5f2af7b`）与 `dash-6.6.143-prod` 保留用于回滚 |
| 运行槽位 | `boot_a`（`_a`，2026-11-28） |
| `boot_a` SHA256 | `cacab8b4ce3cde098589e5c114dbcf6639e58401e4554ffedb363e0685c7241a`（**生产版 `#3`**，2026-11-30 00:44，Full LTO + MLGO + AutoFDO + A720；已开机验证）；上一版 `#2` 验证版 `353c28fe…` 备份于 `/data/local/tmp/boot_a_pre_prod.img`，`#6` `81e14723…` 备份于 `boot_a_pre_ver.img` |
| `init_boot_a` / `b` | a: `ded406b1cb63252f9bfbcaa74fa86817f7848b9d6a6e74d8477c7d551e001ebd`（OS4.0.4.0 官方，实机在用；与 OTA 包内 `init_boot.img` 完全一致）；b: `3d2062ae64992885cb4cfba19bac2699d1e07d7b7df91a8f0a770a493622b70a`（OS4.0.3.0，未随 OTA 更新） |
| `boot_b` SHA256 | `0dc871a520c39aa6cf57a177d3a78dd833b79a3bcfa14a5cca01985dacedc06e`（历史自编 `#8`，非 stock；OTA 的 stock boot 为 `f8f0de69…f2b3c`） |
| 安全 | SELinux `Enforcing`；BakaSU 内建（`CONFIG_KSU=y`）+ SUSFS v2.4.0（10 项特性，f98f082 即 v2.4.0）。SUSFS 伪装已按 OS4.0.4.0 OTA 官方 boot 校准：uname=`6.6.118-android15-8-gb9cc6ec16bc8-abogki536571621-4k` / `#1 SMP PREEMPT Mon Jul 20 11:15:20 UTC 2026`；`/proc/bootconfig` spoof 为 `verifiedbootstate=green`、`device_state=locked`；AVC log spoofing、SUS mount 隐藏开启，SUSFS 日志关闭；配置持久化在 `/data/adb/ksu/.susfs.json`。`/proc/version` 仍暴露 `6.6.143-4k`（SUSFS 无此 spoof 项） |
| 厂商模块 | 638 个 stock 清单 `hard_missing=0 weak_missing=0`；2026-11-22 生产 `#1` 加载 584 个（KSU/NoMount 已内建，与历史 586 个 LKM 口径等价），无 `Unknown symbol`/CRC/vermagic/invalid format 错误；KCFI 13/13 |
| KSU 模块 | 自建 `dash_art_tune` v1.5，显示名「内核附加模块」（BBRv3+fq、4 个 TCP sysctl、ADIOS 幂等、ART/dex2oat 调优、zram `lz4kd` 恢复、WLAN 日志关闭：3 个 persist 开关 + `cnss_diag.conf` bind mount + `wlan_logs` 清理/`tcpdump.pcap0` 目录 + 停止 `vendor_tcpdump`）；2026-11-24 已用 `ksud module install` 安装 v1.5（下次重启生效）；代理客户端为 AsteriskMETA + 增强模块 |
| DroidSpaces | 内核支持 + 用户态 v7.2.0；`droidspaces check` 全绿；Alpine NAT 容器冒烟通过；`CFS_BANDWIDTH`/`CGROUP_PIDS` 关闭，`--cpus`/`--pids-limit` 不可用 |
| PID | `pid_max` 硬钳 32768（`PID_MAX_LIMIT`） |
| 内存扩展 | stock vendor zram + ExtM；lz4kd 经 crypto API 选中，不替换 zram 模块。内核自建 `zram.ko` 默认改为 lz4kd（`ZRAM_DEF_COMP_LZ4KD=y`），实机 vendor zram 仍由附加模块恢复 `[lz4kd]`。**NEON 方向已判否**：lz4asm/lz4p 均为 LZ4 格式解析器不兼容 lz4kd；lz4kd 已实测编码 ~620 MiB/s、解码 ~3 GiB/s，放开向量化后差异在噪声内（TEST_REPORT §60） |
| 压缩子系统 | zstd 保持 1.5.2 不升级：实机 `/data` 未启用 F2FS 压缩（特性位无 `compression`、计数全 0）、zram 用 lz4kd、zswap 关、固件/模块未压缩、EROFS 用 LZ4，crypto 层 `zstd-scomp`/`zstd-generic` 无调用者（TEST_REPORT §63、OPEN_ISSUES H1f） |
| 网络代理 | AsteriskMETA（mihomo core）：TUN/GSO、auto-route/auto-redirect、addrtype、IPv6 NAT、BPF2SOCKS 能力齐备；MPTCP 关闭 |
| TCP Brutal | 外部 `tcp-brutal` v2.0.1，`make brutal` 生成 `brutal.ko` |

完整交付哈希在 `dash/out/artifacts/SHA256SUMS`，构建输入在
`dash/out/artifacts/BUILD_INFO`；本地 artifacts 仍是历史 #8 交付批次，
生产 Full LTO 产物以 Release `dash-6.6.144-prod` 的 SHA256SUMS 为准。历史
System.map 本地副本已缺失（清单保留目标哈希）。当前 NoLTO 验证版只写入
`dash/out/os4-compat/` 和实机 `boot_a`，未覆盖发布产物。真机证据见
[TEST_REPORT.md](TEST_REPORT.md) §50–§51。

### 2. 最近验证

- **2026-11-28（真机，OS4 重启事件与重启后复核）**：调查期间设备发生两次
  `reboot,shell`。pstore 保留了 `init: Received sys.powerctl='reboot,shell'`、
  `reboot reason: shell` 和完整正常 shutdown；没有 Kernel panic/Oops/BUG/Call trace、
  watchdog/lockup 或 OOM deadlock。调查命令均为读取操作，未执行 reboot、刷写或写入
  sysfs/property；调用进程可确认是 `reboot`，更上游调用者未从日志确定。重启后仍为
  `6.6.144-4k #16`，584 个关键厂商模块加载，`/dev/block/dm-71`、16 GiB zram、
  stock 七项 cgroup 控制器均恢复正常。OS4 `PerfInit` 仍报告
  `/proc/sys/vm/swappiness` 无法打开和 `/sys/block/zram0/writeback_quota` 不存在。
  **2026-11-28 定论**：这两项对 dash 属正常——dash 用 XRING（zgroup/xswapd/mctrl）
  内存后端而非 bixi MFZ，stock dash `ikconfig` 为 `MI_MEMORY_FREEZE=n`，故
  `mfz_enable`/`writeback_quota` 本就不存在；`swappiness` 是 SELinux 域权限而非缺
  sysctl。详见 [OPEN_ISSUES.md](OPEN_ISSUES.md) §3 与
  [FEATURES_SURVEY.md](FEATURES_SURVEY.md) 2026-11-28 节、[TEST_REPORT.md](TEST_REPORT.md) §47。

- **2026-11-28（只读搜索，XRING 源码面收敛）**：7 轮不同关键词族 GitHub 搜索确认
  **XRING 源码面无遗漏**（`zgroup`/`zgroup_wb`/`mctrl`/`xswapd`/`smart_cache` 已全在
  `hikari` 子模块，且该子模块 `ufs-mediatek.c` 与 MiCode 官方 `dash-w-oss` **字节一致**）。
  补出 2 个真实缺口：`CONFIG_XRING_ZRAM_LZ4P`（dash 设备 `comp_algorithm` 无 `lz4p`，
  vendor `zram.ko` 内该字符串为 0）与 `kshrink_slabd`（`kallsyms` 无 `shrink_async`），
  完整源码均只在 `marble`（MT6878）公开；另有 MT6991 UFS `power_mode` 参考工程。
  官方 MT6991 6.6.118 树（OnePlus/OPPO）zram 为纯 AOSP，**反证 XRING 是小米专有**。
  三项均为「未做/待决策」，未改代码、未刷机。见
  [TEST_REPORT.md](TEST_REPORT.md) §53、[OPEN_ISSUES.md](OPEN_ISSUES.md) E5/F4/F5。

- **2026-11-27（真机，MGLRU 与小米 SmartCache / OOM panic）**：
  `persist.sys.stability.SmartCacheEnable=true` 与 `MultiCacheEnable=true`
  **互不冲突**，它们是同一个 `SmartCacheService` 的两个子功能
  （分别对应 `/dev/memcg/memory.mctrl.*` 钉文件与 `/sys/kernel/smart_cache/*`）。
  但 OS4 在 `init.mt6991.rc:188` 和 `init.rc:1702` 把 `lru_gen/enabled`
  写 0，**MGLRU 默认关闭是厂商刻意二选一**，不是故障；没有守护进程抢写，
  手动打开可稳定保持。同日上一轮开机在 33.7 h 后出现
  `Kernel panic - not syncing: System is deadlocked on memory`
  （13.4 GB 文件页、16 GB swap 全空、`all_unreclaimable=yes`、
  OOM 域内全是 `oom_score_adj=-1000` 选不出可杀进程）；该轮 panic 前
  MGLRU 曾被手动开启、且树内 `PG_oem_reserved_5` 预读逻辑会削弱文件页
  回收，但**因果未证实**，已恢复 `lru_gen/enabled=0x0000` 并将其保留为
  需要隔离 A/B 的风险项；该逻辑属于当前 AOSP 基线，补丁重放不会丢失。见
  [TEST_REPORT.md](TEST_REPORT.md) §44–§48 与
  [OPEN_ISSUES.md](OPEN_ISSUES.md) §4.3（MGLRU 待决策）。

- **2026-11-27（真机，BBR3 有效性与收益）**：`bbr3` 实机确认工作正常且
  有收益——受控 netns 链路（veth+netem）下，200 ms RTT + 0.5% 丢包吞吐
  29.6–30.6 MB/15s，cubic 仅 1.7–6.7 MB；满速时 RTT 探针 68 ms 平均，
  cubic 792 ms。确定性短板是**丢包下吞吐比老 `bbr` 低 10–30%**
  （`bbr_loss_lower_bounds()` 收缩后恢复不满），已记入
  [OPEN_ISSUES.md](OPEN_ISSUES.md) B 组。热点转发流量不经过手机
  本地 TCP 栈，测不到 BBR3。同日另测 ECN：内核侧协商与 CE 投递正常
  （SYN `[SEW]`、数据 `ECT(0)`、CE 可回显），但 **bbr3 的 ECN 发送端逻辑
  默认不生效**——`bbr_can_use_ecn()` 要求 `TCP_ECN_LOW`，只能由路由 metric
  `RTAX_FEATURE_ECN_LOW` 置位而本机无下发入口；实测 10% CE 下 bbr3 与 bbr
  行为一致、cubic 被 ECE 打到 `cwnd:2`，属 WK 上游设计取舍。
  见 [TEST_REPORT.md](TEST_REPORT.md) §43。

- **2026-11-24（真机，#16 生产版 + ExtM 兼容补丁）**：刷入 `7e36a974…`
  后正常开机（`6.6.144-4k #16`）。`fs/f2fs/sysfs.c` 的
  `gc_pin_file_thresh` 兼容补丁（`DASH-EXTM-COMPAT`）生效：写
  4294967295 返回 0 并截断为 65535，`dmesg` 出现
  `ExtM: setup backing device /dev/block/dm-71`（不再是 loopNN），
  `PerfInit` 日志不再有 `gc_pin_file_thresh: Invalid argument`；
  `dmesg` 无 panic/BUG/WARNING/模块加载错误。
- **2026-11-24（真机，6.6.144 生产 Full LTO 首启）**：`boot_a` 刷入
  `e12ff624…` 后正常开机，`/proc/version` 为 `6.6.144-4k #15`（clang
  r614150）。开机后核查：`dmesg` 无 `BUG:`/`WARNING:`/panic/`brk #0x8228`/
  模块加载失败/rcu stall，`avc denied` 0 条；584 个厂商模块加载
  （`node_cache`/`os_cpu_qi`/`mtk_mbraink`/`cam_fs`/`mi_game`/`task_turbo`
  均在），taint 组合与上一版生产一致；`landlock: Up and running`，
  LSM 链为 `capability,landlock,selinux,bpf,baseband_guard,integrity`；
  `cc=bbr3`、`default_qdisc=fq`、`sdc scheduler=[adios]`；`/proc/config.gz`
  确认 RSEQ/CGROUP_DEVICE/CGROUP_HUGETLB/UBSAN/KFENCE/SLUB_DEBUG 等均为 off，
  `LTO_CLANG_FULL`/`AUTOFDO_CLANG`/`LANDLOCK`/`VXLAN`/`VHOST_NET` 为 on。
  发现 `dash_art_tune` 实机仍是旧 v1.4（把 qdisc 设回 `fq_codel` 且没有 4 个
  TCP sysctl），已装 v1.5（下次重启生效）并手动应用：`tcp_mtu_probing=1`、
  `tcp_ecn=1`、`tcp_slow_start_after_idle=0`、`tcp_notsent_lowat=16384`、
  `default_qdisc=fq`。见 [TEST_REPORT.md](TEST_REPORT.md) §41。
- **2026-11-24（真机，ABI 定位与修复）**：6.6.144 上带 `180-stable-backports`
  与新运行时配置的四个构建全部“花屏后重启、无启动动画”。从原厂
  `boot.img`（`f8f0de69…`）内嵌 BTF 解析出原厂 `task_struct` 4800 /
  vendor data 3008 / OEM data 3520 / `cgroup` 1920 / `bdi_writeback` 904 /
  `backing_dev_info` 1336 作为基线，逐版对照后二分：关 RSEQ 仍花屏、再摘
  writeback 回移仍花屏、**再关 `CGROUP_DEVICE`+`CGROUP_HUGETLB`（六项 ABI
  全部对齐）后正常开机**。根因是配置改坏原厂 ABI，cgroup 子系统编号为主。
  产物：`dash/out/no-cg/`（NoLTO，boot.img SHA256 `43a16a2d…`）。新增构建门禁
  `scripts/check-abi.py`。见 [TEST_REPORT.md](TEST_REPORT.md) §41。
- **2026-11-24（构建级，未刷机）**：仓库切换为跟随 AOSP `android15-6.6`
  开发分支，基线 `a5c942b8c`（6.6.144-r01）。重放 30 个补丁/143 个文件，
  唯一冲突为 f2fs 挂载选项（上游 `resizable_tail_secno` 与 dash `hybrid`
  并存）；同步 BakaSU `de80463`、SUSFS `f98f082`（分支头即 pin）、NoMount
  `6849f00`、tcp-brutal `d2397ff`，工具链刷新到最新 r614150 快照。NoLTO
  全量构建 4m17s 通过，零 warning；KCFI 13/13、638 模块硬/弱缺失均为 0。
  本轮同时按 BakaSU 新设计移除了 AOSP 侧过时的 SELinux 手动 hook（改由其
  运行时 auto hook 接管），并把 ADIOS 更新到 EVONIX `901a0cf`。
  **同日后续（未重编）**：新增 `180-stable-backports`（UDP tunnel 分段 UAF、
  IPv6 解析、DAMON、writeback/ext4，35 补丁/156 文件），按请求启用
  Landlock/RSEQ/HUGETLBFS/CGROUP_DEVICE/VXLAN/VHOST_NET/EVONIX_IO_PRIO
  （**nftables 与 BRIDGE_NETFILTER 按机主要求不引入**）；配置经
  `FAST=1` olddefconfig 验证。见
  [TEST_REPORT.md](TEST_REPORT.md) §40。
- **2026-11-22（实验收尾，已作为生产版发布）**：DASH_PERF 改为标准 Full LTO
  （移除 `--lto-O3`/ext-TSP/MFS/mergeicmps）。NoLTO 与 Full LTO 两版均实机
  启动：BPF loader 正常（此前 Full LTO 的 `schedcls_tether_downstream6_ether`
  EINVAL 不再出现），mtk_mbraink 帧链回溯不再崩溃，585 模块，无
  Oops/panic/SError。模块显示名改为「内核附加模块」，AnyKernel3 包名全称；
  NoMount 的 “Bootloop Prevented” 旧状态已重置。Release `dash-6.6.143-prod`
  已更新并写明刷入方法。见 [TEST_REPORT.md](TEST_REPORT.md) §39。
- **2026-11-22（生产内核首刷，真机）**：Full LTO 生产内核 `#1` 写入 `boot_a`
  （镜像 `d0cdd6ad…`，设备端回读一致），一次启动成功。真实版本行 6.6.143-4k
  与 CI 构建时间吻合；`LTO_CLANG_FULL`/`CFI_CLANG`/`AUTOFDO_CLANG`/MLGO/A720
  tune 全部在运行配置中。无 panic/BUG/KCFI trap/模块校验失败；唯一内核 WARNING
  仍是厂商 `mtk_cmdq_debug` 重复注册。584 模块、BBRv3+fq_codel、ADIOS、
  zram+lz4kd+ExtM 回写设备、SUSFS 10 项、KSU root、DroidSpaces required 全绿、
  UFS health 0x01 未变。见 [TEST_REPORT.md](TEST_REPORT.md) §29。
- **2026-11-22（CI 构建 + 发布）**：Full LTO 生产构建通过
  （run 44923883114，commit `b6aac16`，26 分钟）。修复了 `LD vmlinux.o`
  之后 `__kcfi_typeid_idmap_cpu_replace_ttbr1` 未定义：clang 为多个取址
  TU 生成重复弱绝对 typeid，Full LTO 合并时整体丢弃；改为不透明声明 +
  `arch/arm64/mm/idmap_cfi.c` 单一取址。`Image` 47,684,096 B、
  `Image.lz4` 22,808,794 B（限 67,098,176 B），BTF/kallsyms/最终链接全部
  通过；Release `dash-6.6.143-prod` 已发布 Image/Image.lz4/SHA256SUMS/
  AnyKernel3/KSU 模块。见 [TEST_REPORT.md](TEST_REPORT.md) §28。
- **2026-11-21（构建级，未刷机）**：FEATURES_SURVEY 落地批次完成；固定 r4
  干净树重放 28 补丁/142 文件 + SUSFS override，零 warning/error；NoLTO
  全量构建通过。对实机 #8 历史 `vmlinux` 比较 9102 个公共导出符号，CRC
  `0 mismatch / 0 removed`（新增 10）；`task_struct` 仍 4800B，SYSV 字段保持
  KABI 槽 6/7/8 偏移；638 模块 `hard_missing=0 weak_missing=0`，KCFI 13/13。
  Full LTO 仅在明确要求生产级产物时运行，本轮最终重链接按新策略主动停止；
  未刷入任何手机分区。见 [TEST_REPORT.md](TEST_REPORT.md) §24。
- **2026-11-21（实机 + 构建）**：6.6.143 #8 实机运行 23h51m 无
  panic/OOM/stall/fs 错误，crash buffer 为空；AOSP 基线 bump r2→r4、
  BakaSU/SUSFS 子模块更新后 12 补丁重放无冲突；SUSFS f98f082 优先级
  uid 过滤门控修复（本地 FAST 构建通过）；`mihomo_alpha` KSU 模块
  移除，代理客户端改用 AsteriskMETA（内核 TUN/TPROXY/BPF 能力核对齐备）。
  CI fast [run 44881172820](https://github.com/NuoFang6/dash-kernel/actions/runs/44881172820)
  通过（19 分钟，工具链 cache 命中，flashable 尺寸检查通过）。
  见 [TEST_REPORT.md](TEST_REPORT.md) §22/§23。
- **2026-11-21（构建级）**：DroidSpaces 容器支持内建（kABI 补丁 + 官方 GKI
  fragment）；云端 FAST 构建通过，task_struct 偏移与 9106 个导出符号 CRC
  实证零漂移，vendor `.ko` ABI 不变；未实机。见 [TEST_REPORT.md](TEST_REPORT.md) §21。
- **2026-11-07**：`mihomo_alpha` r5-pgo 增加热点转发所需的 FORWARD 放行；
  真实 Wi-Fi 客户端 IPv4/IPv6、DNS、TUN 转发实测通过。见
  [MIHOMO_ANDROID.md](MIHOMO_ANDROID.md) §5.6。
- **2026-10-30**：6.6.143 #8 实机启动；IPv6 NAT/addrtype、ThinLTO、
  lz4kd+ExtM、mihomo TUN、TFO 持久化、tcp-brutal 验证通过。见
  [TEST_REPORT.md](TEST_REPORT.md) §18/§19。
- **更早的证据**：按日期保留在 [TEST_REPORT.md](TEST_REPORT.md)，
  不在本文件重复。

### 3. 已知限制

完整清单和逐项原因见 [OPEN_ISSUES.md](OPEN_ISSUES.md)。

- stock-only 的 hybrid UFS、SCSI fastdiscard、EROFS 多桶 iostat、UFS 官方
  37 文件 core 未复刻；F2FS/EROFS iostat 是行为级实现，不是逐字 ABI。
- 网络覆盖：TUN 是唯一覆盖本机 IPv4/IPv6 TCP/UDP/ICMP 的完整模式；
  REDIRECT/TPROXY 有 UDP/转发/IPv6 缺口。
- MPTCP 开启会导致启动失败，保持关闭。
- 配置必须与原厂 ABI 对齐：`CONFIG_RSEQ`/`SCHED_MM_CID`、`CONFIG_CGROUP_DEVICE`、
  `CONFIG_CGROUP_HUGETLB` 不可开启；新增 `task_struct` 字段或 cgroup 控制器前
  先跑 `python3 dash/scripts/check-abi.py <vmlinux>`（详见
  [OPEN_ISSUES.md](OPEN_ISSUES.md) §5）。
- 没有 stock vs 自编的 A/B 性能/功耗、suspend/resume、fsck/power-loss 数据，
  不能声明性能收益。
- 厂商模块兼容跳过了签名/CRC/vermagic，仅适用于自有已解锁设备。

### 4. 如何刷新

| 数据 | 来源 |
|---|---|
| 内核版本、AOSP commit、配置哈希 | `dash/out/artifacts/BUILD_INFO` |
| Image / boot / brutal.ko 哈希 | `dash/out/artifacts/SHA256SUMS`（历史 System.map 副本缺失，目标哈希仍在清单） |
| 模块版本 | AsteriskMETA 上游 release（自带 mihomo core；本仓库不再维护模块） |
| 实机证据 | `docs/kernel/TEST_REPORT.md` |
| 缺口状态 | `docs/kernel/OPEN_ISSUES.md` |

更新规则：只改本文件的状态行；不要同步复制到根 README、`docs/README.md`、
`docs/kernel/README.md` 或 `docs/project/NAVIGATION.md`。

---

<a id="src-02"></a>
## 2. dash 构建与交付入口

> 来源：[`docs/kernel/README.md`](README.md) · 21031 字节 · SHA256 `36da72d49f8e13e1d3b54e64992f8cca8ea3f2cbbe51d466577a14d15de8ff99`
> 类别：当前交付 · 状态：当前交付（优先相信）

REDMI Turbo 5 Max（`dash` / 2602BRT18C / MT6991）的 GKI2.0 内核工作区。

设备 stock 为 `6.6.118-android15-8-gb9cc6ec16bc8-abogki536571621-4k`，
GKI 分支 `android15-6.6`，KMI 字符串 `android15-8`，4K 页。当前自编版本、
工具链、产物哈希和实机状态见 [docs/STATUS.md](../STATUS.md)；本文件只维护
构建/更新流程。

### 目录

```text
configs/stock.config          设备 stock 配置，构建起点
configs/abi_symbollist.raw    stock 导出白名单，保持 TRIM_UNUSED_KSYMS
configs/features.fragment     功能开关唯一权威输入(configure.sh 合并进 .config)
patches/                      按特性分目录的补丁；series 是唯一应用顺序
scripts/                      同步、打补丁、配置、构建、boot 打包和静态检查
src/aosp/common/              clean AOSP 浅克隆，可随时重置
toolchains/                   clang r614150（clang 23.0.1）
out/                          构建目录和 artifacts
```

> SUSFS 内核文件（`fs/susfs.c`、`include/linux/susfs*.h`）不存仓库副本，
> apply 时从 pinned 的 `third_party/susfs4ksu` 子模块安装。

### 快速开始

```bash
cd dash
make deps       # Arch/CachyOS 依赖检查
make toolchain  # 获取固定 clang（见 versions.env 的 CLANG_VERSION）
make source     # 跟随 android15-6.6-lts 分支（AOSP_UPDATE=1 拉到分支最新）
make patches    # 重置源码、接入 BakaSU、按 series 打补丁
make config     # stock.config + 功能开关
make build      # 最终生产构建：LTO Full（仅明确要产出生产级内核时运行）
make config FAST=1 build  # 唯一验证开关：NoLTO + 无 AutoFDO + 无 BTF，最快编译；不可刷机
make brutal     # 外部 tcp-brutal v2.0.1 模块（需要先 build）
make boot       # 从 stock boot_b 继承生成 boot.img
bash scripts/finalize.sh  # KCFI + 638 模块 + boot 校验，写 SHA256SUMS
make notes                 # 合并仓库开发笔记为 docs/kernel/DEV_NOTES.md（给 LLM 的避坑包）
```

> **6.6.163 补丁序列（2026-11-30 起跟随 `android15-6.6-lts` 分支）**：`patches/`
> 下是按功能特性分目录的补丁系列（bakasu-susfs / vendor-ko-compat /
> vendor-hooks-os4 / memfd-shim / lz4kd-zram / f2fs / erofs / dash-misc /
> sched-eevdf / bbrv3 / arm64-perf / power-mm / ntsync / adios / bbg /
> stable-backports），`series` 是唯一应用顺序；文件级拆分（每文件只属于一个
> 补丁），归属表在 `dash/scripts/split-patches.py`。已在 `android15-6.6-lts`
> tip `75935bb82`（6.6.163）干净树验证补丁全量重放，零 warning/error；
> 当前实际应用 **32 个补丁**。
>
> **6.6.144 → 6.6.163 升级时补丁系列的调整（2026-11-30）**：
> - 修上下文失配 8 处：SUSFS `fs/namespace.c`（上游 `clone_mnt` 掩码新增
>   `MNT_UMOUNT`）与 `fs/stat.c`（上游新增 `STATX_ATTR_VERITY`）、memfd shim
>   `mm/shmem.c`（`shmem_file_operations` 后的上下文变成
>   `CONFIG_TMPFS_POSIX_ACL`）、lz4 trace `fs/erofs/decompressor.c`
>   （`LZ4_DISTANCE_MAX` 块换成 `LZ4_DECOMPRESS_INPLACE_MARGIN`）、
>   scsi fastdiscard `drivers/scsi/sd.c`（上游新增 `blk_status_t ret;`）、
>   bbrv3 `net/ipv4/Kconfig`（尾上下文 `TCP_MD5SIG` → `TCP_SIGPOOL`）。
> - 删过时 hunk：f2fs `file.c` 的 move_file_range 重叠检查（上游已把检查移到
>   `len` 计算之后）、sched `core.c` 的 `sched_fork` timer_slack（上游已加）、
>   bbrv3 `tcp_output.c` 的 `tcp_send_synack`（上游已加）、arm64 `percpu.h`
>   的 `(val)` 括号修复（上游已合入，整段移除）。
> - 整补丁退役为 `.patch.disabled`：`140-power-mm/0004-cpufreq-opp-init-fixes`
>   （4 个 hunk 全部被上游吸收），以及 `180-stable-backports/` 的
>   `0001-net-udp-tunnel-seg-uaf`、`0002-net-ipv6-parse-hardening`、
>   `0003-damon-fixes`、`0005-ext4-writeback-xarray`（连同既有的
>   `0004-writeback-fixes`，该目录现已全部退役）。
> - `180-stable-backports/0004-writeback-fixes` 仍因破坏原厂 ABI 保持禁用
>   （`bdi_writeback` 904→960、`backing_dev_info` 1336→1392）。
>
> `make patches` 会重置源码再重放，执行前确认没有补丁之外的未固化改动；
> 改 `src/aosp/common` 后用 `make gen-patches` 再生成，不要手改补丁文件。

产物在 `out/artifacts/`，构建日志在 `out/dash/build.log`。非默认
`DEVICE=<name>` 验证构建只写 `out/<name>/`，不会污染共享 artifacts；确需将
变体晋升为交付产物时显式设 `PUBLISH_ARTIFACTS=1`。

> **构建策略（2026-11-21 起）**：日常编译、补丁重放、CRC/KMI 与静态门禁
> 一律使用 `FAST=1`。FAST 是**唯一的验证开关**，含义固定为“最快编译、不看性能”：
> NoLTO + 不带 AutoFDO profile + 关 BTF/压缩调试信息。默认的 LTO Full 构建
> **不得自行运行**：只有机主针对本次构建明确说“授权跑 Full LTO”才可执行，
> “产出生产级内核/最终产物”不等于授权。Full LTO 在 15 GiB 主机上单次链接
> 耗时很长且大量 swap，不作为常规验证门禁；NoLTO 不改变源码级 genksyms CRC。

#### 原厂 task_struct ABI 门禁（2026-11-24 起）

`scripts/check-abi.py` + `configs/abi-baseline.json` 保存从**工厂 boot.img 内嵌
BTF**直接解析出的原厂 ABI 基线，`build.sh` 在生成 `Image.lz4` 后自动运行：
`task_struct` 4800B、`android_vendor_data1` 偏移 3008、`android_oem_data1`
偏移 3520、`cgroup` 1920B、`bdi_writeback` 904B、`backing_dev_info` 1336B
全部是硬门禁，不匹配即构建失败；`kmem_cache` 是软观察项（关闭
`SLAB_FREELIST_HARDENED`/`SLUB_DEBUG` 后会小于原厂 248B，厂商模块只持有
指针）。

`cgroup` 之所以是硬门禁：每个额外控制器都会改变 `enum cgroup_subsys_id`
的编号（`CGROUP_DEVICE` 插在 `memory` 后、`CGROUP_HUGETLB` 在 `net_prio`
后），使 `freezer`/`net_prio` 的 id 后移，厂商模块的
`task_css(task, freezer_cgrp_id)` 内联访问会拿到错误子系统。

原因：MTK 预编译厂商模块按 stock 偏移直接读写这两个区域。2026-11-24
`CONFIG_RSEQ=y`（连带 `CONFIG_SCHED_MM_CID`）在 `task_struct` 插入
rseq/mm_cid 字段，使 `task_struct` 4800→4864、vendor data 3008→3064、
OEM data 3520→3576；`mi_game.ko` 的 `__get_mi_task_struct` 用硬编码
`task+0xdc0`(3520) 写 magic、`task+0xdc8` 存指针，偏移漂移后写进内核
vendor data 尾部，启动即花屏重启（与 MPTCP 同一失败模式）。手动复核：

```bash
python3 dash/scripts/check-abi.py dash/out/dash/vmlinux
```

### AutoFDO profile 优化

`CONFIG_AUTOFDO_CLANG=y` 已内建(arch/Kconfig;不提供 profile 时仅多出
fs-discriminator 元数据,行为不变)。生产构建**默认直接使用 ACK 仓库自带的
预制 profile**,无需先采集:

- profile:`android/gki/aarch64/afdo/kernel.afdo`(ACK 6.6.142 采集,约 4.0 MiB)
- SHA256 钉死在 `dash/versions.env` 的 `ACK_AUTOFDO_PROFILE_SHA256`;
  `lib.sh::verify_autofdo_profile` 在 configure/build 前校验,不匹配即失败
- `build.sh` / `build-tcp-brutal.sh` 自动把 `CLANG_AUTOFDO_PROFILE` 传给
  make;`scripts/Makefile.autofdo` 为每个 TU 注入 `-fprofile-sample-use`

构建级实证(2026-11-21,NoLTO):`dash/out/features-mlgo-afdo` 全量构建 exit 0,
6258 个 `.cmd` 中 3188 个带 `-fprofile-sample-use=.../kernel.afdo`、3230 个带
`regalloc-enable-advisor`;`Image` 38,877,696 B、`Image.lz4` 18,366,486 B。
**未刷机、未做性能 A/B。**

> **LTO 说明**:ACK `scripts/Makefile.autofdo` 只在 ThinLTO 分支给 LLD 传
> `--lto-sample-profile`,Full LTO 分支不传;但 profile 权重已作为 `!prof`
> 元数据写入每个 TU 的 bitcode,Full LTO 在编译期即应用,链接期不传该参数
> 不构成功能缺口(2026-11-21 以最小 Full LTO 对照实验验证)。Full LTO 全量
> 构建已于 2026-11-22 由 CI 通过（run 44923883114），Release
> `dash-6.6.143-prod` 已发布并实机启动验证（当前发布版与实机状态见
> [docs/STATUS.md](../STATUS.md)）。

`CLANG_AUTOFDO_PROFILE=/path/to/other.afdo bash dash/scripts/build.sh` 可覆盖为
自定义 profile;profile 与源码版本强相关,AOSP tag/补丁大改后应重新采集。

#### 可选:自行采集 profile(实验路线,未在 dash 验证)

> **dash 实机限制(2026-11-21)**:当前运行内核只暴露
> `arm_dsu_0`/`armv8_pmuv3`/`armv9_cortex_a720`/`armv9_cortex_x4`,无
> `arm_spe_*` 或 `cs_etm`;stock 同时关闭 `CONFIG_ARM_SPE_PMU` 与
> `CONFIG_CORESIGHT`。arm64 AutoFDO 并非只能用 SPE,也支持 ETM/ETE。MT6991
> 厂商 DTS 已含 8×ETE 与 funnel→ETF→ETR 完整 CoreSight 拓扑,因此优先在
> **单独实验构建**中启用 `CORESIGHT`、`CORESIGHT_SOURCE_ETM4X`、
> `CORESIGHT_LINK_AND_SINK_TMC` 后实机验证,无需先改 DT。下列 ETE/SPE 命令均
> 仅为流程候选,尚未在 dash 验证。

1. **采集**(未来启用对应 PMU 的实验内核,需 root;优先 ETE):

   ```bash
   # ETE/ETM:确认 cs_etm 和 ETR sink 后,用内核内建的 AutoFDO strobing 配置:
   adb shell su -c 'ls /sys/bus/event_source/devices/cs_etm/events/autofdo'
   adb shell su -c 'perf record -e cs_etm/autofdo/ -a \
       -o /data/local/tmp/etm.data -- sleep 600'
   adb pull /data/local/tmp/etm.data .

   # 仅当 ETE 路线不可用且已确认 PMSVer/EL2/PPI 后才调查 SPE:
   adb shell su -c 'ls /sys/devices | grep -i spe'
   adb shell su -c 'perf record -e arm_spe_0/load_filter=1,store_filter=1,ts_enable=1 \
       -a -o /data/local/tmp/spe.data -- sleep 600'
   ```

2. **转换**(主机):ETE trace 先由支持 CoreSight/OpenCSD 的 perf 解码/注入分支样本,
   再用 LLVM AutoFDO 工具转换;SPE 可由支持 SPE 的 `create_llvm_prof` 转换。工具
   版本与参数仍需在选定路线后固定,以下都不是已验证 CLI:

   ```bash
   perf inject --itrace --strip -i etm.data -o etm.inject.data
   # 再以 llvm-profgen/create_llvm_prof 将 trace+vmlinux 转为 afdo.prof
   create_llvm_prof --format=extbinary --spe=/path/spe.data \
       --binary=out/artifacts/vmlinux --out=afdo.prof
   ```

3. **重编**:用刚采集的 profile 覆盖默认路径:

   ```bash
   CLANG_AUTOFDO_PROFILE="$PWD/afdo.prof" bash dash/scripts/build.sh
   ```

   `scripts/Makefile.autofdo` 会注入 `-fprofile-sample-use`;ThinLTO 链接期
   也会挂 `--lto-sample-profile`。自采 profile 不参与哈希校验,使用前应确认
   采集内核与待编译源码版本足够接近。

4. 对照 `out/dash/build.log` 无 profile 缺失告警;产物按 `finalize.sh`
   正常校验。

### CI（GitHub Actions）

> 所有工作流**只保留手动 dispatch 触发**（push/PR/schedule 自动触发已按
> 仓库主人的要求关闭）；跑到 Actions 页手动触发。

- [`.github/workflows/ci.yml`](../../.github/workflows/ci.yml)：轻量检查——
  `shellcheck -S warning`、补丁序列校验（浅克隆 pinned AOSP + `make patches`）。
  DEV_NOTES 的刷新/校验（`make notes`、`collect-notes.py --check`）只在本地
  做，不在 CI 里跑。
- [`.github/workflows/kernel-build.yml`](../../.github/workflows/kernel-build.yml)：
  手动 dispatch 全量构建（工具链 cache 以 `CLANG_VERSION` 为 key）。默认
  `fast=false`：Full LTO + MLGO + ACK AutoFDO + A720 tune；`fast=true` 是
  NoLTO 测试路径，不发布 Release。构建前做内存扩展（16G swapfile + 8G
  zram/zstd + zswap），方案经 `storage-ram-test` 实测；磁盘清理 action 不
  采用——runner 基线约 87GB 空闲。job timeout 360 分钟，Full LTO 在 4 核
  runner 上可能接近上限。artifact 上传（`if: always()`）包含：内核产物
  （Image/Image.lz4/System.map/vmlinux）、`build.log.gz`、构建实际生效的
  `final-config`、补丁系列+configs+versions.env+关键脚本的
  `build-inputs.tar.gz`、provenance `build-info.txt`；`Image.lz4` 超过
  64MiB boot 可刷入预算（67098176 B）时 workflow fail 但 artifact 保留。
  非 fast 且 `release=true` 时，额外打包 `dash_art_tune` KSU 模块和
  AnyKernel3 zip（当前 `Image` + 模块），连同 Image/Image.lz4/SHA256SUMS
  发布到 `tag` 指定的 GitHub Release。
  boot 打包和 `finalize.sh` 需要 gitignored 的 stock `boot_b.img` 与模块
  manifest，仍只在本机执行。
- [`.github/workflows/storage-ram-test.yml`](../../.github/workflows/storage-ram-test.yml)：
  手动 dispatch 的存储/内存方案对比：基线探测、两个磁盘清理 action 实测
  （jlumbroso v2：28GiB/257s；endersonmenezes v4 rmz：26GiB/40s）、
  swap/zram/zswap 可用性与组合彩排。结论：zram/zswap 在 runner 上可用，
  清理 action 非必需。
- [`.github/workflows/upstream-check.yml`](../../.github/workflows/upstream-check.yml)：
  手动 dispatch 对比子模块 pin 与远端分支头，漂移时报单条 issue；CC 系列仓库
  上游已不可达，会一直显示 (unreachable)。
- [`.github/workflows/bump-submodule.yml`](../../.github/workflows/bump-submodule.yml)：
  手动 dispatch，把指定子模块 bump 到分支头并同步 `versions.env` pin，以
  `make source patches` 重放为门禁后自动开 PR；合并与刷机始终是人工决定。

### 当前功能

> 本节是构建范围说明；验证状态以 [docs/STATUS.md](../STATUS.md) 为准，
> 实现细节以 [DESIGN.md](DESIGN.md) 和各功能文档为准。

- BakaSU 内建（`CONFIG_KSU=y`）+ SUSFS inline hook。
- 厂商 `.ko` 加载兼容（签名、vermagic、CRC、namespace、GKI protected export）。
- 13 个 dash OS4 `android_vh_*` trace hooks，供 `node_cache.ko` /
  `os_cpu_qi.ko` 使用；KCFI 哈希已做静态比对。
- `MEMFD_ASHMEM_SHIM`；AOSP 6.6.118 已自带实现，仅启用配置。
- Xiaomi F2FS 增强 iostat 已按 stock 单开关语义工作：只开
  `en_iostat_enable=1` 即可记录，stock `io_lat` 仍由 `iostat_enable` 控制。
- 新增 `f2fs_fault_report` tracepoint；`fault_report.ko` 的
  `/proc/fault_report` 已恢复。
- Xiaomi F2FS lock/priority：`f2fs_lock_elapsed_time`、
  `f2fs_priority_uplift/restore` tracepoint 和 `max_lock_elapsed_time`、
  `adjust_lock_priority`、`lock_duration_priority`、`critical_task_priority`
  sysfs；默认 `adjust_lock_priority=0`，不改变默认行为。`gc_lock` 的全部
  调用点已接入 trace wrapper。
- F2FS VIP：`vip_file_enable` + `f2fs_vip_bsearch/insert/remove`；
  `android_vh_f2fs_is_hiprio_task/usr_task` hook 加保守 fallback（RT 或
  negative-nice 且有用户地址空间的写打开，fallback 上限 8192 个 inode）。
  `vip_inode_count` 是调试用只读计数，不是 stock ABI。
- Xiaomi F2FS hybrid sysfs ABI；hybrid 在缺少原厂 block 映射时安全回退为
  “不支持”，不会重定向写入。
- Xiaomi EROFS iostat sysfs。
- stock core tracepoint：stock 的 1860 个 `__traceiter_*` 全部存在；6.6.143
  上游额外 46 个（合计 1906）。51 个 stock-only hook（含 legacy 0008/0009
  补齐的 MMC/DMA/lazy-resched 调用点）和 2 个 LZ4 事件已恢复，LZ4 已实测触发；
  GKI dynamic task_struct（`arch_task_struct_size`、`vendor_data_pad`、
  1024B vendor 上限）。
- mihomo Android root CLI：TUN `/dev/tun`、MTU 9000/GSO 65536、auto-route、
  auto-redirect、DNS hijack、进程/包名匹配；`CONFIG_NETFILTER_XT_MATCH_ADDRTYPE=y`。
  MPTCP 实测启动失败未启用；详见 [MIHOMO_ANDROID.md](MIHOMO_ANDROID.md)。
- 外部 TCP Brutal v2.0.1：`third_party/tcp-brutal`，`make brutal` 产物
  `brutal.ko`；ABI 白名单保留 `tcp_prot`、`tcpv6_prot` 及注册函数。

> mihomo Alpha KSU 模块已于 2026-11-21 移除：代理客户端统一改用
> [AsteriskMETA](https://github.com/Asterisk4Magisk/AsteriskMETA)（自带 mihomo
> core）与其增强模块；内核侧 TUN/TPROXY/netfilter/BPF 能力保持不变（上文与
> `features.fragment`）。
- NoMount v2.3.1：`third_party/nomount` 子模块，apply 时符号链接进
  `fs/nomount`，`CONFIG_NOMOUNT=y` 内建（上游 Kconfig `default y` +
  `select KEYS`）。仅编译级验证（FAST 构建通过），未实机验证；规则与
  配置由其 KSU metamodule 管理，本仓库不含用户态部分。
- DroidSpaces 容器支持（2026-11-21）：官方 GKI fragment 全套
  （SYSVIPC/POSIX_MQUEUE/IPC_NS/PID_NS/DEVTMPFS/USER_NS/TMPFS xattr+ACL/
  MACVLAN/IP_SET 等，`configs/features.fragment`）；SYSVIPC/IPC_NS 的
  task_struct 字段经 `patches/090-droidspaces` 移入 ANDROID_KABI 填充槽，
  vendor `.ko` ABI 不变。`CFS_BANDWIDTH`/`CGROUP_PIDS` 按官方文档保持
  关闭（会破坏 kABI；`--cpus`/`--pids-limit` 不可用）。参考内核
  `third_party/dash-droidspaces`（同设备，marble 配方 7 轮 CI 实机验证）。
- `TRIM_UNUSED_KSYMS=y`，使用 stock 导出表作为 ABI 白名单。

详细差异、验证分层和未覆盖项见：

- [DESIGN.md](DESIGN.md)
- [TEST_REPORT.md](TEST_REPORT.md)
- [BOOT_PACKAGING.md](BOOT_PACKAGING.md)
- [OPEN_ISSUES.md](OPEN_ISSUES.md)
- [ZRAM_EXTM.md](ZRAM_EXTM.md)：内存扩展/ExtM 与 lz4kd 的实机结论（stock
  vendor zram + crypto lz4kd，不替换 zram 模块）
- [MIHOMO_ANDROID.md](MIHOMO_ANDROID.md)：mihomo Android 实机运行、TUN/TProxy
  内核能力、tcp-brutal 与 MPTCP 结论；KSU 模块已移除，客户端为 AsteriskMETA
- [NODE_CACHE_SOURCE.md](NODE_CACHE_SOURCE.md)：用户提供的 node_cache 重实现
  评估、与 stock 6.6.118 二进制的差异、可借鉴点和 6.6.143 适配清单
- [FEATURES_SURVEY.md](FEATURES_SURVEY.md)：特性调查（WildKernels/GKID/EVONIX + 小米外部来源），
  实现可信度分级（官方/厂商/作者自研/来源不明）、单一决策表与待决策列
- [DEV_NOTES.md](DEV_NOTES.md)：仓库开发笔记合并版；由
  [`scripts/collect-notes.py`](../../dash/scripts/collect-notes.py) 生成。
  只读原笔记，不改源文件；`make notes` 重新生成，`--check` 可校验是否过期。
  日常任务按 [AGENTS.md](../../AGENTS.md) 读单个文档即可，不需要先读全文。

### 厂商 `.ko` 兼容

集成补丁中的 `CONFIG_VENDOR_KO_COMPAT`（6.6.118 时代拆分补丁已删，见 git
历史）在模块加载路径跳过：

- 模块签名验证（保留 GKI 签名配置本身）
- vermagic 检查
- symbol CRC / `module_layout` 检查
- namespace import 检查
- GKI protected export 限制

符号仍然必须真实存在。集成补丁同时适配 BakaSU 三参数
`ksu_handle_sys_read`。关闭校验会降低安全性，
仅用于已解锁的自有设备。

### 更新规则

- 更新 AOSP：本仓自 2026-11-24 起跟随 `android15-6.6` 开发分支。
  `AOSP_UPDATE=1 make source` 拉取分支最新 tip 并把 `AOSP_COMMIT` 钉到该
  commit（`AOSP_PIN=1` 可强制停在当前 pin），然后 `make patches`；如果补丁
  冲突，在 `src/aosp/common` 修正后运行 `make gen-patches` 重新生成特性
  补丁，不要手改补丁文件。流程见
  [patches/README.md](../../dash/patches/README.md)。
- 更新 BakaSU：更新子模块并改 `BAKASU_COMMIT`，然后 `make patches config build`。
- 更新 SUSFS：更新 `SUSFS_COMMIT` 并 bump `third_party/susfs4ksu` 子模块即可；
  SUSFS 文件 apply 时从子模块安装，不需要手动取。bump 可走
  `.github/workflows/bump-submodule.yml`（自动 PR），漂移检测见
  `scripts/upstream-check.sh`（CI 每周跑，报 issue）。
- 源码目录可以随时由脚本重置；长期修改只保存在 `patches/`、`configs/` 和报告。
- 版本、哈希、模块数和验证结论只更新 [docs/STATUS.md](../STATUS.md)；本文件
  只记录构建流程和稳定的构建范围。

### 注意

- 本机 `fastboot boot` 不可用；最终 boot 通过继承 stock 64MB header/vbmeta/AVB
  footer、只替换 kernel 生成，已实机启动成功。不要用 mkbootimg 重建或清空 AVB
  尾部，详见 [BOOT_PACKAGING.md](BOOT_PACKAGING.md)。
- 当前 boot 镜像保留原厂 header v4/空 ramdisk/空 cmdline 和 OEM 签名的
  vbmeta/footer，只把 kernel 换成自编。本次没有写 `vendor_boot`/`dtbo`/`vbmeta`。
  `init_boot_a/b` 已于 2026-10-30 还原为 OS4.0.3.0 官方镜像（sha256
  `3d2062ae…`，两槽相同），设备启动和内置 KSU root 正常；KernelSU patched
  旧副本只留作历史回滚。不要刷紧凑镜像或改 vbmeta flags，否则 bootloop。
- AnyKernel/LunarKernel 也采用同一思路：基于当前 stock boot 用 magiskboot 重封并
  写满分区，保留 AVB 元数据；它的可用不代表存在额外签名权限。
- 内建 BakaSU v4.2.0-rc3 已替代 stock 的 `kernelsu` LKM；584 个 stock 非 LKM
  模块和 node_cache/os_cpu_qi 链已实测加载。
- hooks 的完整调用点系列已实机启动成功；KCFI 静态匹配和启动日志均已通过。仍建议
  在后续改动后做模块加载、长时稳定性和 suspend/resume 验证。

---

<a id="src-03"></a>
## 3. boot / AVB 封装踩坑与硬规则

> 来源：[`docs/kernel/BOOT_PACKAGING.md`](BOOT_PACKAGING.md) · 9267 字节 · SHA256 `6dd251690dda24017ff26f8a1672be218c9618ba3e15172c18e15edd959d58bd`
> 类别：当前交付 · 状态：当前交付（优先相信）

日期：2026-10-29；2026-10-30 更新到构建 #29。适用范围：dash / REDMI Turbo 5 Max
（MT6991），stock `6.6.118`，当前设备的“隐藏解锁”状态。以下结论均来自本机实测，
不是推断。

### 1. 原厂 boot 的真实结构

原厂 `boot_b` 分区是 **64MB**，不是 17MB 的紧凑镜像：

```text
0x00000000 - 0x00000fff   Android boot header v4（1584B）
0x00001000 - 0x1088fff    LZ4 kernel + 零填充
0x1089000 - 0x108997f     原厂 AVB vbmeta（0x980 = 2432B）
...........................零填充
0x3ffffc0 - 0x3ffffff     AVB footer（AVBf）
```

关键字段：

- header version 4，page size 4096，ramdisk_size 0，cmdline 为空
- kernel LZ4 legacy，stock 压缩后 17,317,780B
- AVB footer：`original_image_size = 0x1089000`，
  `vbmeta_offset = 0x1089000`，`vbmeta_size = 0x980`
- vbmeta 起始 magic 为 `AVB0`，签名链为 OEM 签名

### 2. 三次失败及原因

| 尝试 | 结果 | 原因 |
|---|---|---|
| `mkbootimg` 重建的 17MB 自编 boot | 花屏、bootloop | 未保留 64MB 分区布局和 AVB footer；fastboot 写入后尾部校验结构不完整/被破坏 |
| stock kernel + 补齐 64MB、清零 AVB 尾部 | 花屏、bootloop | 明确去掉 AVB footer 和 vbmeta，bootloader 不接受 |
| 原厂 vbmeta 上直接改 `--disable-verity --disable-verification` | 花屏、bootloop | fastboot 只改 offset 120 的 flags，破坏 OEM vbmeta 签名；bootloader 拒绝签名已损坏的 vbmeta |
| **保留原厂 header+vbmeta+footer，仅替换 kernel** | **成功开机** | 见第 3 节 |

`fastboot boot` 在该 LK 上直接返回 `unknown command`，没有 RAM 临时启动这一
条路。`fastboot getvar unlocked` 虽然返回 yes，但系统属性是
`ro.boot.vbmeta.device_state=locked`、`ro.boot.verifiedbootstate=green`、
`ro.boot.flash.locked=1`；这不是标准 Orange State，不能按普通真解锁设备处理。

### 3. 通过的封装方式

最终 boot 由 [scripts/repack-boot.py](../../dash/scripts/repack-boot.py) 生成：

1. 复制整个 stock 64MB boot 作为底包。
2. 保留 header 的 v4 字段和 cmdline，只更新 `kernel_size`，`ramdisk_size=0`。
3. 在 offset 0x1000 写入新的 LZ4 kernel；kernel 结束后到 `original_image_size`
   之间清零。
4. **逐字节保留**原厂 vbmeta（`0x1089000..0x108997f`）和 AVB footer。
5. 如果新 kernel 超过原厂 17,338,368B 的 original image 空间，脚本会把原厂
   vbmeta 搬到新位置并更新 footer 的 original_image_size/vbmeta_offset；footer
   本身不是签名的一部分，vbmeta 字节仍保持原厂签名。

当前最终产物（构建 #29，2026-10-30）：

- `Image.lz4`：17,348,138B
- `boot.img`：64MB，SHA256
  `a28344f9296fb9796b2c8dc231812c59aa76770d069158897d1305dc55ab7cac`
- 新 kernel（17,348,138B）超过原厂 original_image_size 17,338,368B，
  repack 脚本把原厂 vbmeta 从 `0x1089000` 搬到 `0x108d000` 并把 footer 的
  original_image_size 更新为 `0x108d000`；vbmeta 字节和 OEM 签名未变
- boot 内 kernel 与 `out/artifacts/Image.lz4` 字节一致
- 自编内核实机启动成功：`6.6.118-4k #29`，KernelSU built-in，SUSFS 2.3.0，
  node_cache/os_cpu_qi 整条模块链加载；F2FS 单开关 iostat、
  `f2fs_fault_report`、lock/priority trace 与 VIP 已补；stock core
  tracepoint 1860/1860 和 GKI dynamic task_struct 已对齐

### 4. 为什么 LunarKernel 能开机

只读检查
`/storage/emulated/0/Download/QQ/LunarKernel6.6-V2.1.5-canary.zip`
（没有刷它）：

- zip 中**没有 boot.img**，只有裸 `Image`（38,914,560B）；用 lz4 legacy -12
  压缩后约 18,590,000B，已经超过 stock 的 original-image kernel 空间
  （17,334,272B）。
- 安装器是标准 AnyKernel3，调用 `split_boot` + `flash_boot`。
- `flash_boot` 使用包内 `magiskboot repack <当前 boot> boot-new.img`，没有改
  `vbmeta` 分区。
- 包内没有 OEM 私钥，也没有把 vbmeta 重新签成原厂链。
- 它把 `boot-new.img` 用 `cat boot-new.img /dev/zero > $BLOCK` 写满整个 boot
  分区，避免旧 footer 残留。
- magiskboot 必须保留 signed vbmeta 字节，并把 vbmeta/footer 重新定位到新
  kernel 之后（或生成等价的 AVB 结构）；否则 18.6MB 的 kernel 会覆盖原
  vbmeta。该结构在本机隐藏解锁状态下被接受。

结论：不是 Lunar 的内核比我们的“更有特权”，而是它的安装器保留了 stock boot 的
AVB/分区结构；我们最初的 mkbootimg 镜像把它丢了。它不违反 AVB，刚好相反，是
依赖原厂 AVB 元数据。

### 5. 后续硬性规则

1. **不要用 mkbootimg 重建 dash boot 作为最终产物。** 必须从 stock boot
   继承，保留 64MB 分区、header、vbmeta 和 AVB footer。
2. **不要把 boot.img 做成 17MB。** fastboot 写短镜像会留下旧尾部或破坏校验结构。
3. **不要为了自定义 kernel 改 vbmeta flags 或重签 vbmeta。** 本机 bootloader
   拒绝签名被修改的 vbmeta；`--disable-verity --disable-verification` 不是本机
   可行路线。
4. `vendor_boot_b`、`dtbo_b`、`vbmeta_b` 保持本次操作前的状态；本方案只替换
   `boot_b` 中 kernel。`init_boot_a/b` 已于 2026-10-30 还原为 OS4.0.3.0 官方
   镜像（sha256 `3d2062ae…`）；KernelSU patched 旧副本只作历史回滚，不要再用
   它当原厂恢复源。
5. kernel 压缩后必须能放进 stock original-image 空间；脚本支持把 vbmeta 搬迁到
   新位置，但如果超过分区可用空间会明确失败，不能截断。
6. 任何写入前备份完整 `boot_b`/`vbmeta_b`，不要碰 `lk`、`super` 或用户数据。
7. 这不是通用签名绕过方案：在其他安全策略更严格的 bootloader 上，保留旧
   vbmeta 但 hash 不匹配也可能被拒绝。本结论只对当前设备状态有效。

### 6. 恢复命令

```bash
fastboot flash vbmeta_b out/device-backup/vbmeta_b.img
fastboot flash boot_b out/device-backup/boot_b.img
fastboot reboot
```

两个文件的 SHA256 已记录在
[out/device-backup/SHA256SUMS](../../dash/out/device-backup/SHA256SUMS)。恢复不涉及
`lk` 或用户数据。官方 init_boot 可从 OS4 OTA 的 `payload.bin` 提取
（`init_boot`，sha256 `3d2062ae…`）；还原前的 KernelSU patched 副本只作历史
回滚，不要用于恢复原厂 init_boot。

### 7. 启动失败与自动 fastboot（2026-10-30）

**结论：内核源码无法可靠地把“启动失败/内核崩溃”变成自动进入 fastboot。**

- 是否进入 fastboot 由 preloader/LK bootloader 决定：按键、`misc` 分区的
  BCB，以及 bootloader 自己的启动模式逻辑。内核此时已经被加载或尚未成功加载。
- 本机 `misc` 的 BCB 中可见 `bootonce-bootloader`，说明 LK 支持
  “下一次复位进入 bootloader”的一次性命令；但它是**无条件**的，写入后下一次
  复位直接进 fastboot，不会先尝试启动内核再在失败时切换。
- 理论上可以加一个 **late panic notifier**：内核 panic 时把
  `bootonce-bootloader` 写进 `misc`，再复位。它只能覆盖“内核已起来、块设备
  可写”的 panic；早期启动崩溃、死机/看门狗复位、卡死都不会执行，panic 上下文
  写块设备还有死锁风险。因此没有把它作为默认功能合入。
- 不要把 `boot_para`/`misc` 的启动模式当成通用开关；错误值可能导致 bootloop
  或需要按键恢复，且不同 LK 版本格式不同。

实测中 `CONFIG_MPTCP=y` 的启动失败就是看门狗复位：屏幕花屏后重启，没有
pstore/console 日志，内核没有机会执行任何“写 BCB”逻辑。安全网仍然是：

1. 保留完整 `boot_b` 备份（例如
   `/home/nuofang/t5m/backup/boot_b_6.6.143-3_20261030.img`，sha256
   `5d4e1ab1…`）；
2. 测试新内核前确认 `adb reboot bootloader` / 按键组合可用；
3. 失败后 `fastboot flash boot_b <backup>`，不要写 `lk`/`super`/用户数据；
4. 需要临时进入 bootloader 时，按键 **音量下 + 电源**，或从系统
   `adb reboot bootloader`。

### 8. AnyKernel3 安装器：无 ramdisk 时必须走 kernel-only（2026-11-22）

dash 的 `boot` 是 header v4、`ramdisk_size=0` 的 kernel-only 镜像（generic
ramdisk 在 `init_boot`，KSU 内置在内核里）。标准 AnyKernel3 的
`dump_boot()` 会无条件调用 `unpack_ramdisk()`，没有 ramdisk 时直接
`abort "No ramdisk found to unpack"`，不会执行 `write_boot`，因此不会写分区。

`dash/ak3/anykernel.sh` 必须先 `split_boot`，再按
`$SPLITIMG/ramdisk.cpio` 是否存在分支：

- 存在：`unpack_ramdisk` + `write_boot`（标准 AnyKernel3 流程）；
- 不存在：`flash_boot` 只替换 kernel。magiskboot 会把新 `Image` 重新压成
  原镜像的 `lz4_legacy`，保留原厂 vbmeta 字节，并把 footer 的
  `original_image_size` 迁到新位置。

2026-11-22 只读验证（未写分区）：在设备上对原厂 boot + 自编 `Image` 执行同一
repack，输出 64MiB，`KERNEL_SZ=17,905,953` 且与 `Image.lz4` 字节一致；
vbmeta 与生产 boot 相同（sha256 `67fc0027…`）；footer
`original_image_size == vbmeta_offset`，与 `repack-boot.py` 产物布局一致。

---

<a id="src-04"></a>
## 4. 测试报告：静态检查、真机证据与 AVB 复盘

> 来源：[`docs/kernel/TEST_REPORT.md`](TEST_REPORT.md) · 297587 字节 · SHA256 `f325674a0d3c32d0ccf9352ba8e9307aa4eb50dea3c69e81f9f2053f5cc2f09c`
> 类别：当前交付 · 状态：当前交付（优先相信）

> 本文件是**证据日志**：按日期追加实测、构建和失败复盘，不维护“当前状态”。
> 当前版本、哈希和结论见 [STATUS.md](../STATUS.md)；缺口见
> [OPEN_ISSUES.md](OPEN_ISSUES.md)。

测试日期：2026-10-29 起；2026-10-30 更新到 6.6.143 #8。当前结论分为：

- **6.6.143 #8（2026-10-30 晚）**：boot_b `0dc871a5…`，KCFI 13/13，
  638 stock 模块 `hard_missing=0`，586 个模块加载；mihomo TUN+GSO/
  auto-route/auto-redirect 与 tcp-brutal 实机通过，MPTCP 因启动失败关闭；
  详见 §18。
- **已执行并通过**：clean 补丁应用、完整编译、静态符号检查、KCFI 原型检查、
  64MB AVB 保留式 boot 封装；自编内核实机启动成功（`6.6.118-4k`），KernelSU
  built-in、SUSFS、584 个 stock 模块、node_cache/os_cpu_qi/QoS 模块加载。
- **已定位并解决**：早期 bootloop 是 boot 封装丢失原厂 AVB footer/vbmeta，
  不是内核构建错误。最终镜像保留 OEM vbmeta/footer，仅替换 kernel。
- **已补采（2026-10-29 晚）**：node_cache/QoS/F2FS/EROFS sysfs 数值、SUSFS
  版本/特性、F2FS 写入回读校验、EROFS 冷缓存读取计数、584 个 stock 非 LKM 模块
  的逐名对比均已取得。
- **已补齐（2026-10-30）**：F2FS 增强 iostat 已改为 stock 单开关语义；新增
  `f2fs_fault_report` tracepoint，`fault_report.ko` 的 `/proc/fault_report`
  恢复；F2FS lock/priority tracepoint + 4 个 lock sysfs；VIP hook + 保守
  fallback；所有 `gc_lock` 调用点接入 lock trace wrapper；构建 #29 已刷入
  `boot_b` 并启动。
- **已补齐（2026-10-30 晚）**：stock core tracepoint 1860/1860 对齐；
  2 个 LZ4 事件和 51 个 stock-only hook（7 个 export-only 已在 0008/0009
  补调用点）；GKI dynamic task_struct；EROFS iostat 改为每 CPU 统计；
  F2FS task-context 异步 fault report；lazy-resched restore hooks；
  `/proc/iostat_enhance` 经复核是误记并已纠正。
- **完整核对**：见 [STOCK_PARITY_AUDIT.md](STOCK_PARITY_AUDIT.md)。
- **未完成**：fsck/power-loss、长时压力与 suspend/resume、SUSFS 隐藏全项、
  性能/功耗 A/B；hybrid UFS、EROFS 多桶布局、SCSI fastdiscard、
  UFS 官方 37 文件源见 §11/§13、UFS_HYBRID_EVIDENCE 与 OPEN_ISSUES。

### 1. 环境与输入

| 项 | 值 |
|---|---|
| 设备 | `dash` / 2602BRT18C / REDMI Turbo 5 Max |
| stock 内核 | `6.6.118-android15-8-gb9cc6ec16bc8-abogki536571621-4k` |
| 活动槽位 | `_b` |
| AOSP 标签 | `android15-6.6-2026-01_r1` |
| AOSP commit | `f9c84f40b6ba6152b6f51daba0193c9564af4172` |
| 编译器 | AOSP clang r510928（clang 18.0.0） |
| BakaSU | `d5e9e025b8b49155f8014684d64c91742b465f65` |
| SUSFS | `0606e19afae93ffc88e53883dbf3cfced62a7b59` |
| 基线配置 | [stock.config](../../dash/configs/stock.config) |

### 2. 补丁应用

从 clean tag 执行：

```bash
bash scripts/apply-patches.sh
```

结果：16 个补丁全部按 `patches/series` 顺序 `git apply --index` 成功，无 reject、
无 offset 失败。应用后源码 HEAD 仍为 `f9c84f40b6ba6152b6f51daba0193c9564af4172`，
变更均为工作树/索引补丁。

### 3. 构建

```bash
bash scripts/configure.sh
bash scripts/build.sh
```

结果：

- 退出码 0。
- `build.log` 中 `error:` 0，`warning:` 0。
- 使用 stock 配置，未回退到 `gki_defconfig`。
- `Image` 内版本字符串：`Linux version 6.6.118-4k (dash@mikernel)`。
- `CONFIG_LOCALVERSION_AUTO` 未设置，构建脚本抑制 git dirty 后缀。

关键配置：

```text
CONFIG_CFI_CLANG=y
CONFIG_SHADOW_CALL_STACK=y
CONFIG_MODVERSIONS=y
CONFIG_MODULE_SIG_PROTECT=y
CONFIG_TRIM_UNUSED_KSYMS=y
CONFIG_UNUSED_KSYMS_WHITELIST="<dash>/configs/abi_symbollist.raw"
CONFIG_KSU=y
CONFIG_KSU_SUSFS=y
CONFIG_VENDOR_KO_COMPAT=y
CONFIG_MEMFD_ASHMEM_SHIM=y
CONFIG_XIAOMI_ENHANCED_IOSTAT=y
CONFIG_XIAOMI_EROFS_IOSTAT=y
CONFIG_F2FS_VIP_FILE=y
CONFIG_F2FS_FS_HYBRID_UFS=y
CONFIG_BLOCK_HYBRID_UFS=y
```

ABI 白名单使用包内 stock 导出表生成，共 14,845 个名称。构建后
`vmlinux.symvers` 导出 8,996 个符号。保留 `TRIM_UNUSED_KSYMS=y`，没有为了省事
关闭该安全/体积选项。

### 4. 厂商模块静态兼容

脚本：

```bash
python3 scripts/check-vendor-modules.py \
  --symvers out/dash/vmlinux.symvers \
  --manifest ../handoff/dash-gap-handoff/device/module_manifest.tsv \
  --modules ../handoff/dash-gap-handoff/modules
```

结果：

```text
modules=638 kernel_exports=8996 hard_missing=0 weak_missing=0
```

方法：把 638 个 stock `.ko` 当成一个链接集合，先收集所有模块定义符号，再对
`vmlinux.symvers` 的导出集合解析。未解析 hard/weak 均为 0。该检查不等价于
运行时加载，不能证明 CFI 探针、签名、CRC 和硬件 probe。

补丁前同一检查恰好是 13 个 hard missing，全部为 `node_cache`/`os_cpu_qi`
使用的 `android_vh_*` tracepoint；加入 hooks 后归零，说明补丁命中目标而非掩盖
其它缺口。`leds-mtk-disp.ko` 的已知 weak 引用在本集合中可解析，检查报告 0。

### 5. KCFI 原型

```bash
python3 scripts/verify-os4-kcfi.py out/dash/vmlinux out/dash/.config
```

13/13 通过：

```text
remove_mapping / _failed             0xad16e271
filemap_get_folio_end                0xaf94231e
put_super                            0xcf650130
fuse_request_end_ext / _fetch        0x6d1df6d6
mmap_lock_init / _free               0xb294fbeb
percpu_rwsem_init                    0xdabec163
rcu_boost_start / _end               0x922a38d6
sync_rcu_wait_start / _end           0x389e96a6
```

这是对构建出的 `__traceiter_*` 机器码立即数与 stock 模块预期值逐项比较。完整 hooks
镜像也已实机启动并加载 os_cpu_qi/node_cache，启动日志无 KCFI `brk`；仍未做长时
压力/边界场景触发验证。

### 6. boot 镜像

```bash
bash scripts/make-boot.sh
```

生成规则（最终版本）：以 stock 64MB `boot_b.img` 为底包，保留 header v4、
cmdline、原厂 vbmeta 和 AVB footer，只替换 kernel，并写入完整 boot 分区大小。
具体实现见 `scripts/repack-boot.py` 和
[BOOT_PACKAGING.md](BOOT_PACKAGING.md)。本次没有写入 `init_boot_b`、
`vendor_boot_b`、`dtbo_b`、`vbmeta_b`；`init_boot_b` 本身是设备原有的
KernelSU patched 镜像，与交接包的 41B 差异见 §9.1。

检查结果：

```text
output size: 67108864
boot magic: ANDROID!
kernel_size: 17348138
ramdisk size: 0
boot image header version: 4
AVB footer: original_image_size=17354752 vbmeta=17354752+2432
boot SHA256: a28344f9296fb9796b2c8dc231812c59aa76770d069158897d1305dc55ab7cac
```

- boot 内 kernel 与 `out/artifacts/Image.lz4` 字节一致（`cmp` 通过）。
- boot 内 ramdisk 为 0 字节，符合 stock `boot_b`。
- 原厂 AVB footer/vbmeta 逐字节保留；本次 kernel 超过原厂
  `original_image_size`（17,338,368B），vbmeta 被搬到 `0x108d000`，footer 的
  original_image_size 更新为 17,354,752B，vbmeta/OEM 签名未改。这不是“重新签名”，也不是 AVB 合法哈希，
  而是该设备隐藏解锁状态接受的结构。关闭/修改 vbmeta flags 已实测会被拒绝。
- 该精确镜像已刷入 `boot_b` 并成功启动；当前运行分区的 SHA256 与产物一致。

> 注意：`out/artifacts/boot.img` 是已验证的 hooks + Xiaomi 功能版本。
> `out/baseline-6.6.118/boot.img` 是内容不含 hooks/新功能的旧测试镜像，使用旧的
> mkbootimg 封装，**不可启动**，仅保留作内核对照。


### 7. 产物校验和

最终由 `scripts/finalize.sh` 生成 `SHA256SUMS`：

```text
193235f7b85454433ea68c29ceaac697551b32e7aef7b727ee042d1367f8e386  Image
f60bca7052e6d519974b00c50447a6f8ba1615886fc9386cac1c5229d7103826  Image.lz4
a28344f9296fb9796b2c8dc231812c59aa76770d069158897d1305dc55ab7cac  boot.img
ee75ae6c2369621a68b8c21ef7fda8bfa6ad1737df733a3006ffcb27f5ecbce1  config
0a3b685454da3e238dd39a60d7f96a532fc9a95b63e91cf0fae110bae228bc10  System.map
```

产物位于 [out/artifacts](../../dash/out/artifacts)。校验和以目录内 `SHA256SUMS` 为准。

最终复验（2026-10-30 01:54，构建 #29）：补丁 0005 已包含 F2FS 单开关、
`f2fs_fault_report` 和全部 `gc_lock` trace 调用点；补丁 0007 已包含
51 个 stock-only hook、LZ4 事件和 dynamic task_struct。`scripts/finalize.sh`
通过 KCFI 13/13、638 模块 `hard_missing=0 weak_missing=0`，生成的
`boot.img` SHA256 为 `a28344f9...7cac`，已刷入设备 `boot_b` 并启动，
回读分区哈希与产物一致。

### 8. 真机运行验证

最终镜像启动后的实测（全部只读采集；F2FS 写入仅使用
`/data/local/tmp` 临时文件并删除）：

#### 8.1 内核、root 与模块

- `/proc/version`：`6.6.118-4k`（自编，dash@mikernel，clang r510928，构建 #29），
  活动槽位 `_b`；当前 `boot_b` SHA256 与 `out/artifacts/boot.img` 一致：
  `a28344f9296fb9796b2c8dc231812c59aa76770d069158897d1305dc55ab7cac`。
- KernelSU built-in：`su -v` = `4.2.0-rc3-81-gd5e9e025:KernelSU`，
  `ksud -V` = `4.2.0-rc3-81-gd5e9e025 (uapi: 6)`，`su -c id` 返回
  uid 0 / context `u:r:ksu:s0`；ReSukiSU manager 包
  `com.resukisu.resukisu` v4.2.0-rc3 已安装。
- SUSFS：`ksu_susfs show version` = `v2.3.0`；variant = `GKI`；
  `show enabled_features` 返回 SUS_PATH、SUS_MOUNT、SUS_KSTAT、SPOOF_UNAME、
  ENABLE_LOG、HIDE_KSU_SUSFS_SYMBOLS、SPOOF_CMDLINE_OR_BOOTCONFIG、
  OPEN_REDIRECT、SUS_MAP，共 9 项。
- 旧 `kernelsu` LKM 冲突：`/proc/modules` 中没有 `kernelsu`；启动日志有
  `ksuinit::init[1]: KernelSU may be already loaded in kernel, skip!`，
  说明 init_boot 的 KSU wrapper 检测到内建驱动后跳过 `kernelsu.ko`。
- `/proc/modules`：585 个。与 stock `lsmod` 的 585 个名字逐名比较，唯一差异是
  stock 的 `kernelsu` 被内建驱动替代，我方额外加载 `mkp`；其余 584 个 stock
  模块全部加载。
- 关键链：`node_cache`（refcnt 0，依赖 zsmalloc）、`os_cpu_qi`（refcnt 4，
  holders：`cpq`、`mi_reclaim`、`task_turbo`、`os_cpu_qs`）、`os_cpu_qs`、
  `vip_sched`、`task_turbo`、`zsmalloc` 均为 Live。
- 启动 dmesg：`node_cache module insmod success`、
  `node_cache module init success with f2fs path=/data`、
  `task_turbo_v_init ... task turbo hook done`。
- dmesg 错误扫描：`Unknown symbol` / `disagrees about version` /
  `invalid module format` / `vermagic` / `KCFI` / `CFI failure` /
  `brk #` / `Kernel BUG` / `Oops` / `Kernel panic` 均 0 条。
  日志中的 `Call trace` 来自 stock MTK `cmdq`、`cam_fs`、`btmtk` 的既有
  warning，不是本内核新增 panic。

#### 8.2 node_cache 与 QoS 数值

`node_cache` sysfs（`/sys/kernel/node_cache`，root 读取成功）：

```text
max_bytes=41943040  comp_enable=1  comp_ratio=50
reclaim_policy=0    avail_low_wmark_mb=500  shrink_wmark=75
stat:
  init 1 / live_instances 1 / total_ram_mb 15205 / lowmem_mode 0
  cur_cnt 5576 / cur_bytes 1803266 / swapin_cnt 185
  invalid_cnt 0 / shrink_cnt 0 / trace_enable 0
```

数值随启动时间变化；`cur_cnt`/`swapin_cnt` 非零说明压缩缓存层实际工作。
QoS sysfs 与 stock 行为一致：

```text
/sys/kernel/qos_inherit/inherit_enable = QI_ENABLE: 1
/sys/kernel/qos_sched/sched_enable     = QS_ENABLE: 1
/sys/kernel/qos_sched/rt_prio          = ui 98 / render 98
```

#### 8.3 F2FS / EROFS 与数据校验

- `/data` 实际以 F2FS 读写挂载（`dm-67`，478G，options 含 `atgc`、
  `age_extent_cache`、`inlinecrypt`、`checkpoint_merge` 等 stock 选项）。
- F2FS sysfs 属性可读：`en_iostat_enable=0`、`iostat_config` 默认
  `enabled=0 window_period_s=5 latency_threshold_ms=100`、
  `vip_file_enable=1`、`hybrid=0`、`hybrid_free_ratio=10`，window/daily
  输出格式正常。
- F2FS 增强 iostat 单开关已修复并实测（2026-10-30）：保持
  `iostat_enable=0`、只写 `en_iostat_enable=1`，写入 4MiB 后
  `iostat_window_latency` 记录 read=726、write_sync=169、write_async=240、
  meta=91；stock `io_lat` 仍只在 `iostat_enable=1` 时更新。剩余差异是 5 类
  聚合 vs stock 20 槽/per-CPU 布局，不是开关语义。
- F2FS fault report：`f2fs_fault_report` tracepoint 已加入并出现在
  `/sys/kernel/tracing/events/f2fs/`；`fault_report.ko` 启动日志不再报
  `tracepoint f2fs_fault_report not found`，`/proc/fault_report` 内容为 1。
  未做 F2FS 故障注入，实际错误路径未主动触发。
- F2FS 数据完整性：写入 16MiB 随机数据并 `conv=fsync`，`sync` 后
  `drop_caches`，回读 SHA256 完全一致（`985b6bd3...`），随后删除临时文件。
  未做 fsck 或断电测试。
- EROFS 实际挂载 `/`、`/vendor`、`/odm`、`/product`、`/vendor_dlkm` 等；
  sysfs `iostat_enable/iostat_config/iostat_window_period_s/
  iostat_latency_threshold_ms/iostat_window_latency/iostat_daily_latency`
  均存在且可读写。
- EROFS 冷缓存读取（drop_caches 后读 `/odm` 6MB 文件）产生
  `window count=4 bytes=16384`；2026-10-30 改为每 CPU 统计，sysfs 汇总，
  `iostat_config` 输出 `percpu=1`；stock 的 10/5 多桶布局仍未复刻。
- SELinux 始终保持 Enforcing；本次 root sysfs 读取成功，没有关闭 SELinux，
  没有修改文件上下文。性能/功耗和长时稳定性仍见 OPEN_ISSUES。


### 9. 实机启动与 AVB 踩坑总结

所有写入前均先拉取原分区，未触碰 `lk`、`boot_a` 或用户数据。完整分析见
[BOOT_PACKAGING.md](BOOT_PACKAGING.md)。

| 项 | 结果 |
|---|---|
| `fastboot boot` | bootloader 返回 `unknown command`，不支持 RAM 临时启动 |
| boot_a / boot_b / vbmeta_b 备份 | 64MB / 64MB / 8MB，SHA256 与交接包一致 |
| 首次写入：mkbootimg 紧凑自编 boot | 花屏 bootloop，完整 stock boot 恢复成功 |
| 对照：stock kernel + 64MB 零 padding、去 AVB 尾部 | 仍 bootloop，恢复成功 |
| 对照：stock boot + 修改 flags 的 vbmeta | bootloop；flags 改写破坏 OEM vbmeta 签名，恢复成功 |
| **最终：stock header/vbmeta/footer + 自编 kernel** | **成功开机并稳定运行** |
| 当前 boot_b | 与 `out/artifacts/boot.img` SHA256 完全一致 |

定位过程给出的硬结论：

1. boot header、4K page、LZ4 格式、内核 ARM64 header 都正确；不是内核入口格式
   问题。
2. 638 个 stock 模块的 `__versions` 共 36,947 条：其中 31,705 条对应本内核
   vmlinux 导出，逐项 CRC 0 差异；其余 5,242 条是模块间符号，由 stock 模块
   自身解析。`CONFIG_VENDOR_KO_COMPAT` 本身跳过 CRC 检查，所以这不是运行时
   CRC 验证；它说明的是静态符号/CRC 面没有明显漂移。
3. 失败镜像都丢失/破坏了原厂 AVB 元数据：mkbootimg 镜像没有转储尾部；零 padding
   镜像删除了 vbmeta/footer；改 flags 镜像破坏签名。
4. 保留原厂 vbmeta 字节和 AVB footer、只替换 kernel 后立即启动成功。说明本机
   隐藏解锁接受“OEM 签名元数据 + kernel hash 不匹配”的组合，但拒绝没有元数据或
   签名损坏的镜像。
5. LunarKernel zip 只包含裸 `Image`，由 AnyKernel/magiskboot 基于当前 stock boot
   重封并整分区写回，因此保留了同样的 OEM AVB 元数据。它能开机不是因为它有额外
   签名权限，也不是我们的内核有问题。

最终修正：`scripts/make-boot.sh` 改为调用 `scripts/repack-boot.py`，永远从 stock
64MB boot 继承 header、vbmeta 和 footer。不要再使用旧 mkbootimg 产物启动。

#### 9.1 当前分区状态与 init_boot 差异

> 2026-10-30 晚更新：`init_boot_a/b` 已还原为 OS4.0.3.0 官方镜像
> （sha256 `3d2062ae…`）。下表是还原前 00:11 的历史快照，保留作对照。

2026-10-30 00:11 只读 `sha256sum` 实测：

| 分区 | 当前 SHA256 | 判断 |
|---|---|---|
| `boot_a` | `26a826db...311be6` | stock 备份（`out/device-backup/boot_a.img`） |
| `boot_b` | `a28344f9...7cac` | 本次成功镜像（#29），与 `out/artifacts/boot.img` 一致 |
| `vendor_boot_b` | `4e3c1bb4...8cffcf2` | 与交接包一致 |
| `dtbo_b` | `b0b093d7...38d5e5` | 与交接包一致 |
| `vbmeta_b` | `2c14b03d...e91e35` | 与交接包一致 |
| `init_boot_b` | `5bfcf159...086dee` | **与交接包 `22d86fe7...1ba9110` 不一致** |

`init_boot_b` 差异已解包核对：两者都是设备原有的 KernelSU patched init_boot，
都含 init wrapper、`kernelsu.ko`、`ksu_config=bundled=1`；当前镜像仅比交接包
少一个 41 字节的 `stock_image.sha1`（内容为 stock boot 的 SHA1）。本次会话只写
`boot_b`，没有执行 `init_boot` 写入；差异来自交接前的设备 root 工具状态或交接包
与设备现态不同步。当前 init_boot 副本已保存为
`out/device-backup/init_boot_b.current-kSU.img`。**不要把 init_boot 当 stock 原厂
镜像**；恢复仍使用 `out/device-backup/` 的 boot/vbmeta。

### 10. dash-droidspaces 上游检查（2026-10-29）

参考仓库 `lakitu12/kernel_dash_droidspaces` 在 2026-10-29 有更新；本节记录与本
交接有关的部分，不改变已交付镜像。

- `origin/main` 最新为 `6039943a9c1577044586fb90a132ca675eb88458`（2026-10-29
  19:53 +0800），`pushed_at=2026-10-29T14:44:52Z`。
- 关键 main 提交：`5448a6f` 13 个 hook 的真实调用点 + KCFI 原型；
  `885b1b2` 只在 CREATE_TRACE_POINTS pass 定义 `TRACE_INCLUDE_PATH`；
  `7fe006c` 用 kcrctab 钉 `mmap_lock_init/free` CRC；
  `41f923c` 改为在 declaration-only TU 导出这两个 hook（根因修复）；
  `6039943` 对应自检。另有 `OS4_HOOKS=off`、`NO_LZ4_EXPORT`、分组
  `HOOK_CALL_SITES` 等 CI 调试开关。
- 本仓库同步状态：`vendor-hooks/0001,0002,0004,0005,0007-0010` 与上游逐字节相同；
  `0006` 仅因本树 SUSFS 在 `fs/super.c` 插入了 include，调整了上下文位置。
  本镜像的两个 `__tracepoint_*` CRC 实测为 `0x615d194b` / `0xa301bcc9`，
  `os_cpu_qi` Live，无需 `patch-kcrctab.py` 后处理。
- 上游 README 仍写“full call site 会 bootloop”；本仓库的完整 13-hook + 全调用点
  镜像已实机稳定启动。上游后续又记录“没有任何 call site 也 bootloop”，说明其
  bootloop 更可能来自该仓库的 KSU/SUSFS 组合，而不是 hook 调用点；与本仓库
  BakaSU d5e9e025 + SUSFS 2.3.0 的结果不矛盾。
- 上游 `trusty-rescue`、`pid-max-clamp`、KSU/SUSFS pin 更新、DroidSpaces 容器
  配置（SYSVIPC/POSIX_MQUEUE/PID_NS/USER_NS/DEVTMPFS/IP_SET 等）不在本交接
  范围；本内核的 stock config 没有打开这些容器项。若要跑 DroidSpaces，需要另建
  变体并单独实机验证，不能把这个 stock 兼容内核直接当容器内核。
- 新出现的 `exp/ksu-*` 分支（bootwatchdog、diag-flash、diag-recorder、禁用
  SUS_MOUNT/SUS_PATH/nosusfs）是该仓库排查自身 KSU early hang 的诊断分支，未合入
  main。最新检查到 `exp/ksu-diag-recorder` `6b48e83`（2026-10-29 23:40 +0800）
  仍在记录“约 1.5s 崩溃”的黑盒日志；与本交付的 BakaSU 组合无关。

### 11. Stock parity 修复（2026-10-30）

#### 11.1 已补齐

- **F2FS iostat 单开关**：`__update_iostat_latency()` 现在分别判断 stock
  `iostat_enable` 与 Xiaomi `en_iostat_enable`；保持 `iostat_enable=0`、只开
  `en_iostat_enable=1` 时，4MiB 写入实测 read=726、write_sync=169、
  write_async=240、meta=91；stock `io_lat` 仍只在 `iostat_enable=1` 时更新。
- **F2FS fault report**：新增 `f2fs_fault_report` tracepoint，原型与 stock BTF
  一致；只在同步 `f2fs_handle_error()` 触发，避免回调在原子上下文
  `stack_trace_save()`/`queue_work()`。`fault_report.ko` 启动日志不再报
  `tracepoint f2fs_fault_report not found`，`/proc/fault_report` 已出现。
- 补丁 `0005-xiaomi-f2fs-features.patch` 已重新生成；`finalize.sh` 通过
  KCFI 13/13、638 模块 `hard_missing=0 weak_missing=0`。

#### 11.2 本次实机验证

- 构建 #29，`boot_b` SHA256：
  `a28344f9296fb9796b2c8dc231812c59aa76770d069158897d1305dc55ab7cac`。
- 585 个模块（586 包括 `lsmod` 表头）；`fault_report`、`node_cache`、
  `os_cpu_qi`、`vip_sched` 等加载正常；dmesg 无 KCFI/未知符号/panic。
- `persist.sys.stability.fault_report=true` 仍在；`/proc/fault_report` 内容为
  1。`/dev/sys/fs/by-name/userdata/fault_report_enable` 这个 F2FS sysfs 节点仍
  不存在，stock init 对它的写入仍失败；`/proc/fault_report` 的功能已恢复。
- F2FS 数据写入测试只使用 `/data/local/tmp` 临时文件并已删除；未做 fsck、
  断电、压力或故障注入。

#### 11.3 仍未补齐

- `hybrid=1` 仍 `-EOPNOTSUPP`；EROFS iostat 已 per-CPU，但仍是单 aggregate
  bucket，不是 stock 的 10/5 多桶布局。
- SCSI fastdiscard、UFS 官方 37 文件源仍未接入。
- 仍未做长时压力、suspend/resume、fsck/power-loss、性能/功耗 A/B。

### 12. F2FS lock / priority / VIP 实机验证（2026-10-30）

构建 #29 的验证结果：

- `max_lock_elapsed_time=500`、`adjust_lock_priority=0`、
  `lock_duration_priority=120`、`critical_task_priority=120` 默认值正确。
- 将 `adjust_lock_priority` 设为 cp_rwsem 位、`lock_duration_priority=110` 后，
  `f2fs_priority_uplift/restore` 成对出现，例如
  `comm=f2fs_ckpt-254:6 lock_name=cp_rwsem orig_prio=120 new_prio=110`；
  操作结束后恢复 `adjust_lock_priority=0`、`lock_duration_priority=120`。
- `max_lock_elapsed_time=0` 时 `f2fs_lock_elapsed_time` 记录 cp_rwsem/
  node_change 的实际等待时间（如 `total=60 running=0 runnable=60`），验证后
  恢复为 500ms。
- `gc_lock` 全部调用点接入 trace wrapper 后，用 `F2FS_IOC_GARBAGE_COLLECT`
  在 nice 10 的进程里触发 foreground GC（`adjust_lock_priority` 只开 GC 位、
  `max_lock_elapsed_time=0`）。tracefs 记录
  `f2fs_priority_uplift: lock_name=gc_lock lock_type=wlock orig_prio=130
  new_prio=120`、配对的 `f2fs_priority_restore`，以及
  `f2fs_lock_elapsed_time: lock_name=gc_lock lock_type=wlock total=3`。
  测试后恢复 `adjust_lock_priority=0`、`max_lock_elapsed_time=500`，并删除
  临时 ioctl 程序。
- VIP：`vip_file_enable=1`、`vip_inode_count` 初始非零；negative-nice 进程写
  打开使计数增加，普通 nice 写打开不增加，删除文件后计数减少；关闭
  `vip_file_enable` 清零，重新打开后只在新 high-priority 写打开时增加。
- 测试只使用 `/data/local/tmp` 临时文件并已删除；tracefs 事件和
  `adjust_lock_priority` 已恢复；未做长时压力或 suspend/resume。


### 13. stock core tracepoint / dynamic task_struct（2026-10-30，构建 #29）

- 从 clean AOSP 重新应用 `0000`–`0007` 和 vendor-hooks 系列，构建 #29：
  0 error / 0 warning；KCFI 13/13，638 个 stock 模块
  `hard_missing=0 weak_missing=0`。
- 以 stock `stock.kallsyms` 中非模块行（无 `[module]` 后缀）的
  `__traceiter_*` 为集合，当前 `System.map` 与 stock 均为 **1860** 个，
  missing=0、extra=0。
- `0007-stock-parity-hooks.patch` 回移 51 个 hook：其中 44 个带调用点
  （block/MM/CMA/folio/swap/readahead、scheduler/dtrace、fuse、madvise 等）；
  剩余 7 个在 0007 中保持上游的声明/导出状态，随后由
  `0008-mmc-dma-hook-callsites.patch` 和 `0009-lazy-resched-hooks.patch`
  补上 MMC attach/reset/cd、sdhci、dma-heap 和
  `restore_curr_resched` 调用点。
- `lz4_decompress_start/end` 按 stock BTF 的字段
  （`inputsize/outputsize/ret/bypass`，均为 int）在 EROFS LZ4 解压路径实现。
  实机 drop_caches 后读取 `/product/app/AiasstVision/AiasstVision.apk`，
  tracefs 记录到成对的 start/end，例如
  `inputsize=4096 outputsize=4675 ret=4675 bypass=0`。
- F2FS fault report：同步 `f2fs_handle_error()` 和 task context 的
  `f2fs_handle_error_async()` 都触发；原子 end_io 由 `in_task()` 过滤。
- UFS 官方源码编译探针：`ufs-mediatek.c` 可在 6.6.118 头文件下编译，
  modpost 缺 sibling/vendor 符号（`ufs_mtk_init_sysfs`、`ufs_mb_init` 等），
  证明它是 device_modules 模块形态，不能单文件替换。
- GKI dynamic task_struct：新增
  `CONFIG_GKI_DYNAMIC_TASK_STRUCT_SIZE=y`、
  `CONFIG_GKI_TASK_STRUCT_VENDOR_SIZE_MAX=1024`、
  `arch_task_struct_size`、`vendor_data_pad`（GPL 导出）和
  `android_arch_task_struct_size=` early param。未传参数时
  `task_struct` BTF 仍为 4800B/217 成员，与 stock 一致；`/proc/kallsyms`
  可见 `arch_task_struct_size` 和 `vendor_data_pad`。
- `/proc/iostat_enhance` 经 stock `io_monitor.ko` 复核并不存在；实际节点是
  `/proc/io_monitor/iostat/iostat_enabled`，本机构建中 `io_monitor` 已加载且
  节点可读。该项从缺口清单移除。
- EROFS iostat 改为每 CPU 统计（`alloc_percpu`，显示时汇总），
  `iostat_config` 输出 `percpu=1`。实机 drop_caches 后读取
  `/product/app/AiasstVision/AiasstVision.apk`，window/daily 均记录到
  `count>=1 bytes>=4096`。与 stock 的剩余差异是多槽/多阈值布局。

### 14. zram ExtM 内存扩展与 lz4kd（2026-10-30，实机 #4）

- 故障：为 lz4kd 曾 rmmod vendor zram 并 insmod 自编 zram.ko；自编模块只有
  AOSP writeback，没有小米 ExtM 的 `backing_dev`/`xswapd`/zgroup/mctrl/
  smart_cache，导致内存扩展失效。
- 恢复：回到 vendor_boot 自带的 ExtM 版 zram.ko，重新执行
  `/system_ext/xbin/system_perf_init`；`backing_dev=/dev/block/dm-71`，
  `xswapd0` 正常运行。
- lz4kd 不需要替换 zram：本内核把 lz4kd 注册为 crypto `compression`
  （`lz4kd-generic`），stock zram 的 zcomp 走 crypto API，直接
  `echo lz4kd > /sys/block/zram0/comp_algorithm` 成功；重启后
  `comp_algorithm` 为 `[lz4kd]`，`/proc/crypto` refcnt=9。
- 重启后完整链路：11.6s ExtM 绑定 dm-71、16 GiB swap（priority -2）；
  35.9s Scene 重置 zram、36.1s 恢复 dm-71、priority 0；xswapd0 存活。
- 回写验证：`echo all > idle; echo idle > writeback` →
  `ExtM: Flush finished. Mode 2, flush 497 pages`，`bd_stat=497 0 497 ...`，
  无 lz4kd 压缩/解压错误。
- 细节和恢复命令：[ZRAM_EXTM.md](ZRAM_EXTM.md)。

### 15. AOSP 6.6.143 + ThinLTO + pid_max clamp（2026-10-30，实机 #3）

- 源码：AOSP `android15-6.6-2026-10_r2`，commit `bf768be0`，SUBLEVEL=143；
  已确认这是当前 `android15-6.6` 最新 tag（r2）。
- 工具链：clang r614150 / LLD 23.0.1（当前 main-kernel 最新预编译），
  `HOSTCC=clang`、`LD=ld.lld`，构建 0 error / 0 warning。`versions.env`
  的 `CLANG_PREBUILT_BRANCH` 已修正为 `main-kernel`。
- ThinLTO：`CONFIG_LTO_CLANG_THIN=y`；`kernel/pid.o` 为 LLVM IR bitcode，
  `.pid.o.cmd` 含 `-flto=thin`；Image 38,316,544 B。AutoFDO 未启用
  （`# CONFIG_AUTOFDO_CLANG is not set`，缺少 profile，按约定跳过）。
  本次是在已有中间产物上完成 ThinLTO 链接/BTF，未单独记录 clean-build 耗时。
- pid_max clamp：`pid_max=32768`，`echo 100000 > /proc/sys/kernel/pid_max`
  与 `echo 40000` 均失败并保持 32768；dmesg 为
  `pid_max: default: 32768 minimum: 301`。该钳制来自 dash-droidspaces
  pid-max-clamp，用于规避 0x8000 PID 掩码 bug。
- core tracepoint：6.6.143 同步后曾丢失 #29 的 2 个 LZ4 事件，本次已恢复
  `include/trace/events/lz4.h` 和 EROFS 解压调用点。最终 System.map 中
  stock 的 1860 个 `__traceiter_*` 全部存在，另含 46 个 6.6.143 上游新增
  （合计 1906，missing=0）。实机 drop_caches 后读 APK 触发到成对事件：
  `inputsize=4096 outputsize=5613 ret=5613 bypass=0`。
- Zram ExtM：开机约 36 s 后 Scene 选中 `[lz4kd]`，
  `backing_dev=/dev/block/dm-71`，`xswapd0` 存活，swap 16 GiB priority 0；
  `writeback` 实测成功。
- 兼容性：KCFI 13/13；638 个 stock 模块 `hard_missing=0 weak_missing=0`；
  实机加载 586 个模块，`node_cache`/`zram`/`zsmalloc` 正常；KSU root 正常。
- 产物：Image `193908f7…`，Image.lz4 `cffe2e55…`，boot.img
  `5d4e1ab1…`；`boot_b` 已写入并与产物 hash 一致；可用
  `handoff/boot-6.6.143-4/boot.img` 回退到 LTO 前版本。

### 16. 6.6.143 补丁序列重生成（2026-10-30，离线）

- 当前 `patches/series` 改为单个
  `0000-6.6.143-dash-integration.patch`（84 个文件，6138 insertions /
  24 deletions），旧的 6.6.118 拆分系列和 vendor-hooks 移入
  `patches/legacy-6.6.118/` 仅作参考。
- 采用整树 squash 的原因：BakaSU/SUSFS/F2FS/EROFS/vendor-hook 的改动在
  VFS/security/core 文件交错，按旧系列拆分会产生不可独立应用的 hunk。
- 验证：在干净 AOSP `bf768be0` worktree 上执行
  `git apply --index 0000-6.6.143-dash-integration.patch`，再安装
  `patches/susfs/*`；补丁的 84 个文件加 3 个 SUSFS 文件共 87 个文件与当前
  构建工作树 sha256 全部一致，`git apply` 无 warning。
- 未重新从 clean 树跑整树编译；当前 Image 与补丁源码只差 3 个文件的 EOF
  空行清理，不含逻辑差异。`make patches` 现在可以从 bf768 重放，不再回退
  到 6.6.118。

### 17. init_boot 还原为 OS4 官方（2026-10-30，A/B 双槽）

- 还原前实测：`init_boot_a` = `6f8638fc…`（KernelSU patched 20261026），
  `init_boot_b` = `5bfcf159…`（KernelSU patched 20261028）；两者都**不是**
  官方 stock。
- 从 `/home/nuofang/t5m/os4_payload/payload.bin` 提取分区 `init_boot`，
  得到 8,388,608 B，sha256 `3d2062ae64992885cb4cfba19bac2699d1e07d7b7df91a8f0a770a493622b70a`；
  与 `/home/nuofang/t5m/os4_boot/init_boot.img` 一致，带 AVB footer。
- 用 fastboot 将同一官方镜像写入 `init_boot_a` 和 `init_boot_b`；重启后
  两槽 sha256 均为 `3d2062ae…`，`sys.boot_completed=1`，内核仍为
  `6.6.143-4k #3`。
- 还原后回归：内置 KSU root 正常（`uid=0 context=u:r:ksu:s0`）；
  `comp_algorithm` 在 Scene 启动后为 `[lz4kd]`，`backing_dev=/dev/block/dm-71`，
  `xswapd0` 存活；pid_max 仍为 32768 且不可上调。
- 还原前的 patched 镜像已备份为
  `/home/nuofang/t5m/backup/init_boot_a_current_20261030.img` 和
  `init_boot_b_current_20261030.img`，仅作回滚，不是原厂镜像。
- 注意：本次只还原 init_boot；`boot_b` 仍是自编 6.6.143 #3。

### 18. mihomo Alpha / TCP Brutal / IPv6 三模式实机（2026-10-30 晚）

- 内核：`6.6.143-4k #8`，boot_b `0dc871a520c39aa6cf57a177d3a78dd833b79a3bcfa14a5cca01985dacedc06e`；
  config sha256 `9b586a24…`；Image `53aef1a9…`；KCFI 13/13、638 stock
  模块 `hard_missing=0`、实机 586 模块。
- 相对 #3 的内核配置偏离：`NETFILTER_XT_MATCH_ADDRTYPE=y` 和
  `IP6_NF_NAT=y` + `IP6_NF_TARGET_MASQUERADE=y`。`ip6tables -t nat` 已实测
  可用。
  `CONFIG_MPTCP=y`（IPv6+diag）实测启动失败：花屏后看门狗复位，已回退；
  MPTCP 当前关闭。
- mihomo：Alpha `ca8d7c41` 调查，官方 Android arm64 `v1.19.33` 实测。
  TUN `mihomo` MTU 9000、`gso_max_size=65536`、auto-route table 2022、
  nat OUTPUT `mihomo-output` REDIRECT、DNS hijack、进程/包名匹配均生效。
  `inbound-mptcp: false`；`inbound-tfo: true` 配合
  `net.ipv4.tcp_fastopen=3`。
- 连通性：busybox wget 经 TUN HTTP/HTTPS、经 `127.0.0.1:7890` HTTP 代理均
  成功；mihomo 节点健康检查 alive（约 70–82 ms）。
- iptables 规则安装：`addrtype`、`socket`、`TPROXY`、`MARK`、`REDIRECT`、
  `DNAT` 全部 rc=0。
- tcp-brutal v2.0.1 外部模块：`brutal.ko` 签名/vermagic 匹配，`insmod`
  成功；`tcp_available_congestion_control` 含 `brutal`，
  `/proc/net/tcp_brutal/rules` 存在；socket `getsockopt(TCP_CONGESTION)`
  返回 `brutal`。ABI 白名单新增 `tcp_prot`、`tcpv6_prot`、
  `tcp_register_congestion_control`、`tcp_unregister_congestion_control`。
- ExtM/lz4kd 回归：`[lz4kd]`、`backing_dev=/dev/block/dm-71`、16 GiB swap；
  `pid_max=32768`。
- TFO 持久化：标准 `mihomo_alpha` KSU 模块安装后 #8 重启，
  `tcp_fastopen=3`；当前值 3。
- 标准 KSU 模块：`mihomo_alpha` r3，KSU `action=true`，自动启动等待默认路由；
  `tun.enable:false` 实测无 TUN、无 mihomo iptables/ip rule；
  `tun.enable:true` 自动 TUN 正常。action 10 秒无操作退出、音量上停止、
  音量下重启 mihomo（sendevent 注入验证；PID 变化且 TUN 恢复，不重启设备）。
- 三模式：
  - **TUN**：IPv4 204 成功；IPv6 `[2606:4700:4700::1111]:80` 进入
    `PROXY`（目标返回 400，不是链路失败）；`ip -6 rule`/table 2022 完整。
  - **REDIRECT**：IPv4 和 IPv6 TCP 均命中 `REDIRECT` 并进入 `PROXY`；
    nat REDIRECT 的 UDP 会丢失原始目的地址（mihomo 收到
    127.0.0.1:7892 并拒绝 loopback），所以本机 UDP 不可用。
  - **TPROXY**：IPv4 UDP 命中并进入 `PROXY`；TPROXY TCP 在 veth/netns
    测试环境未 accept，且该环境普通 netns→host TCP 本身也不通，结论暂不确定；
    本机 OUTPUT 不能用 TPROXY target。IPv6 TPROXY 未取得可信实测。
- 只有 TUN 覆盖本机 IPv4/IPv6 TCP/UDP/ICMP；“三模式都不漏流量”不成立，
  REDIRECT/TPROXY 有明确协议/转发范围限制。
- 已知非内核问题：mihomo 的 `/data/system/packages.xml` fswatch 报
  `watcher removed`；不影响 TUN/规则/连通性。
- 自动 fastboot：内核无法保证；见
  [BOOT_PACKAGING.md](BOOT_PACKAGING.md) §7。

### 19. mihomo Alpha 子模块、60 应用 pprof 与 PGO（2026-10-30）

- `third_party/mihomo` submodule 固定在 Alpha `ca8d7c4`，工作树无修改。
- 应用遍历脚本：`dash/scripts/mihomo-app-loop.sh`（设备）+
  `dash/scripts/profile-mihomo-apps.sh`（主机）。按 usage 排序，前 80 候选，
  每应用只启动一次；1s 后 `mCurrentFocus` 验证，非前台跳过；每个成功前台
  应用在 5s dwell 内请求 `pprof/profile?seconds=5`，因此没有尾部空闲窗口；
  不 force-stop、不关闭应用窗口。
- 结果：60 成功 / 70 尝试，wall 460s；理论 `60*(5+1)=360s`，余量约 100s。
  60 个片段合并为 `dash/profiles/mihomo-alpha-cpu.pgo`（91 KiB），
  Duration 300.48s，47.25s CPU samples（15.72%），284 节点；主要样本在
  process 解析、rule wrapper、netlink/syscall 和 TUN 连接路径，质量合格。
- PGO：`build-mihomo.sh` 使用上述 profile，`with_gvisor`、PIE、`-trimpath`、
  strip；PGO binary `64,028,968B`，sha256
  `6486910e6427b7ccd9a4e702feaa8d600f788881ed392368fa8f836a04670ace`，
  已替换模块 `bin/mihomo` 并重启；模块 `mihomo_alpha` r4-pgo，
  TUN、TFO、IPv6 回归正常。

### 20. 补丁系列按特性重拆分（2026-11-21，离线）

把 6.6.143 整树 squash `0000-6.6.143-dash-integration.patch`（84 个文件）
重拆为按功能特性分目录的补丁系列（11 个补丁、8 个特性目录），并给维护
流程加了机器校验。**纯仓库重组，不改任何内核代码，无需重新编译验证。**

- 拆分是文件级的：逐 hunk 分析确认每个文件只被一个特性触碰；BakaSU 与
  SUSFS 的 hook 调用点在 VFS/security/core 文件内交错（`fs/namei.c`、
  `block/ioprio.c`、`security/selinux/*` 等），整体归入
  `010-bakasu-susfs`，不做 hunk 级拆分。`fs/erofs/decompressor.c` 的改动
  是 LZ4 trace 事件打点，归 `050-lz4kd-zram/0002`；`mm/filemap.c`、
  `mm/vmscan.c` 相对上游只有 vendor hook 调用点后的空行，归
  `030-vendor-hooks-os4`。
- 新结构：`patches/<NNN-feature>/*.patch` + `patches/series`（每行一个
  特性目录）。归属唯一记录在 `dash/scripts/split-patches.py` 的 `SERIES`
  映射表；`check` 子命令校验 series/映射/补丁内容一致，`write` 从 squash
  再生成，树 diff 出现映射外文件会报错。`scripts/apply-patches.sh` 改为
  按 series 逐目录逐补丁 `git apply --index` 并打印每步进度；
  `scripts/gen-patches.sh`（`make gen-patches`）= src 树 diff → squash →
  拆分 → 校验。
- 验证 1（拆分保真）：`split-patches.py check --squash` 对比原 squash——
  11 个补丁的每个文件 diff 块与 squash 逐字节一致，84 文件全覆盖。
- 验证 2（应用结果）：在干净 `bf768be0` worktree（`git worktree add`）上
  用新 `apply-patches.sh` 完整应用：11 个补丁全部 `git apply --index`
  成功、无 warning；变更文件集（85 个，含 NoMount 的 `fs/Kconfig`）+
  3 个 SUSFS 安装文件与当时构建工作树 sha256 逐一相同；`drivers/kernelsu`
  与 `fs/nomount` 符号链接解析到相同真实目标。
- 验证 3（维护闭环）：`make gen-patches` 从 src 树重新生成，`check`
  （含与新生成 squash 的逐字节比对）通过，产出与现存补丁一致。
- 局限：本次只做离线校验，未重新编译；CI `patch-series` job 的
  `make source patches` 重放是后续每次构建的常设门禁。旧的 6.6.118 系列
  与 6.6.143 squash 从仓库删除，git 历史保留。

### 21. DroidSpaces 内建：云端 FAST 构建 + ABI 逐项核查（2026-11-21，构建级）

**证据分级：构建级（未实机）。** 上游配方来自 Droidspaces-OSS 官方
`Kernel-Configuration.md`（GKI below-6.12 路线）与同设备参考内核
`third_party/dash-droidspaces`（marble 配方已 7 轮 CI + 实机验证）。

- 提交 `dd656e2`：官方 SYSVIPC kABI 补丁的 6.6.143 适配（本树 slot 1-2 已被
  AOSP 占用，故 sysvsem→slot 6、sysvshm→slot 7+8）+ 官方 GKI fragment 全套
  配置；`f3dfc6f` 修 workflow 补 nomount 子模块；`f16afd5` 修 runner zram
  预配置（zram-generator 已激活 zram0 时 comp_algorithm/disksize EBUSY，
  需先 reset）。提交 `522403c` 是补丁拆分 + NoMount 固化。
- 云端构建：[kernel-build run 44873892086](https://github.com/NuoFang6/dash-kernel/actions/runs/44873892086)
  （`fast=true`，LTO_NONE），17 分钟成功；版本串 `6.6.143-4k` 正常；
  build.log 仅 2 条上游 `sorttable.c` 历史 warning，sched.h/kABI 相关 0。
- 配置核查（artifact config）：SYSVIPC/POSIX_MQUEUE/IPC_NS/PID_NS/DEVTMPFS/
  USER_NS/TMPFS_XATTR/TMPFS_POSIX_ACL/MACVLAN/IP_SET/NETFILTER_XT_SET 全部
  `=y`；`DEVTMPFS_MOUNT`/`CFS_BANDWIDTH`/`CGROUP_PIDS`/`MPTCP` 保持 off。
- **task_struct 布局核查（pahole，新 vmlinux vs 本地 #8 旧 vmlinux）**：
  `sysvsem` @ 3616、`sysvshm` @ 3624，与旧构建 `android_kabi_reserved6/7+8`
  的偏移完全一致；layout diff 除该 union 替换外 0 行差异，hole 布局相同
  （forced holes: 32）。
- **符号 CRC 核查（写 12 字节 `kernel_symbol`{value,name,ns} 解析器，
  以本地 #8 `Module.symvers` 校准：9106/9106 名称解析且 CRC 全匹配）**：
  新旧 vmlinux 的 `__ksymtab`/`__ksymtab_gpl`×`__kcrctab`/`__kcrctab_gpl`
  按符号名对齐——9106 个公共符号 **CRC 0 mismatch、0 移除**；多重集比对
  独立复核 0 丢失。仅新增 6 个导出：`from_kuid/from_kgid`（含 `_munged`）、
  `make_kuid/make_kgid`——`CONFIG_USER_NS=y` 的 uid/gid 映射辅助函数，
  纯增量、不动既有条目。
- 结论：vendor `.ko` 依赖的 task_struct 偏移与导出符号 CRC 在构建级均已
  实证不变；kABI 补丁按设计工作。**实机验证缺口仍在**：586 模块加载、
  `droidspaces check`、genksyms 抽查需刷机后复核（见 OPEN_ISSUES §4.4）。

### 22. r4 基线 + BakaSU/SUSFS bump + mihomo 模块移除 + 实机稳定性（2026-11-21）

**证据分级：实机运行稳定性为真机实测；r4/bump 为构建级（CI fast 待过）。**

#### 实机稳定性（真机实测，6.6.143-4k #8）

- 连续运行 23h51m 后审计：`dmesg`（77k 行）0 条 panic/Oops/OOM/stall、
  0 条 f2fs/ext4/erofs 错误、0 条 UFS 错误、0 条 KASAN/kfence；
  `logcat -b crash` 为空。SUSFS 伪装下 `uname` 显示 stock 串
  `6.6.118-...-gc44b714366cc`，实际为自编 #8（正常）。
- 模块加载核对：`hma_uidfake`（外部 HMA LKM，vermagic 6.6.127-dirty，经
  vendor-ko-compat 加载）、`os_cpu_qi/qs/perf_actuator`、`node_cache`、
  vendor 638 清单均正常；`nomount` LKM 为模块自带旧版行为（手机上的
  NoMount metamodule 还没更新到检测内建的版本），与本内核 #8 未内建
  NoMount 一致，非重复 hook。

#### 上游同步（构建级）

- AOSP 基线 `2026-10_r2 (bf768be0)` → `2026-10_r4 (e6c23f62)`；SUBLEVEL
  仍为 143（GKI 分支跟 ASB release，LTS bump 由 Google 管理）。r4 带入
  新 ANDROID 补丁与符号（如 Zebra 符号清单更新）。
- BakaSU `d5e9e02` → `7b65bde`；SUSFS `0606e19` → `f98f082`；
  nomount/tcp-brutal/lz4kd pin 无漂移；clang r614150 (23.0.1) 仍为
  main-kernel 最新，不动。
- 12 个特性补丁在 r4 干净树上重放 0 冲突（apply-patches 输出
  `patch series applied: 12 patches`）。
- `third_party/sukisu-patch` 子模块不被构建链引用（仅 README 提及），
  保留观察，暂不删除。

#### mihomo_alpha KSU 模块移除（决策记录）

- 手机端已卸载 `mihomo_alpha`；代理客户端统一改用 AsteriskMETA
  （GUI，自带 mihomo core / asteriskd / bpf2socks / bpfmatcher /
  AsteriskEnhance）。仓库侧删除：`dash/modules/mihomo_alpha/`、
  4 个 mihomo 脚本、`dash/profiles/mihomo-alpha-cpu.pgo`、
  `third_party/mihomo` 子模块、versions.env pin、bump-submodule.yml
  选项、各 README/STATUS/AGENTS 索引引用。内核 TUN/TPROXY/netfilter
  能力与 `tcp-brutal` 外部模块保留。

#### AsteriskMETA 内核能力核对（静态核对，源码克隆核验）

- bpf2socks：`BPF_PROG_TYPE_CGROUP_SOCK_ADDR`（connect4/6/sendmsg4/6）、
  `SCHED_CLS`（tc ingress/egress classifier）、`SK_REUSEPORT` +
  `REUSEPORT_SOCKARRAY`、LPM_TRIE/LRU_HASH/PERCPU_ARRAY/HASH map 类型。
- bpfmatcher：`SOCKET_FILTER` + LPM_TRIE/HASH。
- config 核查（out/dash/.config）：`BPF/BPF_SYSCALL/BPF_JIT(ALL_ON/
  DEFAULT_ON)/CGROUP_BPF/BPF_LSM/XDP_SOCKETS/NET_CLS_BPF/NET_ACT_BPF/
  NET_SCH_INGRESS/TUN/VETH` 全部 `=y`；TPROXY/REDIRECT/socket/IPRANGE/
  MULTIPORT/CONNMARK match-target 齐；`addrtype` 由本树启用。
- 结论：**无需新增内核配置**。

#### CPU 特性编译期利用核查（静态核对）

- 已启用：LSE atomics（`ARM64_USE_LSE_ATOMICS`）、PAC（`PTR_AUTH_KERNEL`）、
  BTI、Kernel-mode NEON、ARM64 crypto 加速全套（AES-CE/CE-BLK、SHA1/SHA2/
  SHA512-CE、CHACHA20-NEON、POLY1305-NEON、POLYVAL-CE）、
  `CC_OPTIMIZE_FOR_PERFORMANCE`、ThinLTO。stock KMI 约束下无未利用的
  硬件 ISA 开关。

### 23. SUSFS f98f082 bump 链接失败与修复（2026-11-21）

**证据分级：CI 失败日志 + 本地 FAST 构建通过（真机构建级）。**

- **失败**：CI run 44878359543（r4 + BakaSU 7b65bde + SUSFS f98f082）链接
  `ld.lld: error: undefined symbol: susfs_is_priority_uid_filtered`
  （引用于 kernel/sys.c setpriority/getpriority、block/ioprio.c
  ioprio_set/getpriority）。
- **根因**：f98f082（"Sync with upstream"）把 priority-uid filter 实现
  （susfs.c 的 app-strings worker / bitmap / `susfs_is_priority_uid_filtered`）
  包进新的 `#ifdef CONFIG_KSU_SUSFS_PRIORITY_UID_FILTER`（susfs.c
  1785-2209 / 2317-2321），官方 50_add_susfs gki patch 的调用点门控也同步
  改为该 CONFIG（带 `#else` 分支）；但**上游没有为它提供任何 Kconfig 条目**
  （susfs4ksu 子模块、BakaSU kernel/Kconfig 均无）。本仓库固化补丁
  010-0002 的调用点门控仍是旧版 `#ifdef CONFIG_KSU_SUSFS`（=y）→ 函数
  不编译而调用点编译 → 链接失败。旧 pin 0606e19 的实现无门控（无条件
  编译），故此前构建从未暴露。
- **修复（补丁不可手改，走树 + gen-patches）**：
  - 树内 kernel/sys.c（extern + 2 调用点）、block/ioprio.c（extern + 2
    调用点）门控改为 `CONFIG_KSU_SUSFS_PRIORITY_UID_FILTER`，与 f98f082
    官方 patch 对齐；sys.c 中 `ksu_handle_setresuid` 两处保持
    `CONFIG_KSU_SUSFS`（BakaSU hook，与 susfs 无关）。
  - `apply-patches.sh` 幂等注入 `config KSU_SUSFS_PRIORITY_UID_FILTER`
    （depends on KSU_SUSFS，default n）到 fs/Kconfig（借 NoMount 注入
    先例；fs/Kconfig 被 gen-patches 排除，重放安全）。
  - `configure.sh`：`-e CONFIG_KSU_SUSFS_PRIORITY_UID_FILTER` + required
    校验防回归（configure.sh 不读 features.fragment，实际开关以它为准）。
  - features.fragment 同步 =y（保持与旧 pin 行为一致：过滤功能可用）。
- **验证**：12 patches 重放 0 冲突、gen-patches check 通过（12/85 文件）；
  本地 `make config FAST=1 build` 通过（Image.lz4 17M，无 undefined）；
  CI fast 复跑见 §22 提交链接。
- 附带：CI 工具链 cache key 从 `hashFiles(versions.env)` 改为
  `CLANG_VERSION`（本轮 pin bump 无关变动曾每次逐出 1.99GiB clang
  cache）；artifact 收集增强（final-config、build-inputs.tar.gz、
  build-info.txt，`if: always()` 保留失败产物）；Image.lz4 超 64MiB
  boot 预算（67098176 B）时 fail 但不丢弃产物。

### 24. FEATURES_SURVEY 落地批次：NoLTO 构建、CRC/KMI 与 Full LTO 边界（2026-11-21）

**证据分级：补丁重放 + 构建级 + 静态 ABI；未刷机、运行时未验证。**
本节只记录本轮新增证据；功能来源与逐项决策见 `FEATURES_SURVEY.md`。

#### 补丁与配置闭环

- `features.fragment` 改为功能开关唯一权威输入；`configure.sh` 合并 fragment、
  执行 `olddefconfig` 后逐项 required 断言。修复解析器把未加引号整数 `1024`
  误传为字符串的问题，并新增
  `CONFIG_GKI_TASK_STRUCT_VENDOR_SIZE_MAX=1024` 强断言；字符串 `CONFIG_LSM`
  和 `# CONFIG_X is not set` 语义均实测生效。
- 固定 AOSP r4 `e6c23f621ca6e839abdeca58957bbc529536cff1` 干净树完整重放：
  28 个普通补丁、140 个唯一归属文件，以及 1 个 SUSFS 安装后 override；
  `apply-patches.sh` 输出零 warning/error。`split-patches.py check` 确认 series、
  文件归属和 source-tree squash 逐字节一致。
- BakaSU 与 `third_party/susfs4ksu` 子模块工作树均为空；没有修改 BakaSU。
  SUSFS override 只作用于 apply 后安装到 AOSP 树的副本。

#### NoLTO 全量构建

- 最终门禁按机主 2026-11-21 新策略使用 `FAST=1`（NoLTO）；仅明确要求
  “产出最终生产级内核”时才运行 Full LTO。NoLTO 不改变源码级 genksyms CRC。
- 全新 `out/features-final` 从上述干净重放树配置并编译；配置至少包含：
  BBRv3、NTSync、ADIOS（非默认）、BBG、AutoFDO 构建支持、A720 tune、
  `GKI_TASK_STRUCT_VENDOR_SIZE_MAX=1024`；MPTCP、BBG boot/recovery 拦截保持关闭。
- 构建日志除 ACK `scripts/sorttable.c` 两条既有 host warning 外无编译/链接错误；
  `vmlinux`、BTF、`Image` 与 `Image.lz4` 均生成。产物没有打包为 boot，也没有
  写入任何手机分区。`DEVICE=features-final` 最初暴露出 `build.sh` 会把验证
  变体复制到共享 `out/artifacts/`；现已改为只有默认 `DEVICE=dash`（或显式
  `PUBLISH_ARTIFACTS=1`）才发布。共享目录已从当前 boot/备份恢复 manifest 可
  校验的 Image/Image.lz4/config，删除不匹配的 vmlinux/System.map；其中 #8
  System.map 的本地副本已无，仅 `SHA256SUMS` 保留目标哈希，不以别的构建冒充。

#### CRC、结构与厂商模块门禁

以已实机运行的 #8 历史 `handoff/boot-6.6.143-4/vmlinux` 为旧基准，读取
新旧 ELF 的 `__crc_*` 地址及 `__kcrctab{,_gpl}` 中实际 32 位值，按符号名比较：

```text
old=9102 new=9112 common=9102 mismatch=0 removed=0 added=10
```

新增 10 个导出为 USER_NS uid/gid 映射辅助函数 6 个与 BBRv3 所需 TCP 导出
4 个（`tcp_prot`、`tcpv6_prot`、congestion-control register/unregister）；旧导出
无 CRC 变化、无移除。

- 初次检查曾发现 3 个真实漂移并已修复：整数 fragment 解析错误令
  `vendor_data_pad` 从 1024 回落 512；新增 PREEMPT_SHORT 令导出的
  `sched_feat_keys/names` 数组边界进入 genksyms。前者修 parser + 强断言，
  后者用 `__GENKSYMS__` 隐藏新增 feature 条目但保留运行时条目；复验归零。
- `pahole -C task_struct`：新旧均 4800B；`sysvsem` @3616、`sysvshm` @3624，
  对应原 `android_kabi_reserved6` 与 `reserved7/8`，关键偏移不变。
- 638 个 stock `.ko` 离线符号集合检查：
  `modules=638 kernel_exports=9112 hard_missing=0 weak_missing=0`。这是符号解析
  门禁，不替代运行时加载或 CRC 检查。
- `verify-os4-kcfi.py`：13/13 vendor-hook 原型与 stock KCFI hash 一致。

#### Full LTO 调查与停止点

- 首次全新 Full LTO 构建先因主机 OpenSSL 4.1 移除 ENGINE 符号而失败；
  `certs/extract-cert.c` 现按 `OPENSSL_NO_ENGINE` 禁用仅 PKCS#11 ENGINE 分支，
  普通 PEM 路径可构建。
- 随后最终链接暴露 arm64 typed assembly 的
  `__kcfi_typeid_idmap_cpu_replace_ttbr1` 未生成。根因是函数 typedef/extern 仅在
  inline caller 函数体内，Full LTO 丢弃 address-taken 类型元数据；提升到文件
  作用域后，三个调用对象均实测生成该弱 type-id 定义。
- 修复后重链接进入 `LD vmlinux.o` 且无新错误，但 15 GiB 主机大量 swap、链接
  约 12 分钟仍未完成。机主要求停止，并定下“日常验证一律 NoLTO，只有明确要求
  最终生产级内核才 Full LTO”的规则；任务已停止并确认无残留进程。因此本节
  **不声明 Full LTO 构建通过**，只声明配置和两个已发现阻塞已落地修复。

#### 运行时缺口

设备在验证期间由机主断开，本轮本来也明确禁止刷机。BBRv3 `ss -i`、
ADIOS 与 mq-deadline A/B、hide_adb/JDWP、BBG、NTSync、F2FS/Unicode、
suspend/resume 及 638 模块实机加载均保持“未实机”；AutoFDO 仅有构建支持，
此前实机只确认当前运行内核未暴露 `arm_spe_*` 或 `cs_etm` PMU,且主机未安装
profile 转换工具;README 中转换命令只作为未验证 CLI 的流程示意。后续静态复核
已确认 arm64 AutoFDO 也可走 ETM/ETE,且 MT6991 厂商 DTS 已有完整 ETE→ETR
拓扑,但 stock `CONFIG_CORESIGHT=n`;故优先路线改为单独启用 CoreSight 的实验
构建,不先修改 DT 猜测 SPE 中断。

### 25. MLGO regalloc 与 ACK 预制 AutoFDO profile 接线（2026-11-21，构建级）

**证据分级：构建级 + 静态工具链核查；未刷机、未做性能 A/B；Full LTO 全量构建
未运行（按机主“除非授权不跑 Full LTO”的规则）。**

#### MLGO 调查结论修正

- 此前“r614150 不支持 MLGO”的判断来自过时参数
  `-mlgo-regalloc-forcing-model`；该工具链实际接受现行参数
  `-regalloc-enable-advisor=release`。
- 本机探针中 `release` 顾问可成功创建；若工具链未编入对应模型，LLVM 会明确
  报错并回退，而本轮配置与全量构建均未出现该诊断。结论：r614150 自带 MLGO
  寄存器分配 eviction advisor，WildKernels 的 MGLO 即此项，不包含内联 MLGO。
- 接线：`CONFIG_DASH_MLGO_REGALLOC`（默认 y）经 `arch/arm64/Makefile`
  同时写入 `KBUILD_CFLAGS`（clang，NoLTO/ThinLTO）与 `KBUILD_LDFLAGS`
  （LLD，Full LTO 的寄存器分配在链接期）；`configure.sh` 以真实
  NoLTO（clang 编译）与 Full LTO（clang bitcode + `ld.lld -r`）双路径探针
  断言 advisor 可创建。

#### AutoFDO 改用 ACK 预制 profile

- ACK 树自带 `android/gki/aarch64/afdo/kernel.afdo`（6.6.142 采集，约
  4.0 MiB），`BUILD.bazel` 即用它给 `kernel_aarch64` 接线。
- `dash/versions.env` 钉死
  `ACK_AUTOFDO_PROFILE_SHA256=b27ba364e664c5d83daae4cece90dffe95b6388bc2c214c2b2e1a5f35b0654b2`；
  `lib.sh::verify_autofdo_profile` 在 `configure.sh`、`build.sh`、
  `build-tcp-brutal.sh` 构建前校验，不匹配即失败。
- `build.sh` / `build-tcp-brutal.sh` 的 MAKE 数组传入
  `CLANG_AUTOFDO_PROFILE="$AUTOFDO_PROFILE"`，由 ACK
  `scripts/Makefile.autofdo` 为每个 TU 注入 `-fprofile-sample-use`。

#### NoLTO 全量构建实证

`FAST=1`（NoLTO）构建，`out/features-mlgo-afdo`，`.config` 确认
`CONFIG_LTO_NONE=y`：

```text
cmd_total=6258
fprofile-sample-use=3188
mtune=cortex-a720=3188
regalloc-enable-advisor=3230
vmlinux.o LDFLAGS advisor=1
Image=38877696 B
Image.lz4=18366486 B
build.log=5433 lines, error=0（仅 scripts/sorttable.c 两条既有 host warning）
```

计数方法：遍历全部 `*.cmd` 后按参数子串 `grep -l`；`.vmlinux.o.cmd`
另含 `--mllvm=-regalloc-enable-advisor=release`。构建 exit 0，无 profile
mismatch/invalid，无 advisor fallback 诊断。

#### Full LTO 下 profile 是否生效

ACK `scripts/Makefile.autofdo:16` 只在 `CONFIG_LTO_CLANG_THIN` 分支传
`--lto-sample-profile`，Full LTO 分支不传。以最小 Full LTO 样例对照验证：
sample profile 权重已作为 `!prof` 元数据写入每个 TU 的 bitcode，exe 级
Full LTO 链接即使不带该参数，hot/cold 两份 profile 仍生成不同代码，说明
profile 在编译期已应用。因此“缺参数”不是功能缺口；但 **Full LTO 全量构建
本身本轮未跑完，不声明生产配置端到端通过**。

#### 运行时缺口

MLGO 与 AutoFDO 的收益均未测量；未刷机，未做 A/B。AutoFDO 使用 6.6.142
采集的 profile 编译 6.6.143 源码，版本接近但不完全一致，效果需实机验证。

### 26. 调试用 NoLTO 构建与 boot_a 封装（2026-11-21，构建级）

**证据分级：构建级 + 主机侧 boot 结构校验；未刷机。**

#### 构建

`DEVICE=debug-nolto FAST=1 make config build`，输出在
`dash/out/debug-nolto/`。`.config` 关键项：

```text
CONFIG_LTO_NONE=y
CONFIG_AUTOFDO_CLANG=y
CONFIG_DASH_MLGO_REGALLOC=y
CONFIG_DASH_ARM64_TUNE_A720=y
CONFIG_KFENCE_DEFERRABLE=y
CONFIG_RCU_LAZY=y
CONFIG_WQ_POWER_EFFICIENT_DEFAULT=y
CONFIG_MQ_IOSCHED_ADIOS=y
CONFIG_NTSYNC=y
CONFIG_BBG=y
```

`6258` 个 `.cmd` 中：`-fprofile-sample-use` 3188、`regalloc-enable-advisor`
3230、`-mtune=cortex-a720` 3188；构建日志仅 `scripts/sorttable.c` 两条既有
host warning，无 error。产物：

```text
Image      = 38877696 B  sha256 62b57de74a6dca0ab4c8ba0724f88805f3a84d0d60e361690fea40368f48d173
Image.lz4  = 18366486 B  sha256 6ddf9c53fa92d20776739253706779318de86de03ac4805980f616beb9a1a265
kver       = 6.6.143-4k #1 SMP PREEMPT Sat Nov 21 21:57:31 CST 2026
```

#### boot_a 封装

以 stock `handoff/dash-gap-handoff/boot/boot_b.img`（6.6.118，OEM 元数据）为
基底，用 `repack-boot.py` 只替换 kernel：

```text
boot_a.img = 67108864 B  sha256 1b5af31a873687eb6cc5c78fba19f3f8a134db020e75e43a22e0f7f24b7d05ef
unpack_bootimg: header v4，kernel 与 Image.lz4 cmp 一致，ramdisk 为空
AVB: original_image_size=18374656，vbmeta=18374656+2432，OEM 字节保留
```

#### 设备与备份

- 设备 `dash` / serial `9XIBH6KJPFS4IZGQ`，激活槽位 `_a`
  （`boot_a -> /dev/block/sdc37`）。
- 刷前备份：`dash/out/device-backup/20261121-215639-pre-nolto-slot_a/boot_a.img`，
  64 MiB，SHA256 `0dc871a520c39aa6cf57a177d3a78dd833b79a3bcfa14a5cca01985dacedc06e`；
  主机与设备端哈希一致。
- 备份镜像解包后为 `6.6.143-4k #8`；但采集时设备 `uname -a` 仍为 stock
  `6.6.118-android15-8-...`，说明 #8 已写入 boot_a 但尚未重启生效。
- 本轮未刷机。后续只写激活槽位 `_a`；刷入后重启并先记录 `dmesg`/模块加载
  结果，再按 `OPEN_ISSUES.md` §4.4 清单执行。

### 27. NoLTO 调试内核首刷实机启动（2026-11-21，真机）

**证据分级：真机实测（首次启动 + 只读检查）；未做压力、suspend、性能 A/B。**

#### 刷写与启动

- 仅写激活槽位 `boot_a`：`fastboot flash boot_a boot_a.img`，镜像
  SHA256 `1b5af31a…7d05ef`；刷后设备端 `sha256sum /dev/block/by-name/boot_a`
  一致。未触碰 `lk`/`vbmeta`/`super`/`boot_b`。
- 重启后 `sys.boot_completed=1`，`ro.boot.slot_suffix=_a`，
  `ro.boot.verifiedbootstate=green`；SELinux `Enforcing`，`su -c id` 为 root
  （`u:r:ksu:s0`）。机主确认正常开机到桌面。
- **`uname` 不可作为版本依据**：SUSFS `SPOOF_UNAME` 把 `uname -a` 伪装成
  stock `6.6.118-android15-8-...`。真实启动行来自 `/dev/kmsg`：

  ```text
  Linux version 6.6.143-4k (dash@mikernel) ... #1 SMP PREEMPT Sat Nov 21 21:57:31 CST 2026
  ```

- `zcat /proc/config.gz` 确认运行配置：`CONFIG_LTO_NONE=y`、
  `CONFIG_TCP_CONG_BBR3=y`、`CONFIG_DASH_MLGO_REGALLOC=y`、
  `CONFIG_KFENCE_DEFERRABLE=y`、`CONFIG_RCU_LAZY=y`。

#### 功能抽查（运行时）

- `/proc/sys/net/ipv4/tcp_available_congestion_control` =
  `reno bbr bbr3 bic cubic westwood htcp`；切到 `bbr3` 成功并读到 `bbr3`。
  随后回写 `cubic` 初次失败是 KSU `su -c` 只对 `;` 链首个命令提权、后续命令
  落到 shell 域所致，不是 SELinux 策略；用单独 `su -c` 已恢复 `cubic`。
  这个 su 链行为是本轮排查的关键坑，后续多命令统一用 `su -c 'sh -c "..."'`。
- 调度：实际 debugfs 挂在厂商隐藏路径
  `/dev/wrob_xkc/qebsxhwy`；`sched/features` 含 `PREEMPT_SHORT` 与
  `NO_CACHE_HOT_BUDDY`（即 CACHE_HOT_BUDDY 关闭），与构建意图一致。
- ADIOS：`io scheduler adios registered`；`mq-deadline` 同时注册。
- KFENCE：`kfence: initialized - using 524288 bytes for 63 objects`。
- zRAM/ExtM/lz4kd：`ExtM: Added device: zram0`，swap 16 GiB 已启用；
  `/proc/crypto` 含 `lz4kd-scomp`/`lz4kd-generic`。
- SUSFS：`ksu_susfs show version` = `v2.4.0`；`show enabled_features` 返回
  SUS_PATH、SUS_MOUNT、SUS_KSTAT、SPOOF_UNAME、ENABLE_LOG、
  HIDE_KSU_SUSFS_SYMBOLS、SPOOF_CMDLINE_OR_BOOTCONFIG、OPEN_REDIRECT、
  SUS_MAP、PRIORITY_UID_FILTER 共 10 项。
- 模块：`/proc/modules` 584 个；与历史 stock 清单 585 行逐名比较，
  当前少了 `kernelsu`/`nomount` 两个 LKM、多了 `mkp`。KSU 与 NoMount 已
  内建，故 584 与历史 586 口径等价；无 `Unknown symbol`/vermagic/CRC 加载错误。
- `node_cache`、`os_cpu_qi`、`zsmalloc`、`zram` 均加载。
- DroidSpaces 用户态工具已在后续步骤安装并通过检查，见
  `FEATURES_SURVEY.md` 的「实机核对与运行记录」。

#### 日志异常核对

- 内核日志仅 1 条 `WARNING: CPU`：
  `proc_dir_entry '/proc/mtk_cmdq_debug' already registered`
  （`mtk_cmdq_drv_ext`）。该警告在 2026-10-30 #3 历史启动日志中同样存在，
  属于厂商模块重复注册，不是本构建新增。
- 无 `BUG:`、panic、`brk #0x8228`（KCFI）、模块签名/CRC 失败。
- BT 固件下载报错 819 条，历史 #3 日志为 831 条（同类 `tty write failed`），
  `ready_retry` 25 vs 历史 27，属于既有厂商行为，未发现新增回归。
- 本节记录的是 `#1` 首次启动；后续 `#2`（NTSync 修复）、DroidSpaces 与
  逐项实机核对结果见 `FEATURES_SURVEY.md` 的「实机核对与运行记录」。

### 28. Full LTO 生产构建与 idmap CFI typeid 链接修复（2026-11-22，构建级 + CI 发布）

**证据分级：CI 构建/链接/打包实测；未刷机，未做性能 A/B。**

#### 失败现象

Full LTO 生产构建（run 44918126681、44920896595）在 `LD vmlinux.o`
之后、最终 `LD .tmp_vmlinux.btf`/`vmlinux` 阶段失败：

```text
ld.lld: error: undefined symbol: __kcfi_typeid_idmap_cpu_replace_ttbr1
>>> referenced by ld-temp.o
>>>               vmlinux.o:(.idmap.text+0x510)
ld.lld: error: .btf.vmlinux.bin.o: unknown file type
```

第二条是第一条导致 BTF 链接失败的级联。`SYM_TYPED_FUNC_START()` 在
`arch/arm64/mm/proc.S` 里只产生对 typeid 的引用，定义需由 clang 在 C TU
中生成。

#### 根因

clang 对“取过函数地址”的 TU 各生成一份 **弱绝对符号**：

```text
module asm ".weak __kcfi_typeid_idmap_cpu_replace_ttbr1"
module asm ".set __kcfi_typeid_idmap_cpu_replace_ttbr1, 0x3e7ff605"
```

`cpu_replace_ttbr1()` 是头文件 inline，被 `mmu.c`、`kasan_init.c`、
`suspend.c`、`cpufeature.c` 四个 TU 实例化并取地址，于是产生四份重复弱定义。
**Full LTO 合并模块时会把这个重复的弱绝对符号整体丢弃**，最终链接
无法解析 proc.S 的引用。之前加的 `DEFINE_CFI_TYPE`（只让 mmu.c 再生成
一份）因此无效，反而增加重复。

最小复现（本机 toolchain，`ld.lld -r` + LTO）：

- 单 TU 取地址 → 输出保留 `W __kcfi_typeid_...`
- 两 TU 取地址 + 一个 native 引用 → 输出变成 `U __kcfi_typeid_...`，
  最终链接报同样错误

#### 修复（commit `b6aac16`）

- `arch/arm64/include/asm/mmu_context.h`：把符号声明改为不透明对象类型
  `extern char idmap_cpu_replace_ttbr1[];`，使 inline 调用方不再触发
  clang 生成 typeid；`__pa_symbol()` 用法与运行时代码不变。
- 新增 `arch/arm64/mm/idmap_cfi.c`：唯一一次按真实函数原型取地址并
  `DEFINE_CFI_TYPE()`，保证全内核只有一份 typeid 定义。
- `arch/arm64/mm/Makefile`：`obj-$(CONFIG_CFI_CLANG) += idmap_cfi.o`。

Full LTO 探针验证（不跑全量构建）：

```text
mmu.o / kasan_init.o / suspend.o: 无 typeid
idmap_cfi.o: W __kcfi_typeid_idmap_cpu_replace_ttbr1
proc.o:      U __kcfi_typeid_idmap_cpu_replace_ttbr1
LTO -r 链接后: 000000003e7ff605 W __kcfi_typeid_idmap_cpu_replace_ttbr1
```

#### CI 生产构建结果（run 44923883114，commit `b6aac16`）

- 构建 26 分钟；`LD vmlinux.o` 约 10 分钟；`BTF`、`.tmp_vmlinux.kallsyms1/2`、
  `LD vmlinux`、`OBJCOPY arch/arm64/boot/Image` 全部通过。
- smoke：`kernel: 6.6.143-4k (dash@mikernel) ... # SMP PREEMPT`。
- `Image` 47,684,096 B；`Image.lz4` 22,808,794 B
  （flashable limit 67,098,176 B）；`vmlinux` 151 MiB、`System.map` 4.8 MiB。
- 仅既有警告：`scripts/sorttable.c` 两个 host 侧 unused 警告、浅克隆 tag 警告。
- Release `dash-6.6.143-prod` 已发布：
  `Image` `93efcf83…a7dcd`、`Image.lz4` `59b10ded…713ad`、
  `dash_art_tune-ak3-v1.2.zip` `05ea72fc…2115e`、
  `dash_art_tune-v1.2.zip` `07f391e6…a439c`。
- AK3 包内 `Image` 哈希与 Release `Image` 一致；`block=boot`、
  `is_slot_device=auto`，只 `dump_boot`/`write_boot`，不写 `init_boot`；
  包内含 `module/`（KSU 调优模块）。
- 发布 tag 指向实际构建 commit `b6aac16`；此后 `34bf436` 只补了
  `DASH_ARM64_TUNE_X925` 的 Kconfig 默认值（本次未选 X925，不影响产物）。
- 未刷入设备；生产内核的实机启动、模块兼容与稳定性仍待验证。

#### 顺带结论

同轮排查确认 clang r614150 的 MLGO inliner 可用
（`-enable-ml-inliner=release`），但 help 明示其模型
“trained for -Oz only”，属体积模型；未加入 O2 生产构建。

### 29. Full LTO 生产内核首刷实机启动（2026-11-22，真机）

**证据分级：真机实测（首次启动 + 只读检查 + DroidSpaces check）；未做长时压测。**

#### 刷写与身份

- 仅写 `boot_a`：`fastboot flash boot_a`，镜像 SHA256
  `d0cdd6ad…9b6be2`；刷后设备端 `sha256sum /dev/block/by-name/boot_a`
  完全一致。刷前已备份当前 NoLTO `#2`（`3d0d4245…`）到
  `dash/out/device-backup/20261122-004847-pre-prod-slot_a/`。
- `uname` 仍被 SUSFS 伪装；真实版本行来自 `dmesg`：

  ```text
  Linux version 6.6.143-4k (dash@mikernel) ... #1 SMP PREEMPT Sat Nov 21 16:44:37 UTC 2026
  ```

  构建时间与 CI 最终 `LD vmlinux`/`OBJCOPY Image` 时间吻合。
- `sys.boot_completed=1`，槽位 `_a`，verified boot `green`，8 核全部 online。

#### 配置核对（`/proc/config.gz`）

`CONFIG_LTO_CLANG_FULL=y`、`CONFIG_CFI_CLANG=y`、`CONFIG_AUTOFDO_CLANG=y`、
`CONFIG_DASH_MLGO_REGALLOC=y`、`CONFIG_DASH_ARM64_TUNE="cortex-a720"`、
`CONFIG_TCP_CONG_BBR3=y`、`CONFIG_MQ_IOSCHED_ADIOS=y`、`CONFIG_RCU_LAZY=y`、
KSU + SUSFS 全套。与生产配置一致。

#### 启动日志

- 无 `Kernel panic`、`BUG:`、真实 Oops、`brk #0x8228`（KCFI）、
  `Unknown symbol`、`invalid module format`、`disagrees about version`。
- 唯一 `WARNING: CPU` 仍是 `fs/proc/generic.c:398` 的
  `'/proc/mtk_cmdq_debug' already registered`（厂商模块重复注册，历史
  #1/#2 与 stock 时代同有）。12 条 `Call trace` 均为厂商日志
  （cmdq 寄存器 dump、conninfra BT/WiFi pwr_on 回调、该 WARNING 栈）。
- 无 OOM/LMK、无 I/O error、无 hung task/RCU stall。F2FS 仅 1 条
  `Unexpected flush for atomic writes`（小米 F2FS 常见提示，非错误）。
- 未发生 Linux `PM: suspend entry`（0 次）；日志中的 `SPM mcusys_off`
  是 MTK 深空闲唤醒记录，不是 suspend 失败。

#### 模块与功能

- `/proc/modules` 584 个；`zram`/`zsmalloc`/`cfg80211`/
  `wlan_drv_gen4m_6991_6639_new9gen2`/`btmtk`/`conninfra`/`node_cache`/
  `os_cpu_qi`/`mkp` 均加载；`kernelsu`/`nomount` 已内建；模块校验失败 0。
- BBRv3 为默认拥塞控制，`fq_codel` 为默认 qdisc；`adios` 在 `sdc`
  为当前调度器。
- zram0 16 GiB swap 已启用，压缩算法 `lz4kd`，ExtM backing `dm-71`；
  `mm_stat` 492 MB 原始 / 140 MB 压缩 / 160 MB 实占。本轮未触发回写
  （`bd_stat` 全 0），未为验证再制造 UFS 写入。
- SUSFS `v2.4.0`，`enabled_features` 10 项；KSU root `u:r:ksu:s0`。
- `dash_art_tune` v1.2 生效：BBRv3/fq_codel 持续保持，ADIOS 已选；
  ART `features=runtime`、`variant=cortex-a55`、`dex2oat-threads=8`、
  `boot-dex2oat-threads=8`、CPU set 0–7、后台 4 线程/0–3。
- DroidSpaces CLI `check`：required 全绿；可选 FUSE/TUN/OverlayFS/
  netns/bridge/veth/macvlan/IPv6 NAT/mem+swap limit/sandbox 全绿；
  `CFS_BANDWIDTH`/`CGROUP_PIDS` 按设计关闭（`--cpus`/`--pids-limit`
  不可用）。
- UFS health：`eol_info=0x01`、`life_time_estimation_a/b=0x01`
  （0–10%），与刷前一致。
- USB：connected/configured/charging、Type-C sink、adb 正常；日志中
  `mtk-xsphy/mtk-extcon-usb failed to ...` 为启动期厂商 DT 探测信息，
  未见 USB 崩溃或 ANR。

#### 待办

- 生产内核只做了首次启动检查，未做长时稳定性、zram 回写压力、
  suspend/resume 与性能/功耗 A/B。

### 30. OTA payload 解包与 init_boot 在用性核对（2026-11-22，只读）

- 源包：`dash-ota_full-OS4.0.4.0.XPLCNXM-user-17.0-81a5c2e9c7.zip`
  （8,644,649,513 B，A/B full OTA，`post-build=Redmi/dash/dash:17/
  CP2A.260605.016/17OS4.0.261028.233904816.MTPECN.S`，安全补丁 2026-10-01）。
- `payload.bin` 用 payload-dumper-go 2.1.0 提取（manifest SHA256 默认校验）：
  - `boot.img` 64 MiB，SHA256 `f8f0de69…f2b3c`（OS4.0.4.0 stock）
  - `init_boot.img` 8 MiB，SHA256 `ded406b1…001ebd`
- 实机（槽位 `_a`）：`init_boot_a` = `ded406b1…001ebd`，**与 OTA 包内
  `init_boot.img` 完全一致**；`init_boot_b` = `3d2062ae…22b70a`（OS4.0.3.0，
  未随 OTA 更新）。
- 实机 `boot_a` = `d0cdd6ad…`（本仓库 Full LTO 生产内核）；`boot_b` =
  `0dc871a5…`（历史自编 `#8`，不是 stock）。OTA stock `boot.img` 已放到
  `/storage/emulated/0/Download/boot.img`，哈希回读一致。
- 未刷写任何分区，仅提取与比对。

### 31. dash_art_tune v1.3：WLAN 日志关闭（2026-11-22，真机 + 模块）

**证据分级：真机实测（属性、bind mount、目录状态）；模块安装为 KSU 暂存，重启后正式生效。**

#### 变更

- `post-fs-data.sh` 通过 property_service 设置并持久化：
  `persist.vendor.performance.disable.wlan_logs=true`、
  `persist.vendor.cnss_diag.enable=false`、
  `persist.vendor.tcpdump.enable=false`（写入
  `/data/property/persistent_properties`）。
- `cnss_diag.conf`：模块内自带 `LOG_PATH_FLAG=0` 副本，`service.sh` 在
  `/data/vendor/wifi/cnss_diag.conf` 不存在时先创建占位文件，再
  `mount -o bind` 覆盖；挂载失败则回退为直接写文件。
- `/data/vendor/wlan_logs`：删除一级普通文件，`rm -rf tcpdump.pcap0` 后
  重建为同名目录；`vendor_tcpdump` 用 `setprop ctl.stop` 显式停止。

#### 实测

- 手动（不经模块）创建 `cnss_diag.conf`（原文件不存在）：
  `LOG_PATH_FLAG=0`、`wifi:wifi 0660`、label
  `u:object_r:vendor_wifi_vendor_data_file:s0`。
- 三个 persist 属性当前值与持久化存储均正确。
- 应用模块 action 后 `/proc/mounts` 出现
  `/data/vendor/wifi/cnss_diag.conf`（源为模块内副本），读取为
  `LOG_PATH_FLAG=0`；`/data/vendor/wlan_logs` 只剩 `tcpdump.pcap0/` 目录。
- `vendor_tcpdump`（pid 6097，init 服务 `disabled`+`oneshot`，由
  `sys.user.0.ce_available=true` 启动）停止前仍在向已删除的 pcap0 写入
  （fd pos 持续增长）；`ctl.stop` 后服务状态 `stopped`、进程消失，
  30 秒内无新日志文件。Wi-Fi 保持连接（SSID 9529，866 Mbps）。
- 厂商 `android.hardware.wifi-service-lazy`、`wlan_assistant`、
  `tcpdump-vendor` 的字符串中均未发现上述三个 persist 属性名；本 ROM 上
  tcpdump 的关闭实际由模块的 `ctl.stop` + `pcap0` 目录保证，cnss_diag
  当前未运行，配置/属性未被厂商代码读取验证。
- `ksud module install` 将 v1.3 放入 `modules_update/`，当前运行目录仍是
  v1.2 加上 `update` 标记；重启后切换到 v1.3，`service.sh` 会在每次启动
  重新建立挂载、清理日志并停止 tcpdump。

### 32. SUSFS 最佳伪装配置（2026-11-22，真机）

**依据：OS4.0.4.0 OTA `boot.img` 内 stock kernel 字符串 + 设备指纹
`Redmi/dash/dash:17/CP2A.260605.016/OS4.0.4.0.XPLCNXM`。**

- 官方 stock 值（`strings /tmp/ub-boot/kernel`）：
  - release `6.6.118-android15-8-gb9cc6ec16bc8-abogki536571621-4k`
  - version `#1 SMP PREEMPT Mon Jul 20 11:15:20 UTC 2026`
- 原伪装是旧构建（`6.6.118-…gc44b714366cc-abogki519650608`，Jun 4），
  已替换为 OTA 4.0.4.0 的对应值。
- `ksu_susfs config`（持久化到 `/data/adb/ksu/.susfs.json`，ksud 在
  init_event 阶段应用）现在为：

  ```json
  {
    "enabled": true,
    "cmdline_or_bootconfig": "/data/adb/susfs_bootconfig.txt",
    "avc_log_spoofing": true,
    "logging": false,
    "hide_sus_mnts_for_non_su_procs": true,
    "uname": {
      "release": "6.6.118-android15-8-gb9cc6ec16bc8-abogki536571621-4k",
      "version": "#1 SMP PREEMPT Mon Jul 20 11:15:20 UTC 2026"
    },
    "sus_path": [], "sus_kstat": [], "open_redirect": [], "sus_map": []
  }
  ```

- `/proc/bootconfig` spoof 文件由官方 bootconfig 复制，仅把
  `vbmeta.device_state` 改为 `locked`、`verifiedbootstate` 改为 `green`
  （与 `getprop ro.boot.verifiedbootstate=green` 一致）。
- 实测：`uname -a` = 官方 release/version；`/proc/bootconfig` 显示
  green/locked；`enable_log 0`；AVC log spoofing 与 SUS mount 隐藏已开。
- 未添加 `sus_path`/`sus_kstat`/`open_redirect`/`sus_map` 条目：本机
  `/data/adb` 为 0700 root，普通 app 无法遍历，且没有需要重定向/隐藏的
  具体目标；乱加路径可能破坏 KSU 管理器或模块功能。
- 残留暴露（SUSFS 运行时不覆盖）：`/proc/version` 仍为
  `6.6.143-4k (dash@mikernel) … Nov 21 16:44:37 UTC 2026`；
  `/proc/config.gz` 仍是自编配置；`/proc/modules` 含非 stock 模块名。
  这些需要内核侧硬编码/stock defconfig 才能处理。
- 备份：旧配置在 `/tmp/susfs-backup.json`（主机），可用
  `ksu_susfs config restore` 恢复。

### 33. zram 消失 / Scene 附加模块失效排查（2026-11-22，真机）

**结论：不是内核或 zram 驱动丢失，是 Scene 附加模块在配置文件缺失时主动
`swapoff` 了 zram。**

#### 证据链

- `zram0` 一直存在：`disksize=16 GiB`、`backing_dev=/dev/block/dm-71`；
  但 `/proc/swaps` 为空，`mm_stat` 只剩 4 KiB 原始数据。
- Scene 应用在 `2026-11-22 01:05:47` 更新到 `N1 2026.11 PreRelease 5`；
  其附加模块文件时间为 `01:24:31`（应用随更新重装模块）。
- 模块 `uninstall.sh` 第一段会 `rm -f /data/swap_config.conf`；模块重装后
  该文件一直缺失（`swap.xml` 最后写入 04:10，配置仍不存在）。
- `/cache/lmkd_opt.log`（04:12 一次模块运行）：

  ```text
  没有找到配置文件 /data/swap_config.conf
  等待解锁屏幕
  关闭ZRAM
  未配置ZRAM
  ```

- `startup.sh` 主逻辑：`$zram` 未定义时既不是 `"false"` 也不是 `"true"`，
  走 else 分支 → `wait_until_login; sleep 10; swapoff /dev/block/zram0`；
  随后 `set_zram` 因 `$zram != true` 只打印“未配置ZRAM”，不会重建 swap。
- 另有两类 SELinux 拒绝，属于 Scene app（`untrusted_app_34`）直接读
  `/sys/block/zram0`、`/proc/sys/vm/swappiness` 的正常限制，不是本内核
  新引入的策略问题。

#### 处置

- 按 `swap.xml` 当前设置重建 `/data/swap_config.conf`（root 600）：
  `zram=false`、`zram_size=16384`、`comp_algorithm=zstd`、`swap=false`、
  `swap_priority=-2`、`swappiness=125`、`watermark_scale_factor=50`、
  `extra_free_kbytes=131072`。`zram=false` 时模块走“ZRAM将保持系统默认
  配置”，不再关闭厂商 ExtM 的 zram。
- 手动恢复 swap：`mkswap /dev/block/zram0` + `swapon -p 0`，当前
  `/proc/swaps` 为 zram0 16 GiB（priority 0），实测可用。
- 再次执行模块 `startup.sh` 验证：日志为
  `ZRAM将保持系统默认配置` / `未配置ZRAM`，swap 仍在，未再出现“关闭ZRAM”；
  `swappiness=125`、`watermark_scale_factor=50`、`extra_free_kbytes=131072`
  按 `swap.xml` 生效。

#### lz4kd 补充（同日）

- 厂商 init 明确写死 `init.mt6991.rc:191 write /sys/block/zram0/comp_algorithm lz4`，
  所以重启后默认就是 `lz4`，并非 ExtM 自动恢复 `lz4kd`。
- 先前的 `lz4kd` 来自 Scene 模块旧配置的 `comp_algorithm`；`lz4kd` 不在
  zram 的可用算法探测列表里，但 vendor zram 在 disksize 为 0（reset 后）
  仍接受写入。实测 `hot_add` 的临时 zram 上 `echo lz4kd > comp_algorithm`
  成功，而 `lz4kd-scomp` 失败。
- 因此 `dash_art_tune` v1.4 增加 `apply_zram_lz4kd`：开机 `boot_completed`
  后，若 Scene 未接管 zram（配置缺失或 `zram=false`），则
  `swapoff → reset → comp_algorithm=lz4kd → 恢复 backing_dev/writeback_limit
  → disksize → mkswap → swapon`。若 Scene 配置为 `zram=true` 则跳过，尊重
  Scene 自己的算法选择。
- 实测模拟厂商默认 `lz4` 后执行模块 action：comp 变为 `[lz4kd]`、swap
  恢复为 16 GiB（priority -2）、`backing_dev=/dev/block/dm-71` 保留。
- 注意 Scene 应用会在其设置变化时重写 `/data/swap_config.conf`
  （04:27 一次写入把 `zram` 改回 `false`、`comp_algorithm=zstd`），因此
  以模块开机钩子作为最终保证；Scene 模块自动更新删配置的问题仍需
  在 Scene 内重新“应用”一次或避免自动更新。

#### 重启后复核（2026-11-22 04:43，真机）

- Scene 配置现为 `zram=true` / `comp_algorithm=lz4kd` / `zram_writeback=default`；
  `dash_art_tune` v1.4 日志为 `zram: Scene-managed, skip lz4kd`（按设计让位），
  zram 实际 `[lz4kd]`，swap 16 GiB、priority 0。
- ExtM 回写正常：`Flush finished. Mode 2, flush 51209 pages ...`；
  `bd_writes` 持续增长，无 I/O error/SCSI/F2FS error。
- 内存：MemAvailable 3.6 GiB，PSI memory `full avg10≈1%`，无 OOM/LMK；
  swap 使用约 12.4 GiB 属当前多后台应用场景，压力指标不高。
- SUSFS 配置重启后仍生效：uname/bootconfig spoof、AVC log spoofing、
  SUS mount 隐藏、logging off；`/data/adb/ksu/.susfs.json` 保持。
- 模块 584 个；`zram`/`zsmalloc`/`node_cache`/`os_cpu_qi`/`mkp`/`cfg80211`
  均加载；`dash_art_tune` v1.4 已正式生效（无 `modules_update` 残留）。
- Wi-Fi 关闭是用户设置（`wifi_on=0`）；临时开启后成功连接 SSID `9529`
  （866 Mbps），随后恢复关闭。WLAN 日志目录仅 `tcpdump.pcap0/` 目录，
  `vendor_tcpdump` stopped，`cnss_diag.conf` bind mount 为 `LOG_PATH_FLAG=0`。
- UFS health `eol_info=0x01`、`life_time_estimation_a/b=0x01` 未变；
  电池 50%、35.4 °C、充电中。
- 仅见两条良性日志：`vold: open /sys/block/zram0/idle error:-1`（idle 为
  只写节点）、Scene 对 dm-71 `mkswap: xwrite: No such file or directory`
  （dm-swapfile 不接受该格式化，ExtM flush 不受影响）。

### 34. 实验性 perf 构建（DASH_PERF=1）：本地编译器行为验证（2026-11-22，构建级）

目标：在不破坏 584 个已加载厂商模块的前提下，做一版可选的全量性能构建。
CI 入口 `kernel-build` 新增 `perf` 布尔输入；`DASH_PERF=1` 合并
`configs/perf.fragment`，默认路径不受影响。

#### 配置取舍

- 关闭仅影响内核自身 instrumentation、且没有 stock `.ko` 导入的项：
  `UBSAN`、`KFENCE`、`INIT_ON_ALLOC_DEFAULT_ON`、`INIT_STACK_ALL_ZERO`、
  `SLAB_FREELIST_HARDENED`。
- 保留（模块依赖其导出符号/ABI）：`KASAN`（34 个模块导入
  `kasan_flag_enabled`）、`FORTIFY_SOURCE`（217）、`HARDENED_USERCOPY`
  （156）、`LIST_HARDENED`（298）、`STACKPROTECTOR`（523）、
  `SHADOW_CALL_STACK`（x18）、`CFI_CLANG`（KCFI typeid）。
- KASAN 运行时默认改为 `KASAN_ARG_OFF`（保留 runtime 与导出符号），
  需要时仍可用命令行 `kasan=on` 覆盖；list.h 的内联检查在实验配置下
  直接返回 true，`lib/list_debug.c` 的导出函数保留。
- 打开未启用的 arm64 Crypto Extensions：SHA3、SM3/SM4 CE（含 BLK/CCM/GCM）、
  NH Poly1305 NEON、AES CCM。

#### 编译器/链接器

- `KCFLAGS`（最后追加，覆盖内核通用 hardening flag）：
  `-march=armv9.2-a+nosve2+nosve+aes+sha2+sha3+sm4+fp16fml`、
  `-mbranch-protection=none`、`-fno-stack-protector`、
  `-fomit-frame-pointer -foptimize-sibling-calls`；无全局 `-O3`。
- `KBUILD_LDFLAGS`（仅 Full LTO）：`--lto-O3`、
  `-enable-ext-tsp-block-placement`、`-enable-split-machine-functions`、
  `-enable-mergeicmps`。

#### 本地验证（非全编）

- `FAST=1 DASH_PERF=1` 实际 kbuild 编译 `mm/slub.o`、`kernel/fork.o`、
  `net/core/dev.o`、`fs/read_write.o`、`drivers/block/zram/zram_drv.o`、
  `crypto/lz4kd/lz4kd_encode.o`、`kernel/panic.o`、`lib/list_debug.o`、
  `lib/string_helpers.o`、`mm/usercopy.o`、`mm/kasan/hw_tags.o`：
  `ubsan=0`、`__stack_chk_fail` 引用=0、`paciasp=0`、`v/z/p` 寄存器=0、
  `__list_*_valid_or_report` 引用=0。
- 模块符号存在：`panic.o` 定义并导出 `__stack_chk_fail`；
  `list_debug.o` 导出两个 report 函数；`string_helpers.o` 导出
  `fortify_panic`；`usercopy.o` 导出 `__check_object_size`；
  `hw_tags.o` 仍导出 `kasan_flag_enabled`，`.data` 中 `kasan_arg=1`
  （`KASAN_ARG_OFF`）。
- `FAST=0 DASH_PERF=1` 配置确认 `CONFIG_LTO_CLANG_FULL=y`；
  `make -n vmlinux` 的命令行包含 `--lto-O3`、ext-TSP、MFS；
  独立 LTO 小样例验证 `ld.lld` 接受这些参数。

#### CI Full LTO 结果（run 44985627545，commit `6665b50`）

- 工作流 `kernel-build`：`fast=false`、`perf=true`、`release=false`；
  成功，23 分 26 秒，未创建/更新 GitHub Release。
- `Image` 47,036,928 B、`Image.lz4` 23,155,441 B（限 67,098,176 B）；
  相比生产 `#1`：Image -647,168 B，Image.lz4 +346,647 B。
- `final-config` 与 `config` 一致：`CONFIG_DASH_PERF_EXPERIMENT=y`、
  `CONFIG_LTO_CLANG_FULL=y`、`UBSAN/KFENCE/SLAB_FREELIST_HARDENED/
  INIT_ON_ALLOC/INIT_STACK_ALL_ZERO` 均关；KASAN/FORTIFY/USERCOPY/
  LIST/STACKPROTECTOR/SCS/CFI 与新增 Crypto CE 均开。
- `check-vendor-modules.py`：`modules=638 kernel_exports=9111
  hard_missing=0 weak_missing=0`。
- `verify-os4-kcfi.py`：13/13 vendor-hook KCFI hash 与 stock 一致。
- vmlinux 符号：`__ubsan_*` 0 个；`__stack_chk_fail` 仍定义并导出，但
  `.text` 中无调用点；`kasan_flag_enabled`、`kasan_mode`、`fortify_panic`、
  `__check_object_size`、两个 list report 函数均导出。KASAN 初始化函数在
  vmlinux 中直接返回（默认 off）。
- 反汇编函数代码无 SVE/SME；`z/p` 正则在 `__kvm_nvhe_$d`/`__pi_$d`
  局部数据符号（literal pool）上命中，属数据误判。`paciasp` 仅 1 处，
  位于 `poly1305_blocks_neon` 汇编（`SYM_FUNC_START` 宏），C 代码已无 PAC。
- MFS pass 已被 LLD 调度（小样例可见 Machine Function Splitter），但
  最终 vmlinux 没有 `.text.unlikely`，本次 profile 未产生实际冷块拆分。
- 构建日志 0 error；2 条 host 工具 `sorttable.c` 未使用变量 warning。

### 35. 非 CPU 硬件加速实机调查（2026-11-22，生产内核 + adb root）

当前实机仍运行生产内核 `6.6.143-4k #1`（SUSFS 伪装 6.6.118），不是本轮实验
内核。调查来源：`/sys/firmware/fdt`、`/proc/config.gz`、`/proc/modules`、
`/proc/crypto`、`/proc/devices`、`/sys/class/*`、`/dev`、`dmesg`。

#### 已启用的非 CPU 加速器

- GPU：`mali_kbase_mt6991_r49`、`mali_mgm`、`mali_prot_alloc`、
  `mtk_gpufreq_wrapper`/`mtk_gpueb`；`/dev/mali0`；
  `devfreq/48000000.mali` 最高 1.612 GHz（空闲 26 MHz）。
- NPU/APU：`apusys`、`apu_top`、`apu_aov`、`sapu`；`/dev/apusys`、
  `/dev/apusys_sapu`；dmesg 有 APU power/IPI 活动。
- Camera/ISP：`mtk_cam_isp8`、`mtk_imgsys_isp8`、`imgsensor_isp8`、
  `seninf`、`camsv`、`mraw`；dmesg 有 ISP/CSI 活动。
- Video：`mtk_vcodec_dec_v2`、`mtk_vcodec_enc_v2`、`vdec_fmt`、
  `mtk_jpeg`/`jpeg_driver`；`/dev/video*`，dmesg 有 VDEC 解码活动。
- Display：`mediatek_drm`、`mtk_disp_sec`、`mdp_drv_mt6991`、
  `mtk_vdisp_v2`、`mtk_disp_notify`；`/dev/dri/card0`，DSI-1 connected，
  DP-1 connector 存在（当前 disconnected），`usb-dp-selector` 已加载。
- Audio DSP：`adsp`、`adsp_v2`、`audio_ipi`、`mtk_afe_external`、
  `snd_soc_mtk_scp_ultra`；`/dev/adsp`、`/dev/snd`。
- SCP/SSPM/MCUPM：`scp`、`sspm_v3`、`mcupm`、`mtk_scp_ultra`、
  `mtk_tinysys_ipi`。
- TEE/虚拟化：`mitee`、`gz_*`、`gzvm`；`/sys/class/tee/tee0`、
  `teepriv0`；`ro.vendor.mtk_svp_on_mtee_support=1`。
- UFS：`phy_mtk_ufs`、`ufs_mediatek_mod_ise`、`ufs_mediatek_dbg`、
  `rpmb`；`queue/crypto/max_dun_bits=64`、`num_keyslots=32`
  （inline encryption 已启用）；`devfreq/16810000.ufshci` 273/499.2 MHz。
- Crypto：`/proc/crypto` 显示 `aes-ce`、`sha1/256/512-ce`、
  `gcm-aes-ce`、`polyval-ce`、`poly1305-neon`、`chacha20-neon`。
- RNG：`/dev/hw_random`（prng_seeder）、`cctrng`、
  `CONFIG_HW_RANDOM_ARM_SMCCC_TRNG=y`。
- PMU：`armv8_pmuv3`、`armv9_cortex_a720`、`armv9_cortex_x4`、
  `arm_dsu_0`，以及 SMMU MPAM/PMCG event sources。
- DMA/IOMMU：4 个 SMMU、12 个 APDMA 通道、CMDQ 模块。
- 连接/外设：`wlan_drv_gen4m_6991_6639_new9gen2`、`bluetooth`、
  `btmtk_uart_unify`、`conninfra`、`connscp`、`gps_scp`/`gps_pwr`、
  `nfc`（`nfc.initialized=true`）、`ccci_*` 调制解调器通道。
- 安全视频：`mtee-svp`/`SecureVideoPath`、`mm-smmu-svp-disp` 均 okay；
  `/dev/dma_heap` 有 `mtk_svp_page-uncached`、`mtk_prot_region`、
  `mtk_tui_region` 等。

#### 未启用/受限项

- **SHA3/SM3/SM4/NH Poly1305/AES-CCM**：生产 `/proc/crypto` 只有
  `sha3-*-generic`（priority 0）、`nhpoly1305-generic`，没有 SM3/SM4；
  实验配置已启用对应 ARM64 CE/NEON 实现。
- **Coresight/ETM/STM**：DT 有 `funnel@d041000`、`etf@d044000`、
  `etr@d07d000` 与 dummy source，但 `CONFIG_CORESIGHT=n`、`CONFIG_STM=n`；
  且没有 CPU ETM4x/STM 节点，开启只能覆盖 TMC/funnel/dummy，profiling
  价值低，未启用。
- **SPE**：`/proc/cpuinfo` 无 `spe`，`CONFIG_ARM_SPE_PMU=n`，硬件/固件
  不暴露，无法启用。
- **MTE**：`/proc/cpuinfo` 无 `mte`，KASAN HW_TAGS 在这台机器上不会激活；
  实验配置保留 KASAN runtime 符号但没有实际 MTE 开销。
- **UFS WriteBooster/HPB**：`/sys/block/sda/device` 未暴露 `wb_*`/`hpb_*`，
  `cdl_supported=0`、`dyn_cap_needed_attribute=0`；属设备/固件/vendor 驱动
  范畴，内核侧没有可切换开关。
- **pKVM**：DT `/pkvm` 为 disable；GenieZone `/hypervisor` okay，
  `gzvm`/`mitee` 已加载，因此不是缺失，只是换了 hypervisor 方案。
- **DT 明确关闭的接口**：USB1/2、外部 PCIe、MMC、Ethernet、
  eDP/DSI1/2、camfe、fan-cooler、IVI、UFCS、`vhost-*`。这些是硬件未
  布线/未使用或虚拟化用途，不建议仅凭 DT 打开。
- **可选但无消费者**：`CRCT10DIF_ARM64_CE`（T10 DIF 未启用）、
  `AEGIS128_SIMD`（AEGIS 未启用）；未加入实验配置。
- **硬件压缩**：未发现内核可见的压缩加速器节点；zram 仍为软件
  `lz4kd`，没有可打开的硬件压缩开关。

结论：GPU/NPU/ISP/VPU/JPEG/VDEC/VENC/ADSP/SCP/TEE/UFS inline crypto
等主要加速器都由 MediaTek 厂商模块提供并已加载；没有发现因内核配置缺失
而整体不可用的高价值加速器。实验内核相对生产内核新增的硬件加速主要是
SHA3/SM3/SM4/NH Poly1305/AES-CCM CE。

### 36. CPU 特性与 HWCAP 实机核对（2026-11-22，生产内核）

- 8 个核的 Features 完全相同；MIDR part 为 4×`0xd81`、3×`0xd82`、
  1×`0xd85`，不存在异构特性差异，`-march=armv9.2-a` 对全部核心一致。
- userspace HWCAP：`0xefffffff`；HWCAP2：`0x801af3ff`。
- HWCAP 已置位：FP/ASIMD/EVTSTRM/AES/PMULL/SHA1/SHA2/CRC32/ATOMICS/
  FPHP/ASIMDHP/CPUID/ASIMDRDM/JSCVT/FCMA/LRCPC/DCPOP/SHA3/SM3/SM4/
  ASIMDDP/SHA512/SVE/ASIMDFHM/DIT/USCAT/ILRCPC/FLAGM/SB/PACA/PACG；
  仅 **SSBS** 未置位（硬件 Features 同样没有 ssbs）。
- HWCAP2 已置位：DCPODP/SVE2/SVEAES/SVEPMULL/SVEBITPERM/SVESHA3/
  SVESM4/FLAGM2/FRINT/SVEI8MM/SVEBF16/I8MM/BF16/DGH/BTI/ECV/AFP/WFXT。
- HWCAP2 未置位：RNG、MTE、SME/SME2 系列、CSSC、RPRFM、SVE2P1、
  MOPS、HBC、EBF16/SVE_EBF16 等。这些与 `/proc/cpuinfo` 的缺失一致，
  属于硬件不提供，不是内核隐藏。
- 内核配置：`ARM64_SVE=y`、`ARM64_MTE=y`、`ARM64_PTR_AUTH(_KERNEL)=y`、
  `ARM64_BTI=y`、`ARM64_USE_LSE_ATOMICS=y`、`ARM64_AMU_EXTN=y`、
  `ARM64_RAS_EXTN=y`、`ARM_PMUV3=y`、`HW_PERF_EVENTS=y`。
- 注意：`CONFIG_ARM64_MTE=y` 但 HWCAP2_MTE 未置位，KASAN HW_TAGS 在
  本机不会激活；`CONFIG_ARM64_BTI_KERNEL` 未开，userspace BTI 可用但内核
  自身没有 BTI；生产内核有 kernel PAC，实验内核用 `-mbranch-protection=none`
  主动关闭了 C 代码 PAC（userspace PACA/PACG 不受影响）。
- 实验内核的 `-march=...+nosve2+nosve` 只影响内核 C codegen；SVE/SVE2
  对 userspace 仍由 HWCAP 暴露，内核本来也不使用 SVE。
- 加速/监控：cpufreq `sugov_ext` 活跃；available 最高
  CPU0 2.4 GHz / CPU4 3.3 GHz / CPU7 3.73 GHz，但当前 policy 上限为
  1.4/1.9/2.0 GHz（厂商 thermal/power 策略，当前电量 34%），不是内核
  未启用；cpuidle 6 个状态；PMU event sources 有 `armv8_pmuv3`、
  `armv9_cortex_a720`、`armv9_cortex_x4`、`arm_dsu_0` 和 SMMU
  MPAM/PMCG。主线的 `ARM_DSU_PMU`/`ARM_SMMU_V3_PMU` 配置虽为 n，但
  厂商模块已注册对应 event source，不算缺失。
- 未启用/不可用：`ARM_SPE_PMU=n` 且硬件无 `spe`；Coresight 只有
  funnel/TMC/dummy、无 CPU ETM/STM 且 `CONFIG_CORESIGHT=n`；CPU MPAM
  未见；RNDR 指令未暴露（硬件 RNG 由 CCTRNG/SMCCC TRNG 提供）。
- 安全侧提示：`spectre_v2` 当前为 “Vulnerable: Unprivileged eBPF enabled”，
  属内核安全配置，不是性能加速缺失。

结论：**userspace 可见的 CPU 特性与硬件一致，没有发现被内核配置隐藏的
CPU 加速能力**；内核侧 LSE/CRC/Crypto CE/PMU 均已启用。剩余差异是硬件
本身没有的 SPE/MTE/SME/CSSC 等，以及有意取舍的 kernel BTI、实验内核
kernel PAC 和 Coresight。

### 37. AnyKernel3 v1.2 刷入中止排查与 kernel-only 修复（2026-11-22，真机只读）

**结论：用户设备没有被写入；AnyKernel3 在 `unpack_ramdisk()` 就 abort 了，
`write_boot()` 从未执行。根因是 dash boot 为 `ramdisk_size=0`，而标准
AnyKernel3 要求 boot 内有 ramdisk。**

#### 现场日志

第三方用户用 Release 的 `dash_art_tune-ak3-v1.2.zip` 刷入，AnyKernel3 输出：

```text
Parsing boot image: [/data/user/0/.../AnyKernel3/boot.img]
HEADER_VER      [4]
KERNEL_SZ       [17317780]
RAMDISK_SZ      [0]
KERNEL_FMT      [lz4_legacy]
No ramdisk found to unpack. Aborting...
```

- `64+0 records` 是把 `boot_a` 读出 64MiB 的只读 dd；`split_boot` 成功。
- abort 在 `ak3-core.sh:160`（`unpack_ramdisk`），位于 `dump_boot()` 内；
  `write_boot()`（repack + `cat boot-new.img /dev/zero > $BLOCK`）未执行，
  KSU 模块安装也在 `write_boot()` 之后，同样未执行。
- `KERNEL_SZ=17,317,780` 与原厂 boot 的 kernel 大小完全一致（本机
  `device-backup/boot_b.img`），说明该设备仍是原厂 boot，这是首次安装。
- `unexpected ASN.1 DER tag` 与 `VBMETA` 是 magiskboot 解析 AVB 的正常输出，
  不是失败原因。

#### 修复

`dash/ak3/anykernel.sh` 改为先 `split_boot`，再按 `$SPLITIMG/ramdisk.cpio`
是否存在分支：有 ramdisk 走 `unpack_ramdisk` + `write_boot`；没有则直接
`flash_boot` 只替换 kernel。该写法与 `third_party/dash-droidspaces` 中已在
dash 实机验证过的 AnyKernel3 模板一致。

#### 只读验证（未写分区）

在设备上用 Release 包内同源的
`third_party/sukisu-patch/AnyKernel3/tools/magiskboot`（770,632 B；用户日志里的
`unexpected ASN.1 DER tag` 即该版本输出）对原厂 boot 执行 `unpack`，把
`kernel` 换成自编 `Image` 后 `repack`：

- 输出 64MiB，`HEADER_VER 4` / `KERNEL_SZ 17,905,953` / `RAMDISK_SZ 0`；
  kernel 与 `out/artifacts/Image.lz4` 字节完全一致。
- 原厂 vbmeta 字节不变（sha256 `67fc0027…`），footer
  `original_image_size == vbmeta_offset == 0x1115000`，与 `repack-boot.py`
  生成的生产 boot 布局（`0x15c2000`、同一 vbmeta）一致。
- 因此 `split_boot` + `flash_boot` 的产物与本机可开机的生产 boot 结构等价；
  仍需一次真机刷入确认才可称为启动验证。

#### 发布命名

Release 的安装包统一写全称 `AnyKernel3`（例如
`dash_art_tune-AnyKernel3-<ver>.zip`），不再缩写为 AK3。

### 38. DASH_PERF 改标准 Full LTO：NoLTO/Full LTO 双双实机启动（2026-11-22，真机）

**结论：移除 `--lto-O3`/ext-TSP/MFS/mergeicmps 后，标准 Full LTO 的 DASH_PERF
内核可以正常启动；此前 Full LTO 的 BPF 加载失败和 mtk_mbraink 崩溃都不再出现。**

#### 构建与产物

- CI run `45000486463`（commit `ebfc285`，`fast=false, perf=true,
  release=false`），23m14s。
- `arch/arm64/Makefile` 的 perf LDFLAGS 已全部移除；`build-inputs.tar.gz`
  内补丁对 `lto-O3|ext-tsp|split-machine|mergeicmps` 的匹配数为 0。
- `final-config`：`CONFIG_LTO_CLANG_FULL=y`、`CONFIG_DASH_PERF_EXPERIMENT=y`。
- `Image` 45,857,280 B；`Image.lz4` 22,288,250 B（sha256 `53120fd3…`），
  远低于 67,098,176 B 上限。
- 封装 boot：以生产 `boot_a` 备份（`d0cdd6ad…`）为底，kernel 字节与
  `Image.lz4` 一致，vbmeta 字节不变，footer 仍为
  `original_image_size=vbmeta_offset=0x15c2000`；boot 镜像 sha256
  `221cad2d…`。

#### 实机启动

- adb 18s 上线，`sys.boot_completed=1`（14s），`bootanim=stopped`。
- `bpfloader` 正常结束（`init.svc.bpfloader=stopped`），logcat 只有良性的
  `taskRename.bpf` 不存在提示，**没有**之前的
  `schedcls_tether_downstream6_ether` EINVAL / CRITICAL FAILURE。
- `mtk_mbraink` 在 23.15s 正常打印 feature enable，未再触发
  `freq_qos_min_notifier_call+0x114` 的 NULL deref（帧指针修复在标准 Full
  LTO 下同样有效）。
- 585 个模块加载；218s 后仍稳定；严格匹配
  `Unable to handle kernel|Internal error:|Kernel panic|Oops:` 无结果；
  KASAN/KFENCE 无运行期输出。

#### 新启用特性复核

- 同配置下 `/proc/crypto` 已注册并优先使用 CE 实现：`sm3-ce`(400)、
  `sm4-ce`(300) 及 ecb/cbc/ctr/cfb/cts/xts/cmac 系列(400)、
  `ccm(sm4)`/`gcm(sm4)`(400)、`sha3-*`(200，generic 0)、
  `nhpoly1305-neon`(200，generic 100)、`ccm(aes)`/`gcm(aes)`(300)、
  `aes-ce`(250，generic 100)。
- `# CONFIG_UBSAN is not set`、`# CONFIG_KFENCE is not set`、
  `# CONFIG_INIT_ON_ALLOC_DEFAULT_ON is not set`、
  `# CONFIG_SLAB_FREELIST_HARDENED is not set`、`CONFIG_INIT_STACK_NONE=y`；
  厂商模块依赖的 KASAN/FORTIFY/USERCOPY/LIST/STACKPROTECTOR/SCS/CFI 仍为 y；
  `CONFIG_FRAME_POINTER=y`。

#### 发布包命名

- `dash_art_tune-AnyKernel3-v1.4.zip`（sha256 `f25b24fc…`）。
- `dash_art_tune-v1.4.zip` 内 `module.prop`：`name=内核附加模块`，说明为简体中文。
- 本轮 CI `release=false`；随后手动发布为 `dash-6.6.143-prod`，见 §39。

### 39. 实验收尾：生产发布、NoMount 重置与教训（2026-11-22，真机）

#### 生产发布

- `dash-6.6.143-prod` tag 已移到 `ebfc285`；Release 标题改为
  「dash 6.6.143 生产版」，正文写明 AnyKernel3/fastboot 两种刷入方法。
- 资产：`Image` 45,857,280 B、`Image.lz4` 22,288,250 B
  （sha256 `53120fd3…`）、`dash_art_tune-AnyKernel3-v1.4.zip`
  （`f25b24fc…`）、`dash_art_tune-v1.4.zip`（`2f5ad5e6…`）、`SHA256SUMS`。
- 旧的 `dash_art_tune-ak3-v1.2.zip` / `dash_art_tune-v1.2.zip` 已从生产
  Release 移除，避免继续下载到会 abort 的旧安装包。

#### NoMount 旧状态重置

- 设备上的 NoMount 模块曾显示 `description=[🚨 Bootloop Prevented] ...`，且
  `/data/adb/nomount/disable` 存在。原因是实验内核阶段的非正常重启触发了
  NoMount 自带的 `bootloop_check()`。
- 已恢复 upstream 描述
  `A metamodule that replaces OverlayFS/MagicMount with VFS path redirection.`，
  删除 `/data/adb/nomount/disable`，未动其 `boot-completed.sh`/LKM 逻辑。
- 重启后 dmesg 显示 `nomount: Injection completed` 与
  `nomount: boot completed safely.`，模块 API 工作正常，未再次 disable。

#### 设备与模块收尾

- 用 `ksud module install` 安装新 `dash_art_tune-v1.4.zip`；重启后
  `/data/adb/modules/dash_art_tune/module.prop` 显示
  `name=内核附加模块`，`modules_update` 已清空。
- 当前设备：生产 DASH_PERF 标准 Full LTO 内核，585 模块，`bpfloader`
  正常，无 Oops/panic；bbr3/ADIOS/lz4kd 正常；KSU root 正常。

#### 教训

1. **AnyKernel3 不能直接用于 ramdisk-less boot**：`dump_boot()` 会无条件
   `unpack_ramdisk()` 并 abort。必须先 `split_boot`，按
   `split_img/ramdisk.cpio` 是否存在分支；没有 ramdisk 时直接 `flash_boot`。
2. **不要覆盖内核的 `-fno-omit-frame-pointer` / `-fno-optimize-sibling-calls`**：
   厂商模块（`mtk_mbraink`）会用 x29 帧链取返回地址，核心函数省略帧指针会
   让模块 NULL deref。
3. **自定义 LTO flags 会破坏 Full LTO 的 BPF 加载**：`--lto-O3`/ext-TSP/MFS/
   mergeicmps 组合下 `schedcls_tether_downstream6_ether` 返回 EINVAL；标准
   Full LTO 正常。
4. **NoLTO + AutoFDO 存在编译器病态**：clang r614150 的
   `llvm::applyFlowInference` 在 `mm/swap.c` 上长时间不收敛；用 kbuild 的
   per-file `AUTOFDO_PROFILE_swap.o=n` 只关闭该文件。
5. **分支与命名**：实验结果及时合回 `main`，不长期保留多分支；发布包写
   `AnyKernel3` 全称，模块显示名与说明使用简体中文。
6. **第三方 bootloop 保护会留下状态**：实验内核非正常重启会让 NoMount 自行
   disable 并改描述；恢复稳定后要清理 `disable` 标记并还原描述。

### 40. 跟随 android15-6.6 分支：6.6.144 重基线 + NoLTO 构建（2026-11-24，构建级）

#### 目标与结果

2026-11-24 按要求把仓库从固定发布 tag 改为跟随 AOSP `android15-6.6`
开发分支，同步全部源码/子模块/工具链，并在新基线上完成 NoLTO 全量构建。
**未刷机**，未发布 artifacts（产物隔离在 `dash/out/dash/`）。

#### 上游版本判定

- `android.googlesource.com` 直连仍不可达；GitLab/GitHub 在该网络下也曾
  长时间不可用，后恢复。
- 同一时刻各镜像的分支头不一致，必须比对后取最新：
  - TUNA `a5c942b8c`（2026-11-23，`Merge tag 'android15-6.6.144_r01'`）→ 采用
  - USTC `9347319`（2026-11-21）→ 落后
  - BFSU `9e7deb2`（2026-11-18）→ 更旧
  - 发布 tag 仍为 `android15-6.6-2026-10_r4`（6.6.143），没有 2026-11 发布
- `versions.env` 改为 `AOSP_BRANCH=android15-6.6` + `AOSP_COMMIT=a5c942b8c`；
  `AOSP_UPDATE=1 make source` 刷新 pin，`AOSP_PIN=1` 冻结。镜像顺序改为
  TUNA → USTC → 上游。
- AutoFDO profile 随 6.6.144 更新，`ACK_AUTOFDO_PROFILE_SHA256` 改为
  `2aa4fc6e…`。

#### 子模块与工具链

| 组件 | 同步结果 |
|---|---|
| BakaSU | `de80463`（main 最新，含 SELinux sid 回归修复） |
| SUSFS | `f98f082`（官方 GitLab `gki-android15-6.6` 分支头，与 pin 相同） |
| NoMount | `6849f00`（master 最新，虚拟 backing path 修复） |
| tcp-brutal | `d2397ff`（master 头，未变） |
| clang | r614150 版本未变，但同版本目录内容更新：刷新到 `main-kernel`
  `74fa19d5` 的 tree `9258d46`（build 16836431） |

#### 补丁重放与适配

- 30 个补丁在 `a5c942b8c` 上重放；唯一冲突为 `fs/f2fs/super.c`：
  上游新增挂载选项 `Opt_resizable_tail_secno`，与 dash `Opt_hybrid` 同位置，
  两者并存解决。
- **BakaSU 新版链接失败（重要）**：新版把 `my_write_context/my_write_access/
  my_setprocattr` 改成 static 并改用 `ksu_patch_text` 运行时 auto hook；
  `susfs_compat.mk` 通过 grep `hooks.c` 里的 `ksu_selinux_hide_running` 判断
  是否存在“手动 hook”。旧 AOSP 侧集成仍在，触发手动 hook 分支却引用已不存在的
  符号，`vmlinux` 链接报 undefined。解决：回退我们新增的
  `security/selinux/hooks.c` / `selinuxfs.c` 改动（保留 `avc.c` 的 SUSFS
  AVC 日志伪装），让 BakaSU 走 auto hook；映射表同步移除这两个文件，补丁
  文件数 145→143。
- **ADIOS 更新**：EVONIX 自调查快照 `3aca65c` 后新增 3 个 ADIOS 修复
  （starvation recovery、Tier-1 计数并发、pq1 reset 的 `pq_lock`），取
  `901a0cf` 的 `block/adios.c` 全量替换（diff 仅 5 处，均在 dispatch 路径）。
- 参考仓库其余检查：WK-P `70c394f`、GKID `ef6c99d` 与快照相同；WK BBRv3
  15-6.6 补丁最后更新于 2026-06-24；`lakitu12/kernel_dash_droidspaces` 新提交
  主要是 ACK 2026-10_r3 迁移、CI/docs、trusty-rescue 与资源限制探针关闭，
  其 hook export 结论与我们现有 decl-only TU 方案一致，无需采纳。

#### 构建结果

- `FAST=1`（NoLTO）+ AutoFDO + MLGO + A720 tune，**4m17s**，exit 0，
  `warning:` 计数 0。
- 版本 `6.6.144-4k`。
- `Image` 38,943,232 B，SHA256
  `589643bf0faf46489528f0ae52d0430334622f8be990adb04fe7bfbeb731c4b0`。
- `Image.lz4` 18,395,427 B，SHA256
  `47b2cbcd8a5d41cba4b59d6db9cf30f4bd293da6b157bb8e89c2ba9e934ee046`。
- `vmlinux` 181,397,160 B；`vmlinux.symvers` 550K、9112 个导出符号。
- OS4 KCFI：13/13 原型哈希与 stock 一致。
- 厂商模块静态核对：638 个模块，`hard_missing=0 weak_missing=0`。
- `.config`：`CONFIG_LTO_NONE=y`、`CONFIG_AUTOFDO_CLANG=y`、
  `CONFIG_DASH_MLGO_REGALLOC=y`、`CONFIG_DASH_ARM64_TUNE_A720=y`。

#### 教训

1. 国内镜像不是同一时刻的快照：跟随移动分支时必须比对多个镜像的 head，
   并记录 commit；本次 TUNA 比 USTC/BFSU 新 1–5 天。
2. 分支跟随后 AutoFDO profile 与代码一起变化，profile 哈希必须同步更新，
   否则 configure 会按设计拒绝构建。
3. 子模块升级不是“只换 SHA”：BakaSU 移除手动 hook 导出后，AOSP 侧旧调用
   会造成 vmlinux 链接失败；升级后要按上游 compat 探测逻辑重新确认 hook 归属。
4. NoLTO 构建快但依赖增量对象；出现链接错误时应先 `grep undefined symbol`
   定位类别，不要直接全量重编。

#### 40.1 同日后补：EVONIX stable 回移与运行时能力（未重编）

- **回移来源**：EVONIX `hyperos/ksu-susfs`（tip `901a0cf`，基于 6.6.144）。
  逐补丁 `git apply --check` 后按上游时序合并：
  - UDP：`efef513`（tunnel segmentation UAF）
  - IPv6：`180b3a5`（`ipv6_find_hdr()` 越界）、`5780267`（`SEG6_ATTR_DST`
    长度）、`9ff62f1`（`skb_checksum_setup_ipv6()` pull 下溢）
  - DAMON：`a65fe34/eaf86c5/8b524b6/06a6377/c38ab6f/783936f/bc5352d/79e82f4`
    （另有 `74d90fa/c0ead64/fa02385` 已被 6.6.144 基线收录）
  - writeback：`3bfa5fe/5a4d6f3/a5c927f/8384a54/c9c6c96`，ext4
    writeback `6bebd13`；TLB `b6bb0e7` 已被 6.6.144 基线收录。
  - 18 个补丁按序全部 clean apply；新增 `180-stable-backports`（5 个补丁、
    13 个文件），总序列 35 补丁/156 文件，干净重放通过。
- **KMI 处理**：writeback 组新增 `bdi_writeback.switch_work/switch_wbs_ctxs`。
  为尽量不移动既有字段，两个字段已从 `offline_node` 后移到既有 union 之后
  （既有命名字段偏移不变，仍记 KMI 观察项）。
- **ADIOS IO_PRIO**：补上 EVONIX Kconfig（`config EVONIX_IO_PRIO`，default y）
  并在 `features.fragment` 设 `=y`；同日按机主要求把 ADIOS、BBR3、fq 设为内核默认（`MQ_IOSCHED_DEFAULT_ADIOS=y`、`CONFIG_DEFAULT_TCP_CONG="bbr3"`、`CONFIG_DEFAULT_NET_SCH="fq"`），附加模块改为检测到已是默认值时跳过。
- **默认策略**：ADIOS（`MQ_IOSCHED_DEFAULT_ADIOS`）、BBR3
  （`DEFAULT_TCP_CONG="bbr3"`）、fq（`DEFAULT_NET_SCH="fq"`）、
  zram lz4kd（`ZRAM_DEF_COMP_LZ4KD`）设为默认；附加模块检测到已生效时跳过。
  sing-box 的 TUN/TPROXY/mangle/策略路由/BPF/tc/WireGuard 原本具备；
  **nftables 按机主要求未引入**。
- **运行时配置**：新增并经 `make config FAST=1` olddefconfig 验证为 `=y`：
  `SECURITY_LANDLOCK`（ABI v3）、`RSEQ`、`HUGETLBFS`/`CGROUP_HUGETLB`、
  `CGROUP_DEVICE`、`VXLAN`、`VHOST_NET`。
  **按机主要求回退**：`NF_TABLES`/`NFT_*` 与 `BRIDGE_NETFILTER` 保持关闭
  （Docker 仅走 iptables-legacy；sing-box 走 xt/TPROXY 或 TUN）。
  `CFS_BANDWIDTH`/`CGROUP_PIDS` 保持关闭。
- **AFDO 核对**：AOSP dev tip `a5c942b8c` 的
  `android/gki/aarch64/afdo/kernel.afdo` blob 与 afdo 更新提交 `9347319`
  完全相同（`415d6c49…`），即 6.6.144 最新预制 profile；本地 SHA256
  `2aa4fc6e…` 已是该文件，无需更换。
- **Re:Kernel**：官方支持 GKI 6.6.x（LKM 11.5），本内核已具备
  `MODULES/BTF/BPF_SYSCALL/kprobes/netfilter` 与 vendor-ko-compat，可直接
  加载其 LKM 或 eBPF 变体；不内建（其初始化/Netlink 服务属于外部模块）。
- **状态**：以上均**未编译、未刷机**；现有 `out/dash` 产物对应较早的
  30 补丁配置。

### 41. 6.6.144 花屏重启定位：原厂 ABI 对齐（2026-11-24，真机）

#### 现象

6.6.144 基线上的四个构建全部“花屏后重启、无启动动画”：CI `7391add`
（35 补丁 + 新运行时配置）、`test-noadios`（关闭 ADIOS 默认与 IO_PRIO）、
`fix-rseq`（关闭 RSEQ）、`no-wb`（再摘除 writeback 回移 0004）。而同一
6.6.144 基线的 30 补丁、旧配置对照构建可正常启动，pstore/ramoops 无记录
（更像看门狗复位而非 panic）。

#### 方法：直接读工厂镜像的 BTF

`/storage/emulated/0/Download/boot.img`（原厂，SHA256
`f8f0de691b66b22f45ed102b88416267b327841a4267c88a562788d5f39f2b3c`）解出
arm64 Image 后，在偏移 `24222976` 找到唯一一段 BTF（6,127,622 B，SHA256
`5cf08b333a9e4e20b15b67e104d815c5b290417f6b02863c27290aaff931f8b2`），
按 BTF 规范解析出原厂结构布局；各次构建的 `vmlinux` 用 `pahole`/BTF 对照。

原厂关键值：

| 项 | 原厂 |
|---|---|
| `task_struct` | 4800 |
| `android_vendor_data1` 偏移 | 3008 |
| `android_oem_data1` 偏移 | 3520 |
| `cgroup` | 1920（7 个控制器） |
| `bdi_writeback` / `backing_dev_info` | 904 / 1336 |

#### 两处 ABI 破坏

1. **`CONFIG_RSEQ`（连带 `SCHED_MM_CID`）**：`task_struct` 4800→4864、
   vendor data 3008→3064、OEM data 3520→3576。`mi_game.ko`
   `__get_mi_task_struct` 反汇编显示硬编码 `task+0xdc0`(3520) 写 magic、
   `task+0xdc8` 存指针（正是 OEM data 槽），偏移漂移后会写进内核 vendor
   data 尾部。
2. **`CONFIG_CGROUP_DEVICE` + `CONFIG_CGROUP_HUGETLB`**：`cgroup`
   1920→1984，且 `enum cgroup_subsys_id` 编号变化。原厂 7 个控制器为
   `cpuset0 / cpu1 / cpuacct2 / io3 / memory4 / freezer5 / net_prio6`；
   `devices` 插在 `memory` 之后、`hugetlb` 在 `net_prio` 之后，导致
   `freezer` 5→6、`net_prio` 6→7。厂商预编译模块用 stock 常量做
   `task_css(task, freezer_cgrp_id)` 之类的内联访问时会拿到错误的
   `cgroup_subsys_state`。

#### 二分结果（每次一个变量）

| 变体 | 与对照的差异 | 结果 |
|---|---|---|
| `out/dash` 对照 | 30 补丁、旧配置 | **正常启动** |
| `out/fix-rseq` | +回移、+新配置，关 RSEQ | 花屏重启 |
| `out/no-wb` | 同上去掉 writeback 回移 0004 | 花屏重启 |
| `out/no-cg` | 再关 `CGROUP_DEVICE`/`CGROUP_HUGETLB` | **正常启动** |

`no-cg` 的六项 ABI 全部与原厂一致（`task_struct` 4800 / vendor 3008 /
OEM 3520 / `cgroup` 1920 / `bdi_writeback` 904 / `backing_dev_info` 1336），
实机正常开机。结论：**根因是配置把原厂 ABI 改坏，且以 cgroup 子系统编号
为主**；`CONFIG_RSEQ` 同时修掉（它是真实的 task_struct 破坏，只是不是本轮
唯一原因）。

#### 处置

- 保持关闭：`CONFIG_RSEQ`、`CONFIG_SCHED_MM_CID`、`CONFIG_CGROUP_DEVICE`、
  `CONFIG_CGROUP_HUGETLB`。相应地从 `features.fragment` 与 `configure.sh`
  的 required 列表移除。
- writeback 回移 0004 暂不启用：它会让 `bdi_writeback` 904→960、
  `backing_dev_info` 1336→1392，与“ABI 对齐原厂”冲突；除该补丁外的
  UDP/IPv6/DAMON/ext4 回移保留（当前序列 34 补丁）。
- 新增门禁：`dash/scripts/check-abi.py` + `dash/configs/abi-baseline.json`，
  `build.sh` 在生成 `Image.lz4` 后自动运行；`task_struct`（大小、vendor
  data、OEM data）、`cgroup`、`bdi_writeback`、`backing_dev_info` 为硬门禁，
  `kmem_cache` 为软观察项。

#### 生产构建的性能开关（机主要求）

关闭：`UBSAN`、`UBSAN_TRAP`、`INIT_ON_ALLOC_DEFAULT_ON`、`KFENCE`（含
`KFENCE_DEFERRABLE` 要求从 configure 移除）、`SLAB_FREELIST_HARDENED`、
`SLUB_DEBUG`。代价是失去这些运行期检测/加固，热路径少掉分支与额外清零；
`kmem_cache` 布局会因 `SLAB_FREELIST_HARDENED`/`SLUB_DEBUG` 关闭而变小，
记入软门禁观察（厂商模块只持有 `kmem_cache` 指针）。

#### 教训

1. 任何“看起来只是开个功能”的配置都要先跑 ABI 门禁：`task_struct` 字段、
   cgroup 控制器数量都会直接破坏预编译厂商模块。
2. 原厂 ABI 必须从工厂镜像自身取，而不是“用 stock.config 重建一个”：
   BTF 布局还受编译器/补丁影响。
3. 花屏+看门狗复位且 pstore 为空时，优先按 ABI 破坏/早期死锁排查，
   二分时要保证每次只动一组变量。

#### 41.1 生产构建与实机验证（2026-11-24）

按机主要求用生产全优化配方本地构建并刷机：

- 配方：`LTO_CLANG_FULL` + MLGO regalloc advisor + ACK 预制 AutoFDO +
  A720 tune；34 补丁（writeback 0004 仍禁用）；ABI 对齐原厂的配置。
- 构建：`Image` 47,626,752 B（`d158e0a0…`）、`Image.lz4` 22,724,893 B
  （`4a5d2672…`）、`boot.img` 67,108,864 B（`e12ff624…`）；零 warning；
  `check-abi.py` 六项硬校验通过（`kmem_cache` 240≠248 软偏差）；
  KCFI 13/13、638 模块 `hard_missing=0 weak_missing=0`。
- 刷入 `boot_a` 后正常开机，`/proc/version` = `6.6.144-4k #15`。
- 开机后核查：
  - `dmesg` 无 `BUG:`/`WARNING:`/panic/`brk #0x8228`/`Unknown symbol`/
    `module verification failed`/rcu stall；`avc: denied` 0 条。
    （上一版 6.6.143 日志里有 2 条 `WARNING:`——`proc_register` 重复注册与
    eBPF Spectre 提示；本版 `proc_register` 那条不再出现。）
  - 584 个模块加载，`node_cache`/`os_cpu_qi`/`mtk_mbraink`/`cam_fs`/
    `mi_game`/`task_turbo` 均在；taint 组合 `G O` / `G W O` / `P W O`
    与上一版生产一致（`W` 来自 `cam_fs` 模块 init 返回 1 的既有提示）。
  - `landlock: Up and running`；LSM 链
    `capability,landlock,selinux,bpf,baseband_guard,integrity`；
    KernelSU `lsm_hook` 正常 patch。
  - `cc=bbr3`；`sdc scheduler=none [adios] mq-deadline kyber bfq cpq`；
    `io scheduler adios registered`；zram0 swap 正常建立。
- 发现并修复：实机 `dash_art_tune` 仍是旧 v1.4，启动时把
  `net.core.default_qdisc` 写回 `fq_codel` 且没有 4 个 TCP sysctl。已构建
  v1.5（`fq` + sysctl + 幂等）并用 `ksud module install` 安装（下次重启
  生效），同时手动应用当前值：
  `tcp_mtu_probing=1`、`tcp_ecn=1`、`tcp_slow_start_after_idle=0`、
  `tcp_notsent_lowat=16384`、`default_qdisc=fq`。
- 未做：suspend/resume、长时压力、性能/功耗 A/B（本轮只验证启动与错误面）。

#### 41.2 内存扩展 dm 回写退化为 loop 的根因（2026-11-24，真机）

- 现象：`backing_dev=/dev/block/loopNN`（16 GiB loop over
  `/data/extm/extm_file`），而 6.6.143 生产日志里是
  `ExtM: setup backing device /dev/block/dm-71`。
- 取证：从 `system_perf_init` 反汇编出 dm 优先/loop 回退逻辑；自建
  FIEMAP 探针测得文件 944 个 extent（2 MB–1.9 GB、全部按 512B 对齐、
  flags `0x1088`）——均远低于二进制的 50000 上限，extent 检查通过。
- 关键日志（`logcat -s PerfInit`）：
  `Failed write to /dev/sys/fs/by-name/userdata/gc_pin_file_thresh:
  Invalid argument`。
- 源码对比（本地 AOSP tag `android15-6.6-2026-10_r4` vs 6.6.144）：
  - 6.6.143：`strcmp(a->attr.name, "gc_pin_file_threshold")`（拼写错误，
    永远不匹配实际属性 `gc_pin_file_thresh`），写入落到通用 setter，
    4294967295 被截断成 65535；
  - 6.6.144：拼写修正为 `gc_pin_file_thresh`，于是
    `t > MAX_GC_FAILED_PINNED_FILES(USHRT_MAX)` → `EINVAL`。
- 验证：设备上 `echo 4294967295 > gc_pin_file_thresh` 返回失败，
  `echo 65535 > ...` 成功并与当前值一致。
- 结论：这是 6.6.144 上游 f2fs 拼写修复引起的**厂商用户态兼容性回退**，
  不是 ABI 问题；回写功能本身仍可用，只是从 dm-linear 退化为 loop。
  可选修复：在 `gc_pin_file_thresh` 分支把超限值截断为 `USHRT_MAX`。

##### 41.2.1 兼容补丁（2026-11-24）

在 `fs/f2fs/sysfs.c` 的 `gc_pin_file_thresh` 分支把超限值截断为
`USHRT_MAX`（不再返回 `EINVAL`），代码内带 `DASH-EXTM-COMPAT` 标记与移除
条件；补丁由 `patches/060-f2fs-xiaomi/0001-f2fs-xiaomi-features.patch` 承载，
`make gen-patches` 校验通过（34 补丁/152 文件）。重建生产 Full LTO 内核后
需复核：`backing_dev` 恢复为 `/dev/block/dm-71`，且 `logcat -s PerfInit`
不再出现 `gc_pin_file_thresh: Invalid argument`。

##### 41.2.2 验证结果（2026-11-24，真机 #16）

- 构建：`Image` 47,626,752 B（`fdf3b294…`）、`Image.lz4` 22,724,910 B
  （`206d66a3…`）、`boot.img` 67,108,864 B（`7e36a974…`）；ABI 六项硬校验
  通过（`kmem_cache` 240 软偏差）、KCFI 13/13、638 模块
  `unresolved_hard=0/unresolved_weak=0`、零 warning。
- 刷入后 `/proc/version` = `6.6.144-4k #16`，正常开机。
- `dmesg`：`ExtM: setup backing device /dev/block/dm-71`（不再是 loop），
  无 panic/BUG/WARNING/模块加载错误。
- `echo 4294967295 > /sys/fs/f2fs/dm-67/gc_pin_file_thresh` 返回 0，
  读回 65535；`PerfInit` 日志不再出现 `Invalid argument`。
- `dash_art_tune` v1.5 已在本次重启后生效：`tcp_mtu_probing=1`、
  `tcp_ecn=1`、`tcp_slow_start_after_idle=0`、`tcp_notsent_lowat=16384`、
  `default_qdisc=fq`、`cc=bbr3`。

### 42. #16 生产版整机健康检查（2026-11-24，真机）

对象：`6.6.144-4k #16`（Full LTO + MLGO + AutoFDO + A720 tune + ExtM
兼容补丁），`boot_a` 为 `7e36a974…`。检查时开机约 3 分钟、机主正在使用
（Bilibili，load 18.9）。

#### 内核日志（dmesg 67486 行）

| 项 | 结果 |
|---|---|
| `Kernel panic` / `Internal error` / `Unable to handle` / `Oops` / `SError` / `MCE` / `brk #0x8228` | 0（`Oops`/`SError` 的计数是 `mtdoops`/`FSERROR` 子串误匹配） |
| `BUG:` / `WARNING:` | 无内核 BUG；唯一 `WARNING:` 是 GPS 驱动 `POS_CHECK` 的厂商提示 |
| `rcu stall` / `hung task` / `soft lockup` / OOM / `page allocation failure` | 0 |
| `I/O error` / `F2FS-fs ... error` / `EXT4-fs error` / `device-mapper: error` | 0 |
| 模块：`Unknown symbol` / `module verification failed` / `invalid module format` | 0 |
| `avc: denied` | 0 |
| `Call trace:` | 12 处，全部是厂商 `dump_stack()`（`cmdq_proc_create` 重复 proc 目录、`cam_fs` init 返回 1），与上一版一致 |
| `FSERROR`（fs3002 触觉芯片 i2c 读 ID 失败） | 2 条，`#15`/上一版同样 2 条，属基线行为 |

#### 模块与 ExtM

- `/proc/modules` 584 个；`node_cache`/`os_cpu_qi`/`mtk_mbraink`/`cam_fs`/
  `mi_game`/`task_turbo` 均在。
- `ExtM: setup backing device /dev/block/dm-71` 出现两次（12.7s 由
  `system_perf_init` 建立；42.9s Scene 重置 zram 后恢复），均为 dm。
- zram0 swap 16 GiB 建立；`SwapFree≈SwapTotal`（几乎未使用）；
  `xswapd0` pid 370；`memory.xswapd.quota≈7 GiB`。
- `Memory.xswapd.umrenable=0`、`/sys/fs/pstore` 无新记录。

#### 内存 / 温度

- `MemAvailable≈7.9 GiB`、`Cached≈7.0 GiB`；`free` 里的 “free 121 MB” 是
  缓存占满的正常表现。
- logcat 里 `lowmemorykiller: Attempt to wait for a kill...` 是开机期厂商
  lmkd 状态提示，实际 `lmkd Kill` 计数为 0。
- 电池 55%、32.4 °C、状态充电中（机主在用手机，负载不代表待机）。

#### 运行时配置

- `/proc/config.gz`：`LTO_CLANG_FULL`/`AUTOFDO_CLANG`/`DASH_MLGO_REGALLOC`/
  `DASH_ARM64_TUNE_A720`/`SECURITY_LANDLOCK`/`VXLAN`/`VHOST_NET` = on；
  `RSEQ`/`CGROUP_DEVICE`/`CGROUP_HUGETLB`/`UBSAN`/`KFENCE`/`SLUB_DEBUG`/
  `SLAB_FREELIST_HARDENED`/`INIT_ON_ALLOC_DEFAULT_ON` = off。
- SELinux `Enforcing`；`ro.boot.verifiedbootstate=green`（SUSFS spoof）。
- `dash_art_tune` v1.5 日志显示全部幂等命中：
  `bbr3/fq already kernel defaults`、`tcp sysctls already applied`、
  `sdc scheduler already adios`。

#### logcat 噪声（均为既有厂商项）

相机 HAL（`HalIspPluginC3DTBL`/`mtkcam`）、`system_server setState` 时间戳、
`TEES` 找 TA 路径、`libsensor-parseRGB`、`libPowerHal notifyWriteFail`、
`MI-SF` 图层检查、`ComNxpNfc` 扩展缺失等，与内核无关。

原始日志：`dash/out/evidence/20261124-6.6.144-final/`
（`final-dmesg.txt`、`logcat-ef-top.txt`、`system.txt`、`extm-modules.txt`）。

### 43. BBR3 实机有效性与收益测量（2026-11-27，真机 + 受控 netns 链路）

对象：`6.6.144-4k #16`（`boot_a` `7e36a974…`），adbd 已获 `ksu` root。
机主怀疑 BBR3 工作不佳但缺证据，本次用受控链路量化。

#### 结论（先看这张）

| 场景 | bbr3 | bbr | cubic |
|---|---|---|---|
| 20 Mbit / 51 ms RTT，无丢包（15s） | 22.7 / 24.7 MB | 35.9 / 35.2 MB | 4.7 / 5.4 MB |
| 同上，前向路径 1% 丢包（15s） | 28.9 / 25.8 MB | 32.8 / 33.3 MB | 7.4 / 6.7 MB |
| 20 Mbit / 203 ms RTT，0.5% 丢包（15s） | 29.6 / 30.6 MB | 32.0 / 31.2 MB | **1.7 / 6.7 MB** |
| 100 Mbit / 51 ms RTT，无丢包（12s） | 131 MB | 131 MB | 139 MB |
| 满速时注入 RTT 探针（基线 51 ms） | **68 ms 平均 / 120 ms 最大** | 81 / 114 ms | **792 / 1824 ms** |

BBR3 **工作正常且有实际收益**：长 RTT + 丢包链路吞吐是 cubic 的 5–18 倍，
bufferbloat 下延迟比 cubic 低一个数量级，延迟表现略优于老 BBR。
唯一确定的短板是**吞吐比老 BBR 低约 10–30%**，见“缺陷定位”。

#### 实验方法

热点路径不可用作证据：PC 经 `ap0` 走的是**转发**，不产生手机本地 TCP，
热点快慢完全测不到 BBR3（PC 侧 cc 是 `bbr`）。实测该 2.4 GHz/20 MHz 链路
`tx retries` 从 4992 涨到 8717、`rx drop misc` 递增，同算法重复波动
1.5→49 MB，噪声压过算法差异。

改用内核自带 `veth` + `netem` 在手机内部建 netns 受控链路（不碰
`ap0`/`ccmni4`，热点与电脑网络全程未受影响）：`ns1:veth1` ↔ `ns2:veth2`，
双向 netem 设 delay/rate/loss，两侧关闭 veth GSO/TSO/GRO 使 netem 按
真实报文丢包。每次 `iperf3 -C <cc>` 指定算法（非 root 也可，`ksu` 下验证
`-C nosuchcc` 报错说明 `-C` 真实生效），交替执行多轮并取重复值。

#### 缺陷定位：bbr3 带宽估计被丢包压低且恢复不满

20 Mbit / 51 ms / 1% 丢包下连续 36s 采样 `ss -tin`（`bw:` 为 BBR3 的
`bw_lo` 上下界合成估计）：

| 时刻 | bbr3 `bw` | bbr `bw` |
|---|---|---|
| 5s | 19.3 Mbit | 19.6 Mbit |
| 10s | 19.4 | 19.4 |
| 15s | **13.8** | 19.4 |
| 20s | 17.3 | 19.5 |
| 25s | 16.5 | 19.5 |
| 30s | 14.9 | 19.6 |

bbr3 反复被拉低到 13.8–17.3 后只部分爬回；bbr 钉在链路容量 19.4–19.6。
同时 bbr3 的重传数反而更少（311–361 vs 424–455 包 / 15s），说明它是在
丢包触发的 `inflight_lo`/`bw_lo` 乘法收缩（`bbr_loss_lower_bounds`，
`bbr_beta=30%`）后**主动压低发送速率**，而非丢包自身造成。源码位置
`common/net/ipv4/tcp_bbr3.c` 的 `bbr_adapt_lower_bounds()` /
`bbr_loss_lower_bounds()`。

已排除的干扰项：`tcp_plb_enabled=0`；`TCP_ECN_LOW` 只能由路由 metric
`RTAX_FEATURE_ECN_LOW` 置位（`tcp_minisocks.c:437`、`tcp_output.c:363`），
本机未设置，故 `bbr_can_use_ecn()` 恒假、ECN 收缩路径不会被误触发；
netem 不做 CE 标记。

#### ECN：内核链路正常，但 bbr3 的 ECN 发送端逻辑默认不生效

结论分三层，不要混为一谈。

**① ECN 协商与 CE 投递正常（实测）**。`tcp_ecn=1` 时握手 SYN 为
`Flags [SEW]`、SYN-ACK 为 `[S.E]`、后续数据 `tos 0x2 ECT(0)`（tcpdump 抓
`veth` 验证）。netem `loss N% ecn` 标记的 CE 也能到对端并回显：24s 传输中
发送端 `TCPDeliveredCE` 增量 26000+（注意该计数器是**发送端收 ECE ACK**
的统计，读接收端会一直是 0，笔者第一轮就读错了）。

**② bbr3 的 ECN 收缩逻辑在本机永不启用（代码 + 实测双向确认）**。
`bbr_can_use_ecn()` 要求 `ecn_flags` 同时有 `TCP_ECN_OK` 和 `TCP_ECN_LOW`
（`tcp_bbr3.c:301`，与 WK 上游补丁 707 行完全一致，非本仓改动）。
`TCP_ECN_LOW` 的唯一置位点是 `tcp_set_ecn_low_from_dst()`，要求路由 metric
带 `RTAX_FEATURE_ECN_LOW`（`tcp_output.c:363`、`tcp_minisocks.c:437`）；
而 `iproute2` 的 `features` 只接受 `ecn`，`features ecn_low` 直接报
`value not valid`，内核也无对应的 per-route 配置入口。因此 `ecn_eligible`
恒为 0 → `ecn_alpha`/`bbr_ecn_lower_bounds()`/`bbr_ecn_cut()` 整条路径
不执行（这也与 §43 前面「ECN 收缩不会误触发」的判读一致）。

**③ 因 ②，实测中 bbr3 对 CE 不反应，HTCP 等价性也未受影响（实测）**。
在 20 Mbit/51 ms 链路上把前向 netem 从 0% 改到 `loss 10% ecn`（只标 CE、
不丢包），三条流 24s：

| cc | 吞吐 | 发送端 CE 增量 | 末态 |
|---|---|---|---|
| cubic | 22.6 / 22.5 MB | 6132 / 6115 | `cwnd:2 ssthresh:2`，被 ECE 打到停摆 |
| bbr3 | 53.4 / 52.1 MB | 26796 / 26881 | `cwnd:178`、`bw:19.5Mbps`，**不受影响** |
| bbr | 52.0 / 53.5 MB | 26424 / 27646 | `cwnd:190`、`bw:19.4Mbps`，不受影响 |

cubic 的 ECE 响应正常工作（窗口从 26 缩到 2），证明“CE 确实到了并被处理”；
bbr3 与 bbr 表现一致（CE 增量相近，吞吐都在线速），说明 bbr3 把 CE 当噪声
忽略——符合 ② 的判读，即 ECN 发送端逻辑未启用。

**判断**：这是 **WK 上游的设计取舍**（`TCP_ECN_LOW` 需要网络侧配合下发
路由 metric，典型是 Google 数据中心/部分 ISP），不是本仓引入的缺陷。
对日常使用的实际影响是：**bbr3 不会利用 ECN 提前降速**，在支持 ECN 的
AQM 链路上拿不到 ECN 相对丢包的优势；但同时也不会像 cubic 那样被 ECE
打到 `cwnd:2`。若将来要让 ECN 生效，需要 L2/L3 下发 `RTAX_FEATURE_ECN_LOW`
（本机无该入口），或改 `bbr_can_use_ecn()` 放宽到仅 `TCP_ECN_OK`——后者属
行为变更，需重新评估并与上游偏离度一起记录。

**补充：还有一道比 `TCP_ECN_LOW` 更硬的 5 ms 门槛（2026-11-27 静态核查）**。
即使拿到 `TCP_ECN_LOW`，`ecn_eligible` 仍要求
`(min_rtt_us <= bbr_ecn_max_rtt_us || !bbr_ecn_max_rtt_us)`，而
`static const u32 bbr_ecn_max_rtt_us = 5000`（5 ms）。该值在**三份独立来源
完全一致**：`gkid/kernel-patches/bbrv3/bbrv3.patch:2118`（Google 原始）、
`wk-patches/.../android15-6.6.patch:598`（WK backport）、
`.refs/evonix/net/ipv4/tcp_bbr.c:267`（EVONIX）。即 **Google 原始设计**，
非 WK 改动、非本仓改动。手机到任何远端 RTT 均 ≥20 ms（本报告实测链路
51/203 ms），恒不满足 → bbr3 的 ECN 拥塞响应在本机永远不启用。
`bbr_param(sk,name)` 展开为 `static const` 且全文件无
`module_param`/`proc_create`/`debugfs_create`，`TCP_CONG_BBR3=y` 内建，
**没有任何运行时旋钮**可绕过。另经 PC netns 实测确认：`iproute2` 的
`features` 只接受 `ecn`，但原始 netlink 写 `RTAX_FEATURES=0x20` 可成功下发
（`ip route show` 显示 `features 0x20`），故 `TCP_ECN_LOW` 这一层可绕过、
5 ms 这一层不可绕过。

#### Westwood 对比（2026-11-27，同链路实测）

机主问「Westwood 会不会比 bbr3 更好」。用 `tbf`(20 Mbit, 32 KB burst,
74 KB 队列) + `netem` 25 ms 建真实瓶颈，双向关 GSO/TSO/GRO，
`iperf3 -t 16~20`：

| 场景 | bbr3 | westwood | bbr | cubic |
|---|---|---|---|---|
| 51 ms RTT 干净 | 35.7–40.4 MB | 41.4–46.4 MB | 35.8–40.4 MB | 43.4 MB |
| 51 ms + 0.5% loss | 37.8 MB | 25.7 MB | 40.3 MB | 11.1 MB |
| 51 ms + 10% loss | 7.8 MB（retr 670） | **2.0 MB（retr 157）** | 44.2 MB（retr 3462） | — |
| 203 ms + 0.5% loss | 30.2 MB | **7.8 MB** | 30.5 MB | 11.7 MB |
| 满速时 ping（51 ms 基线） | 62–71 ms 平均 | **50.1–50.9 ms（几乎不增）** | 90–97 ms | 863–979 ms |

判读：

- **吞吐**：干净链路 westwood 与 bbr3 实为同一水平（约 18.7–18.9 Mbit/s，
  都打满 20 Mbit 管道；`--json` 核对 westwood `retransmits=0` 且
  `sum_sent==sum_received`）。**带丢包时 westwood 全面差于 bbr3**，
  10% 丢包下只有 2.0 MB vs 7.8 MB，高 RTT 下 7.8 MB vs 30.2 MB。
- **延迟**：westwood 的 `min_rtt`/`ping` 几乎不增长，是它最突出的优点；
  但同一时刻 `ss` 显示 `rtt:1781ms`、`unacked:4039`、`cwnd:5930`，
  说明它靠**极大窗口塞满队列**换取“采样 RTT 不变”，队列占用其实很高。
  这个矛盾表明 westwood 的低延迟读数不能等同于低排队。
- **结论**：**Westwood 不比 bbr3 好**。它的收益只在无损短 RTT 链路的
  延迟读数上，代价是丢包和高 RTT 下吞吐塌陷（正是手机/跨境场景）。

#### 清理与当前状态

netns 已删除（`e1`/`e2`/`w1`/`w2`）、`/data/local/tmp/` 测试脚本与 pcap 已清理、
PC 侧 iperf3 已停止；手机 `tcp_congestion_control=bbr3`、
`default_qdisc=fq`，`ap0`/`ccmni4` qdisc 未改动（`mq`+`fq` 原样），
电脑热点连接全程未断。netns 内的 `tcp_ecn=1/2` 设置随 netns 删除一并
消失，主命名空间 `tcp_ecn=1` 未改动。

原始日志：`/tmp/bbr_*.sh`、`/tmp/hotspot_ab.sh`、`/tmp/hi_rtt.sh`、
`/tmp/ecn*.sh`、`/tmp/cecnt.sh`
（PC 侧脚本副本，手机侧 `/data/local/tmp/` 已清理）。

### 44. 小米 SmartCache / MultiCache 与 MGLRU 的关系（2026-11-27，真机）

对象：`6.6.144-4k #16`（`boot_a` `7e36a974…`），OS4.0.4.0，
`adb root` 走 `ksu`。目的：判断 `persist.sys.stability.MultiCacheEnable`、
`persist.sys.stability.SmartCacheEnable` 是否冲突、是否会让 MGLRU 失效。

#### 结论（先看这张）

| 问题 | 结论 |
|---|---|
| 两个开关彼此冲突？ | **不冲突**。它们是同一个服务的两个子功能，各自独立生效 |
| 会让 MGLRU「失效」？ | **是的，而且是故意的**：OS4 在开机与属性变化时把 `lru_gen/enabled` 写 0，MGLRU 默认就是关的 |
| 有守护进程持续压回吗？ | **没有**。只有 init 的一次性 `write`，手动打开后可稳定保持（实测 120 s 不回退） |
| 建议 | 在与厂商 SmartCache 共存时**不要开 MGLRU**（2.12） |

#### 机制

两个属性都只被一个消费者读取：`miui-services.jar` 里的
`com.miui.server.smartcache.SmartCacheService`（`dexdump` 证据，
`<clinit>` 里 `SystemProperties.getBoolean`）：

| 属性 | 落到哪个字段 | 实际作用 |
|---|---|---|
| `SmartCacheEnable` | `IS_ENABLED` | 按 `/product/etc/smart_cache.xml` 的 level 钉文件，写 `/dev/memcg/memory.mctrl.level`（`/dev/memcg/memory.mctrl.max` 为容量） |
| `MultiCacheEnable` | `IS_CACHE_ENABLED` | 读写 `/sys/kernel/smart_cache/{enable,file,ratio}`，即 vendor zram 侧的 smart cache |
| `PrereadEnable` / `XringPrereadEnable` | 另两个字段 | 读预取，与本次无关 |

`SmartCacheService` 构造时按 `/sys/fs/cgroup/memory.mctrl.level` 是否存在
在 `/sys/fs/cgroup/protect_memcg_` 与 `/dev/memcg/protect_memcg_` 之间选路径；
本机两者都在（cgroup v1 的 `/dev/memcg` 挂载 + cgroup v2 的
`protect_memcg_1..3`）。

`/sys/kernel/smart_cache/` 由**当前加载的 vendor zram 模块**提供
（`/proc/kallsyms` 里 `smart_cache_init/attr_group/enable_attr`
全部标 `[zram]`；`/system_dlkm/lib/modules/zram.ko` 里**没有**这些符号，
说明实机跑的是 vendor_boot ramdisk 里带 ExtM 的那份，与
[ZRAM_EXTM.md](ZRAM_EXTM.md) 一致）。实机状态：`enable=1`、`ratio=50`、
`file` 为只写（`--w------- system`），Metis/mmd 之外的这条链路正常。

#### MGLRU 相关的两处 init 写入

| 文件:行 | 触发 | 动作 |
|---|---|---|
| `/vendor/etc/init/hw/init.mt6991.rc:188` | `on post-fs-data` | `write /sys/kernel/mm/lru_gen/enabled n` |
| `/system/etc/init/hw/init.rc:1702` | `on property:persist.sys.stability.SmartCacheEnable=true` | `write /sys/kernel/mm/lru_gen/enabled 0` |

`dmesg` 实证第二条真实触发：

```text
init: Command 'write /sys/kernel/mm/lru_gen/enabled 0'
      action=persist.sys.stability.SmartCacheEnable=true
      (/system/etc/init/hw/init.rc:1702) took 616ms and succeeded
```

#### 实测（同一次开机内）

| 操作 | `lru_gen/enabled` | 说明 |
|---|---|---|
| 开机后 | `0x0000` | OS4 主动关闭，`CONFIG_LRU_GEN=y` + `LRU_GEN_ENABLED=y` 但被运行时关掉 |
| `echo 7 >` | `0x0003` | arm64 支持 MM_WALK（`cpu_has_hw_af`），NONLEAF 不支持 |
| 连续采样 120 s | `0x0003` ×10 | **无任何组件把它压回**，不是持续冲突 |
| `echo 0 >` | `0x0000` | |
| `setprop …SmartCacheEnable false/true` | `0x0003` → `0x0002` → `0x0000` | init 的写入耗时约 600 ms，中间态可见（CORE 先关、MM_WALK 后关） |

即：**冲突是「策略冲突」，不是「抢写冲突」**。厂商把 MGLRU 当作与
SmartCache/mctrl 二选一的方案，而不是当作可以叠加的优化。

#### 一个必须知道的树内偏差

`mm/readahead.c` 在 `forced` 预读后会遍历刚读入的 folio 并
`set_bit(PG_oem_reserved_5, …)`，`mm/vmscan.c` 的
`folio_check_references()` 在 `lru_gen_enabled()` 时把这个 bit 当成
workingset、返回 `FOLIOREF_ACTIVATE`。也就是说：**开启 MGLRU 后，
forced 预读的每一页都会获得一次「不回收、直接 activate」的机会。**

这段代码：

- 不在 `patches/` 的任何补丁里（`grep -ral oem_reserved_5 dash/patches/`
  为空，`mm/readahead.c` 没有任何补丁头）；
- 上游 `android15-6.6` 没有：`include/linux/page-flags.h` 上游只有
  `PG_oem_reserved_1..4`，本树多了第 5 个；上游 `readahead.c`/`vmscan.c`
  无此逻辑。

后果是 `#16` 的构建输入无法由 `make patches` 复现——`apply-patches.sh`
先 `git reset --hard`，下一次构建会静默丢掉这段行为。已记入
[OPEN_ISSUES.md](OPEN_ISSUES.md) 2.12。

### 45. OOM deadlock panic 复盘（2026-11-27 22:11，真机）

上一轮开机运行约 33.7 h（panic 时 `uptime=121480 s`）后 panic：

```text
Out of memory and no killable processes...
Kernel panic - not syncing: System is deadlocked on memory
sys.boot.reason = kernel_panic,system_is_deadlocked_on_memory
```

现场（`/sys/fs/pstore/console-ramoops-0`，2 MB 环形缓冲只覆盖最后 ~3.4 min）：

| 项 | 值 |
|---|---|
| 触发分配 | `VcodecProcess` `order=2`，`oom_score_adj=-1000` |
| `active_file` / `inactive_file` | 4.2 GB / **9.2 GB**（合计 13.4 GB 文件页） |
| `active_anon` / `inactive_anon` | 373 MB / 23 MB |
| `Free swap` | **16.15 GB / 16.77 GB（几乎完全未用）** |
| 空闲内存 | 33 MB；`all_unreclaimable? yes` |
| 其它 OOM 触发者 | `com.android.nfc`、`m.android.phone`、`android.hardwar`，全部 `oom_score_adj=-1000`；期间已杀掉 `com.android.se`、`ek.voicecommand`、**`system_server`** |
| 伴随噪声 | `mtk_dmabuf_page_pool_shrink: mutex_trylock busy` 刷了 24149 行（该消息在 `handoff/logs-20261030/` 同款出现，属既有厂商行为） |

判读：内存不是被 anon 吃掉的（anon 只有 373 MB），也不是 swap 不够
（16 GB 全空），而是**文件页回收失败**——9.2 GB inactive file 被判
`all_unreclaimable`。OOM 域内的任务全是 `-1000`（Android 给关键/vendor
进程的取值），选不出可杀进程，于是从 `vm.panic_on_oom=0` 走到 deadlock
panic（`panic_on_oops=1` 由 init.rc 写入，已实测生效）。

#### 与本次 MGLRU 操作的时间相关（不能证明因果，但必须记录）

本次会话在 panic 前约 30 分钟手动把 MGLRU 打开过（`echo 7`，随后一次
`echo 1` 落在 `0x0001`），直到 panic 都没有恢复成 0。结合 §44 的
`PG_oem_reserved_5` 逻辑，**开启 MGLRU 会让 forced 预读页被 activate 而非
回收**，与「13.4 GB 文件页、回收全失败」的现象方向一致。

同时必须承认另外两个事实：环形缓冲只剩 3.4 min，看不到文件页是何时涨上来的；
`db_history` 里此前没有任何 `kernel_panic` 记录，说明这是**首次**，而之前
33 h 的运行与本次唯一已知差异就是 MGLRU 被打开过。**结论按证据强度分开写**：

- 真机实测：panic 事实、Mem-Info、swap 未使用、`-1000` 导致无法选杀；
- 静态推断：`PG_oem_reserved_5` + MGLRU 会削弱文件页回收（代码可查）；
- 未验证：这次 panic 是否由 MGLRU 触发（需要受控 A/B 才能定论）。

处置：已把 `lru_gen/enabled` 恢复为 `0x0000`（厂商默认），本轮不再开启。
若要验证，必须单独一轮、只改这一项、并在 `/proc/vmstat`/`meminfo` 上做
文件页增长 A/B，不要与其它调参混在一起。

### 46. OS4 init.rc 逐条 `write` 审计（2026-11-27，真机）

方法：从 `/system/etc/init/hw/init.rc`（1891 行）与
`/vendor/etc/init/hw/init.mt6991.rc`（1253 行）抽出全部 `write <path>`，
去重 126 条，逐条在实机 `[ -e ]` 校验。

> 注意：第一次抽路径时把行尾的 `"` 一起当成了路径的一部分，导致 39 条
> 全部误报 MISS；本节数字是去掉引号后重跑的结果。

#### 我们内核缺失的节点（会影响行为）

> **2026-11-28 订正（见 §52）**：本表是 2026-11-27 的审计快照，保留原样。
> 其中 `anno_writeback` 与 `min_free_order_shift` 的「影响」解读已被本轮纠正：
> dash 用 XRING 内存后端、stock 即无 `mfz/anno_writeback`（`MI_MEMORY_FREEZE=n`），
> 故不是缺口；`min_free_order_shift` 6.x 已删除、stock 亦无效。以 §52 与
> [OPEN_ISSUES.md](OPEN_ISSUES.md) §3 为准。

| 路径 | 触发条件 | 影响 |
|---|---|---|
| `/sys/kernel/dmabuf_hugetlb/enable` | `persist.sys.stability.dmabuf=true/false` | 本机该属性为空、触发不发射；能力不可用（stock 是否有未验证） |
| `/dev/memcg/freeze-app/memory.anno_writeback_enable`<br>`/dev/memcg/protected-app/memory.anno_writeback_{protected,control}` | `sys.boot_completed=1`（**每次开机都写**） | 全机 `anno_writeback` 符号为 0、所有 `.ko` 里也没有；MIUI「冻结应用注解回写」在本内核**没有实现** |
| `/proc/sys/vm/min_free_order_shift` | `on boot` | MTK 私有 sysctl，本树无；`4` 未生效，会影响高阶分配（含本次 panic 的 `order=2`）的回收策略 |
| `/proc/sys/net/ipv4/tcp_default_init_rwnd` | `net.tcp_def_init_rwnd=*` | MTK 私有；属性有值（60）但无 sysctl，写入失败 |
| `/proc/iostat_enhance/enable` | `persist.sys.stability.iostat=true` | 属性为空不触发；真实节点是 `/proc/io_monitor/iostat/iostat_enabled`（存在），与本仓库既有结论一致 |
| `…/ufs_monitor/monitor_enable` | 同上 | 实际节点是 `…/16810000.ufshci/monitor/monitor_enable`（存在）；init 写的是 `ufs_monitor/`，路径本就对不上 |
| `/sys/kernel/tracing/instances/bootreceiver/*` | `bootreceiver.enable=1` | 实例不存在（现有 btspi/hsuart/km/mmstat/wifi） |
| `/dev/sys/fs/by-name/userdata/fault_report_enable` | `persist.sys.stability.fault_report=true`（当前为 true） | F2FS 缺该属性；`/proc/fault_report` 存在，属 OPEN_ISSUES 2.7 的一部分 |
| `/sys/class/leds/vibrator/trigger` | `on init`（无条件） | 实际 LED 是 `aw21024_led`/`white:flash-*` |
| `/dev/blkio/blkio.weight`、`background/blkio.weight`、`blkio.bfq.weight`、`blkio.group_idle`、`blkio.prio.class` | `on init` | 本内核 v1 blkio 只暴露 `blkio.bfq.*` 统计与 `blkio.prio.class`，没有 weight/group_idle；前后台 I/O 权重策略未生效 |

#### 与我们内核无关（stock 同款失败或无实际触发）

`/dev/gauge2/*`（只存在 `/dev/gauge`）、`/sys/module/metis/*`（无 metis 模块，
只有 vendor `scheduler` 里的 `metis_lb_cpu_array`）、`/sys/module/mt6375_charger/*`、
`/sys/module/pd_dbg_info/*`、`/sys/module/mtk_imgsys_cmdq/*`、`/proc/cpu/alignment`
（arm64 无）、`/linkerconfig/*`、`/mnt/rescue/*`、`/sys/block/mmcblk0/*`（UFS 无此设备）、
`/proc/sys/kernel/sched_{latency_ns,tunable_scaling,wakeup_granularity_ns}`
（6.6 EEVDF 已改 `sched_base_slice`，AOSP 与 MTK 都不再导出这三个）。
这些要么属性未置、要么 stock 上同样缺失，不构成本内核偏差。

#### 与 MGLRU 无关但值得记的一条

`init.rc:167` 有 `on property:persist.sys.stability.lz4asm=off →
modprobe -r lz4asm`。本机 `/system/lib/modules/` 82 个模块里**没有**
`lz4asm`，`/proc/kallsyms` 里也没有任何 `lz4asm` 符号——说明 OS4 预留了
「LZ4 arm64 汇编加速」的模块位，但本机型未随包提供。这也解释了为什么
现网 zram 只有 `lzo/lzo-rle/lz4/zstd/lz4kd` 五个纯 C 实现可选（向量化
调研另行记录，本次未展开）。

### 47. OS4 重启事件与重启后复核（2026-11-28，真机）

对象：`6.6.144-4k #16`、OS4.0.4.0，`boot_a`。本轮调查期间设备在未执行
刷写、写 sysfs、写 property、压力测试或 `reboot` 命令的情况下再次掉线重连，
需确认是否为内核故障。

#### 重启原因判定

pstore 的 `console-ramoops-0` 保留了完整关机尾部：

```text
Received sys.powerctl='reboot,shell' from pid: 13693 (reboot)
init: Got shutdown_command 'reboot,shell'
init: Entering shutdown mode
F2FS-fs (dm-67): Stopped filesystem due to reason: 0
mtdoops: mtdoops_do_dump() finish
reboot reason: shell
reboot: Restarting system with command 'shell'
```

同一尾部没有 `Kernel panic`、`Oops`、`BUG:`、`Call trace`、watchdog/lockup 或
OOM deadlock。`ro.boot.crash_reason=Normal`、`vendor.minidump.crash_reason=Normal`，
`persist.sys.boot.reason.history` 连续记录两次 `reboot,shell`。因此本次是
Android init 接收到的用户空间显式 reboot 请求，不是已证实的 kernel panic 或
watchdog；pstore 只能确认调用进程为 `reboot`（pid 13693），不能从现有日志确定
更上游的调用者。调查所执行的命令均为读取命令，未包含 reboot/刷写操作，故不能把
该请求归因于本次内核检查。

#### 重启后兼容性

设备重新启动后再次进入系统，采集时 uptime 约 6 分钟：

- 真实版本仍为 `6.6.144-4k #16`，`ro.boot.slot_suffix=_a`；
- `/proc/modules` 为 584 个模块，`node_cache`、`os_cpu_qi`、`mtk_mbraink`、
  `cam_fs`、`mi_game`、`task_turbo`、`fault_report`、`ufs_mediatek_mod_ise`、
  `zram` 均为 Live；没有看到未知符号、CRC、vermagic 或 KCFI 拒载；
- `/dev/block/dm-71` 存在；`/proc/swaps` 显示 16 GiB `/dev/block/zram0`，
  `SwapFree=16777212 kB`；`/sys/kernel/mm/lru_gen/enabled=0x0000`，符合 OS4
  SmartCache 默认策略；cgroup 仍为 stock 的 `cpuset/cpu/cpuacct/blkio/memory/freezer/net_prio`
  七项，未引入会破坏 vendor ABI 的 device/hugetlb 控制器；
- 当前启动日志未发现新的 panic/Oops/BUG、UFS/F2FS I/O error、未知符号或模块
  格式错误。

#### 仍可复现的 OS4 兼容缺口

> **2026-11-28 订正（见 §52）**：`writeback_quota` 与 `anno_writeback` 对 dash 属正常
> 缺失（dash 用 XRING，无 MFZ），不是缺口；`min_free_order_shift` 6.x 已删。
> 本段保留为 2026-11-27 的历史观测，最终判定见 §52 与 OPEN_ISSUES §3。

当前启动的 `PerfInit` 仍报告 `/proc/sys/vm/swappiness` 无法打开，以及
`/sys/block/zram0/writeback_quota` 不存在。前者是 Android SELinux/节点访问契约
问题，后者是 vendor zram 私有 writeback quota ABI 缺失；它们没有阻止启动，但会
使 OS4 对 zram 回写参数的调节不完整。与 §46 一起看，当前主要行为缺口仍是
`memory.anno_writeback_*`、`vm/min_free_order_shift`、`tcp_default_init_rwnd` 和
v1 blkio 权重节点，而非启动兼容性故障。

### 48. OS4 私有节点与内存源码重放核对（2026-11-28，只读 + 离线）

#### 设备只读采集

对象仍为 `6.6.144-4k #16`、OS4.0.4.0、`boot_a`。通过 USB `adb shell su -c`
采集，未写入 sysfs、proc、property 或分区：

- `/sys/kernel/mm/lru_gen/enabled` 为 `0x0000`；符合 OS4 SmartCache 默认策略。
- `/dev/memcg/memory.swappiness` 存在，读值为 `100`；各类应用/system memcg
  下也存在同名节点。`/proc/sys/vm/swappiness` 对当前 PerfInit 访问仍返回
  `Permission denied`，因此目前只能确认访问契约问题，不能断言 sysctl 缺失。
- `/dev/blkio/background/blkio.bfq.weight` 和
  `/dev/blkio/background/blkio.prio.class` 存在；OS4 请求的
  `/dev/blkio/*/blkio.weight`、`group_idle`、`cpq.level` 仍未发现。现有 BFQ
  节点不等价于 OS4 私有权重 ABI，未做写入或 I/O 调度实验。
- `/sys/block/zram0/writeback_quota`、`mfz_enable`、
  `/sys/kernel/dmabuf_hugetlb/enable` 仍未形成可访问的兼容节点；zram ExtM
  基础链路此前已确认正常，不能据此推断整体 zram 回写失效。
- `/proc/io_monitor/iostat/iostat_enabled` 与 `/proc/fault_report` 的节点存在性
  受 SELinux/proc 权限限制，但此前 §46 已记录实际路径；本轮没有创建别名或修改
  权限。

#### `PG_oem_reserved_5` 来源核对

当前活动 AOSP 树的 `a5c942b8` 基线本身包含 `PG_oem_reserved_5`：
`include/linux/page-flags.h` 定义该 flag，`mm/readahead.c` 在 MGLRU 开启且
forced readahead 时设置，`mm/vmscan.c` 在对应扫描路径清除。`git diff HEAD`
显示这些代码不是当前工作树相对该基线的独立改动，且 `make gen-patches` 的
文件归属约束不会把它们静默丢弃。此前“未纳入 dash/patches、下次 make patches
会消失”的判断已纠正。

#### 结论

本轮完成了节点事实核对和补丁来源核对，但没有实现任何未知厂商 ABI。剩余的
`anno_writeback`、zram quota/MFZ、`min_free_order_shift`、TCP 初始窗口和
blkio 私有权重仍需 stock 二进制/调用者契约及 ABI、行为测试；继续保持缺失状态，
不以同名空节点替代真实实现。

### 49. OS4 TCP 兼容构建、原厂反汇编与 UFS 模块实验（2026-11-28）

- **构建级**：实现 `net.ipv4.tcp_default_init_rwnd`，单位为 MSS 段，范围
  `0..65535`，默认 `0` 不介入。仅初始网络命名空间使用，显式路由或 BPF
  参数优先；仍受现有缓冲与窗口上限限制。工厂镜像没有同名字符串，故这是
  兼容实现，不是已恢复的原厂语义。隔离索引重放 153 个文件成功；以
  `FAST=1 DEVICE=os4-compat` 配置并编译，六项 ABI 硬门禁、KCFI 13/13、
  638 个厂商模块静态符号全部通过（硬/弱缺失均为 0）。
  `dash/out/os4-compat/boot.img` 64 MiB，SHA256
  `4e61e9ca51cf876e2e96b1237327ea5a6e9d199ce26a2f7db48d94594cff7770`；
  解包 kernel 与编译产物一致，未刷机，未实测属性写入或 TCP 握手。
- **原厂静态**：从交接包 `boot_b.img`（SHA256 `b9991f92…8c32`，内核版本
  与 OS4 stock 一致，但不是 §41 记录的同哈希镜像）提取 Image，通过
  `vmlinux-to-elf` 恢复符号地址再以 `llvm-objdump` 核对。F2FS hybrid 经
  `__blkdev_query_disk` 走 ioctl，使用 `0xfffc0000` 能力查询，容量查询用
  `0xffff0000`、`0xfffe0000`，结果左移 18；尚未验证 ext LUN 地址和 GC。
  原厂 `sd_setup_unmap_cmnd` 每个范围填 16 字节大端 descriptor，参数长度
  `8 + 16*N`，另有 `android_vh_sd_setup_unmap_multi_segment` hook；设备边界和
  失败回退尚未恢复。VIP 确认 `f2fs_iget` 查询、`f2fs_unlink` 移除，入选策略
  尚未恢复。EROFS 大小阈值按 KiB 为 16/128/256/512，延迟边界为
  1/5/10/50 ms；窗口输出和合并语义尚未全部恢复。
- **原厂静态**：`f2fs_stop_checkpoint` 对非零 reason 上报类型 1，参数末项为
  reason，未按 `end_io` 过滤上报；当前 `a5c942b8` 基线已有同类调用，未重复添加。
  原厂模块回调查到 `stack_trace_save`、`kmalloc_trace`（`0x820`）及
  `queue_work_on`；这不替代真机故障注入。原厂镜像也未找到
  `min_free_order_shift`、`anno_writeback` 和 `dmabuf_hugetlb` 同名字符串。
- **构建级**：以完整 `drivers/ufs` 副本在临时目录外部构建。完整选项遇到
  vendor debug 的 `check_bus_status` 与 GKI API 布局不匹配，以及 vendor SCSI
  头路径问题。精简变体用 `modules_prepare` 和原厂 `irq-dbg.ko` 导出的
  `mt_irq_dump_status` CRC `0x14de1090` 通过 modpost，生成两个实验 `.ko`，
  位于 `dash/out/os4-compat/ufs-experiment/`。没有替换 GKI core，也未加载模块。
- **真机、只读**：DroidSpaces v7.2.0 `check` 必选全通过，`--cpus`、
  `--pids-limit` 仍不可用；没有运行中的容器，未重测 NAT。KSU 域可读全局
  swappiness 为 `100`，节点标签 `proc_swappiness`；PerfInit 日志仍为
  `Permission denied`，未修改策略。vendor zram `writeback_limit=1835008`、
  `writeback_limit_enable=0`、`zgroup_enable=0`、backing 为 `dm-71`；quota/MFZ
  确认返回 ENOENT。`/proc/fault_report=1`、iostat 实际节点为 `1`，UFS monitor
  为 `0`（控制器 `active`），通用 discard 的 `max_discard_segments=1`。
  iostat、DMA-BUF 属性为空，fault_report 属性为 true，TCP 属性为 `60`。
  RTC 已有唤醒预约，未覆盖；没有刷机、改设备系统设置或写分区。主机临时
  128 MiB F2FS 镜像运行了 `fsck.f2fs --dry-run -f`，不算设备文件系统回归。

### 50. OS4 TCP 初始接收窗口（2026-11-28，真机）

- 完整备份 `boot_a`、`vbmeta_a` 到 `dash/out/os4-compat/rollback.bnJIRV/`。
  以当前 `boot_a` 重封 NoLTO 内核，核对 64 MiB、header v4 和 OEM vbmeta
  字节；只刷 `boot_a`。机主确认进入系统，分区回读 SHA256 与
  `boot-a-test.img` 一致：`eae750b9b4f6c3b0302e3099312c2d76ae898aa4d82dfd8d2cf64e3bdcd8fff0`。
- `6.6.144-4k #1`、`sys.boot_completed=1`、584 模块、ExtM backing 为
  `dm-71`、MGLRU `0x0000`。启动后未手动写入前，OS4 属性和 sysctl 均为 `60`。
- `tcpdump -i lo` 抓取 `nc` 建连的 SYN/SYN-ACK；MSS 为 65495。
  sysctl 从 `1` 到 `60` 时，SYN 窗口从 65495 到 65535，SYN-ACK 从 65483
  到 65535；`2` 也已顶到 16 位窗口上限。连接传输了测试文本，sysctl 已恢复 `60`。
  这验证了窗口路径，不代表移动网吞吐收益或原厂实现逐字等价。

### 51. 候选内核隔离存储与网络回归（2026-11-28，真机）

- 私有 mount namespace + tmpfs 上的 loop 探针失败：SELinux 禁止 kernel 域
  读取 `tmpfs` backing file，导致 loop superblock 读取报 I/O error；没有关闭
  SELinux 或改变策略，失败的 loop 已拆除。
- 改用通过 `zram-control/hot_add` 创建的独立 `zram1`，不是在用的 `zram0`。
  F2FS 128 MiB 测试盘：10 轮各写 16 MiB、`dd conv=fsync`、重命名、卸载、
  只读重挂载后校验 SHA256 一致，设备端 `fsck.f2fs --dry-run` 的结构检查为
  `Ok`（私有 mount namespace 中缺 `/mnt/rescue`，厂商日志初始化有提示）。
  EROFS 32 MiB 测试盘：8 MiB 样本只读挂载、`cmp`、卸载共 10 轮，
  `fsck.erofs` 退出 0。另用 Android NDK 编译的最小探针调用 `F2FS_IOC_MOVE_RANGE`，
  移动 16 MiB 并 fsync 目标；只读重挂载后 SHA256 与源文件一致。
  临时设备已移除。这不是实际 UFS、全局 drop-caches、故障注入或断电验证。
- `unshare -n` 建立两个独立网络命名空间，以 veth 连接，`iperf3 -n 8M`
  通过 IPv4 和 IPv6 分别传输 8 MiB。未改现有路由，不算 DroidSpaces 容器
  NAT 或 AsteriskMETA 转发测试。

### 52. 外部来源调查与内存后端定论（2026-11-28，只读 + 离线）

本轮按机主要求浅克隆/按需 API 拉取了若干小米特性源码仓库（子模块与 pin 见
`dash/versions.env` 末段与 [NAVIGATION.md](../project/NAVIGATION.md) 子模块表），
并对实机做了只读核对。目标：确认哪些「小米内存特性」是本机真缺口、哪些不是。

#### 关键定论：dash 的内存后端是 XRING，不是 bixi MFZ

- **stock dash `ikconfig`**（`xiaomi-dash-dev/redmi_dash_dump/ikconfig`）实测：
  `# CONFIG_MI_MEMORY_FREEZE is not set`，而
  `CONFIG_XRING_ZRAM_MEMCG=y`、`CONFIG_XRING_ZRAM_MEMCG_WRITEBACK=y`、
  `CONFIG_XRING_ZRAM_XSWAPD=y`、`CONFIG_MI_MEMORY_SYSFS=m`。
- **运行态**（`/proc/kallsyms`，只读）：`zgroup_enable_show`、`mctrl_score_read`、
  `smart_cache_attr_group` 均归属 `[zram]`；**无任何** `mfz*`/`anno_writeback`/
  `writeback_quota` 符号。
- **加载的是 vendor_boot ramdisk 的厂商 zram.ko（269480 B，sha256
  `21d0c6c666c455645906943ef603f5cfc9081076dffdb5ad3169127826887429`）**，含
  `zgroup_enable`/`mctrl`/`xswapd`（grep 命中 2/7/10），**无 `mfz_enable`/
  `writeback_quota`**（0/0）。`/system_dlkm/lib/modules/zram.ko` 是 85 KB 的 AOSP
  版（无 XRING），不是实际加载的那份——此前误以该文件判断，已纠正。见
  [ZRAM_EXTM.md](ZRAM_EXTM.md) §3.1。
- **结论**：`mfz_enable`/`mfz_disk_quota`/`writeback_quota`/`anno_writeback_*`
  是 bixi（高通 sm8750 等）机型的 MFZ 实现，**dash 不用、也没有**；PerfInit 在
  dash 上对这些节点报 not-exist 属正常，**不是缺口**。先前把它列为 P1「唯一明确
  该做」是错的，已改判「已证伪(对 dash)」。

#### 设备只读采集（XRING 节点，与 venus 官方协议文档对齐）

`xiaomi-venus-memcg` 子模块的 `Documentation/admin-guide/mm/xiaomi-memcg.rst` 精确
描述了下述节点语义，实测值与之吻合：

- `memory.mctrl.*`：`score`/`level`/`max`/`comp_ratio`/`wb_ratio`/`refault_ratio`
  根值为 `18446744073709551615`（未设）；`group_param` 表头
  `[level] min_score max_score comp_ratio wb_ratio refault_ratio [0] 0 0 0 0 0`；
  `stat` 报 `memcg_id:1 nr_anon:690624`。
- `memory.xswapd.*`：16 个节点全在；`enable=0`、`umrenable=0`、
  `watermark: mem_press_watermark: 3000`（文档 low/high 2500/3000）、
  `quota=7516192768`（7 GiB）、`stat: nr_comp: 0`；`reclaim/swapin/swapout`
  为写接口（读报 Invalid argument 属正常）。
- `zram0/zgroup_enable = 0`。

#### 与本机既有结论一致、无需改动

- `min_free_order_shift`：6.x 已删除，stock 6.6 也无（原厂镜像 §49 亦无同名串）。
- `mi_wmark`/`extra_free_kbytes`：`extra_free_kbytes.sh` 降级写
  `watermark_scale_factor`（实测 50），非必需。
- `memory.swappiness`：`/proc/sys/vm/swappiness=100` 正常；PerfInit 的
  Permission denied 是 SELinux 域权限，不是缺 sysctl。

#### 结论与影响

- `OPEN_ISSUES.md` 中 MFZ/`writeback_quota` 由「P1 待决策」改判「已证伪(对
  dash)」；新增 XRING `zgroup_enable`/`xswapd` 两个真实待决策项。
- `FEATURES_SURVEY.md` 合并总表新增 23 行小米来源对比（决策列均标 待决策/未做/
  已证伪/保持 stock）。
- 未向设备写入任何 sysfs/proc/property，未刷机。所有外部源码仅作只读参考。

### 53. 最后一轮全关键词搜索与 XRING 源码面收敛（2026-11-28，只读 + 真机核对）

目的：在 §52 之后，用**不同代码关键词族**再扫 7 轮 GitHub，确认是否还有遗漏的
可用源码。手段与限速：`gh search code`（按 10 req/min 节流，间隔 7 s）、
`gh search repos`、`gh search commits`、`gh search issues`；命中后用 `gh api`
读 README/Kconfig/源码核实。**未向设备写入任何节点，未刷机。**

#### 新发现 1：XRING `lz4p`（`CONFIG_XRING_ZRAM_LZ4P`）——dash 确实没有

- 全 GitHub 唯一完整源码在 `Pzqqt/android_kernel_xiaomi_marble`：
  `lib/lz4p/` 12 文件（`lz4p_compress.c` 15647 B、`lz4p_decompress.c` 23722 B、
  `lz4p_encode.S` 19580 B、`lz4p_decode.S` 8388 B），`config XRING_ZRAM_LZ4P`
  `bool default n`；`drivers/block/zram/zcomp.c` 里
  `#if IS_ENABLED(CONFIG_XRING_ZRAM_LZ4P) "lz4p",`。`lib/lz4p/lz4p.h` 头注释：
  `XRING shrink slabd Feature / Copyright (C) 2024, X-Ring technologies Inc.`。
- dash 实测缺失：
  - 设备 `su -c cat /sys/block/zram0/comp_algorithm` → `lzo lzo-rle lz4 zstd [lz4kd]`
    （**无 lz4p**）；
  - 厂商 `handoff/dash-gap-handoff/modules/vendor_ramdisk/zram.ko`
    （269480 B，sha256 `21d0c6c666c455645906943ef603f5cfc9081076dffdb5ad3169127826887429`）
    `strings -a | grep -ic lz4p` → **0**；`grep -iE 'slabd|kshrink'` → 空；
    含 `zgroup`/`xswapd`/`smart_cache`/`ExtM`。
  - → 当前 `[lz4kd]` 由**本内核 crypto** 提供，不是厂商 ko（ko 内 `lz4kd` 字符串亦为 0，
    只有 `lzo-rle`/`zstd`）。与 [ZRAM_EXTM.md](ZRAM_EXTM.md) 的既有结论一致。

#### 新发现 2：`kshrink_slabd` 完整源码已定位

- `marble:drivers/staging/kshrink_slabd/kshrink_slabd.c`（230 行，`config KSHRINK_SLABD`
  tristate default n，`Copyright (C) 2024 Xiaomi Ltd.`）。只依赖
  `register_trace_android_vh_shrink_slab_bypass(should_shrink_async, NULL)` 与 `shrink_slab()`。
- 本树依赖已满足：`android_vh_shrink_slab_bypass` 已导出；
  `dash/src/aosp/common/mm/vmscan.c:1131 EXPORT_SYMBOL_GPL(shrink_slab)`。
- dash 实测：`lsmod` 无该模块；`su -c grep -c shrink_async /proc/kallsyms` → **0**。

#### 新发现 3：官方 MT6991 6.6.118 源码可对照（负结果，强化既有定论）

- `OnePlusOSS/android_kernel_oneplus_mt6991` 分支
  `oneplus/mt6991_b_16.0.0_oneplus_ace5_ultra`：`Makefile` = 6.6.118（与设备同版）；
  `drivers/block/zram/zcomp.c` 仅 `lzo/lzo-rle/lz4/lz4hc/842/zstd`，Kconfig 无 XRING/lz4p。
  `oppo-source/android_kernel_oppo_mt6991`（6.6.30）同样为纯 AOSP zram。
- MiCode `Xiaomi_Kernel_OpenSource`：`yili-w-oss` = 6.12.38、`piano-w-oss` = 6.6.57，
  zram 均为上游形态，**无 XRING**。MiCode issue #41194（2026-11-21）仍在请求公开
  `turner-w-oss`（K Pad，MT6991/OS4），**尚未发布**。
- → 结论：**XRING 是小米专有，不是 MTK 平台通用**；dash 的 XRING 只存在于小米
  `kernel_device_modules` 树（我们的 `hikari` 子模块）。

#### 新发现 4：`hikari` 子模块经官方字节比对确认为 stock

- `diff -q` 比较：`third_party/mtk-device-modules-hikari/drivers/ufs/ufs-mediatek.c`
  （3527 行，`gh api` 取自 MiCode `MTK_kernel_device_modules` `dash-w-oss`）
  → **IDENTICAL**。同目录 `ufs-mediatek-{btag,dbg,ise,mbrain,mimic,perf,rpmb,sysfs}.c`
  与 `drivers/block/zram/{zgroup,zgroup_wb,mctrl,xswapd,smart_cache}.c` 均在。
- → 我们引用的 XRING/UFS 源码是官方 stock，不是逆向重实现；此前 §52 的定论进一步加固。

#### 新发现 5：UFS `power_mode`/gear-lane（对应 E1–E3）

- `ShriHari33/mt6991-ufs-gear-lane`（MT6991 实机工程）：debugfs `power_mode` 运行时切
  gear/lane；根因是 **Linux 5.14 起 W-LUN 与 host controller 独立 runtime-resume**，
  只唤醒 controller 时改档会打进仍处 hibernate8 的链路 → `PMC timeout` /
  `exit h8 state fail`；修法 `ufs_debugfs_get_user_access()` → `ufshcd_rpm_get_sync()`。
  另有 `clk_rates` debugfs 与"进 G5 前抬 `ufs_sel`/`ufs_fde`"厂商补丁（**作者未编译**）。
- 我们 6.6 树 `drivers/ufs/core/ufs-debugfs.c` 只有 `exception_event_mask`、
  `exception_event_rate_limit_ms`；**无 `power_mode`**。
- 设备复测：`max_discard_segments=1`（E3 不变）；`clkscale_control` current=0（free run）。

#### 副作用与文档变更

- `OPEN_ISSUES.md`：新增 E5（UFS `power_mode`）、F4（`lz4p`）、F5（`kshrink_slabd`）；
  §3 补 3 条证据链；新增 §4.5 落地预案（建议先做 F5、F4 暂缓，理由：dash 的 `zcomp.c`
  在厂商 ko 内，内核侧加 `lz4p` 不一定能被选中）。
- `FEATURES_SURVEY.md`：合并总表新增 4 行（`lz4p`、`SMART_CACHE` 配置位、UFS gear_lane、
  `kshrink_slabd` 补全源码）；新增末节「最后一轮全关键词搜索」含 8 个新增只读来源与
  逐轮覆盖表。
- `UPSTREAM_NOTES_REVIEW.md`：新增 §7.5。
- **未新增子模块**（无遗漏的整仓入库需求）；`dash/versions.env`、`.gitmodules` 未改。

### 54. KylinKernel 调查 + lz4asm/unionpower/touch_boost 真机复核（2026-11-28，真机）

对象：`6.6.144-4k #1`（NoLTO 验证版），OS4.0.4.0.XPLCNXM，585 个模块加载。
外部来源：`DreamLin114514/KylinKernel_android_GKI5.15_kernel_common_Public`
（5.15.223，小米 13 系列；`--depth 1 --filter=blob:none` 克隆 2.6 MB，唯一 commit
`6070aee add: drivers/module modules`）。本轮只读，未写设备节点、未刷机。

#### 1. lz4asm 的真实身份（订正此前误记）

**不是 zram 加速，是 EROFS LZ4 解压的 NEON 加速模块。**

- 源码 `drivers/module/xiaomi/lz4asm/lz4.c`（547 行，`Copyright (c) 2024 Xiaomi`）+
  依赖 `lib/lz4/lz4armv8/{lz4armv8.S(312 行),lz4accel.c,lz4accel.h}`；
  `config LZ4ASM tristate depends on ARM64 && KERNEL_MODE_NEON && CFI_CLANG`（默认 n）。
- 机制：注册 `android_vh_lz4_decompress_bypass`，在 EROFS 解压前用
  `_lz4_decompress_asm` 解前 `size - 128` 字节（`LZ4_FAST_MARGIN=128`），尾部交回 C
  `__lz4_decompress_safe_partial`；结果与 `outlen` 不符则 `*bypass=false` 交还 EROFS。
  A53 用 `_lz4_decompress_asm_noprfm`。CFI 通过 `__cfi_*` 包装函数再入函数指针表
  `lz4_decompress_asm_fn[NR_CPUS]`（汇编无 kCFI hash，直接入表会被拦）。

#### 2. 前提条件真机核对（全部满足）

- **hook 已在我们的内核**：`/proc/kallsyms` 有
  `__traceiter_android_vh_lz4_decompress_bypass`、
  `__probestub_android_vh_lz4_decompress_bypass`、
  `__ksymtab___tracepoint_android_vh_lz4_decompress_bypass`；
  源码侧 `drivers/android/vendor_hooks.c:221 EXPORT_TRACEPOINT_SYMBOL_GPL(...)`。
- **已在实际解压路径调用**：`fs/erofs/decompressor.c:250`，参数序
  `in,out,inlen,outlen,dip,ret,bypass`，与 Kylin 5.15 完全一致。
- **EROFS 确实用 LZ4**：`/dev/block/dm-15`（/vendor）superblock 读
  `available_compr_algs` = `0100 0000` → **bit0 = LZ4**；六个 erofs 挂载点：
  `/`(dm-13)、`/mnt/vendor/mi_product`(dm-17)、`/mnt/vendor/mi_ext`(dm-18)、
  `/system_ext`(dm-14)、`/vendor`(dm-15)、`/product`(dm-16)，均
  `cache_strategy=readaround`。
- **模块本机不存在**：`/system/lib/modules`(82 文件)、`/vendor/lib/modules`(289)、
  `/vendor_dlkm/lib/modules`(289)、`/system_dlkm/lib/modules`(82) 中
  `lz4asm` 文件名计数 **全 0**；`kallsyms` 无 `lz4asm` 符号。
  ROM 侧只有 `init.rc:167 on property:persist.sys.stability.lz4asm=off →
  modprobe -r lz4asm`，即"预留卸载口"，未随包提供模块。
- **自包含可移植**：模块自带 `__lz4_decompress_safe_partial`，只 include `lib/lz4/*.h`；
  我们 `lib/lz4/lz4_decompress.c:709-710` 已 `EXPORT_SYMBOL` 了
  `LZ4_decompress_safe`/`LZ4_decompress_safe_partial`。
  **但** 我们 `lib/lz4/` 无 `lz4armv8/`（stock AOSP 6.6 也没有），需连同
  `lz4accel.c/h` + `lz4armv8.S` 与 `lib/lz4/Makefile` 一行一起引入。

#### 3. 模块加载实况（纠错：unionpower/touch_boost 是已加载）

`su -c lsmod | grep -iE '^(lz4asm|kshrink|unionpower|touch_boost|vip_sched|mi_rmap|lruvecd)'`：

```
unionpower             24576  0
touch_boost            40960  0
vip_sched              69632  5 mi_game,task_turbo,scheduler,os_cpu_qs,os_cpu_qi,[permanent]
```

- `unionpower.ko`（33056 B，vendor_dlkm）**已加载**；`/proc/unionpower/ioctl` 存在；
  `/sys/module/unionpower/parameters/`：
  `FRAME_MONITOR_ENABLE=0`、`JANK_LIMIT=0`、`JANK_TIMEOUT=83000`、
  `NICE_MORE_LIMIT=3`、`VSYNC_GAP=10000`、`VSYNC_TIMEOUT=10`。
  `FRAME_MONITOR_ENABLE=0` → 当前**不采集帧事件，惰性**。
  `dash.config` 对应 `CONFIG_MI_UNION_POWER=m`。
- `touch_boost.ko`（66536 B，vendor_dlkm）**已加载**；依赖 `__tracepoint_touch_boost`，
  tracefs 有 `touch_boost_trace_event/touch_boost`（`/sys/kernel/tracing/instances/{wifi,km}`）。
- **未加载**：`lz4asm`、`kshrink_slabd`、`mi_rmap_efficiency`、`mi_sw_sync`、
  `kshrink_lruvecd`。

#### 4. 文档变更

- `FEATURES_SURVEY.md`：订正 `lz4asm` 行（zram → EROFS，并记机制/依赖/缺失状态）；
  `unionpower` 行由"❌ 未加载"改为"已加载 + 参数实测"；新增 `touch_boost` 行；
  新增「2026-11-28 KylinKernel(DreamLin114514) 调查」整节。
- `OPEN_ISSUES.md`：F3 由「观察」升级为「未做」，并订正作用对象与前提齐备情况。
- `UPSTREAM_NOTES_REVIEW.md` §7.5、`NAVIGATION.md` §1.1：登记该来源。

#### 5. binder_prio 真机事实（Kylin 的 r3_audit 与我们相反）

Kylin 自定义 early LSM `r3_audit` 按文件名拦截 `binder_prio.ko`；我们真机实测恰好
相反——**该模块在 dash 上是必要且正在工作的**：

- `lsmod`：`binder_prio            32768  0`
- `/proc/kallsyms` 中 `binder_prio` 符号数：**146**
- 文件：`/vendor/lib/modules`、`/vendor_dlkm/lib/modules` 各 1 个
  `binder_prio.ko`；`/system_dlkm`、`/system` 无
- `vendor_dlkm/lib/modules/modules.dep:223` 有
  `/vendor_dlkm/lib/modules/binder_prio.ko:` 登记
- **被系统服务使用**：`android.hardware.graphics.composer@3.3-service.rc:8` 写
  `/proc/sys/binder_prio/composer_pid`；
  `android.hardware.graphics.allocator-V2-service-mediatek.rc:9` 写
  `/proc/sys/binder_prio/gallocator_pid`

→ 结论：**不引入 `r3_audit`**。拦截 `binder_prio.ko` 会直接破坏本机图形栈的
composer/gallocator 优先级通路。

### 55. KylinKernel 提交历史逐 commit 判定（2026-11-28，只读 API）

方法：`gh api repos/.../commits`（100 条）+ 逐 sha 取 patch；源码侧仅
`--depth 1 --filter=blob:none` + 稀疏检出 `drivers/module lib/lz4 include/linux
security block kernel/sched drivers/android`。**未下载 2.5 GB 全树。**

#### 提交构成

100 条中 **82 条是上游**（`UPSTREAM:`/`BACKPORT:`/`ANDROID:`，含 wrapfd 全集、
DAMON、USB gadget UAF、f2fs、wifi/nl80211）；**18 条作者自写**，其中真正技术改动 6 条。

#### 对我们有效的 3 项核查（源码对照）

1. **rtmutex `__waiter_prio()` fair clamp — 我们缺**
   - 我们 `dash/src/aosp/common/kernel/locking/rtmutex.c:327-336`：
     ```c
     trace_android_vh_rtmutex_waiter_prio(task, &waiter_prio);
     if (waiter_prio > 0) return waiter_prio;
     return task->prio;          /* ← 无 rt_prio() 判断 */
     ```
   - Kylin `050a782f1` 修法：`prio = task->prio; if (!rt_prio(prio)) return DEFAULT_PRIO;`
   - 机理（作者原文）：不 clamp 时每个 CFS waiter 的 nice 派生 prio 互不相同，
     每次入队都翻转 top-waiter，把无关任务拖进 `rt_mutex_adjust_prio_chain()`
     与 PI reweight 路径。
   - **后续（2026-11-29）**：已回补，见 §62。本条保留当时的"我们缺"原始判定。
2. **EROFS EOF bound — 我们已有**：`fs/erofs/zdata.c:1852` 已是
   `while ((cur >= end) && (cur < i_size_read(inode)))`（上游 936aa701d82d）。
3. **MGLRU retry — 我们已有正确形态**：`mm/vmscan.c:4674-4686` 只有
   `if (inc_min_seq(...)) continue;` + `goto restart`，无那个把 min_seq 推进两次的
   `while (!inc_min_seq())` 遗留循环。
4. **schedutil 对齐 — 我们已是 6.6 行为**（Kylin 的 `a51df2c44`/`bd43e30e2`
   是把 5.15 拉向 6.6，我们本来就在 6.6）：
   - `cpufreq_schedutil.c:204` 用 `cpu_util_cfs_boost()`
   - `:398` `!uclamp_rq_is_capped(cpu_rq(...)) && sugov_cpu_is_busy(...) && next_f < sg_policy->next_freq && !sg_policy->need_freq_update`
   - `:56 saved_idle_calls` + `:337 sugov_cpu_is_busy()`（`CONFIG_NO_HZ_COMMON` 内）
   - `include/linux/sched/cpufreq.h` 的 `map_util_perf()` 两边定义完全相同
     （`util + (util >> 2)`）

#### HZ 核对（真机）

- 我们：`dash/configs/stock.config:440 CONFIG_HZ_250=y`、`:443 CONFIG_HZ=250`；
  真机 `su -c "zcat /proc/config.gz | grep ^CONFIG_HZ"` → `CONFIG_HZ_250=y`、
  `CONFIG_HZ=250`。
- Kylin：`3bcb468a6 perf(config): raise HZ to 300 after F1 boots on device`，
  提交信息称 "HZ is the one compile-time constant that survives the prebuilt
  vendor module ABI constraint"。

#### ★ 作者的关键工程结论（原文，直接适用于我们）

`c50ba91ca fix(config): revert ABI-breaking knobs, keep KASAN and drop UBSAN only`：

> On-device single-variable bisect from the merge baseline shows that any config
> which changes a struct layout or a compile-time constant bricks boot:
> `/vendor/lib/modules` ships 300 prebuilt, signed modules compiled against the
> OEM layout, so they misread fields and die on the boot path.

被作者试过又回滚的项：`CONFIG_SLUB_DEBUG`（off→改 slab 布局）、`CPU_FREQ_TIMES`、
`SCHEDSTATS`；最终只保留 `HZ_300`。这与我们的硬门禁（RSEQ/SCHED_MM_CID/
CGROUP_DEVICE/CGROUP_HUGETLB 必关、task_struct 4800B 不可动）完全同源。

#### `RMAP_RWSEM_HACK` 评估（不做）

Kylin `8d95c18b1` 引入，`kernel/locking/rwsem.c` 内实现：
- `struct rw_semaphore` 增加 `rmap_class` 字段，`task_struct` 增加 `rmap_rwsem_ctx`
- rmap 读临界区走有界 `cpu_relax()` 自旋 + reader steal（`rmap_hack_spin_count=64`）
- `/sys/kernel/rmap_rwsem_hack/{enabled,spin_count,defer_contended,stats}`，
  每 CPU 计数器 `fast_ok/fast_fall/rsteal_ok/sleep_reader/sleep_writer/handoff_seen/...`
- → **修改 struct 布局，直接破坏我们的 KABI 硬门禁**，不采用。

#### 未公开模块清单（作者明确说 not published）

`23ece6238 cleanup: drop kylin/moon-specific hooks and dead module references` 原文：
> The `kylin_fas`, `kylin_lb`, `kylin_mm_opt`, `kylin_rust_opt`, `mi_qos`,
> `mi_mem_engine`, `mi_wmark`, `dynamic_readahead` and `moon` modules are not published.

该 commit 实际 revert 了 `kylin_fas` 的 per-task uclamp util-floor hook
（`include/linux/sched.h`、`kernel/sched/core.c`）、
`android_vh_filemap_map_pages_range` launch-boost hook
（`mm/filemap.c`、`include/trace/hooks/mm.h`、`vendor_hooks.c`），并删除
`include/linux/kylin_mm_opt.h`。`8604d8518` 再把 `drivers/block/zram` 与
`mm/zsmalloc` 恢复为 vanilla 5.15.223。→ **这些代码在公开树里已不存在**。

#### 另一条交叉印证

Kylin `gki_defconfig` 保留 `CONFIG_MI_MEMORY_FREEZE=y` +
`CONFIG_MEMORY_FREEZE_LEGACY=y` + `CONFIG_MIUI_ZRAM_MEMORY_TRACKING=y`
—— 小米 13（SM8550/bixi 系）后端。**再次印证 MFZ 是 bixi 系特性，dash 用 XRING、用不到。**

### 56. XIAOMI_*_IOSTAT 等符号的来历核查（2026-11-28，源码级）

起因：上一版文档称这两个符号「都在 ACK 树里，不是闭源」——**经核查该说法错误**。

#### 判定方法

在 `dash/src/aosp/common`（pin `a5c942b8c` = android15-6.6.144_r01）执行
`git status --short fs/f2fs/Kconfig fs/erofs/Kconfig` → 两者均为 **`M`**，
即相对 ACK tip 有本地改动；再把改动相对 `a5c942b8c` 基线 diff 出来看规模与内容。

#### 结论：是我们新增的，不是 AOSP 自带

- `config XIAOMI_ENHANCED_IOSTAT` / `config XIAOMI_EROFS_IOSTAT` 在
  `a5c942b8c` 基线**不存在**，由本仓库补丁加入。
- 规模（`git diff --cached --stat`）：
  - f2fs：`Kconfig +28`、`Makefile +1`、`f2fs.h +14`、`file.c +26`、`iostat.c +49`、
    `sysfs.c +184`、`xiaomi.c +415`(新)、`xiaomi.h +133`(新)、`super.c +18` 等，
    共 **12 文件 +864/−14**
  - erofs：`iostat.c +258`(新)、`iostat.h +58`(新)、`sysfs.c +32`、`data.c +21`、
    `decompressor.c +8`、`internal.h +6`，共 **8 文件 +390/−3**
- **不是空实现**：Kconfig help 原文即声明为保守实现——
  「Keep the stock dash sysfs ABI for window and daily I/O latency statistics…
  no vendor binary is required」
  「The vendor per-device percpu layout is **not** reproduced; statistics are
  aggregated per mounted filesystem」。
  `fs/f2fs/xiaomi.c` 头注释：
  「The vendor source is not public. This file provides the observable interfaces
  and a conservative implementation」。

#### 同时确认的另两个自研符号

- `CONFIG_F2FS_VIP_FILE`：`vip_file_enable` / `vip_inode_count` 节点，默认休眠
  （help: "intentionally dormant until a caller inserts a VIP inode"）。
- `CONFIG_F2FS_FS_HYBRID_UFS` + `CONFIG_BLOCK_HYBRID_UFS`：**刻意 no-op**。
  `block/Kconfig:29` 的 help 写「The AOSP implementation has no paired-LUN device
  mapping and reports devices as not capable」；
  `fs/f2fs/xiaomi.c:382` 起 `f2fs_hw_support_hybrid()` **`return false`**、
  `f2fs_hw_hybrid_get_avail()` 输出 0。注释：
  「guessing it could misdirect writes. Report no capability so F2FS always uses
  the normal allocator」。
  → 这正是 **OPEN_ISSUES E1「`hybrid=1` → `-EOPNOTSUPP`」的根因**：真实
  paired-LUN hybrid 分配器不存在。

#### 接口覆盖核对（真机）

`su -c "ls /sys/fs/f2fs/*/"` 现有：
`en_iostat_enable`、`iostat_enable`、`iostat_config`、`iostat_window_latency`、
`iostat_daily_latency`、`iostat_window_period_s`、`iostat_latency_threshold_ms`、
`iostat_period_ms`、`vip_file_enable`、`vip_inode_count`。

stock `init.rc` 对 f2fs 只写三项：`iostat_enable`(1650)、
`en_iostat_enable`(1843 置 1 / 1853 置 0)。→ **OS4 实际写入的接口我们全覆盖**。

**仍缺**：`/proc/iostat_enhance/enable`（`init.rc:1844`），属 UFS/block 层而非
f2fs sysfs，由 `persist.sys.stability.iostat_params` property 门控；对应
OPEN_ISSUES F1「观察」，默认路径不受影响。

#### 对可还原性的修正结论

- **GKI 本体可逐字还原**：checkout `android15-6.6-2026-01_r1`（= stock 6.6.118）
  即得**不含这些补丁**的原厂形态。
- **当前自编树 = 原厂形态 + 自研兼容层**。兼容层是行为级、诚实声明不等价，
  不可当作 stock 等价物表述。


### 57. 原厂 boot BTF 驱动的结构级对齐（2026-11-28）

**证据分级：构建产物实测（System.map / vmlinux / BTF）+ 原厂 boot 解析。**

#### 方法

此前所有"原厂 vs 自编"对比都停在 **config** 与 **kallsyms 符号名**两个层面，
两者都不足以发现结构体布局差异。本轮从原厂 boot 解出内核 Image，提取
内嵌 BTF（偏移 24222976，6,127,622 B，SHA256 `5cf08b33…`，与 §41 记录一致），
用 `bpftool btf dump format c/raw` 得到原厂全部 struct 的真实字段与偏移，
再与本编 `vmlinux` 的 BTF 做机器化比对。

#### 结果：43 个结构大小不符，19 个结构仅原厂有

f2fs / erofs 相关的全部差异（原厂 → 本编，单位为字节）：

| 结构 | 原厂 | 本轮之前 | 差异性质 |
|---|---|---|---|
| `f2fs_sb_info` | 4920 | 4704 | 因 `hi` 小 88 |
| `f2fs_hybrid_info` | 192 | 104 | `die` 36→72、`gc_alloc_mode` u32→u32[5] |
| `f2fs_die_info` | 72 | 不存在 | 缺 `gc_count` 64位、`wbt/rbt/dbt`、`gc_type_count[2]` |
| `f2fs_vip_manager` | — | 不存在 | 原厂是 sorted+unsorted 双表整体结构 |
| `enhanced_iostat` / `iostat_stats` | — | 不存在 | 原厂 window[20]/daily[10]/delay[10] |
| `erofs_iostat` / `erofs_iostat_stats` | — | 不存在 | 原厂 window[10]/daily[5]/delay[5] |
| `f2fs_stat_info` | 944 | 800 | 未对齐（调试统计，优先级低） |
| `f2fs_mount_info` | 512 | 384 | 含 `hybrid` 等厂商挂载项 |
| `f2fs_bio_info` / `f2fs_io_info` / `f2fs_gc_control` / `f2fs_inode_info` | 448/128/72/1480 | 440/120/64/1472 | 各差 8 字节，厂商附加字段 |

#### 关键判断：**Rodin 版不是 dash 的同一实现**

前一轮把 `omajili-manbu/Xiaomi_Rodin_Kernel_Enhance`（MT6878）的实现直接移植进来，
理由是其 erofs 9 个全局符号与 stock kallsyms 一一对应。BTF 比对否证了这一点：

| 项 | 原厂 dash | Rodin |
|---|---|---|
| f2fs 对象 | `enhanced_iostat`（`dev_id` + `en_iostat_enable` + `window_period_ns`） | `mi_iostat_obj`（`key` + `enable` + `period_ns`） |
| f2fs 数据 | `iostat_stats`：window/daily/delay + ab 组，20/10/10 桶 | 二维 `win_all/win_exceed/cum_*/hist` |
| erofs 对象 | `erofs_iostat`（`iostat_enable` / `window_period_ns`） | `erofs_iostat_obj`（`enable` / `period_ns`） |
| erofs 数据 | `erofs_iostat_stats`：10/5/5 桶 | `erofs_iostat_cpu`：daily[2][5]/window[5]/… |
| VIP | `f2fs_vip_manager{sorted,unsorted,…}` | `vip_arr` + `vip_map` 槽位表 |

符号名相同只是因为两套实现都实现了同一组语义，**不是同一份代码**。
这直接说明：**符号面对齐不等于实现对齐**，必须用 BTF 校验。

#### 本轮改动（全部按原厂 BTF 重建，不保留 Rodin 形态）

- `fs/f2fs/iostat.c`：`struct enhanced_iostat` + `struct iostat_stats`
  （window_stats[20] / window_ab_stats[20] / daily_stats[10] / daily_ab_stats[10]
  / delay_stats[10]，cell 为原厂 `struct latency_stats{sum_lat,peak_lat,bio_cnt}`），
  全局 `iostat_array[5]` + `iostat_array_size()`，按 `s_bdev->bd_dev` 索引。
- `fs/erofs/iostat.c` + `internal.h`：`struct erofs_iostat` +
  `struct erofs_iostat_stats`（10/10/5/5/5），`sbi->iostat` 指针。
- `fs/f2fs/{f2fs.h,node.c,file.c,inode.c,data.c,sysfs.c}`：VIP 改为
  `struct f2fs_vip_manager`（sorted 数组 + unsorted 环形缓冲），
  `vip_file_enable` 走 `NM_I(sbi)->vip.enabled`。
- `fs/f2fs/xiaomi.h`：`f2fs_die_info`（72 B，含 `atomic64_t wbt/rbt/dbt`、
  `gc_type_count[2]`）、`f2fs_hybrid_info`（192 B，`gc_alloc_mode[5]`）。
- `drivers/scsi/sd.c` + `Kconfig`：新增 `SCSI_DISCARD` / `SCSI_FASTDISCARD`
  （原厂 config 同为 `=y`），即 OPEN_ISSUES **E3** 的真身——多 descriptor UNMAP
  + `fastunmap_cmd_count` / `multi_unmap_len_max` 两个 sysfs 节点。

#### 兼容性影响：零

`f2fs_vip_manager` / `enhanced_iostat` / `erofs_iostat` / `f2fs_die_info` 等
**没有出现在任何厂商 `.ko` 的导入符号里**（`stock.kallsyms` 中带 `[module]`
后缀的记录对这些名字为 0），也未 `EXPORT_SYMBOL`。它们只影响内核自身行为，
不影响 638 个预编译模块的加载。

#### 仍未对齐（明确记录，不外推）

- `f2fs_stat_info`（944 vs 800）、`f2fs_mount_info`（512 vs 384）、
  `f2fs_bio_info`/`f2fs_io_info`/`f2fs_gc_control`/`f2fs_inode_info`（各差 8 B）：
  需原厂对应源码，公开仓库均无；无模块依赖，仅影响内核内部。
- `mthp_compact` / `nr_free_mthp` / `nr_free_fraged` / `set_inode_dst_flag` /
  `__alloc_busy` / `__blkdev_query_disk`：dash 专属 MM/block 补丁，
  全 GitHub 代码搜索无结果，无公开源码。
- `f2fs_init_post_read_wq` / `f2fs_update_die_usage` / `f2fs_inode_set_task_flag` /
  `f2fs_get_alloc_range` / `f2fs_init_ext_cursegs` / `f2fs_handle_error_async`：
  同上，dash 专属，无公开源码。
- 原厂 `xiaomi_feature_info{void *fast_discard_info}` 这层额外封装未复刻；
  本编用 `sd.c` 内的 session 级静态指针实现等价功能。

### 58. BTF 对齐版首次实机验证（2026-11-28/29，真机）

**证据分级：真机实测。** 刷入 `boot_a`（`bb4c3cd5…`，`#5 SMP PREEMPT
Sat Nov 28 23:42:37 CST 2026`），分区回读哈希一致。

#### 启动与健康

| 项 | 结果 |
|---|---|
| 内核版本 | `6.6.144-4k #5` |
| 厂商模块 | **585** 个加载，`hard_missing=0` |
| dmesg | 无 panic / Oops / `Unknown symbol` / CRC 或 vermagic 错误（`cmdq` 的 Call trace 是 stock 已有的启动期噪声） |
| ExtM 回写 | `/sys/block/zram0/backing_dev` = `/dev/block/dm-71` |
| SELinux | `Enforcing` |
| zram 算法 | `[lz4kd]` |
| 关键模块 | `mi_reclaim` / `vip_sched` / `rss_monitor` / `dynamic_readahead` / `mi_memory` / `mi_mempool` / `mi_game` / `fault_report` / `unionpower` / `binder_prio` / `zram` 全部 loaded |

#### iostat 语义已与原厂一致（此前是自造语义）

f2fs（`/sys/fs/f2fs/dm-67`）：

- `iostat_window_period_s` = **60**（旧实现为 5）
- `iostat_latency_threshold_ms` = **100,100,100,100,100**（旧实现是单个值）
- `iostat_config` 与 `vip_inode_count` 节点**已移除**——原厂 kallsyms 中本就没有
  `f2fs_attr_iostat_config` / `f2fs_attr_vip_inode_count`

真实 IO 下的计数（`dd bs=128k count=80 oflag=direct` 后）：

```
Normal:  [WRITE] 16K 1439次 / 128K 198 / 256K 27 / 512K 15 / 512K+ 30，peak 12ms
Abnormal: 全 0，Threshold 显示 100
Delay: 1ms 段 54 次（另一次单文件读）
```

EROFS（`/sys/fs/erofs/dm-13`）：

- 只剩原厂 4 个节点：`iostat_enable` / `iostat_config` / `iostat_daily_latency` /
  `iostat_window_latency`（我们曾多出的 `iostat_window_period_s`/
  `iostat_latency_threshold_ms` 已移除）
- `iostat_config` = `60,100,100,100,100,100`（6 值，原厂格式）
- 真实读放大后：16K 段 12 次、128K 段 1 次、Delay 1ms 段 47 次、5ms 段 1 次

#### E3 SCSI fastdiscard 实测生效

```
写前: max_discard_segments = 1
echo 16 > /sys/class/scsi_disk/0:0:0:0/fastunmap_cmd_count
       max_discard_segments = 16      ← 多 descriptor UNMAP 已武装
       multi_unmap_len_max  = 1338    ← 已观测到真实的多块 UNMAP
```

`host0` 的 `proc_name` 为 `ufshcd`，说明 `sd_ufshcd_attached()` 判定正确。
**E3 由此从「未做」转为「已实现并实测」**。

#### 本轮发现并修复的实现缺陷

首次刷入的版本在显示层有一个索引错误：`daily_*` 表被错误地加上了窗口 slot
偏移，导致 Abnormal 的计数落到相邻 size bucket（实测 47 次出现在 `512+` 而
Normal 侧 `512+` 为 0）。原因是 windowed 与 cumulative 两种形状共用了一个
索引计算。已在 `erofs_iostat_collect()` 与 `mi_dump_section()` 中把两种情形
分开处理（`windowed` 参数），窗口表加 `slot * cells` 偏移，累计表直接按
`dir * cells + i` 寻址；`iostat_window_latency` 同时输出当前窗口与上一个
完成窗口两段，与原厂输出一致。

##### 第二版（`#6`，`81e14723…`）复测：索引缺陷已确认修复

同一项验证在修复后重跑，两侧计数自洽：

```
erofs daily：Normal 16K=76 / 128K=21 / 256K=1 / 512K=1，Abnormal 全 0
             Delay 1ms=98 / 5ms=1  →  76+21+1+1 = 99 = 98+1  ✅ 一致
             修复前同一操作会出现 Abnormal 512+ = 54 而 Normal 512+ = 0
f2fs  daily 与 window(current) 数字逐格相同，window(previous) 全 0（未轮转）
```

窗口轮转实测（`iostat_window_period_s=2` 临时缩短）：

```
第一轮 bs=64k×100 → 轮转后进入 previous window
第二轮 bs=512k×20 → 占用 current window
输出同时给出 current / previous 两段，与 stock 输出形态一致
```

#### 最终状态

| 项 | 结果 |
|---|---|
| 内核 | `6.6.144-4k #6`（`81e14723…`） |
| 厂商模块 | 585 加载，`Unknown symbol`=0，`version magic`/`invalid format`=0 |
| 真 panic / Oops / BUG | **0**（`dmesg` 里的 20 条字面匹配全部来自启动参数名如 `mtdoops.dump_oops`、`ramoops`） |
| 结构 BTF 对齐 | 10/10 精确命中（`enhanced_iostat` 64、`iostat_stats` 1696、`erofs_iostat` 64、`erofs_iostat_stats` 856、`f2fs_die_info` 72、`f2fs_hybrid_info` 192、`f2fs_vip_manager` 48、`vip_inode_sorted` 8、`vip_inode_unsorted` 4、`latency_stats` 24） |
| 全局符号缺口 | 原厂独有 78 → **61**（剩余全部为无公开源码的 dash 专属补丁） |
| fastdiscard | 默认 `fastunmap_cmd_count=0`、`max_discard_segments=1`（不武装）；写 16 后升到 16 并观测到 `multi_unmap_len_max=1338` |

### 59. 蓝牙相关排查（2026-11-29，真机 + 历史日志比对）

**证据分级：真机实测 + 历史日志静态比对。** 触发问题：`#6` 上是否发生过蓝牙
相关问题。结论：**未发现由本内核引入的蓝牙故障**；现存告警全部可归因到厂商
`.ko` 的既有日志噪声或 Android 用户态，且其中多项在 stock 时代的日志里同样出现。

#### 排查范围

| 通道 | 结果 |
|---|---|
| 内核配置 | `CONFIG_BT*` 共 18 项，与 `stock.config` **逐行相同**（`BT=m`、`BT_HCIUART=m` 含 `SERDEV/H4/LL/BCM/QCA`、`BT_HIDP=m`、`BT_RFCOMM=m`、`BT_DEBUGFS=y`） |
| 模块 | `btmtk_uart_unify`(581632) `conninfra` `connfem` `connadp` `hci_uart` `btqca` `btbcm` `bluetooth`(716800) `rfkill` 全部 loaded；`/dev/stpbt` 存在（`192,0`） |
| 内核硬错误扫描 | `WARNING:`/`BUG: `/`Call trace`/`Oops:`/`Internal error`/`Unable to handle`/`Unknown symbol`/`version magic`/`disagrees` → **合计 0** |
| 进程 | `android.hardware.bluetooth-service-mediatek`、`...finder-service-mediatek`、`uart_launcher`、`com.xiaomi.bluetooth`、`com.android.bluetooth` 均在 |
| 适配器状态 | `State: ON`，已配对 **2** 台（PC `z8d6-cachyos` via KDE Connect），当前连接 **0** |
| 崩溃/ANR | crash buffer 无蓝牙条目；tombstone 最新为 11-03/11-21（早于 `#6`）；最新 ANR 是 11-28 15:47 的 `LauncherOverlayWindow`，与蓝牙无关 |

#### 内核侧非零日志：逐条定性

| 日志 | 本轮次数 | 定性 |
|---|---|---|
| `btmtk_wakeup_uarthub ready_retry[49]` | 41 | 厂商 `.ko` 的 UART-hub 唤醒重试计数打印，**每次随后都紧跟 `driver_own success, fw_awake = 1`**，即重试成功。历史日志同一条同参数：`#3`(6.6.143) 27 次、`dash-gap-handoff` 采集 10 次。**不是回归** |
| `btmtk_uart_event_filter compare fail` | 1 | 固件 log 过滤器的预期不匹配分支（下一行即打印 `skb->data` 原始帧），不丢数据 |
| `btmtk_dump_start: not in drv own ... reject` / `__power_dump[BT] ... reject` | 各 4 | 未持有 driver own 时拒绝 dump，属正常保护；`#3` 与 gap-handoff 日志里为 0 次，仅说明本轮有 bluetoothd 主动请求 dump |
| `uarthub_is_uarthub_clk_enable: UNIVPLL CLK is OFF(0x0,exp:0x1)` | 2 | uarthub 状态打印。`#3` 日志的同一函数只打印 `SPM REQ` 分支（8 次），没有该分支；但**紧随其后的 `driver_own success` 说明时钟随后被拉起**，无失败后果 |
| `avc: denied { read } bluetooth_prop`（`CCBluetooth` / `tv.danmaku.bili`） | 5 | 用户态 SELinux 策略问题，scontext 为 `platform_app` / `untrusted_app_34`；**SELinux 策略不在内核镜像内**，与本内核无关 |

#### 上一轮启动残留（pstore）

`console-ramoops-0`（20161 行，`873 s`）是**正常关机**的一段：末尾有
`reboot set flag n`、`mtdoops_do_dump`、`wifi shutdown finished`、`lvts_shutdown`，
`Kernel panic|Internal error|Unable to handle|BUG: |Oops:` 匹配 **0**。其中：

- `ready_retry[49]` 8 次 —— 与 `#3` 同一常量。
- `***BT turn off fail!***` 1 次（`869.908 s`），上下文是
  `bt_close: fops is not allow close(5)`：关机序列里两个关闭者竞争
  fops 状态，第二个被拒后打印。**发生在关机 teardown**，随后
  `btmtk_cif_disconnect` 正常走完（`pinctrl_exec bt_rst_off`、`main_free_memory: Success`、
  `cif_disconnect end`），无挂死、无泄漏告警。
- 待唤醒源列表含 `bt_drv_trx`/`bt_drv_io`/`spi6.0`/`ttyCMIPC1`：那是**已武装唤醒源的清单**，
  出现在该 boot 两次 `alarmtimer ... error -16` 中止的 suspend 之后；
  中止方明确是 `alarmtimer.0.auto`，不能归因蓝牙。

#### 用户态蓝牙栈告警（均非内核）

| 日志 | 次数 | 归属 |
|---|---|---|
| `btif_storage: prop2cfg/cfg2prop Unknown prop type:{24,240,224,225}` | 69 | AOSP `btif_storage` 读到自身不认识的 blended 配置类型；数据仍被跳过并继续 |
| `btif_sock_rfc: SDP discovery ... FAILURE` | 14 | **对端 PC 不响应 SDP**（KDE Connect 场景，`b0:dc:ef:b5:f7:f6` = `z8d6-cachyos`）；本机当前 0 连接，失败符合预期 |
| `btif_dm_get_local_class_of_device: COD property is empty` | 2 | 缺 `bluetooth.device.class_of_device` 属性 |
| `mtk_a2dp_game: API level not supported` | 2 | 厂商 A2DP 库与当前 API level 不匹配 |
| `SocketHalImpl: Socket service is not declared` / `GattHalImpl: ... not declared` | 2+2 | 本机走 MediaTek 旧式 HAL 拆分，GD 侧探测不到这两个 AIDL 服务属预期 |

#### 一条未定性的观察（不记为缺口）

`/sys/class/bluetooth/` 在适配器 `ON` 状态下**为空**（`find /sys/devices -maxdepth 4 -name 'hci*'` 也无结果），
即未见 `hci0` 注册。同一时刻厂商 HAL 服务在跑、已配对设备列表正常、`/dev/stpbt` 存在，
所以数据面明显是走 `btmtk_uart_unify` 自有通路。**没有 stock 侧同状态对照**，
无法判断 stock 是否同样为空，因此**不写入 `OPEN_ISSUES.md`**（避免把未验证观察
记成缺口）。若后续出现"蓝牙能配对但不能连/不能传数据"，这是第一个要复核的点。

### 60. LZ4 系压缩算法的 NEON 可行性实测（2026-11-29，真机 ARM64 + 用户态交叉编译）

**证据分级：真机实测（用户态 ARM64 真指令）+ 源码级对照。** 触发问题：能否给
zram 的 lz4kd 引入 lz4asm（NEON），lz4kd 去掉 delta（`d`）后是否等同标准 lz4k，
OPLUS lz4k 与标准 lz4k 有何差异、能否 NEON 化，以及 XRING `lz4p` 是否值得引入。

方法：把上游源码（`third_party/sukisu-patch/other/zram/{lz4k,lz4k_oplus}`、本树
`crypto/lz4kd/`、KylinKernel `lz4asm`、marble `lz4p`）抽到 `/tmp` 以用户态
编译，用 NDK r30 `--target=aarch64-linux-android30` 产出 ARM64 静态二进制，
`adb push` 到 dash 真机（MT6991，4K 页）跑；样本为 `libc.so`/`sh`/`toybox`。
**所有数字都是真机上的 ARM64 指令实测，不是 x86 推算。**

#### 60.1 三种 LZ4K 变体的格式与算法关系

| 变体 | 块档位 | 状态区 | 与标准 lz4k 的关系 |
|---|---|---|---|
| 标准 `lz4k`（华为 2020.07.07） | 4/8/16/32/64 KB 五档，首字节存 `in_log2 - 12` | `HT_LOG2=12` → 8 KiB | 基准 |
| 本树 `lz4kd`（2022.03.20，`-DLZ4K_DELTA`） | **只有 4 KB**，首字节恒为 0 | 被 delta 状态撑到 **32 KiB** | 同源，编码器已针对 4KB 重写 |
| OPLUS `lz4k_oplus` | **只有 64 KB**，无首字节 | 8 KiB | 与标准 **64KB 档**参数完全相同 |

交叉解码实测（4 KB 输入，四种数据形态）：

```text
pattern13/std_enc= 33  kd_dec(std)=OK  std_dec(kd)=OK  byteeq=same
text      /std_enc= 63  kd_dec(std)=OK  std_dec(kd)=OK  byteeq=same
runs      /std_enc=1473 kd_dec(std)=OK  std_dec(kd)=OK  byteeq=diff
```

- **`lz4kd` 的 4 KB 码流与标准 `lz4k` 的 4 KB 档位比特级兼容，双向可解。**
  `-DLZ4K_DELTA` 只影响“是否导出 delta API 与状态区大小”，不影响 4 KB 编解码
  主路径——`lz4kd_encode()` 从不调用 `lz4kd_encode_delta()`，所以“没用其中的 d”
  这个说法是**正确的**：zram 走的就是纯 lz4k 4KB 算法。
- OPLUS 与标准**不对应**：把 OPLUS 码流交给 `lz4kd_decode` 全部失败，反之亦然
  （`kddec(oplus)=FAIL` / `oplusdec(kd)=FAIL`）。但 `lz4k_decompress(标准 64KB
  码流的 body)` 成功——证明 OPLUS 只是标准 **64 KB 档**的一份改写副本，块大小
  被写死成 64 KB，因此与 dash 的 4 KB 页 zram **不可能互通**。
- CR（真机样本，字节总数）：`lz4kd` 比标准 4KB 档**好 3–6%**（`git` 样本
  −5.7%、`bash` −3.1%），因为 2022 版换了 hash 与输出编码；OPLUS 64 KB 比标准
  64KB 差 1.7–4.2%。

#### 60.2 真机吞吐（ARM64，4096 输入 / 8192 输出，即 zram 真实条件）

```text
ENC lz4kd 627-628 MiB/s | LZ4(参考实现) 483-486 MiB/s | 标准lz4k 620-625 MiB/s
DEC lz4kd 3089-3110 MiB/s | LZ4 2990-3353 MiB/s
```

两个关键量级差：
- **编码只有解码的 ~1/5**。zram 写入路径的瓶颈在编码，不在解码。
- `lz4kd` 编码已经比参考 LZ4 快 ~30%，解码与 LZ4 持平。**它已经不是一个“慢实现”。**

#### 60.3 lz4asm（KylinKernel / 小米 2024）能不能给 lz4kd 用：不能

`lib/lz4/lz4armv8/lz4armv8.S`（312 行）+ `drivers/module/xiaomi/lz4asm/lz4.c`
（547 行）解析的是 **LZ4 标准 token 格式**（1 字节 token：高 4 位 literal 长度、
低 4 位 match 长度 −4；随后按小端读 2 字节 offset）。而 `lz4k`/`lz4kd` 用
**24 位自有 utag**：offset 与 match 长度的位宽由 `off_log2 + nr_log2` 决定
（4KB 档 = `NR_LOG2=4`、`OFF_LOG2=12`），literal 长度从 tag 剩余高位读出。
两者的位布局、长度扩展编码、EOB 约定都不同，**不存在“把 lz4asm 接进 lz4kd”
的路径**——只能在 zram 上换用别的算法（如 LZ4 本身），而那就不是 lz4kd 了。

同一结论适用于 XRING `lz4p` 的解码汇编：`lz4p_decode.S` 同样是 LZ4 token
解析器（`Permtable`/`Copylength_table` 是 LZ4 的 match 展开表），与 LZ4K 无关。

#### 60.4 lz4p 值不值得引入：解码 +3~10%，编码还不如 lz4kd

把 `lz4p_encode.S` / `lz4p_decode.S` 用宏 shim 直接汇编成 ARM64 目标文件，
与参考 LZ4 和 lz4kd 在真机同场对比：

```text
DEC  xring_asm 2890-3143 MiB/s | LZ4 C 2789-2862 MiB/s      → asm 快 3~10%
ENC  xring_asm  550-554 MiB/s  | LZ4 C  484-486 MiB/s       → 比 C 快 ~14%
ENC  lz4kd     611-628 MiB/s                                 → 仍比 xring_asm 快 ~10%
```

即 XRING 汇编只在 **LZ4 格式内部**有意义，对 dash 的 zram 无净收益：
- 它产出的是 LZ4 标准格式，要换掉 lz4kd → **CR 损失**（lz4kd 比 LZ4 好 3~6%，
  见 60.1）；
- 拿它的解码汇编去加速 lz4kd → **格式不兼容**，不可行；
- 它的编码汇编虽比 LZ4 C 快 14%，但仍**慢于现有 lz4kd**，而且换算法就换 CR。

结论：**`lz4p` 对 dash 不值得引入。** 仅在“必须以 LZ4 格式与厂商 ko 互通”时
才有价值，而 dash 的 `[lz4kd]` 由本内核 crypto 注册、与厂商 ko 无关。

#### 60.5 给 lz4kd 手写 NEON 的收益上限：已用两组独立实验证明接近 0

**(a) 编译器已无向量化空间。** 内核 arm64 用 `-mgeneral-regs-only`
（`arch/arm64/Makefile:39`）编译 C，实测：

```text
lz4kd_decode.c 编译后向量指令数：  -mgeneral-regs-only → 0     不加 → 27
```

也就是说当前内核里的 lz4kd **一条 NEON 指令都没用**。但放开限制让编译器自动
向量化后，真机吞吐：

```text
DEC  gr(0 vec) 3089/3110 MiB/s  |  正常编译(27 vec) 2990/3055 MiB/s
ENC  gr 604/607 MiB/s           |  正常 601/607 MiB/s
```

**两者在噪声内（±4%），向量化甚至略慢。** 原因是 lz4kd 的热路径是
“读 tag → 小段 memcpy → 再读 tag”的紧耦合标量链，每段拷贝只有 16–64 字节，
向量化后的循环建立/收尾开销抵消了带宽收益。

**(b) 手写 NEON 拷贝只影响解码，而解码不是瓶颈。** 把 `lz4kd_private.h` 里四个
copy helper（`while_lt_copy_x` / `copy_x_while_lt` / `copy_2x_as_x2_while_lt` /
`while_lt_copy_2x_as_x2`）换成 64 字节/轮 的 `vld1q_u8`+`vst1q_u8` 版本，
在真机上正确性未通过（重叠语义被破坏，段错误）——这本身就说明 **LZ4K 的拷贝
是“重叠/自引用”语义，不能简单替换成批量 NEON 拷贝**，必须先逐段展开 pattern
（这正是 XRING `Copylength_table` 在做的事，但那是 LZ4 格式）。

即便做对，收益上限也被 (60.2) 封死：解码已 3 GiB/s，zram 每页一次调用还要
`kernel_neon_begin/end`（`fpsimd.c:1908`，含 `fpsimd_save` +
`fpsimd_flush_cpu_state`），而编码侧 600 MiB/s 完全不受益。

#### 60.6 delta（`d`）是否参与实测路径：逐项验证（2026-11-29 补充）

上一版本节没写清“测试里 lz4kd 到底用没用 d”。这里逐项验证，结论是
**delta 从未参与编解码，但它的存在确实让内核每页多清零 24 KiB**。

**(1) 调用链里没有 delta。** 全树 `lz4kd_encode_delta` / `lz4kd_decode_delta`
的引用只有 `include/linux/lz4kd.h` 里的**文档注释**；`lz4kd_crypto.c` 无任何
delta 调用，`lz4kd_encode()` 内部也不调用 `lz4kd_encode_delta()`。
crypto 层只走 `lz4kd_encode()` / `lz4kd_decode()`。

**(2) 码流逐字节相同。** 同一 304 页样本，内核配置（链接 delta 目标文件、
`state=32768`）与不链接 delta（`state=8192`）产出的压缩流做 FNV-1a 哈希：

```text
kernel config (-DLZ4K_DELTA)  state=32768  blocks=304  total=979843  fnv=5d117dfbf841cdcc
without -DLZ4K_DELTA          state=8192   blocks=304  total=979843  fnv=5d117dfbf841cdcc
```

码流、长度、哈希全部一致 → **delta 不改变算法与输出**。

**(3) 但状态区实际只用 8192 B。** 按内核大小（32768）分配并填哨兵，编码后扫描
最高被写字节：

```text
encoded=63, highest state byte touched = 8191 (of 32768)
-> 真实使用 8192 B；[8192, 32768) 这 24 KiB 从未被触碰
```

**(4) 这 24 KiB 每页都要清零，并带来 ~1.5% 编码开销。**
`lz4kd_encode.c:380` 每次调用执行
`m_set(state, 0, encode_state_bytes_min())`——即每压一页清 32 KiB 而非 8 KiB。
真机实测（8192 页 × 6 轮 × 7 次取中位数）：

```text
kernel build (-DLZ4K_DELTA, 清零 32 KiB) : ENC 585 MiB/s   6.67 us/page
without -DLZ4K_DELTA        (清零 8 KiB) : ENC 594 MiB/s   6.57 us/page
```

**先前 §60.2/§60.8 里 lz4kd 的 586 MiB/s 来自不链接 delta 的构建（state=8192），
比内核实际配置乐观约 1.5%；内核真实值应为 ~585 MiB/s / 6.67 us/page。**
这不改变任何结论方向（lz4kd 仍快于 LZ4 C 的 461 MiB/s，解码仍快于 lz4asm），
但数字按此校正。

#### 60.7 真正可做的低风险优化（不是 NEON）

| 项 | 依据 | 实测收益 |
|---|---|---|
| 去掉 `-DLZ4K_DELTA` | 状态区 32 KiB → 8 KiB（`lz4kd_encode_state_bytes_min()` 实测），delta 路径从未被调用 | 每 CPU 省 24 KiB；编码 585 → 594 MiB/s（+1.5%）；码流不变 |
| 保持 4 KB 档 | 已确认与标准 lz4k 4KB 比特级兼容 | 无 |

`-DLZ4K_DELTA` 只用于导出 `lz4kd_encode_delta*` API 并把状态区撑到 32 KiB；
zram 只用 `lz4kd_encode`/`lz4kd_decode`，删掉 define 后**码流逐字节不变**
（(2) 已用哈希证明）。**此项尚未实施，仅实测了宏的实际效果。**

#### 60.8 lz4armv8.S（Kylin lz4asm 的 NEON 解码器）量化对比（2026-11-29 补充）

上一节只说明了 lz4asm **不能**用于 lz4kd。本节回答另一个问题：它在**自己的格式
（LZ4）**下到底比 LZ4 C 快多少、比 lz4kd 快多少。

方法：把 `lib/lz4/lz4armv8/lz4armv8.S` 用宏 shim（`SYM_FUNC_*`、`adr_l`）
单独汇编成 ARM64 目标文件，**确认是 NEON 版**（`.text` 848 B / 212 条指令，
其中 32 条 `ldr q`/`str q`/`ldp q`/`stp q`/`tbl`），与参考 LZ4 C 实现在真机
同场对比。样本：设备上 6 个 ELF/JAR 拼接 71 MB，取 8192 个可压缩 4KB 页
（跳过 383 个不可压缩页），`REPS=6 × 7 轮取中位数`，每轮 192 MiB。

```text
CR:    LZ4 2439 B/page (59.6%)   lz4kd 2456 B/page (60.0%)
```

| 路径 | 编码 MiB/s | us/page | 解码 MiB/s | us/page | vs LZ4 C | vs lz4kd |
|---|---|---|---|---|---|---|
| LZ4 C（参考实现） | 461 | 8.46 | 2163 | 1.81 | — | −9.1% |
| lz4asm（prfm，留 128B 余量） | — | — | 2251 | 1.74 | **+4.0%** | −5.4% |
| lz4asm（noprfm，留 128B 余量） | — | — | 2327 | 1.68 | **+7.6%** | −2.2% |
| lz4p XRING asm（留 128B 余量） | — | — | 2254 | 1.73 | +4.2% | −5.2% |
| **lz4kd**（不链接 delta，state=8192） | **586** | **6.66** | **2379** | **1.64** | **+10.0%** | 基准 |

逐页延迟分布（8192 页 × 7 轮，批内平均，ns/4KB-page，两轮重复）：

| 路径 | avg | p50 | p99 |
|---|---|---|---|
| LZ4 C | 1745–1750 | 1745 | 4620–4783 |
| lz4asm prfm | 1807–1831 | 1807–1831 | 3019–3110 |
| lz4asm noprfm | 1730–1745 | 1730–1745 | 2879–3019 |
| lz4p XRING | 1769–1812 | 1769–1812 | 2956–3081 |
| **lz4kd**（state=8192 构建） | **1591–1634** | **1591–1634** | **3850–3870** |

结论（四点，均与上一节一致且更精确）：

1. **lz4asm 只在 LZ4 格式内部有 ~4–8% 解码收益**，而且是 `noprfm` 变体更好
   （A53 用 `noprfm` 分支是合理的，MT6991 上同样如此）；加 `prfm` 反而拖慢。
2. **但它仍比现有 lz4kd 慢 2–5%**（1.68 vs 1.64 us/page）。也就是说：dash 的
   zram 已经跑在一个**比 lz4asm 更快**的解码器上。
3. `lz4asm` 的 p99 比 LZ4 C **更低**（3019 vs 4620 ns，−35%），这是它唯一的
   真实优势：汇编路径没有 C 实现里的分支预测失败与 `wildcopy` 抖动。但 lz4kd
   的 p99 是 3850 ns，差距只有 20%，且 avg 更快。
4. 全缓冲模式（不给 128B 余量）会**越界写并段错误**——印证 Kylin 的
   `LZ4_FAST_MARGIN=128` 是硬性契约，不是优化选项。

#### 60.9 「lz4asm 2.06×」这一说法的溯源与校正（2026-11-29 补充）

外部（另一会话）给出过一段结论：*“零改动编进我们 6.6 树，真机纯解码
microbench：4 KiB 页 3893 ns → 1890 ns，2.06×，输出逐字节一致”*。本节核查这个
数字的测量条件，并与 lz4kd 同场对比。

**(1) 事实部分成立。** `lz4accel.c/h` 在 KylinKernel 与 SHuiTU68/OPLUS 两处
确实同源、`lz4armv8.S` 指令体相同（仅寄存器分配不同）；它确实不是压缩算法而是
LZ4 解码加速器，不能当 zram 算法用。这些与 §60.3 一致。

**(2) 数字不能跨格式移植，且测量基线有问题。** 用完全相同的代码、同一台设备、
同一份 8192 页样本，只改变“C 侧是否被 sanitizer 插桩”：

```text
                       LZ4 C      lz4asm      lz4kd      lz4asm/LZ4C
无插桩（真实内核条件）  1797 ns    1729 ns    1659 ns       1.04x
ASan 插桩 C 侧          4009 ns    1746 ns    3943 ns       2.30x
```

**同一份汇编，比值从 1.04× 变成 2.30×——唯一的变量是 C 侧被插桩。**
`.S` 汇编文件天然没有 sanitizer 插桩，所以“C 有插桩 / asm 无插桩”会把 asm
的收益放大 2–3 倍。

那段的 3893 ns（基线）与 `2.06×` 正好落在这个插桩区间：3893 ≈ 本表 4009 ns
的 ASan 基线，1890 ≈ 本表 1746–1729 ns 的 asm。**即那次测量是在 C 侧带
sanitizer/KASAN、asm 侧不带的条件下做的，2.06× 是插桩差异，不是 lz4asm 的
真实收益。**

**(3) 为什么 dash 上这个测法不成立。** dash 内核确实 `CONFIG_KASAN=y`
（`stock.config:7570`，`KASAN_HW_TAGS`/`KASAN_VMALLOC`），但**实际编译出的
crypto 对象零插桩**：

```text
dash/out/os4-compat/crypto/lz4kd/lz4kd_decode.o  ->  U memcpy, U memset （仅 2 个）
dash/out/os4-compat/crypto/lz4.o                 ->  0 asan 符号，0 MTE 指令
```

即在这份树里，KASAN 只对 `mm/` 等子系统生效（`mempool.o` 有 5 个 asan 符号），
crypto 压缩路径本来就不带这种开销。所以拿一个“带插桩的 C”当基线，
在 dash 上**不代表任何真实运行路径**。

**(4) 与 lz4kd 的同场结论（无插桩，真实条件）。**

| 路径 | ns/4KB 页 | MiB/s | vs LZ4 C | vs lz4kd |
|---|---|---|---|---|
| LZ4 C | 1797 | 2173 | — | −8% |
| lz4asm（Kylin NEON） | 1729 | 2258 | **+4%** | −4% |
| **lz4kd（4KB 档 lz4k）** | **1659** | **2353** | **+8%** | 基准 |

**lz4kd 比 lz4asm 还快 4%。** 这与 §60.8 的独立测量（lz4kd 1.64 us vs
lz4asm 1.68–1.74 us）一致，两次实验互相印证。

**(5) 另外两点校正。**
- 那段说“零改动编进 6.6 树、编译无 warning”——能编译通过不代表能用于 zram：
  `lz4asm` 只提供 `_lz4_decompress_asm` 解压入口，**没有压缩入口**，而 zram
  算法必须同时提供 compress 与 decompress，见 §60.3。
- 挂载点差异（Kylin 挂 EROFS、OPLUS 挂 F2FS `fs/f2fs/compress.c:353`）是对的，
  但那两处**都工作在 LZ4 格式上**。dash 的 zram 用 lz4kd（LZ4K 格式），
  仍不适用。

**(6) 真实结论。** lz4asm 在 LZ4 格式上是有效的 NEON 加速器，但：
- 真实收益是 **+4%（noprfm 变体 +8%）**，不是 2.06×；
- 比现有 lz4kd **慢 4%**；
- 不能当 zram 算法（无压缩入口、格式不兼容）。
它值得做的场景仍是 **EROFS 的 LZ4 解压**（F3），那里格式匹配且有 p99 收益。

#### 60.10 结论

1. **lz4kd 的 `d` 确实没用**（§60.6 三重验证：无调用者、码流哈希相同、状态区
   实只用 8192 B），其算法 = 标准 lz4k 的 4 KB 档，且已针对 4KB 重写过编码器
   （CR 比 2020 标准版好 3~6%）。4KB 码流与标准版**双向兼容**。但该宏让内核
   每页多清零 24 KiB，实测成本约 1.5% 编码速度。
2. **OPLUS lz4k 是标准 lz4k 的 64KB 档副本**，与 4KB 页 zram 不兼容，且 CR 更差；
   它自身也没有 NEON。
3. **lz4asm 不能用于 lz4kd**（LZ4 格式解析器，位布局不同）；对 lz4kd 而言是
   正确的“不做”。
4. **给 lz4kd 加 NEON 的收益已被两组实验证明在噪声内**：编译器放开向量化
   ±4%，且真正的瓶颈是编码（600 MiB/s）而非解码（3 GiB/s）。
5. **lz4p 不值得引入**：解码 +3~10%、编码仍慢于 lz4kd，代价是丢掉 3~6% CR。
6. **外部“lz4asm 2.06×”是插桩差异**（§60.9）：同代码同机器，仅 C 侧是否带
   sanitizer 就能让比值在 1.04× 与 2.30× 之间跳变；dash 实际编译的 crypto
   对象零插桩，真实收益是 +4%，且仍慢于 lz4kd 4%。

### 61. 内核插桩/加固 flag 的真实开销审计（2026-11-29，源码级 + 真机 ARM64）

**证据分级：源码级确认（编译命令与产物反汇编）+ 真机实测。** 触发问题：当前内核
是否存在 KASAN/插桩/调试导致的性能损失；`-mgeneral-regs-only
-fno-omit-frame-pointer -ftrivial-auto-var-init=zero -fstack-protector-strong`
这组 flag 是否必要、能否优化。**未重启设备，全部为只读检查与用户态 microbench。**

#### 61.1 结论先行

| 疑点 | 实际状态 | 证据 |
|---|---|---|
| KASAN 编译期插桩 | **不存在** | 编译命令只有 `-fsanitize=kcfi`；全内核抽样 80 个 `.o`，MTE 指令数 **0** |
| KASAN 运行时开销 | **不存在（且这台 CPU 用不了）** | CPU `Features` 无 `mte`；`hw_tags.c:240` `if (!system_supports_mte()) return;` → `kasan_flag_enabled` 永不为真 |
| MTE 硬件检查 | 未启用 | 同上；MT6991 非 ARMv8.5+ MTE 机型 |
| `ftrivial-auto-var-init=zero` | **真实存在，是四项里最贵的一项** | 见 §61.3 |
| `-fno-omit-frame-pointer` | 存在，成本微小但**必要** | `mtk_mbraink` 依赖 x29 链回溯（见 `perf.fragment:19-23`） |
| `-fstack-protector-strong` | 存在，成本微小 | 523 个厂商模块 import `__stack_chk_fail` |
| `-fsanitize=kcfi` / `-mbranch-protection=pac-ret` | 存在，成本微小 | KCFI 是 ABI 约定，不能去 |
| `-mgeneral-regs-only` | 存在，**对 lz4kd 等标量代码零成本** | §60.5 已证：放开它向量化收益在噪声内 |

**核心结论：当前刷入的 `#6`（os4-compat NoLTO）没有 KASAN 插桩、没有 MTE 检查，
不存在“被 KASAN 拖慢”的问题。** 之前 §60.9 里那段外部“2.06×”的基线是**测试
程序自身的 sanitizer**，与内核实际构建无关。

#### 61.2 为什么 KASAN 没有插桩：`Makefile.lib` 的 HW_TAGS 短路

```text
scripts/Makefile.lib:158-163
ifeq ($(CONFIG_KASAN),y)
ifneq ($(CONFIG_KASAN_HW_TAGS),y)          <-- HW_TAGS=y 时整段跳过
    _c_flags += $(if ..., $(CFLAGS_KASAN), $(CFLAGS_KASAN_NOSANITIZE))
endif
endif
```

`CONFIG_KASAN_HW_TAGS=y`（`os4-compat/.config:7688`）→ **编译期不加任何
`-fsanitize=kernel-hwaddress`**。HW_TAGS 的设计是把检查交给 MTE 硬件，不靠编译器
插桩。而 `mm/kasan/hw_tags.c:240` 在 CPU 无 MTE 时直接 `return`，连
`kasan_flag_enabled` 都不置位。

实测反证：

```text
dash/out/os4-compat/{fs,mm,crypto} 抽样 80 个 .o  -> MTE 指令(irg/stg/ldg) = 0
所有 .o 的编译命令  -> -fsanitize 仅 kcfi，无 kasan
device /proc/cpuinfo Features -> 无 mte（有 sve/sve2）
```

`mm/kasan/hw_tags.c` 还被本仓库改过（`git diff` 12 行），默认
`kasan_arg = KASAN_ARG_OFF`，仅为保住 `kasan_flag_enabled` 符号供 34 个厂商 ko
import。**即 KASAN 在这个内核里纯粹是 ABI 占位，零运行时成本。**

#### 61.3 四项加固 flag 的实际开销（真机 ARM64，逐项隔离）

方法：同一份代码、同一台设备，逐项加 flag 编译成 ARM64 静态二进制，各跑
3 轮取稳定值。两个测试：
- **深调用链 + 512B 栈缓冲**（最坏情况，放大栈相关开销）
- **嵌套调用 + 200B 结构体局部变量**（贴近内核热路径）

最坏情况（深链 + 512B 栈数组，ns/call，3 轮一致）：

```text
lean         45    基准
+zeroinit    50-51   +11~13%   <-- ftrivial-auto-var-init=zero
+ssp         46      +2%
+kcfi/pac    47-49   +4~9%
+frameprt    46-48   +2~6%
```

贴近内核热路径（嵌套调用 + 200B 局部，ns/iter，3 轮）：

```text
                r1      r2      r3    平均增量
lean          44.25   43.87   43.78   基准
+zeroinit     44.54   44.61   44.56   +1.5%
+ssp          44.73   44.75   46.86   +2.3%
+kcfi/pac     45.73   45.70   45.76   +4.0%
+frameprt     46.21   46.09   45.86   +4.8%
全叠加(kernel) 47.93   48.22   47.88   +8.9%
```

**四项全叠加在真实热路径上是 8-9% 开销，其中 kcfi/pac 与帧指针各占约 4%。**
在 zram 编码/解码这类不返回、不进深链的紧循环里，§60.5 已实测其影响在噪声内
（<2%）。

#### 61.4 这些 flag 是否必要

| flag | 必要性 | 依据 |
|---|---|---|
| `-fsanitize=kcfi` + `pac-ret` | **必须保留** | 厂商 `.ko` 按 KCFI typeid 调用内核函数；去掉会导致 indirect call 校验失败。`configure.sh:181` 把 `CONFIG_CFI_CLANG` 列为 required 断言 |
| `-fno-omit-frame-pointer` | **必须保留** | `mtk_mbraink` 用 `__builtin_return_address()` 走 x29 链；`perf.fragment:19-23` 记录首次 NoLTO perf boot 关掉它后 NULL-deref |
| `-fstack-protector-strong` | **可去但有 ABI 风险** | 523 个厂商模块 import `__stack_chk_fail`；符号必须存在，但宏本身不是模块调用目标，理论可关（`build.sh` 正是这么做的，见下） |
| `-ftrivial-auto-var-init=zero` | **可去，收益最大** | 来自 `stock.config:7006`（原厂配置），非本仓库要求；`perf.fragment:13` 已明确 `# CONFIG_INIT_STACK_ALL_ZERO is not set` + `CONFIG_INIT_STACK_NONE=y` |
| `-mgeneral-regs-only` | **可去，但无收益** | §60.5 实测放开向量化后 lz4kd ±4%、甚至更慢；只有需要 SIMD 的代码才值得单独 `CFLAGS_REMOVE_` |

#### 61.5 已有的优化通道：`DASH_PERF=1` 早就写好了，但 `#6` 没启用

`build.sh:29-37` 在检测到 `CONFIG_DASH_PERF_EXPERIMENT=y` 时会注入：

```bash
kcflags+=" -march=armv9.2-a+nosve2+nosve+aes+sha2+sha3+sm4+fp16fml"
kcflags+=" -mbranch-protection=none -fno-stack-protector"
```

`perf.fragment` 同时关掉 `INIT_STACK_ALL_ZERO`/`UBSAN`/`KFENCE`/
`INIT_ON_ALLOC`/`SLAB_FREELIST_HARDENED`。**这是为性能预热好的一条通道。**

但当前构建 **`# CONFIG_DASH_PERF_EXPERIMENT is not set`**
（`os4-compat/.config:662`），所以：

```text
实际生效: -fstack-protector-strong -ftrivial-auto-var-init=zero
          -fno-omit-frame-pointer -fsanitize=kcfi -mbranch-protection=pac-ret
```

即 §61.3 里“全叠加”那一列就是 `#6` 的真实状态。**要把这 8-9% 拿回来，只需要
`DASH_PERF=1` 重新配置构建**（README 记录 2026-11-22 生产版曾用 DASH_PERF，
后改为标准 Full LTO）。

#### 61.6 可执行的优化建议（按收益排序）

| # | 动作 | 预期收益 | 风险 |
|---|---|---|---|
| 1 | 构建时加 `DASH_PERF=1`（关 `INIT_STACK_ALL_ZERO` + 去 `-fstack-protector`） | 热路径 **5-7%**（§61.3 中 zeroinit 1.5% + ssp 2.3% 之外，还含 `-march=armv9.2` 收益） | 中：`__stack_chk_fail` 符号仍需存在（`CONFIG_STACKPROTECTOR` 配置保留，只改 codegen，`build.sh` 已是这个设计）；需重刷验证 |
| 2 | 单独关 `CONFIG_INIT_STACK_ALL_ZERO`（不动 stack protector） | 约 **1.5%** 热路径；最坏情况 12% | 低：`stock.config:7006` 是原厂值，关掉只是失去 uninit-stack 防护；无 ABI 影响 |
| 3 | `-mgeneral-regs-only` 对 lz4kd 放开 | **0%**（§60.5 实测噪声内） | 不建议：还要写 `CFLAGS_REMOVE_`，无收益 |
| 4 | 关 KASAN | **0%**（本就没插桩） | 不建议：会丢 `kasan_flag_enabled`，34 个厂商模块可能失败 |

**注意**：以上都涉及重新构建和刷机，本次未执行（用户要求不重启设备）。
`DASH_PERF=1` 会改 `-mbranch-protection` 与 `-march`，属于 codegen 级变更，
必须走完整 `finalize.sh` + 实机验证流程。

#### 61.7 （可选）delta 的收益估算：无实机、跑真代码（2026-11-29）

不依赖 ExtM 改造、不刷机，直接用本树 `crypto/lz4kd/` 的**真实 delta 代码**
（`lz4kd_encode_delta.c` / `lz4kd_decode_delta.c`，`-DLZ4K_DELTA`）在真机上跑，
以“相邻页作参考页”模拟 delta 在 zram 上的最佳使用方式。

样本：设备上 8192 页（71 MB 的 ELF/JAR 拼接）与 336 页（libc 前 1.3 MB）。

```text
pages=8192  pairs=4096
  plain lz4kd : 10452464 B
  with delta  :  9238258 B   -> 省 11.6%
  delta 在 3880/4096 对上更优 (95%)；decode 失败 0

pages=336   pairs=168
  plain lz4kd :   421610 B
  with delta  :   363848 B   -> 省 13.7%
  delta 在 165/168 对上更优 (98%)；decode 失败 0
```

同一批数据的吞吐：

```text
ENCODE  plain 6620 ns/page  |  delta 34920 ns/page   -> delta 是 plain 的 5.3x
DECODE  plain 1021 ns/page  |  delta  1470 ns/page   -> 1.44x（含参考页 memcpy）
```

（336 页小样本的 decode 比值 0.71x 是缓存热/样本偏差，以 8192 页那组为准。）

**结论：delta 的收益是“省 12% 空间，代价是编码慢 5 倍”。** 而 §61.3 已测出编码
本来就是 zram 的瓶颈（620 MiB/s vs 解码 3 GiB/s）——把瓶颈环节再拖慢 5 倍，
对日常使用是净损失。这也独立印证了 `#lz4kd` 会话里的判断：delta 不划算。

**注意本估算的两个乐观前提：**
1. 假设“相邻页恰好相似”。真实 zram 的页来自不同进程，相似页**不一定物理相邻**，
   要真用上 delta 必须先有“相似页识别 + 页别名/迁移”那一层（即 SDDC/Crystal
   那套几百 KB 的额外机制），而那套在 houji 上有已知读回错页/零页问题。
2. 这是纯算法层测量，没有算进 `zcomp_ext`/sddc 元数据、参考页常驻内存、
   以及失去 ExtM 的代价。

#### 61.8 `CONFIG_INIT_STACK_ALL_ZERO` 已关闭（2026-11-29，配置级验证）

按机主要求，把 stack auto-init 关掉。落点选在**唯一权威功能输入**
`dash/configs/features.fragment`（不是 `perf.fragment`，也不是 `stock.config`，
后者是原厂基线快照，保持不动）：

```ini
# CONFIG_INIT_STACK_ALL_ZERO is not set
CONFIG_INIT_STACK_NONE=y
```

并在 `configure.sh` 的 `required` 断言里加 `CONFIG_INIT_STACK_NONE`，防止
`olddefconfig` 静默丢弃。

**为什么安全**：`Makefile:899-906` 的 `INIT_STACK_ALL_ZERO` 分支只往
`KBUILD_CFLAGS` 追加 `-ftrivial-auto-var-init=zero`，**不导出任何符号、不改任何
结构体布局**（对照：`init_on_alloc`/`init_on_free` 是 `EXPORT_SYMBOL` 的，但那是
`INIT_ON_ALLOC_DEFAULT_ON`，本次没动）。因此厂商 `.ko` 的 ABI/符号依赖不受影响。

`make config FAST=1` 验证：

```text
dash/out/dash/.config:7121  CONFIG_INIT_STACK_NONE=y
dash/out/dash/.config:7122  # CONFIG_INIT_STACK_ALL_PATTERN is not set
dash/out/dash/.config:7123  # CONFIG_INIT_STACK_ALL_ZERO is not set
```

其余关键项未受影响：`CONFIG_CRYPTO_LZ4KD=y`（7317）、`CONFIG_KASAN=y`（7685）、
`CONFIG_CFI_CLANG=y`（761）、`CONFIG_STACKPROTECTOR_STRONG=y`（749）。
`required` 断言全部通过（`make config` 未 `die`）。

**预期收益**：§61.3 实测 1.5%（热路径）～12%（最坏情况：深调用链 + 大栈缓冲）。
**本次未编译、未刷机**（机主要求跳过），实际收益需下次构建后复测。

#### 61.9 lz4kd 比标准 lz4k 好的 3–6% 从哪来（消融实验，2026-11-29）

§60.1 测出 `lz4kd` 比标准 `lz4k` 的 4KB 档 CR 好 3–6%，但两者 4KB 码流**双向
兼容**。这看似矛盾：兼容说明格式相同，那收益必然来自**搜索质量**而非格式。
用真实代码做消融，把 lz4kd 逐项改回 lz4k 的对应实现，看 CR 变化
（7727 个可压缩页，数值越小越好）：

```text
lz4kd orig        18991510   基准
lz4kd hash6       19446243   +2.4%   （把 hash64_5b 换回 lz4k 的 hash64_6b）
lz4kd one-probe   20724526   +9.1%   （去掉第二遍探测，改为 lz4k 的单遍搜索）
lz4kd both        21015391   +10.7%  （两项都改）
std lz4k 4KB      19633259   +3.4%
```

**归因结论：收益来自两处搜索策略差异，格式完全一致。**

1. **双遍探测（贡献最大，约 6.7 个百分点）**。lz4kd 每个位置连查两次
   `hash(r)` 和 `hash(r+1)` 才前进，等于把有效步长减半、匹配命中率更高；
   lz4k 每轮只查一次。`§60.1` 里 lz4kd 的 `STEP_LOG2=5` 与 lz4k 相同，所以
   差异不在步长，而在**每步探测次数**。
2. **哈希函数（约 1 个百分点）**。lz4kd 用 `hash64_5b`（取 5 字节、m=889523592379），
   lz4k 用 `hash64_6b`（取 6 字节、m=227718039650203）。5 字节哈希的桶分布
   在 4KB 页上更贴合 LZ4K 的 `HT_LOG2=12` 表。

这也解释了为什么 `both` 变体（+10.7%）比**真正的 lz4k**（+3.4%）还差：`both`
只改了这两个点，但保留了 lz4kd 的 `OFF_LOG2/NR_LOG2` 与输出编码器，所以它不是
lz4k。反过来说，lz4kd = lz4k 格式 + 更贵的搜索 + 4KB 专用输出路径。

**代价**：双遍探测让编码更慢。§60.2/§60.8 实测 lz4kd 编码 ~620 MiB/s
（vs LZ4 C 461 MiB/s），解码 ~3 GiB/s。

#### 61.10 为什么内核不能随便用更多指令集（尤其 SVE）（2026-11-29，真机 + 源码）

**结论：不是“不想”，是 SVE 在内核里拿不到任何额外位宽。**

**(1) 内核态 SVE 的向量长度被硬编码为 16 字节。**
`arch/arm64/kernel/fpsimd.c:125-132`：

```c
[ARM64_VEC_SVE] = {
	.name = "SVE",
	.min_vl = SVE_VL_MIN,
	.max_vl = SVE_VL_MIN,        /* <= 不是硬件 VL，是内核上限 */
	.max_virtualisable_vl = SVE_VL_MIN,
},
```

内核只承认 `SVE_VL_MIN = 16 字节`，与 NEON 的 128 位**完全一样**。真机实测
`/proc/sys/abi/sve_default_vector_length = 16`，用户态 `svcntb()` 也返回 16。
这台 MT6991 的 SVE 实现本身就是 16 字节宽，**用 SVE 比 NEON 没有任何位宽优势**，
只是换了套指令编码。

**(2) 内核态不保存 SVE 状态。**
`build.sh:31` 的注释就是这条：*"SVE/SVE2 stay disabled: kernel mode does not
preserve SVE state."* `kernel_neon_begin()`（`fpsimd.c:1908`）只做
`fpsimd_save()`/`fpsimd_flush_cpu_state()`，管的是 FPSIMD 寄存器；SVE 的
`z/p` 寄存器在异常返回/上下文切换时不被内核路径保护。所以在内核里用 SVE
是**未定义行为**，不是性能取舍。

**(3) `-march` 档位对现有代码没有可测收益。**
真机同一份 lz4kd，用五档 `-march` 编译（ns/page，两轮）：

```text
             ENC    DEC
v8-a        5970   1427 / 1404
v8.2+dot    5974   1409 / 1431
v9-a        5987   1460 / 1397
v9.2(dash)  5987   1399 / 1458      <-- 当前 perf 通道用的档位
v9.2+full   5993   1418 / 1412
```

**全在 ±1% 噪声内。** 原因：lz4kd 是纯标量整数代码（4/8 字节 load/store +
比较 + 跳转），没有任何 SIMD 数据并行；`-march` 提升的是“**可被利用的**指令”
（dotprod、sm4、sha3、fp16 融合等），而这段代码没有能吃到它们的算子。

**(4) 什么情况下才值得上更多指令集。**
只有当代码本身有数据并行 + 内核态允许用 NEON 时才成立，而且必须：
- 汇编实现（`.S`）或 `CFLAGS_REMOVE_... += -mgeneral-regs-only` 的独立编译单元；
- 调用点包在 `kernel_neon_begin()/kernel_neon_end()` 之间，且调用者保证
  `may_use_simd()`（不能在中硬中断/NMI/关中断上下文）；
- 收益要能盖过每次调用的 `fpsimd_save()` 开销。

§60.3/§60.8 已验证：lz4asm 这种“真的用了 32 条 NEON 指令”的解码器，在 4KB 页上
真实收益也只有 +4%（p99 降 35%），且比不上现有 lz4kd。**这就是“更多指令集”
在本工作负载上的实际上限。**

#### 61.11 把 dash 全部指令集交给编译器会发生什么（实测，2026-11-29）

问题：如果去掉 `-mgeneral-regs-only`、并用 `-march=armv9.2-a+sve2+...` 把所有
指令集都打开编译 dash 的代码，会生成什么、运行会怎样。

**(1) 编译器会静默生成 SVE 指令，而且会进到真会执行的热路径。**

同一份 `lz4kd_decode.c`，两种编译方式：

```text
-mgeneral-regs-only（内核现状）        : SIMD/SVE 指令 = 0
-march=armv9.2-a+sve2+...（全开）      : NEON 22 条 + SVE 6 条
```

SVE 那 6 条落在 `out_repeat_slow()`——**LZ4K 的 match 展开拷贝循环**：

```text
<out_repeat_slow>:
  46c: 2558e3e0   ptrue  p0.h
  47c: a4294060   ld1b   { z0.h }, p0/z, [x3, x9]
  480: e4294040   st1b   { z0.h }, p0,      [x2, x9]
  4a0: 2518e3e0   ptrue  p0.b
  4ac: a40b4060   ld1b   { z0.b }, p0/z, [x3, x11]
  4bc: e40b4040   st1b   { z0.b }, p0,      [x2, x11]
```

即：编译器把“逐字节 memcpy 循环”向量化成了 SVE 的 `ld1b/st1b`。这不是死代码——
`out_repeat_slow` 被 `decode()`（`lz4kd_decode.c:187`）在 offset < R_COPY_MIN 的
重叠匹配时调用，是 zram 解压的常规路径。

**(2) 哪些 `-march` 档位会踩进来（关键）**

```text
armv8-a / armv8.2-a+dotprod / armv8.5-a   ->  SVE=0  NEON=22   安全
armv9-a                                   ->  SVE=6  NEON=22   << 静默引入
armv9.2-a                                 ->  SVE=6  NEON=22   << 静默引入
armv9.2-a+nosve                           ->  SVE=0  NEON=22   安全
armv9.2-a+nosve+nosve2                    ->  SVE=0  NEON=22   安全
```

**`armv9-a` 及以上默认包含 SVE**，必须显式 `+nosve` 才能关掉。`build.sh:34`
之所以写 `-march=armv9.2-a+nosve2+nosve+...`，就是在防这个。
（但注意：`build.sh` 那段只在 `DASH_PERF_EXPERIMENT=y` 时才生效，且此时它同时
加了 `-fno-stack-protector`；当前构建未启用，所以**现在用的是 Makefile 默认
`-mgeneral-regs-only`、无 `-march`，是安全的**。）

**(3) 用户态跑不出问题，但内核态会——区别在于谁保存 z/p 寄存器。**

用户态实测（同一份代码，三个变体，真机 ns/page，3 轮）：

```text
                        ENC     DEC
general-regs-only      6279    1601/1695/1730
全开(含 SVE)           6256    1620/1631/1562
全开(+nosve)           6289    1568/1616/1637
```

**三者都在 ±8% 噪声内，没崩，也没变快。** 原因：用户态异常返回时内核做完整的
SVE 上下文切换（`fpsimd_save()` → `sve_save_state()`，`fpsimd.c:520`），
且这台 MT6991 的 SVE 向量长度实测就是 **16 字节**（`svcntb()=16`，
`/proc/sys/abi/sve_default_vector_length=16`），与 NEON 位宽相同，**没有额外收益**。

内核态的情况根本不同：

```text
fpsimd.c:125-132
[ARM64_VEC_SVE] = {
	.min_vl = SVE_VL_MIN,
	.max_vl = SVE_VL_MIN,        /* 内核只承认 16 字节 */
	.max_virtualisable_vl = SVE_VL_MIN,
}
```

- `kernel_neon_begin()`（`fpsimd.c:1908`）只调 `fpsimd_save()` +
  `fpsimd_flush_cpu_state()`，**不调 `sve_save_state()`**——SVE 的 `z/p`
  寄存器不在它的保护范围内。
- `fpsimd_save()` 里的 `sve_save_state()` 分支（`:520`）服务于**用户态任务
  切换**，判据是 `TIF_SVE` 线程标志，内核路径不会命中。
- 内核全树 `arch/arm64/lib/*.S`、`arch/arm64/crypto/*.S` **零 SVE 指令**，
  upstream 从不在内核里用 SVE。

**(4) 实际会发生什么**

1. **不会有编译错误**——编译器不知道自己在给内核编译，`-march` 照单全收。
2. **不会有启动崩溃**——SVE 指令在这颗 CPU 上能正常译码执行。
3. **会静默破坏用户态 SVE 状态**：内核态用 `z0/p0` 写入后，该 CPU 的
   `TIF_SVE` 任务若恰好是“live SVE state”（`fpsimd_save()` 注释里的
   `last->to_save == FP_STATE_CURRENT && TIF_SVE`），返回用户态时
   `fpsimd_save()` 会比对 `sve_get_vl() != vl` 并 `force_signal_inject(SIGKILL)`
   ——**直接杀进程**；若 VL 恰好相等则不报错，而是把内核写脏的 `z` 寄存器
   当成用户数据还原，**造成静默数据错乱**。
4. **性能无收益**：VL=16 = NEON 位宽，且 §61.10 已测 `-march` 提档对本工作
   负载 ±1%。

**这就是为什么 `-mgeneral-regs-only` 不是保守，而是正确性要求**：
它让编译器在所有内核 C 文件里禁用 FP/SIMD/SVE 寄存器，从源头保证内核不会
碰这些寄存器。个别确实需要用 SIMD 的文件（如 `aegis128-neon-inner.o`）才
单独 `CFLAGS_REMOVE_... += -mgeneral-regs-only`，并且只用 NEON，不用 SVE。

**现有 SIMD 豁免先例（全部只用 NEON，无 SVE）**：

```text
arch/arm64/lib/Makefile:10        CFLAGS_REMOVE_xor-neon.o        += -mgeneral-regs-only
crypto/Makefile:122               CFLAGS_REMOVE_aegis128-neon-inner.o += -mgeneral-regs-only
lib/raid6/Makefile:47-51          CFLAGS_REMOVE_recov_neon_inner.o / neon1..neon8.o
```

这些文件用 `-march=armv8-a` 级别的字符，从不请求 SVE——upstream 的惯例就是
“内核里最多到 NEON”。

#### 61.12 delta 已从构建中移除（2026-11-29，源码级 + 回归验证）

按机主要求，把 lz4kd 里用不到的 delta 部分从构建中删掉。改动两处源
（`crypto/lz4kd/Makefile` 及其在补丁里的同一段，避免重新 apply 时回退）：

```diff
 lz4kd-objs := \
 	lz4kd_crypto.o \
 	lz4kd_encode.o \
-	lz4kd_decode.o \
-	lz4kd_encode_delta.o \
-	lz4kd_decode_delta.o
+	lz4kd_decode.o

-ccflags-y += -I$(src)/include -DLZ4K_DELTA -O3
+ccflags-y += -I$(src)/include -O3
```

**删除是安全的，四重验证：**

1. **没有调用者**：全树 `lz4kd_encode_delta`/`lz4kd_decode_delta` 的引用只有
   `include/linux/lz4kd.h` 的文档注释；`lz4kd_crypto.c` 只挂
   `coa_compress`/`coa_decompress`。
2. **没有厂商模块依赖**：本机 60 个 `.ko` 样本 `llvm-nm -u` 无任何 `lz4kd`
   引用；设备 `/proc/crypto` 显示 `lz4kd` 的 `module: kernel`、`refcnt: 1`
   （只来自 zram 自己）。ABI 基线（`abi_symbollist.raw`/`abi-baseline.json`）
   里 `lz4kd` 计数为 **0**。
3. **能编译**：不带 `-DLZ4K_DELTA` 编译 `lz4kd_encode.c`/`lz4kd_decode.c` 通过
   （`lz4kd_encode_delta.c:31` 的 `#ifdef LZ4K_DELTA` 只是包住
   `lz4kd_encode_state_bytes_min` 的导出，删掉 define 后由 `lz4kd_encode.c`
   自己导出 8 KiB 版本）。
4. **码流与 CR 不变**：304 页样本往返全部正确，压缩流 FNV-1a 哈希
   **前后完全一致**：

```text
无 delta 版: state_bytes_min=8192   blocks=304 total=979843 fnv=5d117dfbf841cdcc
有 delta 版: state_bytes_min=32768  blocks=304 total=979843 fnv=5d117dfbf841cdcc
```

**收益**：少编译 2 个翻译单元（484 行）；每 CPU 编码状态从 32 KiB 降到 8 KiB；
每次 encode 的 `m_set(state,0,...)`（`lz4kd_encode.c:380`）少清 24 KiB，
§60.6 实测约 **+1.5% 编码吞吐**（585→594 MiB/s）。

**注意**：本树 `crypto/lz4kd/` 是 patch 生成物，手工改会被
`apply-patches.sh` 覆盖——所以补丁源里的同一段也一并改了，并修正了
`@@ -0,0 +1,10 @@` → `@@ -0,0 +1,7 @@` 的 hunk 计数。

#### 61.13 编译器在内核允许范围内是否已经开到最大（2026-11-29，编译命令审计）

从真实构建的 `.lz4kd_decode.o.cmd` 提取的优化相关 flag：

```text
-O2 ... -O3                      (lz4kd 的 Makefile 后置 -O3，覆盖内核 -O2)
-mtune=cortex-a720               (CONFIG_DASH_ARM64_TUNE)
-mllvm -regalloc-enable-advisor=release    (CONFIG_DASH_MLGO_REGALLOC，已生效)
-fprofile-sample-use=.../kernel.afdo        (CONFIG_AUTOFDO_CLANG)
 -fdebug-info-for-profiling / -mllvm -enable-fs-discriminator=true
-falign-functions=4
-fsanitize=kcfi -mbranch-protection=pac-ret
-mgeneral-regs-only
```

**已经开满的部分**（无需再动）：AutoFDO 采样 profile（官方 6.6.144 / Pixel 10
采集，README 记录 Boot +3.3%、Cold app launch +4.2%、Binder-rpc +28.3%）、
MLGO regalloc、`-mtune=cortex-a720`、函数对齐、`-O3`（lz4kd）。

`-O2` vs `-O3` vs `-Oz` 实测（ns/page，3 轮）：

```text
      ENC               DEC
-O2   5973/5983/5971    1401/1402/1418
-O3   5976/5974/5979    1394/1400/1401
-Oz   6198/6197/6209    1563/1566/1564
```

**-O2 与 -O3 在 lz4kd 上无差别（噪声内）；-Oz 明确更差（编解码都慢 3~11%）。**
保留 -O3 无害，但它不是收益来源。

**还没开、但可以开的（按收益/风险排序）**：

| # | 项 | 现状 | 预期 | 风险 |
|---|---|---|---|---|
| 1 | 去掉 `-ftrivial-auto-var-init=zero` | **本次已做**（§61.8） | +1.5%（热路径）~12%（最坏） | 低，无符号影响 |
| 2 | 去掉 delta 编译 + `-DLZ4K_DELTA` | **本次已做**（§61.12） | +1.5% 编码；省 2 个 TU | 低，码流不变 |
| 3 | `DASH_PERF=1`（去 `-fstack-protector-strong` + `-march=armv9.2-a`） | 通道就绪，未启用 | 再 +2~4% | 中：`__stack_chk_fail` 符号仍在，但 codegen 变了，需实机验证 |
| 4 | 全内核 `-O3` | 内核默认 -O2 | 实测 lz4kd 无差别 | 不建议：内核整体 -O3 涨体积、可能变慢 |
| 5 | `-fno-math-errno` 等浮点 flag | 未开 | **0%** | 不值得：内核 C 代码根本不用浮点（`-mgeneral-regs-only`） |
| 6 | 更多 `-march` 指令集 | 未开 | **0%**（§61.10 实测 ±1%） | 不建议：还会误引入 SVE（§61.11） |

**结论：在“不破坏 ABI/正确性”的约束下，编译器侧已经基本开满。** 剩下的收益
空间不在编译器，而在 ① 已有配置项没启用（`DASH_PERF`）、② 代码本身
（如 lz4kd 的双遍搜索换 CR，§61.9）。

#### 61.14 当前还能做的安全优化清单（2026-11-29 汇总）

把 §60–§61 所有已验证项按“是否安全 / 收益是否已实测”归拢。**"安全" 的定义：
不改导出符号、不改结构体布局、不改 on-swap 码流、不引入内核态 SIMD。**

**A. 已做（本次会话）**

| 项 | 收益（实测） | 验证状态 |
|---|---|---|
| 关 `CONFIG_INIT_STACK_ALL_ZERO` | +1.5% 热路径，最坏 12% | 配置级验证，**未编译/未刷机** |
| 移除 delta 编译 + `-DLZ4K_DELTA` | +1.5% 编码；省 2 TU / 每 CPU 24 KiB | 编译通过 + 码流哈希一致，**未编译内核/未刷机** |

**B. 可做、低风险、需一次构建+刷机验证**

| 项 | 预期 | 说明 |
|---|---|---|
| `DASH_PERF=1` 重新构建 | +2~4% | 去掉 `-fstack-protector-strong` codegen + `-march=armv9.2-a+nosve`。`__stack_chk_fail` 符号仍由 config 保留，厂商 ko 不受影响。这是最后一块“现成但没启用”的收益 |

**C. 可做、收益明确但要权衡**

| 项 | 收益 | 代价 |
|---|---|---|
| 自建 zram 承接 ExtM（`#lz4kd` 会话路线） | 不再依赖 vendor ko，可用自编 zram | 移植 `bixi-v-oss` zram_drv + 9 个缺失函数；与 delta 无关 |
| `zram` 用 LZ4HC 替代 lz4kd | CR 更好 4~5%（§60.1 的 LZ4HC 数据） | 编码慢一个数量级，不划算 |

**D. 验证过但**不建议**（收益 ≤0 或有硬风险）**

| 项 | 理由 |
|---|---|
| 开 SVE / 更宽 `-march` | §61.10/61.11：VL=16 无收益，且内核态不保存 z/p，会 SIGKILL 或静默错数据 |
| 放开 `-mgeneral-regs-only` 向量化 lz4kd | §60.5：收益在 ±4% 噪声内，手写 NEON 还破坏重叠语义 |
| 引入 lz4asm 加速 zram | §60.3/60.8/60.9：格式不兼容，且比 lz4kd 慢 4% |
| 引入 lz4p | §60.4：编码仍慢于 lz4kd，丢 3~6% CR |
| 启用 delta | §61.7：省 12% 空间但编码慢 5 倍；且需放弃 ExtM |
| 关 KASAN | §61.1：本就没插桩，0 收益，会丢 `kasan_flag_enabled`（34 个 ko 依赖） |
| 全内核 `-O3` | §61.13：lz4kd 上 -O2/-O3 无差别，整体 -O3 涨体积 |

**E. 真正的性能大头不在这些开关上**

§21 与 STATUS 的记录显示：真正影响体感的是 `-mtune=cortex-a720` + AFDO +
MLGO（都已开启）、UFS 调度（fastdiscard，已做）、以及 zram 编码瓶颈本身
（~620 MiB/s，受限于算法而非编译）。**继续在编译 flag 上抠，边际收益已经很小。**

#### 61.15 逐一实测"手动开 -O3 是否有明显收益"（2026-11-29，真机 ARM64）

问题：内核默认 `-O2`，有没有哪些代码手动改 `-O3` 能明显变快。方法：挑出内核
真正热、且可独立验证的实现，用**内核真实编译命令**（从 `.o.cmd` 重放）对比
`-O2`/`-O3`，再在真机上量吞吐。

**结论先行：没有一个能测出明显收益。全部在噪声内。**

| 候选 | O2 | O3 | 结果 |
|---|---|---|---|
| **crc32**（slice-by-8 纯表实现） | 1180 MiB/s | 1180 MiB/s | **完全相同**（3 轮 × 3 次全部 1180） |
| **LZ4 解压** | 2116 / 2100 / 2112 MiB/s | 2097 / 2099 / 2123 MiB/s | ±1% 噪声 |
| **lz4kd 编码/解码**（§61.13） | 5973 ns | 5976 ns | 无差别 |
| **zstd decompress block** | .text 21969 B / 11 函数 | 23853 B / 10 函数 | 体积 +8.6%，多内联 |
| **huf_decompress** | .text 20241 B | 22525 B | 体积 +11% |
| **lz4_decompress**（内核 lib/lz4） | .text 10432 B | 10464 B | 几乎不变 |

**为什么没有收益——三个层次的原因：**

1. **crc32 是内存带宽瓶颈，不是指令瓶颈。** slice-by-8 每处理 8 字节要从表里
   读 8 个 `u32`（32 字节），实际是“读表 + 读数据”双流。O3 那 63 条多出来的
   指令（553→616）全落在循环展开上，而循环体已经被内存延迟卡死。
   1180 MiB/s 三次数值完全一致，说明它稳定地卡在某个带宽/延迟平台上。
2. **LZ4 解压是“不可预测分支”瓶颈。** 每个 token 的 literal/match 长度都是
   数据相关的，分支预测失败率主导，O3 的额外优化（更激进的展开、重排）反而
   可能增加代码体积、恶化 I-cache。实测 O3 甚至偶尔略慢。
3. **zstd 是唯一 O3 真正改变代码结构的**（少一个函数 = 多内联），但
   **zstd 不在热路径上**：`# CONFIG_ZRAM_DEF_COMP_ZSTD is not set`，
   zram 用的是 lz4kd；zstd 只服务 `F2FS_FS_ZSTD` 和内核解压支撑，属于
   按需触发，不是常驻热点。

**顺带发现一个真问题：`-regalloc-enable-advisor=release` 会让某些 TU 编译失败。**

复现：用内核保存的编译命令重编 `lib/crc32.o`，带上
`-mllvm -regalloc-enable-advisor=release`（来自 `arch/arm64/Makefile:53`,
`CONFIG_DASH_MLGO_REGALLOC=y`）时 clang 直接报：

```text
error: Requested regalloc eviction advisor analysis could not be created. Using default
1 error generated.
```

去掉该 flag 后立刻编译成功。**注意：这条错误信息里写着 "Using default"，
但它仍然是 fatal error**——clang 把这条诊断标成了 error 级别。

这解释了我这次 `make lib/crc32.o` / `make Image` 尝试失败的原因（`scripts/mod/empty.o`
同样报这个错）。但**现存产物是构建成功的**（`lib/crc32.o` 时间戳 11-29 00:01），
说明正常 `make Image` 流程要么没触发，要么当时 clang 状态不同。
**这是一条待确认项**：MLGO regalloc 在当前工具链上是否真的生效，还是被
静默降级/跳过。建议下次构建时观察 `build.log` 里是否出现该 error。

#### 61.16 手动 -O3 的最终建议

| 代码 | 建议 | 理由 |
|---|---|---|
| crc32 / crc32c | **不要** | 实测 0 收益，纯带宽瓶颈 |
| lz4 / lz4kd | **不要** | 实测 0 收益；lz4kd 上游本来就带 -O3，也无差别 |
| zstd 压缩侧（`zstd_lazy` 等，155 KB .text） | **可以试**，但前提是 F2FS 压缩真的常用 | 唯一 O3 明显改结构的地方；但它不在 zram 路径 |
| 内核通用 memcpy/memset | **不要** | 是手写汇编（`arch/arm64/lib/*.S`），与 C 优化级别无关 |
| 全内核 -O3 | **不要** | 体积涨、I-cache 压力大，实测无收益 |

**总的判断：在这颗 SoC + 这个工作负载上，`-O2` 已经吃到了编译器能给的东西，
瓶颈在内存带宽和不可预测分支，不在编译优化级别。**

#### 61.17 arm64 memcmp：optimized-routines 的 SIMD 版是否真的更好（2026-11-29，真机）

问题：当前 `arch/arm64/lib/memcmp.S` 来自 Arm optimized-routines
`7a9fd1603e`，另外三个文件 pin 的是更老的 commit。理论上它比内核原版
（标量 `ldp` + `ccmp`）更好吗。

**结论：是，但只在 ≥32 字节区间；≤16 字节区反而略慢。综合仍是净收益。**

方法：把两个版本用同样的宏 shim 汇编成 ARM64 目标文件，用函数指针调用
（防止编译器把 memcmp 内联成常量比较），真机 400 轮改 2000 次取中位数。

```text
len    标量 e823e3ab   SIMD 7a9fd1603e   变化
  8        2 ns            3 ns          慢 50%
 16        2 ns            2 ns          持平
 32        4 ns            2 ns         快 2.0x
 64        5 ns            3 ns         快 1.7x
128        6 ns            5 ns         快 1.2x
256       12 ns            7 ns         快 1.7x
1024      46 ns           21 ns         快 2.2x
4096     194 ns           78 ns         快 2.5x
```

机制：SIMD 版用 `ldr q0..q3` + `eor`/`umaxp` 一次比较 64 字节，
再用 `fmov` 取出差异；标量版是 `ldp` + `ccmp` 链，每轮 16 字节且
`ccmp` 依赖前一条标志位（串行链）。短串吃亏是因为 SIMD 版要做
`umaxp`+`fmov` 的固定收尾开销。

**顺带：内核 memcmp 比 bionic 快得多**（同法对比）：

```text
len   kernel(SIMD)  bionic
  8      2 ns        6 ns
 16      2 ns        5 ns
 32      2 ns        9 ns
 64      3 ns        7 ns
256      9 ns       16 ns
1024    21 ns       61 ns
4096   115 ns      119 ns
```

短串 2-4x、中段 1.7-2.9x。说明内核这个 SIMD 实现本身质量很好。

#### 61.18 optimized-routines 还有哪些值得替换（2026-11-29）

对比内核现有文件与上游 `master`：

| 文件 | 内核状态 | 上游有 | 判断 |
|---|---|---|---|
| `memcmp.S` | SIMD（7a9fd1603e） | 是 | **已是最优**，无需再动 |
| `memchr.S` | **116 B，纯标量，0 条 SIMD** | SIMD (`ld1`+`cmeq`，32 B/轮) | **最值得替换** |
| `memrchr` | **内核根本没有这个函数** | 有 SIMD 版 | 新增机会（见下） |
| `strlen/strcmp/strncmp` | 有，pin 189dfefe/98e4d6a5 | 有 | 版本偏旧，可评估升级 |
| `memset.S` | 有（非 optimized-routines） | 有 | 低优先（内核 memset 已按 cacheline 优化） |
| `memcpy.S` | 有（afd6244a） | 有 | 已是最常用版本，风险高，不动 |

**memchr 实测（全扫描、目标不存在，这才是真实热点）：**

```text
len    内核(标量)   bionic(SIMD)   差距
  16      3 ns        8 ns        kernel 快
  32      4 ns        7 ns        kernel 快
  64      6 ns        7 ns        接近
 128     12 ns        6 ns        bionic 快 2x
 256     24 ns        9 ns        bionic 快 2.7x
1024     33 ns       10 ns        bionic 快 3.3x
4096     33 ns       10 ns        bionic 快 3.3x
```

**≥128 字节时内核 memchr 比 SIMD 版慢 2-3.3 倍。** 这是本次审计里唯一
找出的、有确定量级收益的替换点。

为什么这个差距重要：`memchr` 在内核里用于解析字符串（`kstrto*`、
`strsep`、sysfs/procfs 解析、`sscanf`），扫描路径长但目标常常不存在，
正好命中上表最差区间。不过这些都不是 zram 那样的每页级热点，所以
**收益是"减少偶发长扫描"，不是稳态吞吐**。

`memrchr`（从尾部查找）内核完全没有实现——但 AOSP 侧本来就不用它
（`grep -rn memrchr lib/ include/` 零命中），所以不是缺口，只是备选。

#### 61.19 MLGO 配置核查：配置正确且确实生效（2026-11-29）

上一节（§61.15）曾怀疑 MLGO regalloc 可能没生效，**该怀疑已被推翻**。

**(1) 配置与接线都正确：**

```text
configs/features.fragment:146   CONFIG_DASH_MLGO_REGALLOC=y
out/os4-compat/.config:661      CONFIG_DASH_MLGO_REGALLOC=y

arch/arm64/Makefile:52-55
ifeq ($(CONFIG_DASH_MLGO_REGALLOC),y)
KBUILD_CFLAGS   += -mllvm -regalloc-enable-advisor=release
KBUILD_LDFLAGS  += --mllvm=-regalloc-enable-advisor=release
endif
```

编译命令里确实带着 `-mllvm -regalloc-enable-advisor=release`
（从 `.lz4kd_decode.o.cmd` 提取可见）。

**(2) 之前的失败是"用错 clang"，不是配置问题。**

复现差别：

```text
预置 toolchain (clang r614150, Android 23.0.1)
  -regalloc-enable-advisor=release       -> OK
  -regalloc-enable-advisor=development   -> error（需要外部模型，正常）
系统 clang 23.1.4 (/usr/sbin/clang)
  -regalloc-enable-advisor=release       -> error!
```

`build.sh:11` 里有 `export PATH="$TOOLCHAIN_DIR/bin:$PATH"`，
`TOOLCHAIN_DIR=clang-prebuilt/clang-r614150`（`CLANG_VERSION=r614150`），
所以**正常构建会命中预置 clang，MLGO 生效**。我上次手工重放编译命令时
没设 PATH，命中了系统 clang，才看到那个 error。

**(3) MLGO 确实改变了生成代码**：用预置 clang 重编 `lib/crc32.o`
（带 advisor）与现存产物反汇编对比，**代码不同**。说明 advisor 真的
参与了寄存器分配决策，不是空转。

**(4) 一个值得记住的坑**：`-regalloc-enable-advisor=development` 会
直接 fatal error。如果以后换工具链或有人手工加这个值，构建会断。
`release` 是 AOT（编译期内置模型），`development` 才需要运行时模型文件。

**结论：MLGO 无需改动。** OPEN_ISSUES 的 H1c 可以关闭。

#### 61.20 strchr 是比 memchr 更大的替换点（2026-11-29，真机）

在评估 optimized-routines 其余候选时发现：内核 `strchr.S` 是**逐字节循环**
（36 B，纯标量 `ldrb`+`cmp`+`ccmp`），在“字符不存在”的全程扫描场景下差距
**远大于 memchr**。

真机实测（字符不存在，300 轮 × 3000 次取中位数，ns/call）：

```text
len    KERNEL(标量)   bionic(SIMD)   差距
 16      10             3~4          kernel 慢 2.5x
 64      38             4            kernel 慢 9x
 256    160             8            kernel 慢 20x
1024    665            24            kernel 慢 27x
4096   2291           106            kernel 慢 21.6x
```

**4096 字节无命中扫描：2291 ns vs 106 ns = 21.6 倍。** 这是因为 strchr 的
典型场景是 `strchr(s, '.')`、`strchr(s, '\n')` 这类“在字符串里找分隔符”，
字符串通常几十到几百字节且**目标常常不存在**（返回 NULL 表示“没有分隔符”），
正中这个最差区间。

与 memchr 的对比：memchr 的 SIMD 版在 4 KiB 处领先 4.6×；strchr 的 SIMD 版
领先 21.6×。**strchr 是 optimized-routines 里对 dash 收益最大的单点替换。**

`strrchr` 同为 40 B 标量逐字节实现，同样可以换；上游有 `strrchr.S`。

#### 61.21 strchr/strrchr 的可行性核查（2026-11-29）

**(1) 内核约束核查**：strchr 返回 `char*`（sysfs/procfs 解析、`strsep` 内部、
`kstrto*`），调用方极多，签名必须完全一致：`char *strchr(const char *s, int c)`。
上游 `strchr.S` 的入口参数与返回值与内核一致（x0/x0）。

**(2) 上游 SIMD strchr 的对齐假设**：与 memchr 相同——`bic src, srcin, #31`
先取 32 字节对齐块，第一块用掩码清除前导部分。无对齐要求，`ld1` 支持
非对齐加载。实测对齐敏感性（memchr 版）：off+1/+8/+15/+31 只差 1-2 ns。
strchr 同构。

**(3) endianness**：上游 strchr 用 `cmeq`+`addp` 的 syndrome 方案，
与字节序无关；内核 arm64 仅支持小端，安全。

**(4) 符号约定**：内核需要 `__pi_strchr` + weak `strchr` +
`EXPORT_SYMBOL_NOKASAN(strchr)`，和 memchr 的封装方式完全一样。

**(5) 一个额外注意事项**：strchr 必须处理 **NUL 终止符语义**——扫描到 `\0`
必须停止并返回 NULL（除非要找的就是 `\0`）。上游实现已处理（`cmeq` 同时对
NUL 比较）。**这一点与 memchr 不同**，memchr 是定长扫描。因此
**不能**把 strchr 直接指向 memchr 的 SIMD 核心，必须用上游 strchr.S 本体。

### 62. J1 rtmutex `__waiter_prio()` clamp 落地（2026-11-29，源码级 + 单 TU 编译）

#### 来源链路

1. **上游原始修复**：mainline `715f7f9ece46`，"locking/rtmutex: Squash !RT tasks to
   DEFAULT_PRIO"（2021-08-15，v5.16 进入）。提交原文：
   > Ensure all !RT tasks have the same prio such that they end up in FIFO order
   > and aren't split up according to nice level.
   > The reason why nice levels were taken into account so far is historical. In
   > the early days of the rtmutex code it was done to give the PI boosting and
   > deboosting a larger coverage.

   该提交一次性引入 `__waiter_prio()` + `waiter_update_prio()`，并把
   `task_to_waiter()`、`rt_mutex_adjust_prio_chain()`、`task_blocks_on_rt_mutex()`
   三处裸赋值全部改为走它。**v6.6 vanilla 的形态就是**
   `prio = task->prio; if (!rt_prio(prio)) return DEFAULT_PRIO; return prio;`
   （`kernel/locking/rtmutex.c:326-334`，已用 GitHub contents API 在 `ref=v6.6`
   逐行确认）。

2. **ACK 为何丢了**：ACK `android15-6.6` 在同一函数里插入了
   `trace_android_vh_rtmutex_waiter_prio(task, &waiter_prio); if (waiter_prio > 0)
   return waiter_prio;`，同时把上游 clamp 删成裸 `return task->prio;`。
   整文件 `diff` 的结果：vanilla v6.6 vs ACK，`kernel/locking/rtmutex.c` 只有 46 行
   差异，全部是 4 个 `trace_android_vh_*` 调用点 + 这一处 clamp 回退，没有任何
   其他重构。也就是说 **ACK 不是有意改语义，是加 hook 时顺手删掉了 clamp**。

3. **Kylin 的修法**：`DreamLin114514/KylinKernel_android_GKI5.15_..._Public`
   `050a782f133c`，"fix(locking): restore rtmutex waiter prio clamp for fair tasks"，
   13 行、单文件，逻辑与上游 `715f7f9ece46` 完全一致（保留 vendor hook 优先）。
   这是上游修复的**回补**，不是新发明。

#### 本树改动

`kernel/locking/rtmutex.c:327-348`（`dash/src/aosp/common` 工作树）：

```c
static __always_inline int __waiter_prio(struct task_struct *task)
{
	int waiter_prio = 0;
	int prio;

	trace_android_vh_rtmutex_waiter_prio(task, &waiter_prio);
	if (waiter_prio > 0)
		return waiter_prio;

	/*
	 * Squash all !RT tasks to DEFAULT_PRIO (upstream 715f7f9ece46).
	 * Without this clamp every CFS waiter sorts with its own
	 * nice-derived prio, so each enqueue can flip the top waiter and
	 * drag unrelated tasks through rt_mutex_adjust_prio_chain() and
	 * the PI reweight path.
	 */
	prio = task->prio;
	if (!rt_prio(prio))
		return DEFAULT_PRIO;

	return prio;
}
```

落点：`dash/patches/080-dash-misc/0003-rtmutex-waiter-prio-clamp.patch`（新增
`SERIES` 映射条目，`make gen-patches` 生成，`split-patches.py check --squash` 通过：
36 patches / 161 files）。

#### 为什么零 ABI

- `__waiter_prio()` 是 `static __always_inline`，无导出符号；
- 不触碰 `struct task_struct`、`struct rt_mutex_waiter`、`struct rt_mutex_base`
  任何字段（`struct rt_waiter_node.prio` 的语义从"nice 派生 prio"变成
  "RT prio 或 DEFAULT_PRIO"，类型和偏移都不变）；
- 不新增/删除/重命名任何全局符号，`/proc/kallsyms` 无变化；
- 唯一可观测差异是 PI 树排序键的取值，属于运行时行为，厂商 .ko 无法感知。

#### 编译验证

**只编译了真正含 `__waiter_prio()` 的翻译单元**（`rtmutex.c` 从不单独编译，
它被 `rtmutex_api.c`（`RT_MUTEX_BUILD_MUTEX`）和 `spinlock_rt.c`
（`RT_MUTEX_BUILD_SPINLOCKS`）`#include` 进去）：

```bash
export PATH=dash/toolchains/clang-prebuilt/clang-r614150/bin:$PATH
make -C dash/src/aosp/common O=$PWD/dash/out/dash ARCH=arm64 LLVM=1 LLVM_IAS=1 \
  CROSS_COMPILE=aarch64-linux-gnu- CC=clang LD=ld.lld AR=llvm-ar NM=llvm-nm \
  OBJCOPY=llvm-objcopy OBJDUMP=llvm-objdump READELF=llvm-readelf STRIP=llvm-strip \
  HOSTCC=clang HOSTCXX=clang++ HOSTLD=ld.lld LOCALVERSION= \
  KCFLAGS=-D__ANDROID_COMMON_KERNEL__ kernel/locking/rtmutex_api.o
```

结果：`CC kernel/locking/rtmutex_api.o` 零 warning/error（`-Werror` 生效）。

一个反例留给后来者：直接 `make kernel/locking/rtmutex.o` 会失败
（`-Werror,-Wunused-function` 报 `task_blocks_on_rt_mutex` 与
`rtmutex_spin_on_owner`），因为这两个函数在 `RT_MUTEX_BUILD_MUTEX` /
`CONFIG_SMP` 下由别的 TU 使用，裸编译时全被 `#ifdef` 掉。这**不是**本补丁引入的
问题。

#### 剩余（未做）

真机 A/B：`lockstat`/`perf lock` 看 PI 链长度与 `rt_mutex_adjust_prio_chain`
调用次数，加桌面流畅度对比。按 AGENTS.md 要求，结论区分"真机实测/静态匹配/
未验证"——本条目前是**代码级已实现 + 单 TU 编译通过**，**未刷机、未实测**。

#### 61.22 memchr 已替换为 optimized-routines SIMD 版（2026-11-29，已改代码）

> **⚠ 后记（同日晚）：已回退。** 本节的替换违反 kernel-mode NEON 规则
> （`vrepchr` 跨迭代存活，被抢占后内核自身返回错误结果），见 §66.3/66.4。

**已实施。** `arch/arm64/lib/memchr.S` 从“每轮 8 字节标量位运算”
替换为上游 optimized-routines 的 32 字节 SIMD 版（`ld1` + `cmeq` + `addp`
+ syndrome 位掩码）。

**(1) 正确性：穷尽测试 2,080,257 例全部通过。**

覆盖：长度 0..512 × 起始对齐 0..31 × 字符值 0..255 步长 17 ×
（字符不存在 / 字符在多个位置）× 零长度传 NULL 不 deref。

```text
cases=2080257 fails=0 ALL PASS
```

**(2) 性能（真机，目标字符保证不存在 = 全扫描）：**

```text
len    旧(标量)   新(SIMD)    加速
  16       3        6         0.50x  (略慢)
  32       4        6         0.67x  (略慢)
  64       6        5         1.2x
 128      12        5         2.4x
 256      24        8         3.0x
1024      98       23         4.3x
4096     398       86         4.6x
```

新实现代码 216 B / 14 条 SIMD 指令（旧版 116 B / 0 条）。

**(3) 可复现性：已加入 patch 体系。**

- `scripts/split-patches.py` 的 `120-arm64-perf/0001` 归属表加入
  `arch/arm64/lib/memchr.S`（否则 `gen-patches` 报 "no mapping entry"）
- `make gen-patches` 重新生成：35 patch / 160 文件，校验通过
- 在干净 base 上 `patch -p1 --dry-run` 全部 hunk 通过
- 应用后的文件与源码树 **逐字节相同**，且应用后的版本复跑 208 万用例
  仍然 `ALL PASS`

**(4) 已知取舍**：≤32 字节时比旧版慢 2-3 ns。这个区间调用开销本身占主导
（约 2-3 ns），且内核里 memchr 的典型调用是解析较长缓冲区，故净收益明确。

#### 61.23 strlen 与 strchr 已替换为 optimized-routines SIMD 版（2026-11-29，已改代码）

> **⚠ 后记（同日晚）：strchr 部分已回退；strlen 保留但属已知 ABI 违规**
> （结果自洽，仅覆盖用户态 caller-saved v0–v2），见 §66.3/66.5。

**已实施。** 两个函数从标量实现换成上游 optimized-routines SIMD 版。

**(1) strlen：所有长度都变快（含短串）。**

旧版（`98e4d6a5c13c8e54`，8 字节/轮 `(x-1) & ~(x|0x7f)`）→
新版（32 字节/轮 `ldp q` + `uminp` + `cmeq` + `fmov`）：

```text
len     OLD(标量)   NEW(SIMD)   加速
   8       4           3         1.3x
  16       4           3         1.3x
  32       5           3         1.7x
  64       5           4         1.25x
 128       7           5         1.4x
 256      12           6         2.0x
1024      40          18         2.2x
4096     153          72         2.1x
```

memchr 在 ≤32 B 会略慢，strlen 不会——因为上游 strlen 对前 32 字节走
`ldp` 两次 + 标量 NUL 检测的快速路径，只有长串才进 SIMD 主循环。
这比 memchr 的设计更贴合“字符串通常很短”的现实。

**(2) strchr：差距巨大，是本轮最大的单点收益。**

旧版（36 B，`ldrb`/`cmp`/`ccmp` 逐字节）→ 新版（32 字节 syndrome）：

```text
len     OLD(标量)   NEW(SIMD)   加速
  16      11          10         持平
  64      38           5         7.6x
 256     160           8        20x
1024     665          24        27.7x
4096    2304         106        21.7x
```

**(3) 正确性：540,224 例穷尽测试全部通过。**

覆盖：
- strlen：长度 0..600 × 对齐 0..63 × 两种字节内容（ASCII / 全 0xFF）
- strchr：长度 0..600 × 对齐 0..31 × 字符 {0, 'a', 'z', '\n', 0x7f, 0x141(>255)}
  × （不存在 / 在每个位置出现）

```text
cases=540224 fails=0 ALL PASS
```

特别验证了两个易错点：
- **strchr 的 NUL 语义**：`strchr(s, 'x')` 扫到 `'\0'` 必须返回 NULL。上游用
  每字节 2 bit 的 syndrome（bit0=字符命中，bit1=NUL 命中）区分，测试里
  `c=0`（找 NUL 本身）与 `c` 不存在两种情况都正确。
- **strlen 的页跨界**：新版首次探测读 32 字节，因此带
  `MIN_PAGE_SIZE(4096) - 32` 边界检查，靠近页尾的短串走 `page_cross` 分支
  （对齐读 32 字节 + 掩码掉前导），不会越界触发缺页。旧版只读 16 字节故无此
  检查；这是新版唯一新增的逻辑，已通过全长度 × 全对齐测试覆盖。

**(4) 寄存器使用说明**：上游 strchr 用 v16..v18。经核查内核
`arch/arm64/lib/` 现有 NEON 代码（memcmp）只用 v0..v5，v16+ 无先例但
**v16-v18 是标准 NEON 寄存器（非 SVE）**，`ld1`/`bif`/`uminp` 等均合法，
无需 `kernel_neon_begin`（与 memcmp/memchr 同走 `__pi_*` 路径）。
保留上游原编号以免引入改写错误，仅在注释中说明。

**(5) strncmp 不替换**：上游 `strncmp.S` 同样是 **0 条 SIMD 指令**（纯标量
`ldp`+`ccmp`），与内核现状同构，替换无收益。上游自己也没为 strncmp 写 SIMD 版。

### 63. 实机 zstd 使用面排查：全部未启用（2026-11-29，真机只读）

**证据分级：真机实读（只读 sysfs/proc，未重启、未刷机）** + 源码级对照。触发问题：
lib/zstd 1.5.2 是否值得升级到上游 1.5.7（`OPEN_ISSUES.md` H1f）。本 § 只回答
"实机到底有没有在用 zstd"。

**重要的上下文限定**：本轮 `adb shell` 读到的是**设备当前运行的
`6.6.118-android15-8-gb9cc6ec16bc8-abogki536571621-4k`（GKI/stock 内核）**，
**不是**本仓库自编的 6.6.144 镜像。因此下面的数字说明的是"这个设备现在的使用面"，
对将来刷入自编内核后的使用面属于**推断**（配置层面：本仓库 `.config` 同样是
`ZRAM_DEF_COMP_LZ4KD=y`、`ZRAM_DEF_COMP_ZSTD` 未设、`F2FS_FS_ZSTD=y` 但压缩特性
取决于挂载参数与 mkfs 特性位），不是实测。

#### 63.1 F2FS `/data` 未启用压缩（实测）

```text
$ adb shell "mount | grep -Ei 'f2fs|/data'"
/dev/block/dm-67 on /data type f2fs (rw,lazytime,seclabel,nosuid,nodev,noatime,
  background_gc=on,gc_merge,discard,discard_unit=block,user_xattr,inline_xattr,
  acl,inline_data,inline_dentry,noflush_merge,barrier,extent_cache,
  age_extent_cache,mode=adaptive,active_logs=6,reserve_root=134217,reserve_node=0,
  resuid=0,resgid=1065,inlinecrypt,alloc_mode=default,checkpoint_merge,
  fsync_mode=nobarrier,atgc,memory=normal,errors=continue,lookup_mode=perf)
```

挂载选项里**没有** `compress_algorithm=` / `compress_extension=` /
`compress_percent=` / `compress_watermark=`。`/metadata`（`sdc16`）同样没有。
`/sys/fs/f2fs/dm-67/` 下**根本不存在** `compress_algorithm`、`compress_extension`
这两个节点。

```text
$ adb shell "su -c 'cat /sys/fs/f2fs/dm-67/features'"
encryption, extra_attr, projquota, quota_ino, verity, casefold, pin_file
```

`features` 里**不含 `compression`**，即该分区的 mkfs 特性位根本没有压缩。

#### 63.2 压缩计数全为 0（实测）

```text
$ adb shell "su -c 'for f in compr_new_inode compr_saved_block \
    compr_written_block compress_percent compress_watermark; do \
    echo -n \"\$f=\"; cat /sys/fs/f2fs/dm-67/\$f; done'"
compr_new_inode=0
compr_saved_block=0
compr_written_block=0
compress_percent=0
compress_watermark=0
```

`/sys/fs/f2fs/sdc16/`（`/metadata`）同样五项全 0。`/data` 已用 133 GiB / 478 GiB
（28%），**没有一个压缩块**。`extension_list` 中虽然列着 `mp wm og jp` 等冷文件
后缀，但压缩特性位未开，该列表不生效。

#### 63.3 其他子系统：只有 zram 之下的 lz4kd 与 crypto 注册（实测）

```text
$ adb shell "su -c 'cat /sys/block/zram0/comp_algorithm; cat /proc/swaps'"
lzo lzo-rle lz4 zstd [lz4kd]
Filename        Type      Size      Used      Priority
/dev/block/zram0 partition 16777212  4403280   0
```

唯一 swap 后端 zram0（16 GiB，已用 4.4 GiB）的 `comp_algorithm` 是
**`[lz4kd]`**，zstd 只是候选之一、未被选中。`mm_stat` 首行
`4507779072 1697239901 ...` 显示 4.5 GB 原始数据全部经 lz4kd。

```text
$ adb shell "su -c 'grep -i -A4 zstd /proc/crypto'"
name         : zstd
driver       : zstd-scomp
module       : kernel
priority     : 0
refcnt       : 1
selftest     : passed
type         : scomp
--
name         : zstd
driver       : zstd-generic
module       : kernel
priority     : 0
refcnt       : 1
```

`crypto/zstd.c` 的两个算法**都已注册并通过自检**，但 `refcnt: 1` 且没有实际
压缩用户：F2FS 压缩未开（63.1/63.2），`dmsetup targets` 无 zstd 目标，
`/sys/module/zswap/parameters/enabled` 不存在（zswap 未启用）。

固件/模块解压也未走 zstd：

```text
$ adb shell "su -c 'ls -d /sys/module/zstd*; lsmod | grep -i zstd'"
（两处均空输出）
$ adb shell "su -c 'for f in /vendor/lib/modules/*.ko; do head -c4 \$f | od -An -tx1; done'"
→ 285 个 .ko 全部为 7f454c46（未压缩 ELF）
```

`lsmod`/`/sys/module/zstd*` 无输出说明 zstd 编进内核（非模块）；vendor `.ko`
全部是未压缩 ELF，说明 `MODULE_COMPRESS_ZSTD` 未生效。EROFS（`/` 与
`/mnt/vendor/mi_product`）的压缩算法只有 LZ4，不涉及 zstd。

```text
$ adb shell "su -c 'ps -A | grep -i zstd'"
（无输出，rc=1）
```

#### 63.4 结论

- **实机当前没有在用 F2FS zstd 压缩，也没有任何子系统在用 zstd 压缩数据。**
  zstd 的唯一"存在感"是 `crypto` 层注册的 `zstd-scomp`/`zstd-generic` 两个算法
  （refcnt 1，无人调用），以及内核自带的 `DECOMPRESS_ZSTD`（仅用于开机解压
  内核镜像本身，与业务路径无关）。
- 由此，1.5.2→1.5.7 的收益（小块 fast 级别压缩 +10~20%、ARM 解压 +4~8%、
  1.5.5 的 level≥16 偶发损坏修复）**落在实机不走或极少走的路径上**：F2FS 压缩
  未启用、zram 用 lz4kd、zswap 关、固件/模块未压缩、EROFS 用 LZ4。
- **未验证项**：本仓库自编 6.6.144 如果将来以
  `compress_algorithm=zstd` 挂载 `/data`（需要 mkfs 时带 `compression` 特性位，
  不能仅靠挂载参数后加），上述结论就会改变。这一点**未在自编内核上验证**，
  属于配置路径层面的推断。

### 64. F3 `lz4asm` 落地：EROFS LZ4 解压 NEON 加速（2026-11-29，源码级 + 单 TU 编译 + 真机守页/字节级校验）

**证据分级：源码级 + 内核构建系统下单 TU 编译 + 真机实测（只读，未刷机）。**
§60.3/§60.8/§60.9 只回答了「lz4asm 不能给 lz4kd 用」和「它在 LZ4 格式上快多少」；
本节是把它**真正接进本树**的落地记录。**没有刷机**，所以「性能」一栏仍是
§60.8 的用户态测量值，不是 EROFS 实挂载的端到端收益。

#### 64.1 结论先行

| 项 | 结果 |
|---|---|
| 是否接入 | **是**，`CONFIG_LZ4ASM=y`（内建，非模块） |
| 编译 | 通过，`make lib/lz4/` 零 warning（r614150 / clang 23.0.1，NoLTO） |
| 汇编产物 | `.text` 852 B / 213 insn，其中 **32 条 NEON**（`ldr q`/`str q`/`ldp q`/`stp q`/`tbl`） |
| 与 Kylin 原版比对 | 848 B / 212 insn + **2 条 `bti c`** = 852 B / 213 insn，**逐指令等价** |
| SVE | **0 条**（无 `z`/`p` 寄存器、无 `ptrue`/`whilelo`）；C 侧 `-march` 未带 sve |
| C 侧 SIMD | **0 条**（`-mgeneral-regs-only` 生效，NEON 只在 `.S` 里） |
| kCFI | asm 无 hash，但只被**直接 CALL26** 调用；函数指针表存的是有 hash 的 C 包装，间接调用点有 `cmp`+`brk #0x8228` 校验 |
| 真机守页测试 | **18/18 通过**（见 §64.5） |
| 真机字节级扫描 | **820/820 通过**，410 个 4KB 页，无越界写（见 §64.6） |
| 实挂 EROFS 的端到端收益 | **未验证**（未刷机） |

#### 64.2 改了什么（本树 vs Kylin 5.15 原版）

源码来自 `KylinKernel: drivers/module/xiaomi/lz4asm/lz4.c`（547 行）+
`lib/lz4/lz4armv8/{lz4armv8.S,lz4accel.c,lz4accel.h}`（下称「上游」）。本树落点：

```text
lib/Kconfig                      +12  CONFIG_LZ4ASM（bool，紧邻 LZ4_DECOMPRESS）
lib/lz4/Makefile                 +8   obj-$(CONFIG_LZ4ASM) += lz4armv8/ lz4asm/
lib/lz4/lz4armv8/Makefile        9
lib/lz4/lz4armv8/lz4armv8.S      315  上游 312 + 头文件/注释；指令体不变
lib/lz4/lz4armv8/lz4accel.c      76   上游 48；加 kCFI 包装 + prfm 开关
lib/lz4/lz4armv8/lz4accel.h      83   上游 56；补 include/pragma once/注释
lib/lz4/lz4asm/Makefile          10
lib/lz4/lz4asm/lz4asm.c          540  上游 547；见下 5 条差异
```

五处**有意偏离**（都不是算法改动）：

1. **内建而非模块。** 上游是 `tristate`+`module_init`。dash 的 boot.img 只带
   `Image` 和可选的 `brutal.ko`，`system_dlkm`/`vendor_dlkm` 里没有任何加载
   `lz4asm.ko` 的路径（stock `init.rc` 只有一行 `persist.sys.stability.lz4asm=off
   → modprobe -r lz4asm`）。做成模块**永远不会被 arm**。改为
   `device_initcall`，在任何用户态挂载 EROFS 之前注册 tracepoint。
   `TRIM_UNUSED_KSYMS=y` 下模块还要把 `kernel_neon_*`/`fpsimd_context_busy`
   等拉进白名单，内建则完全不新增导出面。
2. **CFI 包装。** 上游 `lz4accel.c` 把 `_lz4_decompress_asm` 直接塞进函数指针
   表并经 `__cfi_*` 宏改名。本树把两个包装显式写成 `static int
   lz4asm_call_{prfm,noprfm}()`：**只有 C 包装的地址进函数指针表**，包装内部对
   汇编做直接调用。反汇编确认 `lz4_decompress_accelerate` 里的间接调用前有
   `cmp w16,w17; b.eq; brk #0x8228`，而 asm 入口全部是
   `R_AARCH64_CALL26`（不经过 hash）。
3. **默认 noprfm。** 上游按 A53 选择；MT6991 没有 A53。§60.8 实测 MT6991 上
   noprfm 2327 MiB/s vs prfm 2251 MiB/s（+3.4%），所以默认 `prfm=0`，
   `lz4asm.prfm=1` 可切回上游行为。A53 条件仍保留。选择在每 CPU 首次使用时锁存。
4. **参数语义。** 上游 `lz4asm.support=1` 才能生效（依赖 init.rc 传参）。
   本树默认 `support=1`（加载即武装），`support=0` 显式关闭；`prfm` 作为
   同一命名空间的第二个参数。
5. **`%p` 而非 `%px`。** 错误日志里的内核指针改为 `%p`（6.6 下 `%px` 会绕过
   `kptr_restrict`），其余格式串不变。

**保留不动的部分**：`__lz4_decompress_safe_partial()`（尾部 C 解码器）逐字节
照搬上游。可以换成 `lib/lz4` 的 `LZ4_decompress_safe_partial`（现在总是链进
内核），但 §60.8 的 4–8% 是用**这份代码**当尾部解码器测的，换掉会让测量失效；
而且这条路径是回退路径（NEON 结果不符时才走），保守更好。

#### 64.3 `.S` 的 6.6 适配点

```text
- SYM_FUNC_START/_END 用 <linux/linkage.h> 的真宏（arm64 版本会插 bti c）
- SYM_INNER_LABEL(Failed, SYM_L_LOCAL)、SYM_DATA_START_LOCAL/END 用于
  Permtable/Copylength_table（.rodata，`.p2align 8`）
- adr_l 用 arch/arm64/include/asm/assembler.h 的实现
- 删掉上游的 <linux/version.h> 分支（w6/x6 直接固定，6.6 走 >=5.4 分支）
- 去掉上游 shimasm.h（那是用户态/独立汇编时用的宏 shim；内核树不需要）
```

`-mgeneral-regs-only`（`arch/arm64/Makefile:39`）只作用于 C；`.S` 用 `a_flags`
汇编，NEON 指令合法 —— 实测与 Kylin 原版指令数一致即为证。

#### 64.4 编译验证（本树真实构建系统）

在 `/tmp/lz4build`（throwaway `O=`，不影响 `out/dash`）用 r614150 跑：

```text
make O=/tmp/lz4build ARCH=arm64 LLVM=1 LLVM_IAS=1 ... lib/lz4/
  CC      lib/lz4/lz4_compress.o
  CC      lib/lz4/lz4hc_compress.o
  CC      lib/lz4/lz4_decompress.o
  AS      lib/lz4/lz4armv8/lz4armv8.o
  CC      lib/lz4/lz4asm/lz4asm.o
  CC      lib/lz4/lz4armv8/lz4accel.o
  AR      lib/lz4/{lz4armv8,lz4asm}/built-in.a
```

`olddefconfig` 后 `CONFIG_LZ4ASM=y` 保留（Kconfig 依赖
`ARM64 && KERNEL_MODE_NEON && TRACEPOINTS && ANDROID_VENDOR_HOOKS` 全部为 y）。

产物核对：

```text
lz4armv8.o  .text=852  .rodata=544
            32 条 NEON（ldr/str/ldp/stp q + tbl），总计 213 insn
            入口 0x0 与 0x1d0 都是 bti c + stp x29,x30
            0 条 z/p 寄存器指令（无 SVE）
lz4accel.o  0 条 NEON（-mgeneral-regs-only 生效）
lz4asm.o    0 条 NEON
            lz4_decompress_accelerate：cmp w16,w17 / b.eq / brk #0x8228 / blr x8
            asm 调用全部 R_AARCH64_CALL26
```

**未做**：全量 `make build`（`FAST=1` 全量编译约 40–60 分钟，且机主主线正在用
源码树跑 gen-patches，本节只做了单目标编译）。

#### 64.5 真机守页测试（PROT_NONE，2026-11-29）

框架借自 `ARCH/arm64 memchr/strlen` 的守页法（`/tmp/memcmptest/pagecross.c`
思路）：4 页匿名映射，第 4 页 `PROT_NONE`，把被解码的缓冲区尾部顶到未映射页边界，
SIGSEGV 用 `sigsetjmp` 捕获。被测对象是**内核构建产出的 `lz4armv8.o`**
（`adb push` + NDK 静态链接，`dip=0`），不是重新汇编的副本。

三条契约：

```text
A  生产契约：dst_end = dst + olen - 128，src_end = src + clen - 128（同 lz4asm.c）
   → 不得触碰下一页；dptr 之前的所有字节必须与参考一致
B  违反契约：把已回退的 dst_end/src_end 直接贴到 PROT_NONE 页
   → 应当 fault（证明 128 B margin 是硬约束而非优化）
C  只回退 dst、src 给满（EROFS 实际是把整个 pcluster 当输入）
   → dptr 不得超过 dst_end，且已产出前缀逐字节正确
```

结果（MT6991 实机，7 个向量 × 2 个变体）：

```text
guard-page cases=18 fails=0  ALL PASS
no-margin（违反契约）6 次，其中 fault 2 次
  （另 4 次最后一个 store 恰好落在预算内，不 fault —— 预期行为）
产出逐字节正确前缀：10/18
  （其余 8 次是被跳过的 clen<=128 向量，走 C 路径，asm 根本不调用）
```

**一个中途发现的测试自身缺陷**（值得记下，因为它反证了 margin 的语义）：
最初我把 src 和 dst 放在**同一块**守页区尾端，两者重叠 → 全部 DECODE-ERR。
LZ4 的 match 依赖 `dst_offset`，src/dst 重叠不是合法输入。改成两块独立守页区后
才有意义。这说明：**任何声称测过 lz4asm 的脚本，src/dst 必须分块**。

#### 64.6 真机字节级扫描（410 个 4KB 页，2026-11-29）

`pages.bin`：512 个页（宿主 liblz4 压缩），其中 **410 个 `clen>128`**
（即 lz4asm 真的会走 asm 的那些），覆盖 5 类形态：

```text
mode 0  文本样、词级重复（长 offset）
mode 1  ELF 头样二进制：0 填充 + 指针状长 match
mode 2  period 4..40（小 offset，走 Permtable + Copylength_table）
mode 3  近全 literal，少量 8 字节长 match
mode 4  近不可压缩（clen≈4096）
```

每页用**两个变体**各解一遍，检查三件事：返回 0；`dptr-dst` 不超过
`olen-128`；`dptr` 之前逐字节 == 原文；`dst_end` 之后 128 B 哨兵未被写。

```text
corpus: pages=410 checks=820 ok=820 bad=0  ALL PASS
```

即：**两个变体、410 个真实页，无一越界、无一写穿 128 B 尾部、无一字节错。**

#### 64.7 仍未做 / 风险

- **实挂 EROFS 的端到端收益未测**：需要刷机 + 在真实 EROFS 上 A/B。
  §60.8 的用户态数字是解码 microbench，不是 EROFS 读放大后的收益。
- **NEON 上下文开销**：每次调用都 `kernel_neon_begin/end`
  （`fpsimd_save` + `fpsimd_flush_cpu_state`）。§60.5 已算过这笔账；在 4KB 页粒度
  上，EROFS 解压比 zram 更可能摊销不掉，须实挂载才知道净值。
- **`dip`（inplace_io）**：汇编里 `Done1` 分支会回写最后一个 token 的长度字节
  （`strb w_tmp_match_length, [save_src]`）。这条路径**守页测试只覆盖了 `dip=0`**；
  `dip=1`（EROFS inplace 解压，`zero_padding` 特性开着时可能发生）**未做实测**。
  代码逐字节照搬上游，但上游该分支的正确性本仓库未独立验证。
- **ABI**：不新增任何导出符号，不改任何 struct；`lib/Kconfig` 新增一个 bool。

### 65. XRING zgroup / xswapd 的真实活跃度判定（2026-11-29，真机只读 + vendor ko 反汇编）

问题：`zgroup_enable`/`zgroup_wb` 与 `memory.xswapd.*`（后台换出线程）是否是我们
需要对齐的原厂活跃行为？结论先行：**`zgroup_enable=0` 是 stock 的默认且具决定性
短路作用——zgroup/zgroup_wb 的按 memcg 记账与回写是死代码，`xswapd0` 线程存在但
零唤醒，ExtM 的 `backing_dev`/`idle`/`writeback` 走完全独立路径且正常工作。**
全程只读，未向设备写入任何节点，未刷机。

取证环境说明：`/proc/version` = `6.6.144-4k #6`（本仓库 NoLTO 内核）；
`uname -a` 因 SUSFS 显示为 `6.6.118-android15-…`，属伪造串，不代表实际内核。
zram 为 vendor_boot ramdisk 的厂商 `zram.ko`（`lsmod` 中 `zram`/`zsmalloc`，
`/sys/module/zram/initstate=live`），未替换。

#### 65.1 【真机实测】运行态：zgroup 从未初始化，XRING 记账全零

- `dmesg`（本次启动 `dmesg.log` 与上次 `dmesg.old.log` 各只有 1 条 `zgroup`）：
  仅 `zgroup: zgroup_wb init success`，**从未出现** `zgroup: zram0 zgroup init
  success`。该成功串只在 `zgroup_alloc()` 走完 `zcomp_meta_alloc`+
  `wb_meta_alloc`+`zgroup_add()` 后才打印（`zgroup.c:612-618`）。
- `/sys/block/zram0/zgroup_enable` = `0`；节点 mtime = `2026-11-29 15:35:46.630`
  （开机时刻），此后无人改写过。
- `/dev/memcg/memory.xswapd.stat` 全部计数为 0：`nr_comp/nr_ext/nr_wb/sz_*`
  均为 0，事件计数 `wake_up/shrink_node/shrink_anon/shrink_wb/reclaimed/
  writeback/dry_run` 均为 0。
- `/dev/memcg/memory.mctrl.stat`：`comp_pages: 0`、`comp_size: 0`、
  `wb_exts/wb_pages/wb_size: 0`（仅 `nr_anon`/`nr_file` 有值，属普通 memcg 统计）。
- `/sys/block/zram0/bd_stat` = `0 0 0 0 0 0`（ExtM 自己的 dm 回写计数）。
- 但 zram 压缩是真实工作的：`mm_stat` 显示 orig=4.42 GB、compr=1.66 GB；即
  **数据走 ExtM/zsmalloc 主路径，与 XRING 记账无关**；这也解释了为什么
  `bd_stat=0`（本启动尚未发生 idle 回写）而压缩量很大。
- `xswapd0` 线程存在（pid 357，`/proc/357/stack` = `xswapd+0xb0/0xaa4 [zram]`，
  `wchan=xswapd`，状态 S），但它是 `xswapd_init()` 里 `run_xswapds()` 无条件
  `kthread_create` 出来的；`enable=0` 时 `wakeup_xswapds()` 首行
  `if (!is_xswapd_enable()) return` 直接返回，主循环 `wait_event_freezable`
  永不满足 → **线程常驻但零工作**，与 stat 全 0 完全吻合。
- `memory.xswapd.enable=0`、`umrenable=0`（stock 默认）；`quota=7516192768`
  （7 GiB）；`watermark` 为默认 `3000/3000/2500/75`；`refault_ctrl` 默认
  `200 / 22000`；`shrink_interval` 默认 `10/10000/1024`；`reclaim_size=100`。
  这些值全部等于 `xswapd.h` 的 `DEF_*` 常量，确认无人配置过。
- `memory.mctrl.level` 仅 `protect_memcg_{1,2,3}` 分别为 `1/2/3`（SmartCache
  的 cache memcg 槽位），其余 68 个 memcg 为 `0`；`mctrl.score=0` 全部未设。
  SmartCache 自身是活的：`/sys/kernel/smart_cache/enable=1`、`ratio=50`。

#### 65.2 【静态推导】`zgroup_enable` 的赋值点与短路链

- 此前源码树缺少 `zram_drv.c`，本轮在另一子模块找到对应实现：
  `third_party/xiaomi-venus-memcg/drivers/block/zram/zram_drv.c:2511-2541`
  ——`zgroup_enable_show/store` 读写 `zram->group_enabled`；store 在
  `init_done()` 后返回 `-EBUSY`，即**只能在 disksize 之前设**。该实现是
  venus（SM8350）变体，语义与 XRING 一致（`Documentation/admin-guide/mm/
  xiaomi-memcg.rst:102`：「a real pre-disksize switch. It cannot change while
  IO is possible」）。
- vendor `zram.ko` 反汇编确认同一语义与字段位置：
  - `zgroup_enable_show` 读 `[zram+0x1d0]`；`zgroup_enable_store` 写
    `[zram+0x1d0]`，且在 `[zram+0x160]`（disksize）非零时返回 `-EBUSY`；
  - 全模块对 `0x1d0` 的访问只有 3 处：show、store、`zram_control_ioctl`
    的 SET_BDEV 分支（未开时返回 `-EPERM`）；
  - `disksize_store` **无条件**调用 `zgroup_alloc`（重定位表可见
    `R_AARCH64_CALL26 zgroup_alloc`），但 `zgroup_alloc` 首行
    `if (!zram->zgroup_enable) return 0;` 直接返回 → 对象不创建、
    `zram->zgroup=NULL`、`zgroup_head` 保持空表。
- 因此下游全部自动短路：
  - `zgroup_get_enable()` 返回 `list_empty(zgroup_head)` = false；
  - `zgroup_track_obj`/`zgroup_untrack_obj`/`zgroup_track_obj_fault` 首行
    `if (!zgroup) return`；
  - `xswapd_enable_write`/`umrenable_write` 因 `!zgroup_get_enable()` 直接
    `-EPERM`（这就是为什么两个节点读回 0 且无法开启，除非先开 zgroup）；
  - `zgroup_memcg_wb`/`zgroup_memcg_rb`/`wakeup_xswapds` 均为空操作。
- **`backing_dev` 为什么能设上**：厂商 ko 里是两条互不相关的路径。
  `backing_dev_store`（0x3574）只做 `filp_open_block`+`blkdev_get_by_dev`+
  `bitmap`/`nr_pages`，其全部外部调用里**没有** zgroup 相关符号；而需要
  `zgroup_enable` 的是 ioctl 路径 `ZRAM_IOC_SET_BDEV(0x40a05c01)` →
  `zgroup_set_bdev()` → `-EPERM`。`system_perf_init` 在 dm 模式下走的是
  **ExtM `backing_dev` sysfs 写入**（`/sys/block/zram0/backing_dev`，
  log 为 `ExtM: setup backing device %s`），所以 `dm-71` 正常设上，
  与 zgroup 是否开启无关。
- 为什么设备上是 0 而不是 1：`system_perf_init` 里写 `zgroup_enable` 的分支
  受多个 property/access() 门控（`persist.sys.xring_extm.enable`、
  `persist.sys.mmcg` 系列、`/sys/block/zram0/zgroup_enable` access 检查）；
  设备上 `persist.sys.xring_extm.enable=true`、`persist.sys.mfz.enable=0`、
  `persist.sys.xring_extm.debug=0`、`persist.sys.umms=false`，而节点 mtime
  仍是开机时刻 —— 该分支未被走到（更可能是 access() 门控短路），属
  **厂商出厂即关闭**，不是被我们的内核改掉。

#### 65.3 结论：哪些必须对齐、哪些不必、哪些无法验证

- **不必对齐（stock 默认关闭，非活跃路径）**：XRING zgroup 的按 memcg 记账/
  分组回写；`xswapd` 自动换出/回写；`zgroup_wb` 的 32 KiB packed extent 池、
  加密 extent、`zgroup_read_wq/write_wq`。它们在设备上**从未被初始化**，
  因此不存在「我们缺了它」的功能差异。
- **保持 stock（厂商模块自带，我们不碰）**：ExtM 的 `backing_dev`、
  `idle`/`writeback`/`writeback_limit(_enable)`、`bd_stat`/`idle_stat`/
  `new_stat`、`mm_stat`；SmartCache（`/sys/kernel/smart_cache/*` +
  `memory.mctrl.level/score`，实测 enable=1/ratio=50、3 个 level 已分配）。
- **必须保持的隐藏契约（若将来换自建 zram 才需逐条实现）**：
  1. `backing_dev` 必须接受 ExtM 的「dm-linear 设备路径」写法，且在
     `initstate=0` 时接受写入（`system_perf_init`/Scene 都会重设）；
  2. `idle`/`writeback`/`writeback_limit`/`writeback_limit_enable`/
     `bd_stat`/`idle_stat`/`new_stat` 节点与格式（`bd_stat` 为
     `%8llu %8llu %8llu` 三列 4K 单位）；
  3. `comp_algorithm` 在 disksize=0 时接受任意已注册 crypto comp 名
     （当前 `lz4kd` 就是这样选中的）+ `max_comp_streams`；
  4. zram 对象尺寸/字段偏移若被用户态 ioctl 依赖（`ZRAM_IOC_SET_BDEV` 的
     160 B 头 + 16 B extent），换实现必须保持 uapi 不变；
  5. `memory.mctrl.*` 与 `/sys/kernel/smart_cache/*` 由 vmlinux 或厂商 ko
     提供均可，但 **vendor hooks/tracepoint 必须全部存在且被调用**：
     `android_vh_mem_cgroup_alloc/free/css_online/css_offline`、
     `mem_cgroup_charge`、`filemap_add_folio`、`shrink_node(_memcgs)`、
     `should_memcg_bypass`、`tune_scan_type`、`get_page_wmark`、
     `del_page_from_lrulist`、`lruvec_del_folio`、`lru_gen_del_folio_skip`
     （本树均已核对存在：`vendor_hooks.c` 导出 + `vmscan.c/filemap.c/
     memcontrol.c/page_alloc.c/mm_inline.h` 调用点）；
  6. **OEM 私有字段布局**：`struct mem_cgroup` 的 `android_oem_data1[2]`
     （`pahole`：offset 2288，size 16）与 `struct pglist_data` 的
     `android_oem_data1`（offset 8688，size 8）——`mctrl` 用
     `memcg->android_oem_data1[1]`、`xswapd` 用 `pgdat->android_oem_data1`，
     **任何字段增删或重排都会让厂商 ko 写坏内存**。这就是「不能改 struct
     布局」的具体化。
- **无法验证**：`zgroup_enable=1` 时 XRING 行为的正确性（设备上没有可开启的
  前置条件组合，且强行开启属于改设备状态，本轮不做）；自建 zram 承接 ExtM
  后的真实回写一致性（需换模块 + 重启验证，超出只读范围）。

#### 65.4 对「死代码」判断的意义

`zgroup_enable=0` 把整套 XRING 变成**编译进来但运行时不可达**的代码：
`zgroup.c`/`zgroup_wb.c` 的函数体仍在 `zram.ko` 里（可被 kallsyms 看到、
被 KCFI/CRC 校验），但永远不会被调用到有副作用的深度。因此：

- 「dash 缺 XRING 对齐」这个说法应改写为「dash 的 XRING 默认不启用」；
- 我们自编内核**不需要**移植 zgroup/zgroup_wb/xswapd 逻辑，只需要维持
  65.3 第 5、6 条的 hook/tracepoint 与结构偏移；
- 若未来要复刻 stock，`zgroup_enable` 必须由用户态在 disksize 之前写 1，
  而非内核默认开——否则与 stock 行为相反。

### 66. arm64 字符串函数 NEON 替换的 ABI 违规判定与回退（2026-11-29，源码级 + 真机裸 svc 实验）

#### 66.1 问题发现

§61 曾把 `memcmp/memchr/strlen/strchr` 四个 arm64 lib 函数换成 ARM
optimized-routines 的 SIMD 实现（memchr 4.6×、strchr 21.7×、strlen 2.1×@4KB），
并在实现注释中断言 "`__pi_*` 路径不需要 `kernel_neon_begin`"。本轮复核发现该
断言**错误**，整个替换违反 arm64 kernel-mode NEON 规则：

- `Documentation/arch/arm/kernel_mode_neon.rst`（arm32 原文，arm64 同理）：
  kernel mode 发任何 NEON 指令前必须 `kernel_neon_begin()` 做 eager preserve
  + 置 `TIF_FOREIGN_FPSTATE`，用完 `kernel_neon_end()` 置回；
- arm64 的 FPSIMD 是**懒保存**：`kernel_entry` 只存 x0–x29；syscall 进出
  完全不保存/恢复 FP 寄存器；返回用户态仅在 `TIF_FOREIGN_FPSTATE` 置位时
  重载（`fpsimd_restore_current_state`，signal.c:1343）；
- mainline torvalds/master 的 `arch/arm64/lib/{memcmp,memchr,strlen,strchr}.S`
  全部为 **0 条 SIMD**（本轮逐个拉取核对），上游刻意如此；
- 全树 99 处 `kernel_neon_begin()` 调用点（crypto glue、raid6 wrapper 等）
  全部正确包裹，`arch/arm64/lib/xor-neon.c` 甚至拆成"包装单元 + NEON 单元"
  两个编译单元。

#### 66.2 真机实验：普通 syscall 不动用户 FP 寄存器

`/tmp/fptest/raw3.c`：一个 asm 块内 `movi v0..v7`=已知值 → 裸 `svc getpid`
（无任何 libc 调用）→ `eor+umaxv+umov` 提取比较（注意 `cmeq` 不写 NZCV，
早期用 `cset` 判断的版本是测试自身缺陷）。

| 变体 | 结果 |
|---|---|
| 无 svc（对照组） | changed=0/8 |
| 有 svc | **changed=0/8** —— v0–v7 完好 |

结论：内核默认不碰 FP 寄存器（懒保存成立）；因此**任何**内核态代码未经
`kernel_neon_begin` 写 v 寄存器，都会直接覆盖用户态的实时浮点状态。

#### 66.3 四个函数的风险分级（结构差异）

| 函数 | 循环内 v 寄存器来源 | 被抢占后 | 风险 |
|---|---|---|---|
| memcmp | v0–v5 每轮 `ldr q*` 从内存重载 | 下轮重算，**内核结果仍正确** | 仅 ABI 违规（写用户 caller-saved v0–v5） |
| strlen | v0–v2 每轮 `ldp q` 重载；循环前无 v 常量预置 | 同上 | 同上（较轻） |
| memchr | `vrepchr`(v0)/`vrepmask`(v5) **跨迭代存活** | 常量变垃圾 → **内核返回错误匹配/错误 NULL** | ABI 违规 + **内核自身结果错误（静默数据损坏）** |
| strchr | `vrepchr`/`vrepmask_0`/`vrepmask_c` **跨迭代存活** | 同上，更危险 | 同上 |

memchr/strchr 的"内核算错"不崩溃、只返回错值，调用方会拿错长度/错位置——
比 ABI 违规严重一个等级。

#### 66.4 决策与执行

机主决策（2026-11-29 第一轮）：**只回退 memchr/strchr，保留 memcmp/strlen**；
strlen 经核查与 memcmp 同类（无跨迭代 v 状态，内核结果自洽）。

已执行：
- `git checkout HEAD -- arch/arm64/lib/{memchr,strchr}.S`（回到 76 行/
  34 行标量版，0 SIMD）；
- `split-patches.py` 120-arm64-perf 映射移除两文件、描述加回退记录；
- `make gen-patches` 重新生成（37 patches / 169 files），`0001-arm64-lib-perf.patch`
  含 memcmp/strlen 的 SIMD 版。

#### 66.7 真机隔离实验：memcmp/strlen SIMD 确认致病，全部回退（2026-11-29 深夜）

第一轮回退后的验证版（FAST=1 NoLTO + VER=1 无 AutoFDO + VER_BTF=0 无 BTF，
含 memcmp/strlen SIMD + lz4asm + rtmutex clamp）刷入 `boot_a` 后，
**内核零 panic**（ramoops console-ramoops-0 全程无 Oops/BUG/CFI trap，
结束于 `reboot: Restarting system with command 'userrequested'`），但
**用户态系统性崩溃**：

- `/data/aee_exp/`：db.fatal.01.JE（system_server_crash）、
  db.fatal.02.NE（zygote64 SIGSEGV）、db.fatal.03.NE（system_server SIGSEGV）；
- 32 个 tombstone 全部落在 23:07–23:09 崩溃窗口：zygote64 ×10、
  systemui/personalassistant/securitycenter/settings/phone 等 app 全线
  SIGSEGV，zygote 1s uptime 反复崩 → 两次桌面加载（软重启循环）；
- tombstone_06（system_server Jit thread pool，`SsaLivenessAnalysis::Analyze`
  内 SEGV_ACCERR）与 tombstone_22（binder 线程经 zygisk 注入路径
  SEGV_MAPERR fault=0xfff0000000000000）。

**隔离变量法**：构建只去掉 memcmp/strlen SIMD（保留 lz4asm + rtmutex clamp +
全部其它改动）的隔离版 `#2`（boot.img `353c28fe…`）刷入——**稳定运行，
零新 tombstone**。同 userspace（同 LSPosed/zygisk 模块集）唯一内核增量
差异即 memcmp/strlen SIMD → **根因确认**。

机制与 §66.5 预言一致：memcmp/strlen 在**每个** syscall（含频繁的
read/open/stat/getdents64）里无条件覆盖用户态 v0–v2/v0–v5，且 strlen
SIMD 版的 ldp q0/q1 在 32B 边界处理中写 v0–v2；zygisk 注入器与 ART JIT
在 syscall 前后持有活 FP 状态（JIT 寄存器分配/手写 asm 不假设 caller-saved
跨 svc 存活的路径真实存在），寄存器被吞后随机 SIGSEGV。

**机主最终决策（2026-11-29）：memcmp/strlen 也还原标量，并把
"NEON 不用于 arm64 lib 通用字符串/内存函数"记录为永久约束。**
性能收益本就微小（memcmp 热点 8–32B 区间 SIMD 版持平或更慢，
≥1024B 才 2.2×，绝对值 <50ns；相对日常负载 <0.02% CPU），
不值得任何稳定性风险。

已执行：
- `git checkout HEAD -- arch/arm64/lib/{memcmp,strlen}.S`（0 SIMD）；
- split-patches.py 映射同步移除，`make gen-patches`（37 patches / 167 files）；
- 隔离版 `#2`（= 现在的最终内容）继续实机验证。

**永久约束（进 OPEN_ISSUES/备注）**：arm64 内核 `arch/arm64/lib` 的
memcmp/memchr/memcpy/memset/strlen/strchr/strcmp/strncmp/strnlen/strrchr
等通用函数**不得使用 NEON/SIMD 指令**，除非整个函数体被
`may_use_simd()+kernel_neon_begin()/kernel_neon_end()` 包裹（而通用函数
包 wrapper 的开销即上游不这么做的理由）。例外：像 `lib/lz4/lz4armv8` 这类
有显式入口包装、仅在特定子系统（EROFS 解压）调用的专用加速器是合规的
（TEST_REPORT §64，隔离实验亦证实无害）。

#### 66.5 保留项的残余风险（**后记：此节低估了风险，见 §66.7 隔离实验**）

memcmp/strlen 每次调用仍会覆盖用户态 v0–v5/v0–v2（page_cross 路径前 32B
也用）。可见消费路径：
1. syscall 后立即收到信号 → `setup_sigframe`→`fpsimd_preserve_current_state()`
   存进信号帧的是被覆盖后的垃圾（handler 内 v0–v2/v0–v5 不可用）；
2. 自带 inline `svc` 且 FP 值跨 syscall 存活的用户态代码（JIT、手写 asm）。

普通编译代码不受影响（v0–v7 是 AAPCS64 caller-saved，编译器不假设其跨
调用存活）——这就是 memcmp SIMD 版此前长时间使用未出事的原因。触发可见
损坏需"syscall 内走了 strlen/memcmp + 该线程 v0–v7 有活数据 + 有可见消费"
三条件同时成立，概率低但**非零**。若将来出现用户态 FP 相关诡异 bug，
第一嫌疑即此。彻底合规只有两条路：加 `may_use_simd()+kernel_neon_begin/end`
C 包装（每次调用 local_bh_disable + fpsimd_save + 置 foreign flag，
FP 密集负载净负收益，上游因此不做），或全部回退标量。

#### 66.6 编译验证

保留的 `memcmp.S`/`strlen.S` 与回退后的 `memchr.S`/`strchr.S` 均在内核构建
系统下（`make O=out/dash ARCH=arm64 LLVM=1 LLVM_IAS=1`，r614150）单独编译
通过，0 warning。回退前后对象：strlen 2664B/16 SIMD、memcmp 保留 SIMD、
memchr/strchr 恢复 0 SIMD。

### 67. 发布前全量日志审计与 60 应用压力测试（2026-11-30，真机）

对象：`#2` 验证版（`353c28fe…`，NoLTO/无AutoFDO/无BTF），开机 ~45 分钟、
负载含 60 个应用冷启动 + 全部后台驻留 + 16 GiB zram 打满。

#### 67.1 结论：发现并修复 1 个真 bug，其余全部为 stock 侧噪声

| 类别 | 条目 | 定性 |
|---|---|---|
| **我们的 bug（已修）** | `lz4asm: NEON decompress mismatch (-1 != 15945)` × 6 | **真缺陷**，见 §67.2，已修 |
| stock userspace | `SIGTRAP`/`__cfi_check_fail` in `libaudioclient_aidl_conversion.so`（com.baidu.baidutranslate，00:18） | 用户态 CFI 类型哈希不匹配，走 userspace `linker64 __loader_cfi_fail`；内核 `CONFIG_CFI_CLANG=y` 与 stock 逐行相同，**与内核无关** |
| stock vendor | `vold: open /sys/block/zram0/idle error:-1` × 5（每 120 s） | stock vold 写 stock `zram.ko` 的 WO 属性；该 ko 来自 `/system_dlkm`（vermagic `6.6.118…`），**不是我们的产物**，见 §67.3 |
| stock vendor | `cpu_isolate_set_cur_state: set cpuN iso 0 error 1` × 120 | `cpu_isolate_cooling.ko` + `mtk_core_ctl.ko`（MTK thermal），树内无此符号 |
| stock vendor | `failed to get slave cp charger` × 549、`failed to load switch dev` | 充电器双 CP 检测，stock 固有 |
| stock vendor | `GDL… POS_CHECK WARNING`（GPS 寄存器轮询）、`[MTK_LPW][ERROR]`（视频解码低功耗）、`mali Grow on pagefault`、`btmtk_wakeup_uarthub ready_retry` | 各自 vendor 驱动的已知噪声 |
| 预期安全行为 | `KernelSU: ksu ioctl: permission denied for cmd=… uid=10410` × 3 | 非管理器 UID 尝试调用 KSU ioctl 被拒，正确行为 |

内核硬错误（`WARNING:`/`BUG:`/`Oops`/`Call trace`/`Unknown symbol`/`vermagic`/
`disagrees`）在 83,726 行 dmesg 中合计 **0**（唯一字面命中是 GPS 驱动的
`POS_CHECK WARNING` 字符串）。
零新 tombstone、零新 AEE/`db.fatal`、`logcat -b crash` 仅上述 1 条用户态崩溃。

#### 67.2 真 bug：lz4asm 在 EROFS inplace（dip=1）路径上失败

6 次失败参数完全一致：`dip[1]`、`inputsize=4096`、`outputsize=15945`、
`ret=-1`（`-ERANGE`）。

**根因**：`z_erofs_lz4_handle_overlap()` 在 `rq->inplace_io` 且满足
`!partial_decoding && may_inplace && outpages >= inpages && omargin` 足量时
走 maptype 3，返回 `out + (outpages - inpages) << PAGE_SHIFT` —— 即 **src
落在 dst 缓冲区内部**。软件 LZ4 逐字节推进天然容忍这种重叠；NEON 解码器
以 16/32 B 为单位读写，会覆盖尚未消费的输入，于是 `check_dst_overflow`
之外的路径返回 `-ERANGE`。

这正是 lz4asm 落地文档 §64.7 里标注的「`dip=1`（inplace_io）分支未单独
实测」那条遗留项——压力测试把它暴露出来了。

**修复**（`lib/lz4/lz4asm/lz4asm.c:lz4_decompress()`）：asm 加速条件加
`!dip`，inplace 输入一律走软件 C 解码器。EROFS 的 `docopy`/软件路径本来就
是权威实现，正确性无损；代价是 inplace 场景（非默认、仅重叠页内压缩时出现）
失去 NEON 加速。

**兜底链路仍然完整**：即便将来出现新的不匹配，`lz4_decompress_accelerate()`
检测到 `r != outlen` 会 `pr_err_ratelimited` 并设 `*bypass = false`，EROFS
退回软件解码——本次 6 次失败全程无数据损坏，证明兜底有效。

#### 67.3 zram 到底是谁的：加断言从根源消除歧义

`CONFIG_ZRAM=m` 会让内核配置声明 zram 模块，但 **dash 从不执行
`make modules`**（`build.sh` 只 `make Image`），`out/dash` 下没有任何 `*.ko`。
设备上的 zram/zsmalloc/node_cache 全部来自 `/system_dlkm/lib/modules/`，
vermagic 为 stock `6.6.118-android15-8-…`，未定义符号里没有 zram/zsmalloc
专属项（111 个全是通用内核 API + crypto）。

为永久消除「这是我们的 zram 还是原厂的」这类猜测，`build.sh` 在 `Image`
之后加断言：

```bash
stray_ko="$(find "$OUT_DIR" -name '*.ko' -print -quit)"
[[ -z "$stray_ko" ]] || die "unexpected kernel module in $OUT_DIR ..."
echo "module check: no .ko built (all device modules are stock) ok"
```

即：一旦有人把构建改成也编模块，构建直接失败并说明理由。

#### 67.4 内存/swap 极限状态验证（16 GiB zram 打满）

| 指标 | 压力峰值 | 30 s 后 |
|---|---|---|
| `/proc/swaps` used | 16,777,176 KiB（100%） | 12,598,404 KiB |
| MemFree | 34,760 KiB | 42,176 KiB |
| MemAvailable | 1,464,476 KiB | 2,422,796 KiB |
| zram `mm_stat` | 原始 17.18 GB / 压缩 4.22 GB（压缩率 3.97×） | — |
| zram `bd_stat`（bd_count/bd_reads/bd_writes） | 829,738 / 173,020 / **1,359,363** | — |

`bd_writes` 135 万次说明 ExtM 把 zram 冷页回写 `dm-71` 的链路在 swap 打满时
确实在工作，且压力解除后 swap 能回收 4 GB+，`allocstall_*` 无危险增长
（`allocstall_dma32=0`），未出现 OOM killer 动作。

#### 67.5 发布前待办

- lz4asm dip 修复需重新构建 + 刷机，用同样的 60 应用压力测试复测
  `lz4asm.*mismatch` 应为 **0**；
- 生产版（Full LTO + MLGO + AutoFDO + A720 tune）尚未构建。

### 68. 生产版 `#3`（Full LTO）构建、刷机与压力复测（2026-11-30，真机）

#### 68.1 构建

`make build`（无 FAST / 无 VER）：`LTO_CLANG_FULL` + MLGO
`-regalloc-enable-advisor=release`（反汇编/命令实测确认）+ ACK 预制 AutoFDO
（**此次 `mm/swap.c` 也吃 profile**，见 §68.2）+ `cortex-a720` tune +
`INIT_STACK_NONE`。

| 项 | 结果 |
|---|---|
| 耗时 | **21m11s**（user 55m55s / sys 6m12s），主机 15 GiB 有明显 swap |
| warning | **0** |
| ABI 硬校验 | 六项全 ok（`kmem_cache` 240≠248 为已评审软偏差） |
| 新断言 | `module check: no .ko built (all device modules are stock) ok` —— §67.3 加的断言首次通过 |
| `Image` | 47,561,216 B |
| `Image.lz4` | 22,674,040 B |
| `boot.img` | 67,108,864 B，`cacab8b4ce3cde098589e5c114dbcf6639e58401e4554ffedb363e0685c7241a` |
| `/proc/version` | `6.6.144-4k #3 SMP PREEMPT Mon Nov 30 00:44:20 CST 2026` |

已刷 `boot_a`（分区回读一致），45 秒开机。

#### 68.2 `mm/swap.c` 的 AutoFDO 病态确认不复现

§61 记录的 clang r614150 `llvm::applyFlowInference` 在 `mm/swap.c` 上不收敛的
问题，本轮**删除了 `build.sh` 里的 `AUTOFDO_PROFILE_swap.o=n` 逃生阀**后：
- 单 TU 强制重编 **2.4 s** 完成（此前是数十分钟不收敛）；
- 生产构建 `out/dash/mm/.swap.o.cmd` 确认含
  `fprofile-sample-use=…/kernel.afdo`；
- 全部 1555+ TU 构建零 warning、21 分钟完成。

推断原因：ACK 在 6.6.144 更新了 profile blob（`ACK_AUTOFDO_PROFILE_SHA256`
= `2aa4fc6e…`，§40），病态输入已随之消失。

#### 68.3 真机警告溯源：Full LTO **没有**引入任何新警告

初看 `#3` dmesg 有 15 条字面命中，逐条溯源并与两个基线版本对比（三版横跨
NoLTO / Full LTO）：

| 警告 | `#2` NoLTO | `#3` Full LTO | `#16` Full LTO(11-24) | 溯源 |
|---|---|---|---|---|
| `proc_register` WARNING | **4** | **4** | **4** | vendor `mtk_cmdq_drv_ext.ko` 在 probe 时对 `/proc/mtk_cmdq_debug` 重复 `proc_mkdir`（dmesg 明写 `already registered`），调用栈 `cmdq_proc_create ← cmdq_probe` |
| `btmtk_uart_send_and_recv` dump | **3** | **3** | **3** | vendor `btmtk_uart_unify.ko` 蓝牙固件下载 tty 写失败时的主动 `dump_stack()` |
| `Unprivileged eBPF is enabled` | **1** | **1** | **1** | `# CONFIG_BPF_UNPRIV_DEFAULT_OFF is not set` 与 `stock.config` **逐行相同**；改了会偏离 stock，属硬约束不能动 |
| `cpu_isolate_set_cur_state error` | **9** | **9** | **9** | MTK thermal 幂等调用：`[Core Force Pause] Already Resume` 表示 CPU 已是目标状态，`core_ctl_force_pause_request` 返回 1 被当 error 打印；`core_ctl_force_pause_cpu` 由已加载的 `mtk_core_ctl.ko` 提供（模块间符号，不走内核导出表） |
| GPS `POS_CHECK WARNING` | 0 | 1 | 0 | vendor GPS 驱动寄存器轮询，随机触发 |

**关键方法学教训**：先前误判「`#2` 没有 `proc_register`」是**观测窗口错误**——
`#2` 的 `dmesg` 环形缓冲区只剩运行期（2317 s 起）8 万行，开机 0.7 s 那条早被
冲掉。用 AEE `boot_log_*.gz`（完整抓开机窗口）对比才公平，三版数量完全一致。

**内核自身代码：零 warning、零 BUG、零 Oops。**

#### 68.4 lz4asm dip 修复的压力复测

§67.2 的 `!dip` 修复在最终 `vmlinux` 反汇编中确认：

```
ffffffc080c5d82c: tbnz w5, #0x0, <fallback>   // w5 = dip，非零即跳过 asm
```

60 应用压力测试（16 GiB zram 打满至 13.4 GB）后：
- `lz4asm.*mismatch` / `lz4asm: asm failed` = **0**（修复前为 6）；
- tracepoint 实测解压 **25,417 次**，`bypass=0`（走 asm 加速）；
- 内核硬错误仍只有上述 GPS 一条 vendor 消息；
- 无新 tombstone、无新 AEE `db.fatal`（现存 4 个全部是 11-29 23:07/23:08
  崩溃版留下的旧记录）。

#### 68.5 其它实机项

| 项 | 结果 |
|---|---|
| zram | `comp_algorithm` = `[lz4kd]`，`backing_dev` = `dm-71` |
| ExtM 回写 | `bd_stat` = 697,209 / 120,667 / 1,123,853（bd_count/reads/writes） |
| swap 峰值 | 13.4 GB / 16 GiB，压力后可回收 |
| SUSFS | `verifiedbootstate=green`、`flash.locked=1`、uname 伪装 `6.6.118…` |
| 稳定性 | 压力后 loadavg 127（16,286 线程，60 应用全部驻留后台，属应用自身负载），系统可响应 |

### 69. 全组件升级到 6.6.163 + clang r639965（2026-11-30，构建级）

#### 69.1 升级内容

| 组件 | 旧 | 新 | 说明 |
|---|---|---|---|
| AOSP 基线 | `android15-6.6` tip `a5c942b8c`（6.6.144） | `android15-6.6-lts` tip `75935bb82`（**6.6.163**） | 开发分支停在 6.6.144，改跟 lts；`KMI_GENERATION=8` 未变，ABI 世代不变 |
| clang | r614150（23.0.1） | **r639965（24.0.1）** | `main-kernel` 最新快照；LLD 同步 24.0.1 |
| BakaSU | `de80463b` | `6a9851e0` | `kernel: add ksu_advance_original_types compat layer` |
| susfs4ksu | `f98f0822` | `27dd26e1` | `KernelSU: Sync with upstream` |
| sukisu-patch | `eec45788` | `4ee085a3` | 新增 `3.10/0001-SUSFS-port-v2.4.0-to-Linux-3.10.patch`；`AnyKernel3` 子树哈希不变 |
| dash-droidspaces | `6039943a` | `f37e68b7` | 参考项目，不参与编译 |
| AutoFDO profile | — | 不变 | 6.6.163 lts tip 的 `android/gki/aarch64/afdo/kernel.afdo` 与 6.6.144 字节一致（SHA256 `2aa4fc6e…`），pin 无需改动 |
| nomount / tcp-brutal / hyperos-lz4kd / 小米研究类 | — | 已在分支头 | `6849f00a` / `d2397ff8` / `e58761a1` / 其余四个经 `gh api` 核对均等于远端头 |

组织更名：`third_party/sukisu-patch` 上游从 `SukiSU-Ultra` 更名为 **`SukiSU-Nova`**（GitHub 保留重定向）。`.gitmodules` 已改直链 `https://github.com/SukiSU-Nova/SukiSU_patch.git`。

`third_party/cc-dash-*` 四个参考子模块的上游仓库已从 GitHub 删除（`gh api` 返回 404，org 本身仍存在）。它们不参与编译，保留原 pin 未动。

#### 69.2 补丁系列适配（6.6.144 → 6.6.163）

重放 32 个补丁全部成功。为适配上游变更做了三类处理：

**A. 上下文失配（6 处，仅改上下文行）**

| 补丁 | 文件 | 上游变更 |
|---|---|---|
| `010-bakasu-susfs/0002` | `fs/namespace.c` | `clone_mnt` 的 mnt_flags 掩码新增 `MNT_UMOUNT` |
| `010-bakasu-susfs/0002` | `fs/stat.c` | statx 属性块新增 `STATX_ATTR_VERITY` |
| `040-memfd-ashmem-shim/0001` | `mm/shmem.c` | `shmem_file_operations` 后的上下文变成 `CONFIG_TMPFS_POSIX_ACL` |
| `050-lz4kd-zram/0002` | `fs/erofs/decompressor.c` | `LZ4_DISTANCE_MAX` 块换成 `LZ4_DECOMPRESS_INPLACE_MARGIN` |
| `075-scsi-fastdiscard/0001` | `drivers/scsi/sd.c` | `sd_setup_unmap_cmnd` 新增 `blk_status_t ret;` |
| `110-net-bbrv3/0001` | `net/ipv4/Kconfig` | 尾上下文 `TCP_MD5SIG` → `TCP_SIGPOOL` |

**B. 删除过时 hunk（上游已实现同样改动）**

- `060-f2fs-xiaomi/0001`：`f2fs_move_file_range` 的重叠检查，上游已把检查移到 `len` 计算之后（语义与补丁一致）。
- `100-sched-eevdf/0002`：`sched_fork` 的 `p->timer_slack_ns = p->default_timer_slack_ns;` 上游已加。
- `110-net-bbrv3/0001`：`tcp_send_synack` 的 `tp` 声明与 `retransmit_skb_hint` 修复上游已加。
- `120-arm64-perf/0002`：`arch/arm64/include/asm/percpu.h` 的 `(val)` / `~(uN)(val)` 括号修复整段被上游合入，percpu.h 段整体移除（该补丁现只剩 mmu_context.h + mm/Makefile + idmap_cfi.c）。

**C. 整补丁退役为 `.patch.disabled`**

| 补丁 | 原因 |
|---|---|
| `140-power-mm/0004-cpufreq-opp-init-fixes` | 4 个 hunk 全部被上游吸收（`zalloc_cpumask_var(&policy->cpus)`、`init_rwsem` 提前、`(unsigned long)be32toh()` 强转） |
| `180-stable-backports/0001-net-udp-tunnel-seg-uaf` | `uh = udp_hdr(skb)` 移到 `pskb_may_pull` 之后的 CVE 修复已在上游 |
| `180-stable-backports/0002-net-ipv6-parse-hardening` | `skb_maybe_pull_tail` 长度参数、`ipv6_find_hdr` 的 `-EBADMSG`、seg6 `NLA_POLICY_EXACT_LEN` 三处均在上游 |
| `180-stable-backports/0003-damon-fixes` | `damon_set_regions` 校验、`count_age` 参数、`damon_va_young` 去 `folio_sz` 全在上游 |
| `180-stable-backports/0005-ext4-writeback-xarray` | folio 写回判定已在上游 |

`180-stable-backports/` 目录现已全部退役（连同既有的 `0004-writeback-fixes`，后者因破坏原厂 ABI 长期禁用）。

#### 69.3 FAST 开关合并

此前验证构建需要 `FAST=1`（NoLTO）+ `VER=1`（去 AutoFDO）+ `VER_BTF=0`（去 BTF）三个变量。现合并为单一 `FAST=1`：

- `scripts/configure.sh`：FAST 时 `CONFIG_LTO_NONE=y` + 关 `DEBUG_INFO_BTF`/`DEBUG_INFO_BTF_MODULES`/`DEBUG_INFO_COMPRESSED_ZSTD` + 开 `DEBUG_INFO_REDUCED`。
- `scripts/build.sh`：FAST 时清空 `CLANG_AUTOFDO_PROFILE`，并禁止 `PUBLISH_ARTIFACTS=1`。
- `Makefile`：去掉 `VER` / `VER_BTF` 透传。

语义固定为「最快编译、不看性能」，与生产构建（FAST 未设，Full LTO + AutoFDO + BTF）互斥。

#### 69.4 验证构建结果（真机未验证）

全量干净构建（先 `rm -rf out/dash` 避免旧工具链路径残留）：

- 零 warning，`EXIT=0`；
- 版本串：`6.6.163-4k (dash@mikernel) ... clang version 24.0.1 ... LLD 24.0.1`；
- `.config`：`CONFIG_LTO_NONE=y`、`CONFIG_DEBUG_INFO_REDUCED=y`、无 `DEBUG_INFO_BTF`；`.cmd` 中无 `-fprofile-sample-use`（AutoFDO 已按预期关闭）；
- ABI 硬门禁六项全过：`task_struct` 4800、`android_vendor_data1` 3008、`android_oem_data1` 3520、`cgroup` 1920、`bdi_writeback` 904、`backing_dev_info` 1336；`kmem_cache` 240（软偏差，既有结论）；
- `module check: no .ko built` 通过；
- `Image` 32,451,072 B → `Image.lz4` 15,445,216 B（压缩率 47.60%）。

**这一步只证明编译、配置与 ABI 形状正确，不构成实机结论。** 生产 Full LTO 构建与真机验证由 GitHub CI 完成。

首次构建曾失败：`out/dash` 里残留旧工具链路径（`clang-r614150/.../stddef.h` 已随旧版本删除）。删掉 `out/dash` 重建即可，非源码问题。

---

<a id="src-05"></a>
## 5. 未完成项、风险与验证缺口

> 来源：[`docs/kernel/OPEN_ISSUES.md`](OPEN_ISSUES.md) · 33653 字节 · SHA256 `d3569fdcc644ab3a00a3565385ebe36ec109714a58995dbb97dd05c4e63f1025`
> 类别：当前交付 · 状态：当前交付（优先相信）

> 本文件是当前缺口、风险和可执行 todo 的唯一台账。当前版本与实机状态见
> [STATUS.md](../STATUS.md)；原始命令、日志和失败复盘见
> [TEST_REPORT.md](TEST_REPORT.md)；特性取舍见
> [FEATURES_SURVEY.md](FEATURES_SURVEY.md)。
>
> 最后更新：2026-11-29（原厂 BTF 结构级对齐完成；新增 **K 组「不可补齐」定格条目**，
> E3/E4 已关闭；**A3/A4（XRING zgroup/xswapd）已定性收口——stock 默认关闭，非活跃路径**）。
> 以 OS4.0.4.0、实机 `6.6.144-4k #6`（dash，NoLTO 验证版）实测为准。
> 本文为**表驱动、单一表格**：每行一个缺口，带「默认被 OS4 用？」和「决策」两列。
>
> **如何快速看出"仍然 OPEN"**：只看 §2.1 的判定分类。决策列以
> `OPEN-待决策` / `OPEN-未做` / `OPEN-不可补` 开头者为**仍未闭合**；
> `已关闭` / `已证伪` / `保持 stock` / `不做` 者为**已定性收口**，不需再动。

### 1. 结论摘要

当前内核可正常运行 OS4：设备正常启动，**585** 个关键厂商模块加载，ExtM 回写设备
`/dev/block/dm-71`，F2FS/EROFS 挂载正常，stock 七项 cgroup 控制器不变，本轮调查
未发现由内核引起的 panic/Oops/UFS·F2FS I/O 错误或模块拒载（实机 `6.6.144-4k #6`）。

**2026-11-29 进展**：用原厂 boot 的 BTF 做了结构级比对，发现并修正了此前"符号名对上
即视为对齐"的错误判断——E3（SCSI fastdiscard）与 E4（f2fs/erofs iostat、VIP）已按
原厂结构逐字段重建并实机验证，**两项已关闭**。同时确认了 **9 组无法补齐的项**（K1–K6、K8），它们全部无公开源码或无硬件接口，且**无任何厂商模块引用**，
因此不影响与 stock 的运行时兼容性。

**本轮最重要的纠正**：dash 的 zram 内存后端是 **XRING（zgroup/xswapd/mctrl）**，
不是小米 bixi 机型的 **MFZ**。stock dash `ikconfig` 实测
`# CONFIG_MI_MEMORY_FREEZE is not set`，而 `CONFIG_XRING_ZRAM_MEMCG=y`、
`CONFIG_XRING_ZRAM_MEMCG_WRITEBACK=y`、`CONFIG_XRING_ZRAM_XSWAPD=y`；真机
`/proc/kallsyms` 中 `zgroup_enable_show`/`mctrl_score_read`/`smart_cache_attr_group`
均归属 `[zram]`。故先前判定的「MFZ 是 P1 缺口」**对 dash 不成立**——
`mfz_enable`/`writeback_quota`/`anno_writeback_*` 在 dash 上本就不存在。

**2026-11-29 追加定性（XRING 活跃度）**：`zgroup_enable` 在 stock 上默认 **0**，
且 `zgroup_alloc` 首行即短路，`zgroup_head` 恒空 → `zgroup`/`zgroup_wb` 的
按 memcg 记账与回写、`xswapd` 的自动换出/回写全部是**运行期不可达**代码；
`xswapd0` 线程由 init 无条件创建但 `wakeup_xswapds()` 因 enable=0 直接返回
（stat 全 0）。真机 ExtM 的 `backing_dev=dm-71`+`idle`/`writeback`/`bd_stat`
走的是**独立于 zgroup 的路径**（把手写 `/sys/block/zram0/backing_dev`）。
其「编译进来」只说明需保持 vendor hooks/tracepoint 与
`mem_cgroup.android_oem_data1[2]`（2288/16B）、`pglist_data.android_oem_data1`
（8688/8B）布局不变，**不表示我们需要对齐其行为**。取证见 TEST_REPORT §65。

### 2. 缺口总览（唯一表格）

决策语义（前缀即状态）：
`OPEN-待决策` = 等机主定夺；`OPEN-未做` = 我方未实现但源码可得；
**`OPEN-不可补` = 已确认无公开源码 / 上游已删除，无法还原**；
`已关闭` = 本轮已完成并实测；`已证伪` = 经核实不是缺口；
`保持 stock` = 用厂商模块不自研；`观察` = 仅监控；`不做` = 定案不做。

| 编号 | 项目 | 默认被 OS4 用？ | 实机现状（2026-11-28） | 决策 |
|---|---|---|---|---|
| A1 | `mfz_enable`/`mfz_disk_quota`/`anno_writeback_*`（小米 bixi MFZ） | **否**（dash 不用 MFZ） | stock dash `MI_MEMORY_FREEZE=n`，故无此节点；PerfInit 报 `mfz_enable not exist` 属正常 | 已证伪(对 dash)——bixi/高通特性，不移植 |
| A2 | zram `writeback_quota` | 否 | 不存在（正常） | 已证伪(对 dash) |
| A3 | **XRING `zgroup_enable`** | 否（stock 默认 **0**，从未初始化） | 节点存在，值 **0**，mtime=开机时刻；`zgroup_alloc` 首行短路，无 `zram0 zgroup init success`；见 TEST_REPORT §65 | 已定性——stock 出厂关闭；zgroup/zgroup_wb 为运行期死代码，**不需对齐** |
| A4 | **XRING `memory.xswapd.*`**（后台换出线程） | 否（stock `enable=0`/`umrenable=0`，零唤醒） | 16 节点全在，值全为 `DEF_*` 默认；`xswapd0` 线程常驻但 `wakeup_xswapds()` 因 enable=0 直接 return，stat 全 0；见 TEST_REPORT §65 | 已定性——stock 默认关；**不需对齐** |
| A5 | `memory.mctrl.*`（SmartCache 组策略） | 是 | 9 个节点全在；根值为 `-1`(未设)，`group_param` 表头与 venus 文档一致；`SmartCacheEnable=true` | 保持 stock（不重写；语义见 venus 文档） |
| A6 | zram `zgroup_enable` 伪造 | — | — | 不做——禁止用空节点冒充（会让 PerfInit 切到不支持模式） |
| B1 | blkio v1 `weight`/`group_idle` | 是（`on init` 写） | 根缺 `weight`/`group_idle`，子有 `blkio.bfq.weight` | OPEN-待决策（alias 到 bfq / 记不适用） |
| B2 | blkio `cpq.level` | 是（`smartfocusio.v1=on`） | vip/hipri/lowpri/limit 无 `blkio.cpq.level`；调度器有 cpq 但当前 `[adios]` | OPEN-待决策（先定 cpq vs ADIOS） |
| B3 | `/proc/sys/vm/min_free_order_shift` | 名义上 | 不存在；6.x 已删，stock 6.6 也无 | 已证伪（不做） |
| B4 | `extra_free_kbytes` / `mi_wmark` | 是（shim 路径） | shim 已写 `watermark_scale_factor=50`；`/sys/kernel/mi_wmark` 无 | 已证伪（非必需） |
| C1 | `memory.swappiness`（PerfInit 报 Permission denied） | 是 | `/proc/sys/vm/swappiness=100` 正常；属 SELinux 域权限 | 不做（非内核缺口，不新增 sysctl） |
| D1 | stock 小米模块（mi_reclaim/vip_sched/rss_monitor/dynamic_readahead/mi_memory/mi_mempool/mi_game/fault_report） | 是 | 全部已加载并工作（mi_reclaim `refill_total:15567`） | 保持 stock（不自研；dada 重建版多 DO NOT LOAD） |
| E1 | Hybrid UFS | 否 | `hybrid=1` → `-EOPNOTSUPP` | OPEN-不可补（stock-only，禁伪造） |
| E2 | UFS 官方 core 变体替换 | 否 | 未替换 | OPEN-不可补（依赖未齐） |
| E3 | SCSI fastdiscard / 多 descriptor UNMAP | 否（sysfs 门控，默认不武装） | **已按原厂实现**（`SCSI_DISCARD`+`SCSI_FASTDISCARD`=`y`，`fastunmap_cmd_count`/`multi_unmap_len_max` 节点，见 TEST_REPORT §57） | 已关闭——2026-11-29 实机实测 `max_discard_segments` 1→16、`multi_unmap_len_max=1338`（TEST_REPORT §58） |
| E4 | F2FS/EROFS VIP、iostat 行为级 vs stock | 部分（iostat 默认关） | **已按原厂 BTF 重建**：`enhanced_iostat`/`iostat_stats`(20/10/10)、`erofs_iostat`(10/5/5)、`f2fs_vip_manager`(sorted+unsorted)（TEST_REPORT §57） | 已关闭——BTF 10 结构逐字段对齐（TEST_REPORT §57/§58） |
| E5 | UFS `power_mode`/gear-lane debugfs 运行时切档 | 否（非 stock） | 我们的 `ufs-debugfs.c` 只有 `exception_event_mask`/`exception_event_rate_limit_ms`；设备 `clkscale_control` current=0 | OPEN-未做——研究/调试价值高；源码见 FEATURES_SURVEY 末节（MT6991 实机修复可用） |
| F1 | iostat_enhance / UFS monitor 路径不匹配 | 否（property 门控） | 缺 `/proc/iostat_enhance`，但 `/proc/io_monitor` 已用 | 观察 |
| F2 | `/sys/kernel/dmabuf_hugetlb/enable` | 否（property 门控） | 缺失 | 观察 |
| F3 | `lz4asm`（**EROFS** LZ4 解压 NEON 加速，非 zram） | 是（`CONFIG_LZ4ASM=y`，**已接入本树**） | 源码已适配进 `lib/lz4/{lz4armv8,lz4asm}/`：`.S` 852 B/213 insn 含 **32 条 NEON**、0 条 SVE；C 侧 0 条 SIMD（`-mgeneral-regs-only` 生效）；asm 仅被直接 CALL26 调用、函数指针表存 kCFI 已 hash 的 C 包装。`make lib/lz4/` 零 warning（TEST_REPORT §64.4） | **已完成代码接入 + 真机校验，未刷机**：守页测试 18/18（含「去掉 128 B margin 必 fault」的反证）、410 页 × 2 变体 820/820 字节级校验全过（TEST_REPORT §64.5/§64.6）。**仍开放**：实挂 EROFS 的端到端收益未测；`dip=1`（inplace）分支未单独实测。zram 方向仍判否（LZ4K 位布局不兼容，§60.3）；**2026-11-30 压力测试发现 dip=1（inplace）路径失败**——NEON 16/32B 宽写覆盖未读输入致 -ERANGE（6 次，全部安全回退软件解码，无数据损坏），已在 `lz4asm.c` 加 `!dip` 门控修复（TEST_REPORT §67.2） |
| F4 | **XRING `lz4p` zram 压缩算法**（`CONFIG_XRING_ZRAM_LZ4P`） | 否（stock dash 未编入） | 设备 `comp_algorithm` = `lzo lzo-rle lz4 zstd [lz4kd]`，无 `lz4p`；vendor `zram.ko` 中 `lz4p` 字符串 0 | **已判否（不值得引入）**——真机实测其 NEON 解码仅比 LZ4 C 快 3~10%，编码 550 MiB/s 仍慢于现有 lz4kd 的 ~620 MiB/s，且它是 LZ4 格式，换用会丢 lz4kd 的 3~6% CR（TEST_REPORT §60.4） |
| F5 | **`kshrink_slabd`**（异步 shrink_slab） | 否 | `lsmod` 无；`/proc/kallsyms` 中 `shrink_async` 计数 0 | OPEN-未做——性能项；完整源码两处（`marble:drivers/staging/kshrink_slabd/` 230 行精简版；`KylinKernel:drivers/module/xiaomi/kshrink_slabd/` 634 行），仅需本树已导出的 `android_vh_shrink_slab_bypass` + `shrink_slab` |
| G1 | MGLRU / SmartCache 与 OOM deadlock 因果 | 否（厂商默认关） | `lru_gen=0x0000`，SmartCache 默认开 | OPEN-待决策（隔离 A/B 前保持关） |
| H1 | 性能/功耗 A/B（stock vs 自编） | — | 缺数据 | OPEN-未做 |
| H1b | **加固 flag 的 8–9% 热路径开销（部分已处置）**（`ftrivial-auto-var-init=zero` + `fstack-protector` + `kcfi/pac` + 帧指针全叠加） | 否（`DASH_PERF_EXPERIMENT` 未启用） | 真机逐项隔离实测：zeroinit +1.5%、ssp +2.3%、kcfi/pac +4.0%、帧指针 +4.8%，全叠加 +8.9%；KASAN **无插桩**（HW_TAGS 走 `Makefile.lib:160` 短路，且 CPU 无 `mte`）（TEST_REPORT §61） | OPEN-待决策：`DASH_PERF=1` 通道已就绪（`build.sh:29` 注入 `-fno-stack-protector` + `-march=armv9.2`，`perf.fragment` 关 `INIT_STACK_ALL_ZERO`），但需重编 + 重刷验证。**已处置**：`INIT_STACK_ALL_ZERO` 已在 `features.fragment` 关闭并加断言（TEST_REPORT §61.8），配置级验证通过，**未编译未刷机**；剩余 ssp/kcfi/帧指针按 ABI 需要保留 |
| H2 | suspend/resume ≥10 次 | — | 缺数据 | OPEN-未做 |
| H3 | UFS 长时 I/O / 冷缓存回读 / power-loss | — | 缺数据 | OPEN-未做 |
| H1c | ~~MLGO regalloc 是否真的生效~~ **已关闭：配置正确且生效** | 否（`CONFIG_DASH_MLGO_REGALLOC=y`，已生效） | 预置 clang r614150 的 `-regalloc-enable-advisor=release` 可用且改变代码生成（重编 `lib/crc32.o` 与产物反汇编不同）；此前的 error 是手工重放命令时未设 PATH、命中系统 clang 23.1.4（它不支持该 advisor）导致（TEST_REPORT §61.19） | 已关闭——无需改动。注意 `=development` 会 fatal error，只能 `release` |
| H1d | **arm64 lib 通用字符串/内存函数 NEON 化（memcmp/memchr/strlen/strchr 四项，microbench 2–21.6×，见 §61.17–61.23）** | — | microbench 收益真实，但真机隔离实验（2026-11-29，TEST_REPORT §66.7）证实：memcmp/strlen SIMD 在每个 syscall 覆盖用户态 v0–v5，zygisk/ART JIT 持有跨 svc 存活 FP 状态被吞 → zygote/system_server/systemui 全线 SIGSEGV 软重启循环（内核零 panic）；memchr/strchr 另有跨迭代 v 常量被抢占后内核自身返回错误结果的问题 | **永久关闭**（2026-11-29 机主决策）：四项全部还原标量；**以后不再把 NEON 用于 arm64 lib 通用字符串/内存函数**——例外仅限有 kernel_neon_begin 包装的专用加速器（如 lz4armv8，§64/§66.7 证实无害） |
| H4 | mihomo/AsteriskMETA 网络回归（TUN/热点/弱网/30min） | — | 未做 | OPEN-未做 |
| H5 | KSU/SUSFS/BakaSU/DroidSpaces 独立回归 | — | 部分验证，未独立回归 | OPEN-未做 |
| H1f | **lib/zstd 仍是 1.5.2（2022-01），上游内核已到 1.5.7** | 否（未升级） | 版本差：本地 1.5.2；Linux 6.15-rc1 起 `65d1f5507ed2` 导入 1.5.7，此后 6.15–6.19/master 未再变；stable 6.6.y 仍是 1.5.2。AOSP 的 3 处 delta 在 1.5.7 已上游化；厂商 `.ko` **零个** import 任何 `zstd_*`/`ZSTD_*`；`ZSTD_frameHeader` 有兼容宏；唯一移植成本是 6.6 缺 `include/linux/unaligned.h`；补丁需新增目录（52 文件/+3.8k 行）。**实机使用面（2026-11-29 只读实测，跑的是 stock `6.6.118` GKI，非本仓库自编 6.6.144）**：`/data` 挂载无 `compress_algorithm`/`compress_extension`，`/sys/fs/f2fs/dm-67/features` 不含 `compression`，五项压缩计数全 0；zram 选 `[lz4kd]`；zswap 未启用；285 个 vendor `.ko` 全为未压缩 ELF；EROFS 只用 LZ4；`ps -A` 无 zstd 进程。仅 crypto 层注册 `zstd-scomp`/`zstd-generic`（refcnt 1，无人使用）。详见 TEST_REPORT §63 | **已决策：不升级（方案 C）**——lib/zstd 在现代路径上没有实际用户，1.5.7 的收益（小块 fast 压缩 +10~20%、ARM 解压 +4~8%、level≥16 损坏修复）全部落在实机不走的路径上，不值得新增 52 文件/+3.8k 行补丁与 6.6 专有 `unaligned.h` shim。**以后 zstd 除非出现真实使用场景（例如要开 F2FS `compress_algorithm=zstd`、或改用 zswap/zram zstd），否则不升级**。注意：若要开 F2FS 压缩需 mkfs 阶段带 `compression` 特性位，不是后加挂载参数能解决的 |
| H6 | 隔离 FS 的 checkpoint/end-I/O 故障注入 | — | 静态核对过 | OPEN-未做 |
| I1 | `zram.ko` 文件身份（已澄清） | — | **运行的是 vendor_boot ramdisk 的厂商 zram.ko（269480 B，含 zgroup/mctrl/xswapd，无 mfz；sha256 `21d0c6c6…`）**，不是 `/system_dlkm` 的 85 KB AOSP 版；见 [ZRAM_EXTM.md](ZRAM_EXTM.md) | 已澄清（保持 vendor zram；不得替换） |
| J1 | **rtmutex `__waiter_prio()` fair-task clamp** | 否（内核内部正确性） | ACK 在 `__waiter_prio()` 加 `android_vh_rtmutex_waiter_prio` hook 时丢掉了上游 `715f7f9ece46`（v5.16，"locking/rtmutex: Squash !RT tasks to DEFAULT_PRIO"）的 clamp——裸 `return task->prio;` 使每个 CFS waiter 的 nice 派生 prio 互不相同，每次入队都可能翻转 top-waiter，牵连 `rt_mutex_adjust_prio_chain()` 与 PI reweight | **已实现（代码级，未刷机）**——2026-11-29 按上游原样回补（Kylin `050a782f1` 同改法）：`prio = task->prio; if (!rt_prio(prio)) return DEFAULT_PRIO; return prio;`，保留 vendor hook 优先。落在 `patches/080-dash-misc/0003-rtmutex-waiter-prio-clamp.patch`；`kernel/locking/rtmutex_api.o` 编译通过。零 ABI（不改 struct、不改导出符号，只改 static inline 逻辑）。待真机 A/B（`lockstat`/`perf lock` PI 链长度 + 桌面流畅度）后关闭 |
| J2 | **`CONFIG_HZ` 250 → 300** | 否（编译期常量） | stock 与真机 `/proc/config.gz` 均为 `HZ_250`；Kylin 作者实机 bisect 确认 **HZ 是唯一能改且不改 struct 布局的编译期常量**（改别的 struct 项直接起不来） | OPEN-待决策——可试；需 A/B（帧率/输入延迟 vs 待机电流，tick 开销 +20%） |
| J3 | `RMAP_RWSEM_HACK`（rmap rwsem 读快路径） | 否 | 我们完全没有；Kylin 自建：给 `struct rw_semaphore` 加 `rmap_class`、`task_struct` 加 `rmap_rwsem_ctx` | 不做——**改 struct 布局 = 破坏 KABI**，与厂商模块硬约束直接冲突 |
| J4 | `CONFIG_LOCK_EVENT_COUNTS` | 否 | stock 无 | OPEN-未做——纯观测项，日常构建可不开 |
| K1 | **厂商 MM 私有补丁（11 项符号）** | 否（内核内部） | 原厂独有 `mthp_compact`/`mthp_compact_busy_threshold`/`mthp_compact_low`/`mthp_compact_triggered`/`mthp_kobj`/`mthp_page_percentage`/`nr_free_mthp`/`nr_free_fraged`/`set_inode_dst_flag`/`__alloc_busy`/`__blkdev_query_disk`；全 GitHub 代码搜索**零结果** | OPEN-不可补——无公开源码；无任何厂商模块引用，不影响 638 个 .ko |
| K2 | **f2fs dash 专属补丁（9 项符号）** | 否（内核内部） | `f2fs_init_post_read_wq`/`f2fs_destroy_post_read_wq`/`f2fs_get_alloc_range`/`f2fs_handle_error_async`/`f2fs_init_ext_cursegs`/`f2fs_inode_set_task_flag`/`f2fs_update_die_usage` + 旧名 `f2fs_init_xattr_caches`/`f2fs_destroy_xattr_caches` | OPEN-不可补——同上；`post_read_wq` 对应原厂 `f2fs_sb_info` 的 `post_read_wq` 字段，上游已重构为 `wq` |
| K3 | **原厂 f2fs 结构与上游 6.6.144 的版本差** | 否（内核内部） | `f2fs_stat_info` 944 vs 800、`f2fs_mount_info` 512 vs 384、`f2fs_bio_info`/`f2fs_io_info`/`f2fs_gc_control`/`f2fs_inode_info` 各差 8B；双向差异（原厂有 `inline_xattr_slab*`、我们有 `max_atc_write_bio_size`/`pinned_area_max_secno`） | OPEN-不可补——需原厂源码；无模块依赖 |
| K4 | **5.x 时代旧 API（4 项）** | 否 | 原厂保留 `ring_buffer_read_prepare`/`ring_buffer_read_prepare_sync`/`cpudl_set_freecpu`/`cpudl_clear_freecpu`，上游 6.6 已删除 | OPEN-不可补——上游删除，除非回移旧实现（无收益） |
| K5 | **上游重命名/删除（5 项）** | 否 | `nf_conncount_add`/`nf_conncount_count`（我们为 `_skb` 后缀）、`ip_route_output_tunnel`、`ip6_dst_lookup_tunnel`、`inet_frag_rbtree_purge` 可见性/名称不同 | OPEN-不可补——语义等价，仅符号名差异 |
| K6 | **纯符号可见性差异（4 项）** | 否 | `xfrm_state_delete_tunnel`、`f2fs_proc_root`、`iostat_array`、`destroy_params`：我们有同名实现但为 `static`，原厂为全局 `T`/`B` | OPEN-不可补——无模块引用，改可见性无收益 |
| K7 | **加固/调试守卫（28 项）** | 否 | KFENCE / UBSAN / SLUB_DEBUG / SLAB_FREELIST_HARDENED / INIT_ON_ALLOC / slabinfo 等原厂 `=y`，我们按机主要求关闭 | **不做**——机主明确决策，不是缺口 |
| K8 | **`f2fs.h` 的 `hybrid` 挂载项与 `f2fs_hw_support_hybrid()` 真实实现** | 否 | 原厂 `f2fs_hw_support_hybrid` 依赖配对 ext LUN + block 层 hybrid driver；AOSP GKI 无此接口 | OPEN-不可补——硬件能力缺失，保持显式 no-op（见 E1） |
| K9 | **`xiaomi_feature_info{void *fast_discard_info}` 外层封装** | 否 | 原厂多一层全局封装；我们直接用 `sd.c` 内静态指针实现等价功能 | **不做**——功能等价，无外部消费者 |

> 「已证伪」的行是对先前台账的纠正，不要重新实现（详见 §3）。

#### 2.1 判定分类（先看这里判断哪些仍然 OPEN）

共 **25 个 OPEN**（表内 43 行 − 18 行已收口），分三类：

- `OPEN-待决策`（6）：A3 A4 B1 B2 G1 J2 —— 等机主定夺，**不擅自做**。
  （J1 已实现、待真机 A/B，见 §4.6 与 J1 行）
- `OPEN-未做`（10）：E5 F4 F5 H1 H2 H3 H4 H5 H6 J4 —— 源码可得、方案已写，
  只是没排期。（F3 已从本类移出：代码已接入并做真机校验，剩余只是实挂载收益与
  inplace 分支，见 §4.5 与 F3 行。）
- `OPEN-不可补`（9）：**E1 E2 K1 K2 K3 K4 K5 K6 K8** —— 已确证**无法从公开来源还原**：
  - K1（11 项厂商 MM 补丁）、K2（9 项 f2fs 补丁）：全 GitHub 代码搜索零结果。
  - K3（6 个 f2fs 结构的上游版本差）：需要原厂源码才能逐字段补齐。
  - K4/K5/K6（13 项）：上游已删除或纯符号可见性差异，回移无收益。
  - E1/E2/K8（hybrid UFS）：依赖配对 ext LUN + block 层 hybrid driver，AOSP GKI 无此硬件接口。

**已收口、不需再动**：`已关闭`（E3 E4）、`已证伪`（A1 A2 B3 B4）、
`保持 stock`（A5 D1 I1）、`不做`（A6 C1 K7 K9 J3）、`观察`（F1 F2）。

> 三个 OPEN 类别的区别：`待决策` 是**等机主**，`未做` 是**能做但没做**，
> `不可补` 是**做不了**。只有前两类可能在本轮或下轮被推进。


### 3. 已证伪 / 保持 stock 的证据链（供复核）

- **MFZ 对 dash 不适用**：stock dash `ikconfig` = `# CONFIG_MI_MEMORY_FREEZE is not set`；
  运行态 kallsyms 无 `mfz*`/`anno_writeback`/`writeback_quota` 符号；
  有 `zgroup_enable_show`、`mctrl_score_read`、`smart_cache_attr_group`（均 `[zram]`）。
  MFZ 是 bixi/sm8750（高通）机型实现（`CONFIG_MI_MEMORY_FREEZE`，源码在
  BIXI 6.6 与 ONEFEI 0048），dash（MT6991）走 XRING。**不移植 MFZ。**
- **`writeback_quota`**：PerfInit 检查项，属 bixi MFZ 路径；dash 无此路径，正常缺失。
- **`min_free_order_shift`**：Linux 5.x 已删；BIXI 6.6 无；全 GitHub 6.x `page_alloc.c`
  搜不到；stock OS4 同样无效。
- **`mi_wmark`/`extra_free_kbytes`**：设备走 `/system/bin/extra_free_kbytes.sh`，
  属性不存在时降级写 `watermark_scale_factor`（实测 50，默认 10 → 已生效）。
- **`swappiness` 报错**：`/proc/sys/vm/swappiness=100` 正常；是 `system_perf_init`
  域 SELinux 权限，不新增 sysctl。
- **stock 小米模块**：实测已加载并工作（见总表 D1），`/proc/kallsyms` 证明它们在跑；
  dada 仓库的重建版多为 PARTIAL 或 `DO NOT LOAD`（充电/电池/TEE/Wi-Fi 族绝不可刷），
  我们**保留 stock `.ko`**，只借鉴接口与思路。
- **XRING 源码权威性已字节核验**（2026-11-28）：`third_party/mtk-device-modules-hikari/
  drivers/ufs/ufs-mediatek.c`（3527 行）与 MiCode 官方 `MTK_kernel_device_modules`
  的 `dash-w-oss` 分支 `diff -q` **完全一致**；同目录 `drivers/block/zram/`
  含 `zgroup/zgroup_wb/mctrl/xswapd/smart_cache`。→ 引用的 XRING 源码是 stock，不是逆向版。
- **XRING 非 MTK 通用**（2026-11-28 反证）：官方 MT6991 6.6.118 树
  `OnePlusOSS/android_kernel_oneplus_mt6991` 与 OPPO `mt6991` 的
  `drivers/block/zram` 均为纯 AOSP（无 XRING/lz4p）；公开 GKI 树
  `yili-w-oss`(6.12.38)/`piano-w-oss`(6.6.57) 也无 XRING。→ XRING 仅存在于小米
  `kernel_device_modules`（即我们的 `hikari` 子模块）。
- **`lz4p`/`kshrink_slabd` 是真实缺口**（2026-11-28）：设备 `comp_algorithm`
  无 `lz4p`、vendor `zram.ko` 内 `lz4p` 字符串 0、`kallsyms` 无 `shrink_async`；
  两者完整源码只在 `marble`（MT6878）公开。**注意**：当前 `[lz4kd]` 来自本内核
  crypto，不是厂商 ko（ko 内 `lz4kd` 字符串同样为 0，只带 `lzo-rle`/`zstd`）。

#### 3.1 「不可补齐」的证据链（K1–K6、K8，2026-11-29 复核）

- **K1 厂商 MM 私有（11 项）**：对 `mthp_compact`、`mthp_page_percentage`、
  `nr_free_mthp`、`nr_free_fraged`、`set_inode_dst_flag`、`__alloc_busy`、
  `__blkdev_query_disk` 逐个跑 `gh search code`，**全部返回空**。
  `mthp_compact` 的命中全是厂商 `init.rc` 里写 sysfs 的字符串，不含实现。
- **K2 f2fs dash 专属（9 项）**：`f2fs_init_post_read_wq`、`f2fs_update_die_usage`、
  `f2fs_inode_set_task_flag`、`f2fs_get_alloc_range`、`f2fs_init_ext_cursegs`、
  `f2fs_handle_error_async` 同样 `gh search code` 零结果；`f2fs_init_xattr_caches`
  /`f2fs_destroy_xattr_caches` 是 **5.4 时代的旧名**（`third_party/xiaomi-venus-memcg`
  5.4.302 树里就是复数形式），上游 6.6 已改为单数 `f2fs_init_xattr_cache`。
- **K3 f2fs 结构版本差**：用原厂 BTF 逐字段比对得出。`f2fs_sb_info` 4920 vs 4792
  （差 128，**双向**：原厂有 `post_read_wq`/`inline_xattr_slab*`，我们有上游后加的
  `max_atc_write_bio_size`/`pinned_area_max_secno`），`f2fs_stat_info` 944 vs 800、
  `f2fs_mount_info` 512 vs 384、`f2fs_bio_info`/`f2fs_io_info`/`f2fs_gc_control`/
  `f2fs_inode_info` 各差 8B。
- **K4 旧 API（4 项）**：`ring_buffer_read_prepare(_sync)` 在 5.4 树
  (`third_party/xiaomi-venus-memcg/kernel/trace/ring_buffer.c:4410`) 存在，
  6.6 上游已删；`cpudl_set_freecpu`/`cpudl_clear_freecpu` 同理。
- **K5 重命名/删除（5 项）**：`nf_conncount_add`→我们在 6.6 用 `nf_conncount_add_skb`
  （6.6 上游签名变化），`ip_route_output_tunnel`/`ip6_dst_lookup_tunnel` 上游已删。
- **K6 可见性（4 项）**：`xfrm_state_delete_tunnel` 在 `net/xfrm/xfrm_state.c:2783`
  是 `static`（Rodin 也是 `static`），原厂 dash 为全局；`f2fs_proc_root`
  (`fs/f2fs/sysfs.c:24`)、`iostat_array` 同理。
- **K8 hybrid UFS**：原厂 `f2fs_hw_support_hybrid()` 需要配对 ext LUN + block 层
  hybrid driver；AOSP GKI 无 `device_hybrid_capable` 之类接口，
  Rodin（MT6878）也完全没有 hybrid 实现。→ 保持显式 no-op 是唯一安全选择。
- **共性**：以上符号在 `stock.kallsyms` 里带 `[module]` 后缀的记录中**一条都没有**——
  即没有任何厂商 `.ko` 导入或引用它们。所以"补不齐"不影响 585 个模块的加载与运行，
  只影响内核自身那部分统计/分配逻辑的完整度。

### 4. 待决策项的执行预案（机主定后按此做）

#### 4.1 XRING 后端（A3/A4）——已收口，不需对齐
- 源码：`third_party/mtk-device-modules-hikari/drivers/block/zram/{zgroup,zgroup_wb,
  mctrl,xswapd,smart_cache}.c`（mt6991 分支）；`zgroup_enable` 的 show/store 语义
  见 `third_party/xiaomi-venus-memcg/drivers/block/zram/zram_drv.c:2511-2541`
  与 `Documentation/admin-guide/mm/xiaomi-memcg.rst:102`（disksize 前的开关）。
- [x] 只读核对完成（TEST_REPORT §64）：`zgroup_enable=0` 是 **stock 默认**；厂商
      `zram.ko` 的 `zgroup_alloc` 首行短路，`zgroup_head` 恒为空表，
      `xswapd_enable_write` 因此 `-EPERM`，`wakeup_xswapds()` 直接 return。
      → zgroup/zgroup_wb/xswapd 全部是**运行期不可达**的代码，不是缺口。
- [x] 结论：**不移植、不启用、不伪造**。自编内核只需保持
      vendor hooks/tracepoint（`mem_cgroup_alloc/free/css_online/css_offline`、
      `mem_cgroup_charge`、`filemap_add_folio`、`shrink_node(_memcgs)`、
      `should_memcg_bypass`、`tune_scan_type`、`get_page_wmark`、
      `del_page_from_lrulist`、`lruvec_del_folio`、`lru_gen_del_folio_skip`）
      以及 `struct mem_cgroup` 的 `android_oem_data1[2]`（offset 2288/16 B）与
      `struct pglist_data` 的 `android_oem_data1`（offset 8688/8 B）布局不变。
- [ ] 仅当将来确认要复刻 stock 时才做：`zgroup_enable` 必须由用户态在
      disksize **之前**写 1（内核默认不得为 1，否则与 stock 相反）。

#### 4.2 blkio（B1/B2）
- [ ] `weight` → `blkio.bfq.weight` alias 评估；`group_idle` 在 BFQ 无对应，明确记「不适用」，
      不改 cgroup 子系统编号。
- [ ] 先决策 cpq 与 ADIOS 取舍；确定恢复才实现 `cpq.level`。

#### 4.3 MGLRU（G1）
- [ ] SmartCache 关闭、仅改 MGLRU 的受控 A/B（meminfo/vmstat/文件页/swap/OOM/lockup/功耗）。
      未完成前 MGLRU 日常构建保持关闭。

#### 4.4 验证缺口（H1–H6）
- [ ] 逐项补实测；结果追加 TEST_REPORT，STATUS 只留摘要。
- [x] BBR3 ECN 5ms 门槛属上游策略、丢包吞吐短板已有受控链路实测（TEST_REPORT §43），不作兼容缺陷。

#### 4.5 新增可选性能项（F3/F4/F5，2026-11-28 搜出的真实缺口）
- **F5 `kshrink_slabd`**（建议优先，风险最低）：完整源码两处可选——
  `marble:drivers/staging/kshrink_slabd/{Kconfig,Makefile,kshrink_slabd.c}`（230 行，最精简）
  或 `KylinKernel:drivers/module/xiaomi/kshrink_slabd/`（634 行，多 `/proc` 节点与 LRU 统计）。
  **建议取 marble 版**。依赖已满足：本树 `android_vh_shrink_slab_bypass` 已导出、
  `mm/vmscan.c:1131 EXPORT_SYMBOL_GPL(shrink_slab)`。落地步骤：拷 3 文件到
  `drivers/staging/kshrink_slabd/` → `drivers/staging/Kconfig` 加 source →
  `drivers/staging/Makefile` 加 `obj-$(CONFIG_KSHRINK_SLABD)` → `CONFIG_KSHRINK_SLABD=m`
  → 跑 `check-abi.py`（新增独立模块，理论上不动 KABI）→ 实机 insmod + `/proc` 节点核对。
- **F3 `lz4asm`（EROFS 解压 NEON 加速，非 zram）— 已接入，见 TEST_REPORT §65**：
  源码 `KylinKernel: drivers/module/xiaomi/lz4asm/lz4.c`（547 行）+
  `lib/lz4/lz4armv8/`。落地形态：
  ```text
  lib/Kconfig                       CONFIG_LZ4ASM (bool, 依赖 ARM64 &&
                                    KERNEL_MODE_NEON && TRACEPOINTS &&
                                    ANDROID_VENDOR_HOOKS)
  lib/lz4/Makefile                  一行 obj-$(CONFIG_LZ4ASM)
  lib/lz4/lz4armv8/{Makefile, lz4armv8.S, lz4accel.c, lz4accel.h}
  lib/lz4/lz4asm/{Makefile, lz4asm.c}
  ```
  **内建而非模块**：boot.img 只带 Image + 可选 brutal.ko，没有加载
  `lz4asm.ko` 的路径，模块永远不会被 arm；`device_initcall` 在用户态挂 EROFS
  之前注册 hook。**CFI**：asm 无 hash，只被直接 `CALL26` 调用，函数指针表存的是
  kCFI 已 hash 的 C 包装。**默认 noprfm**（MT6991 上比 prfm 快 3.4%，§60.8）。
  校验：`make lib/lz4/` 零 warning；守页 18/18；410 页 × 2 变体 820/820 字节级
  全过（§64.5/§64.6）。**仍开放**：实挂 EROFS 端到端收益未测（未刷机）、
  `dip=1` inplace 分支未单独实测、每次调用的 `kernel_neon_begin/end` 摊销需
  实挂载才知道净值。
- **F4 `lz4p`**（zram 压缩算法，优先级最低）：需引 `lib/lz4p/`（12 文件，含 `.S` NEON 汇编）
  + `lib/Kconfig`/`lib/Makefile` + `zcomp.c` 注册 `"lz4p"`。**风险**：dash 的 zram 是
  厂商 ko，`zcomp.c` 在 ko 内不在内核镜像里 → 内核侧加 `lz4p` 也**不一定**能被厂商
  zram 选中。落地前必须先确认 dash 厂商后端是否预留算法名（当前 `comp_algorithm`
  无 `lz4p` 已说明未预留）。因此**建议 F4 暂缓**。
- **E5 UFS `power_mode`**：只读研究价值；`ShriHari33/mt6991-ufs-gear-lane` 的
  `proposed/0001`+`0002` 对 stock `android15-6.6` 干净应用（其对 stock 6.6 未编译验证）。
  若要动 UFS，必须先在 stock 上 dry-run + 单独验证，不与 F3/F5 混做。

#### 4.6 KylinKernel 移植候选（J1/J2，2026-11-28 提交历史深挖）
- **J1 rtmutex `__waiter_prio()` clamp——已实现（2026-11-29，代码级）**：改动 13 行、
  单文件 `kernel/locking/rtmutex.c`。把 `return task->prio;` 换成
  `prio = task->prio; if (!rt_prio(prio)) return DEFAULT_PRIO; return prio;`。
  上游依据：mainline `715f7f9ece46`（v5.16）"locking/rtmutex: Squash !RT tasks to
  DEFAULT_PRIO"，v6.6 vanilla 即如此；ACK 加 vendor hook 时丢失（gh compare
  android15-6.6 vs v6.6，rtmutex.c 仅 `-use attach_state` 一处删除）。落点
  `patches/080-dash-misc/0003-rtmutex-waiter-prio-clamp.patch`；
  `rtmutex_api.o` 编译通过（内含 `__waiter_prio` 的全部调用方）。
  零 ABI：不改 struct、不改导出符号。**剩余**：真机 A/B——`lockstat`/`perf lock`
  看 PI 链长度与 `rt_mutex_adjust_prio_chain` 调用次数；A/B 桌面流畅度。
- **J2 `CONFIG_HZ_300`（可试）**：仅改编译期常量，不改 struct——Kylin 作者在
  MTK/高通双端 bisect 证实这是**唯一安全的 config 调优维度**。代价 tick 开销 +20%。
  验证：待机电流、帧时间分布（`dumpsys gfxinfo`）、输入延迟。**与 J1 分开 A/B**。
- **J3 `RMAP_RWSEM_HACK`：不做**（改 `struct rw_semaphore` + `task_struct`，
  破坏 KABI 硬门禁）。
- **不需要移植**：EROFS EOF bound、MGLRU retry、schedutil 三项对齐——我们
  6.6 已全部具备（见 TEST_REPORT §55 源码对照）。
- **拿不到**：`kylin_fas`/`kylin_lb`/`mi_qos`/`mi_mem_engine`/`mi_wmark`/`moon` 等
  作者明确未公开，公开树代码已 revert 干净。

### 5. 必须保持的兼容约束（硬门禁，非决策项）

- `CONFIG_RSEQ`/`SCHED_MM_CID` 必须关；否则 `task_struct` 与厂商 `mi_game.ko` 硬编码偏移漂移。
- `CONFIG_CGROUP_DEVICE`、`CONFIG_CGROUP_HUGETLB` 必须关；否则 cgroup 子系统编号与
  `struct cgroup` 布局漂移。七项 v1 controller 保持
  `cpuset/cpu/cpuacct/blkio/memory/freezer/net_prio` 顺序。
- writeback 回移 0004 暂不启用；新增字段只放允许的 KABI/OEM reserve 槽。
- 每次改配置/结构必跑 `python3 dash/scripts/check-abi.py <vmlinux>`，并核对厂商模块加载/
  KCFI/dmesg/OS4 启动日志。
- MGLRU 默认关、MPTCP 关（`inbound-mptcp: false`）。
- 不关 SELinux，不写 `lk`/`super`/用户数据，不清 AVB footer、不改 vbmeta flags。

### 6. 已关闭或不再列为缺口

- LTS 缺口、init_boot 未还原、ExtM dm 回写失败、stock core tracepoint 缺失、
  F2FS lock/priority、lz4kd/zram 基础路径、DroidSpaces 基础容器能力：已分别验证。
- ExtM `gc_pin_file_thresh` 兼容补丁已实机验证，`backing_dev=dm-71`；不回退。
- `tcp_default_init_rwnd` 已实现并真机验证（OS4 写 60、回环 A/B 生效）。
- OS4 调查期间两次 `reboot,shell` 无 kernel panic 证据。
- **E3 SCSI fastdiscard / 多 descriptor UNMAP**：2026-11-29 按原厂实现并实机验证
  （`max_discard_segments` 1→16、`multi_unmap_len_max=1338`），见 §2 表与
  TEST_REPORT §57/§58。
- **E4 F2FS/EROFS iostat 与 VIP 语义**：2026-11-29 按原厂 BTF 逐字段重建
  （10 个结构大小精确命中），实机验证窗口轮转与计数自洽，见 TEST_REPORT §57/§58。
- `writeback_quota`、`min_free_order_shift`、`mi_wmark`、`swappiness`、MFZ：见 §3「已证伪」。

---

<a id="src-06"></a>
## 6. 实现路径、与 stock 的差异和回退

> 来源：[`docs/kernel/DESIGN.md`](DESIGN.md) · 13062 字节 · SHA256 `3f8ce40ca73af67fa677d0a6a77421a2aa6527c6c7b782e4c493cb2576482956`
> 类别：当前交付 · 状态：当前交付（优先相信）

### 1. 基线与交付边界

- 设备：`dash` / REDMI Turbo 5 Max / MT6991，stock
  `6.6.118-android15-8-gb9cc6ec16bc8-abogki536571621-4k`。
- AOSP 基线：`android15-6.6-2026-10_r2`，commit
  `bf768be0eed008588dc4e0db0b2f76c026a35818`（`SUBLEVEL=143`）；
  当前版本和产物见 [STATUS.md](../STATUS.md)。
- 工具链：AOSP `clang-r614150`（23.0.1），构建全程 clang/LLD。
- 配置起点：[stock.config](../../dash/configs/stock.config)，不是 `gki_defconfig`。
- 页面大小 4K；保留 `CFI_CLANG`、`SHADOW_CALL_STACK`、`MODVERSIONS`、
  `MODULE_SIG_PROTECT` 和 `TRIM_UNUSED_KSYMS`；启用
  `CONFIG_LTO_CLANG_THIN=y`，AutoFDO 未启用。
- 交付物不写 `lk`、`super` 或用户数据；实机测试只使用 `boot_b`，并在写入前备份
  完整 boot/vbmeta 分区。默认仍应优先无写入验证，任何刷机由设备所有者决定。

### 2. 补丁系列

[patches/series](../../dash/patches/series) 是唯一应用顺序。补丁按功能特性
分目录存放，拆分是文件级的（每个文件只属于一个补丁，归属唯一记录在
`dash/scripts/split-patches.py` 的 `SERIES` 映射表），生成和应用流程见
[patches/README.md](../../dash/patches/README.md)。

| 特性目录 | 内容 |
|---|---|
| `010-bakasu-susfs` | BakaSU 内建 + SUSFS inline hook（VFS/security/core 交错文件不可再拆） |
| `020-vendor-ko-compat` | 厂商 .ko 兼容（签名/vermagic/CRC/namespace/GKI 保护导出） |
| `030-vendor-hooks-os4` | dash OS4 `android_vh_*` vendor hooks |
| `040-memfd-ashmem-shim` | MEMFD_ASHMEM shim 配置接入 |
| `050-lz4kd-zram` | lz4kd crypto 模块、LZ4 trace 事件、zram 后端 |
| `060-f2fs-xiaomi` | Xiaomi F2FS 增强（iostat/VIP/hybrid/lock priority） |
| `070-erofs-xiaomi` | Xiaomi EROFS iostat sysfs |
| `080-dash-misc` | dash 维护性独立修复（pid_max clamp、rtmutex `__waiter_prio` clamp） |
| `third_party/susfs4ksu`（子模块） | `kernel_patches/` 下的 SUSFS 内核文件，由 `scripts/apply-patches.sh` 安装，仓库不存副本 |

旧 6.6.118 拆分系列（0000–0009 + vendor-hooks）与 6.6.143 整树 squash
`0000-6.6.143-dash-integration.patch` 已于 2026-11-21 从仓库删除，
仅存 git 历史。

BakaSU 以固定提交的本地符号链接接入，不复制上游历史。特性系列在干净
`bf768be0` 上 apply 后，与构建工作树逐字节一致（见 TEST_REPORT §20）。

### 3. 厂商模块与 trace hooks

stock 的 638 个模块作为一个整体检查。它们需要 13 个 AOSP 6.6 基线没有的
tracepoint：

- `node_cache`：`remove_mapping`、`remove_mapping_failed`、
  `filemap_get_folio_end`、`put_super`；另使用基线已有的
  `android_vh_do_new_mount_fc`。
- `os_cpu_qi`：`fuse_request_end_ext`、`fuse_request_fetch`、
  `mmap_lock_init`、`mmap_lock_free`、`percpu_rwsem_init`、
  `rcu_boost_start`、`rcu_boost_end`、`sync_rcu_wait_start`、
  `sync_rcu_wait_end`。

实现采用 `include/trace/hooks/dash_os4_stub.h` 的 `DECLARE_HOOK`，在
`vendor_hooks.c` 中定义并导出。`mmap_lock_init/free` 的 `EXPORT_TRACEPOINT_SYMBOL_GPL`
单独放在只声明、不定义 tracepoint 的
`drivers/android/dash_os4_decl_exports.c`，以复现 stock 的 modversion CRC。
13 个原型均写入编译期 extern 原型 pin，构建后用
`scripts/verify-os4-kcfi.py` 对 `__traceiter_*` 的实际 KCFI 立即数逐项核对。

调用点参考 `dash-droidspaces` 的 OS4 hooks 系列（固定到本地 submodule 的
`6039943`）。本次完整调用点系列已随最终镜像实机启动成功，`os_cpu_qi` 整条 QoS
依赖链和 `node_cache` 均加载，启动日志无 KCFI `brk`、未知符号或 CRC/vermagic
拒载。参考仓库记录的历史 bootloop 未在本机构建中复现；如未来改动调用点后异常，
仍按 [OPEN_ISSUES.md](OPEN_ISSUES.md) 的分组方式回退。

#### stock core tracepoint / dynamic task_struct

当前集成补丁以 AOSP `android15-6.6-2026-10_r2` 为参考，回移 stock 6.6.118
有、2026-01 AOSP 没有的 51 个 hook，并回移其中 44 个的调用点（历史拆分补丁
`0007-stock-parity-hooks.patch` 已删，见 git 历史）。`dma_heap_buffer_alloc_lat_*`、`mmc_*`/`sdhci_get_cd`、
`restore_curr_resched` 在上游只有声明/导出，保持相同的“事件可用、无内核调用点”
状态。`lz4_decompress_start/end` 没有公开源码，按 stock BTF 的
`inputsize/outputsize/ret/bypass` 字段在 EROFS LZ4 解压路径实现；它记录的是
EROFS 解压，不宣称覆盖所有 LZ4 使用点。

GKI dynamic task_struct 按 AOSP/OnePlus 公开实现接入：
`CONFIG_GKI_DYNAMIC_TASK_STRUCT_SIZE` 选择
`ARCH_WANTS_DYNAMIC_TASK_STRUCT`，`arch_task_struct_size` 默认等于
`sizeof(struct task_struct)`，`android_arch_task_struct_size=` early param
可把 slab 分配扩大到 `GKI_TASK_STRUCT_VENDOR_SIZE_MAX=1024`，并导出
`vendor_data_pad`。不传参数时 `task_struct` 布局与 stock 相同（4800B）。

### 4. BakaSU 与 SUSFS

- 内建 `CONFIG_KSU=y`、`CONFIG_KSU_MULTI_MANAGER_SUPPORT=y`。
- `CONFIG_KSU_SUSFS=y`，关闭 tracepoint/manual hook，使用 inline hook。
- 集成补丁中的 `CONFIG_VENDOR_KO_COMPAT` 只放宽模块加载校验，不伪造缺失符号；
  未知符号仍会导致加载失败。
- 安全影响：模块签名/CRC/vermagic/protected-export 检查被关闭，仅适用于已解锁的
  自有设备。`MODULE_SIG_PROTECT=y` 本身保留，以便随时关闭兼容开关回到严格模式。

### 5. memfd ashmem shim

交接说明假设需要从 MiCode 6.6.89 移植，但 AOSP 6.6.118/6.6.143 树已经包含：

- `mm/memfd-ashmem-shim.c`
- `mm/memfd-ashmem-shim.h`
- `mm/memfd-ashmem-shim-internal.h`
- `mm/shmem.c` 中的两个 hook
- `mm/Kconfig`、`mm/Makefile` 和 arm64 GKI defconfig 的配置

因此没有新增重复实现，只启用 `CONFIG_MEMFD_ASHMEM_SHIM=y`。这避免双份 ioctl
和 shmem 逻辑，兼容性风险低于强行移植 6.6.89 版本。

### 6. Xiaomi F2FS 功能

公开源中没有找到与 stock 二进制逐行一致的原厂实现，因此采用行为级等价实现，
并在 sysfs 名称上保持 stock ABI 可发现性。代码在
`fs/f2fs/xiaomi.c`、`fs/f2fs/xiaomi.h`。

#### 增强 iostat

- `CONFIG_XIAOMI_ENHANCED_IOSTAT=y`，依赖现有 `CONFIG_F2FS_IOSTAT=y`。
- 复用已有 `f2fs_iostat` / `f2fs_iostat_latency` tracepoints；不重复定义事件。
- 在 `iostat.c` 的 bio 完成延迟路径追加聚合，按 read / write_sync /
  write_async / meta 分类统计 window、daily、超阈值次数。
- 新增 sysfs：`en_iostat_enable`、`iostat_config`、
  `iostat_window_period_s`、`iostat_latency_threshold_ms`、
  `iostat_window_latency`、`iostat_daily_latency`。
- 和 stock 的差异：stock 有 20 槽窗口和按 10 档粒度/设备 percpu 的布局；本实现
  按文件系统做 5 类聚合，输出值语义一致但不保证逐字节输出格式相同。没有原厂
  percpu 内存开销，统计精度和窗口语义略有差异。
- 实测开关语义（2026-10-30 修正）：`__update_iostat_latency()` 现在分别判断
  `iostat_enable` 和 `en_iostat_enable`。stock MIUI init 的
  `iostat_enable=0, en_iostat_enable=1` 组合已实测能记录
  read/write_sync/write_async/meta；stock `io_lat` 仍只在 `iostat_enable=1`
  时更新。剩余差异仍是 5 类聚合 vs stock 20 槽/per-CPU 布局。

#### F2FS fault report

- 新增 `include/trace/events/f2fs.h` 中的 `f2fs_fault_report` tracepoint，原型
  与 stock BTF 一致：`(struct super_block *sb, unsigned int err_code,
  const char *function, unsigned int line)`。
- 同步错误路径 `f2fs_handle_error()` 和 task-context 的
  `f2fs_handle_error_async()` 都会触发；原子 end_io 路径由 `in_task()` 过滤，
  避免 `fault_report.ko` 的 `stack_trace_save()`/`queue_work()` 在原子上下文
  执行。另有基线自带的 `f2fs_stop_checkpoint()` 上报：非 shutdown 时传入
  `REPORT_FAULT_STOP_CP` 和停止原因，不按 `end_io` 过滤。见测试报告 §49；
  尚未实测故障注入下的原子上下文行为。
- `fault_report.ko` 通过 `for_each_kernel_tracepoint()` 找到事件，启动日志不再
  报 `tracepoint f2fs_fault_report not found`，`/proc/fault_report` 已出现。

#### F2FS lock / priority

- 移植了 stock/上游的 `fs/f2fs/lock.c`：`f2fs_lock_context`、`f2fs_time_stat`、
  `f2fs_rwsem.sbi/name`、`f2fs_down_read_trace()`/`f2fs_up_read_trace()` 等。
- 新增 stock 原型 tracepoint：`f2fs_lock_elapsed_time`、
  `f2fs_priority_uplift`、`f2fs_priority_restore`；事件字段与 stock BTF 一致。
- sysfs：`max_lock_elapsed_time`（默认 500ms）、`adjust_lock_priority`
  （默认 0，bitmask）、`lock_duration_priority`（默认 120）、
  `critical_task_priority`（默认 120）。
- 默认不改变任务优先级；打开 `adjust_lock_priority` 后，在指定锁的临界区把
  非 RT 任务提升到 `lock_duration_priority`，解锁时恢复，并发出
  uplift/restore。`f2fs_lock_elapsed_time` 只在事件启用且超过阈值时记录。
- 2026-10-30 真机已验证 cp_rwsem 的 uplift/restore（120→110）、
  cp_rwsem/node_change 的 elapsed 事件，以及 foreground GC 的 `gc_lock`
  uplift/restore 和 elapsed 事件；tracefs 和 sysfs 已复原。
- `gc_lock` 的全部调用点（GC 线程、前台 GC ioctl、balance_fs、checkpoint、
  discard/trim、disable/enable checkpoint、resize）均已接入 trace wrapper。

#### VIP file

- `CONFIG_F2FS_VIP_FILE=y`，实现排序 inode 管理器：
  `f2fs_vip_bsearch`、`f2fs_vip_insert`、`f2fs_vip_remove`，并暴露
  `vip_file_enable`；增加只读调试计数 `vip_inode_count`。
- 选择策略：调用 stock 的 `android_vh_f2fs_is_hiprio_task` 和
  `android_vh_f2fs_is_usr_task` hook；没有模块注册时，fallback 为“有用户地址空间的 RT 或 negative-nice 任务以
  写方式打开普通文件”，manager 上限 8192 个 inode；删除/evict 时移除。
- 与 stock 的差异：fallback 是行为级策略，manager 布局在 `f2fs_sb_info`
  而非 stock 的 `f2fs_nm_info`；`vip_inode_count` 是额外调试 ABI。
- 真机已验证：high-priority 写打开使计数增加、普通写不增加、删除减少、
  关闭开关清零、重新打开后恢复选择。

#### Hybrid UFS

- `CONFIG_F2FS_FS_HYBRID_UFS=y` + `CONFIG_BLOCK_HYBRID_UFS=y`。
- 暴露 `hybrid`、`hybrid_free_ratio`、`hybrid_die_info`，提供
  `f2fs_hw_support_hybrid()` / `f2fs_hw_hybrid_get_avail()` 和
  `hybrid=%u` 挂载参数。
- 关键取舍：AOSP GKI 没有配对 ext LUN 的 block hybrid allocator。缺少该硬件契约
  时伪造地址映射可能导致写错介质。因此能力查询明确返回 false，`hybrid=1` 返回
  `-EOPNOTSUPP`，分配始终走原始单设备路径。`hybrid=0` 和 sysfs 只读接口可正常工作。
  这是安全回退，不是原厂双区域分配。

### 7. EROFS iostat

- `CONFIG_XIAOMI_EROFS_IOSTAT=y`。
- 在 `erofs_read_folio()` 和 `erofs_readahead()` 的实际读路径记录耗时、字节数、
  peak/avg、超阈值次数。
- 同时提供 `iostat_enable`、`iostat_config`、`iostat_window_period_s`、
  `iostat_latency_threshold_ms`、`iostat_window_latency`、
  `iostat_daily_latency`。
- 2026-10-30 改为每 CPU 统计（`alloc_percpu`），sysfs 汇总各 CPU；与原厂
  剩余差异是原厂有 10 个 window 槽/10 个 abnormal 槽/5 个 daily 槽和 5 档阈值，
  本实现每 CPU 只有一个 aggregate bucket，`iostat_config` 输出 `percpu=1`。
  只统计 EROFS 读路径，不虚报压缩解压线程细分。

### 8. UFS 与 lz4kd

- UFS：包内官方 MTK UFS 源保留为参考，但本次没有把 37 个文件整体替换进 AOSP
  核心。原因：stock 的 UFS 初始化被 bootloader/内核命令行 blacklist，且替换核心
  UFS 会扩大启动风险；本任务的可选优先级低于已验证的 GKI 构建。
- lz4kd：已实现普通 lz4kd 压缩算法接入（非 delta zram）。stock vendor zram
  通过 crypto API 接受本内核注册的 `lz4kd-generic`，无需替换 zram 模块；
  当前 Scene 开机配置已选中 `[lz4kd]`。注意本机“内存扩展”是 ExtM，位于
  vendor zram 模块内部，替换 zram 会破坏回写；详见
  [ZRAM_EXTM.md](ZRAM_EXTM.md)。

### 9. 安全与回退

- 所有产物可用 `STOCK_BOOT_IMG` 重新继承生成。最终 boot 由
  `scripts/repack-boot.py` 保留原厂 64MB header、OEM vbmeta 和 AVB footer，只替换
  kernel；不写入 init_boot/vendor_boot/dtbo/vbmeta。该封装方式已实机启动成功，
  细节和失败对照见 [BOOT_PACKAGING.md](BOOT_PACKAGING.md)。
- 源码树可随时由 `scripts/apply-patches.sh` 重置并重新应用，长期修改只在
  `patches/`、`configs/` 和报告文件中。
- `out/baseline-6.6.118/` 是 6.6.118 时期的对照内核和旧式 mkbootimg boot；
  该 boot 不可启动，仅作历史对照，不得误当作 stock 原厂镜像。

---

<a id="src-07"></a>
## 7. 实机 vs stock 特性核对

> 来源：[`docs/kernel/STOCK_PARITY_AUDIT.md`](STOCK_PARITY_AUDIT.md) · 10216 字节 · SHA256 `ac49cd8995bf8a3ddb181e0588638bc9d791208a851e4c7bf79a21328ee30c95`
> 类别：当前交付 · 状态：当前交付（优先相信）

> 本文表格是 6.6.118 #29 的历史快照，不是当前状态；当前版本见
> [STATUS.md](../STATUS.md)。6.6.143 下 stock 的 1860 个 traceiter 全部保留，
> 另有 46 个上游新增，LZ4 事件已恢复；详见
> [TEST_REPORT.md](TEST_REPORT.md) §15。

对象：当前设备运行的自编内核 `6.6.118-4k #29`，对比设备 stock
`6.6.118-android15-8-gb9cc6ec16bc8-abogki536571621-4k`。
结论只区分“已核对一致”“已实现但有行为差异”“未实现/阻塞”，不把
“模块能加载”当成“功能完全等价”。

### 1. 总览

| 项 | stock | 当前 #29 | 结论 |
|---|---|---|---|
| config | 2259 项 | 2266 项，0 个值冲突 | 仅 7 个缺失项，见 §2 |
| 已加载模块 | 585 | 585 | 唯一差异 `kernelsu` LKM → 内建 KSU + `mkp` |
| stock 模块符号 | 638 模块 | `hard_missing=0 weak_missing=0` | 可加载性一致 |
| core tracepoint | 1860 | 1860 | `__traceiter_*` missing=0/extra=0 |
| KCFI | — | 13/13 静态哈希 | OS4 hooks 全部匹配 |
| 启动 | stock | #29 已启动 | 无 KCFI/未知符号/panic |

### 1.1 安全补丁差异

本机 stock 的安全补丁是 `2026-10-01`（`ro.build.version.security_patch`）。
2026-10-30 已把基线升级到 `android15-6.6-2026-10_r2`（6.6.143）；旧版本文中
“当前基线 6.6.118、缺少 2026-02..10 LTS”是历史状态，已不再成立。
KMI 字符串仍是 `android15-8`；当前版本和验证状态见 [STATUS.md](../STATUS.md)，
版本升级复核清单见 [UPSTREAM_NOTES_REVIEW.md](UPSTREAM_NOTES_REVIEW.md) §6。

### 2. config 差异

stock 有、当前没有的 7 项：

| 配置 | 性质 | 影响 |
|---|---|---|
| `CONFIG_SCSI_DISCARD` | 功能 | 通用 `sd` discard 仍可用；stock fastdiscard 未实现 |
| `CONFIG_SCSI_FASTDISCARD` | 功能 | 多 descriptor UNMAP 未实现 |
| `CONFIG_MODULE_SCMVERSION` | 元数据 | `/sys/module/*/scmversion` 缺失 |
| `CONFIG_LOCALVERSION_AUTO` | 构建元数据 | 为可复现构建主动关闭 |

2026-10-30 实际尝试同时打开 `LOCALVERSION_AUTO`/`MODULE_SCMVERSION`：
`make kernelrelease` 变为 `6.6.118-gf9c84f40b6ba-dirty`，会丢掉现有的
`-4k` 后缀并改变所有自编模块的 vermagic；因此回退，保留可复现构建。
| `CONFIG_CC_CAN_LINK` | 构建探测 | 主机工具链检测，非运行时 |
| `CONFIG_CC_CAN_LINK_STATIC` | 构建探测 | 同上 |
| `CONFIG_UAPI_HEADER_TEST` | 构建测试 | 不参与运行时 |

除此之外两边没有 `y/m` 值冲突；zram、EROFS、F2FS、LZ4、GKI hacks 等一致。
stock `zram` 默认算法是 `lz4`；但 stock zcomp 走 crypto API，本内核注册
`lz4kd-generic` 后可直接选中 `[lz4kd]`，不需要替换 zram。注意 stock 的
“内存扩展”是 ExtM（vendor_boot 里的 ExtM 版 zram.ko + xswapd），替换
zram 模块会破坏回写；见 [ZRAM_EXTM.md](ZRAM_EXTM.md)。

### 3. 已核对一致 / 已补齐

- **core tracepoint**：1860/1860；51 个 stock-only hook、2 个 LZ4 事件已补，
  44 个 hook 有调用点，7 个与 AOSP 上游一样仅声明/导出。
- **GKI dynamic task_struct**：`arch_task_struct_size`、`vendor_data_pad`、
  1024B vendor 上限、early param 均已具备；未传参时 task_struct 4800B/217 成员
  与 stock BTF 一致。
- **BakaSU + SUSFS**：内建 KSU、SUSFS v2.4.0（10 项 enabled_features，含
  priority-uid filter）；stock `kernelsu` LKM 不再加载。
- **厂商模块兼容**：638 个 stock 模块静态无硬缺失；`node_cache`、`os_cpu_qi`
  及 QoS 依赖链、`io_monitor`、`fault_report`、`ufs_mediatek_mod_ise` 均加载。
- **F2FS lock/priority**：`f2fs_lock_elapsed_time`、
  `f2fs_priority_uplift/restore`、4 个 lock sysfs、全部 `gc_lock` 调用点。
- **F2FS fault report**：`f2fs_fault_report` tracepoint、`/proc/fault_report`；
  2026-10-30 增加 `f2fs_handle_error_async()` 的 task-context 上报（`in_task()`
  保护），避免原子 end_io 路径调用可能睡眠的 fault_report 回调。
- **`/proc/iostat_enhance`**：复核为误记；实际是
  `/proc/io_monitor/iostat/iostat_enabled`，当前存在。
- **7 个 export-only hook**：`dma_heap_buffer_alloc_lat_*`、`mmc_*`/
  `sdhci_get_cd`、`restore_curr_resched` 已在 0008/0009 补上调用点；其中
  `restore_curr_resched` 按 OnePlus 公开的 lazy-resched 实现接入
  `do_notify_resume()`/`exit_to_user_mode_prepare()`。
- **UFS monitor 路径**：stock 内核和模块字符串都只有 `monitor`，当前
  `/sys/devices/.../monitor/monitor_enable` 与模块一致；`/ufs_monitor` 只出现在
  `vendor_file_contexts`，未找到内核节点或写入者，不再列为已确认缺失。

### 4. 已实现但与原厂行为有差异

#### F2FS 增强 iostat

- sysfs 开关/窗口/日统计/阈值存在，单开关语义已修复。
- 当前是 5 类聚合（read/write_sync/write_async/meta），不是 stock 的
  20 槽窗口 + 每 10 档粒度 + per-CPU 布局；`iostat_window_latency` 的输出格式
  不保证逐字节等于 stock。

#### F2FS VIP

- `vip_file_enable`、排序 manager、`f2fs_vip_bsearch/insert/remove` 存在。
- 当前选择策略是 hook + 保守 fallback（有用户地址空间的 RT/negative-nice
  写打开），上限 8192；stock 的原厂选择策略和 `f2fs_nm_info` 布局未复刻。
- 关闭开关时 manager 为空，开销为零。

#### F2FS fault report

- 同步 `f2fs_handle_error()` 和 task context 的
  `f2fs_handle_error_async()` 都会触发；原子 end_io 路径由 `in_task()` 过滤，
  避免 fault_report.ko 回调在原子上下文做 `stack_trace_save()`/`queue_work()`。
- 与 stock 的差异：`f2fs_stop_checkpoint()` 等路径没有额外上报，stock 是否
  覆盖这些路径未确认。

#### EROFS iostat

- 已改 per-CPU，sysfs 汇总；`iostat_config` 输出 `percpu=1`。
- stock 是每 CPU 10 个 window 槽 + 10 个 abnormal 槽 + 5 个 daily 槽 +
  5 档阈值；当前每 CPU 只有 1 个 aggregate bucket，统计粒度和输出格式不同。

#### LZ4 tracepoint

- `lz4_decompress_start/end` 的字段/ABI 按 stock BTF 实现，但调用点只在
  EROFS 解压路径；stock 是否覆盖其它 LZ4 解压路径未确认，不能宣称全部覆盖。

### 5. 未实现 / 阻塞

#### F2FS hybrid UFS（最大功能缺口）

- `hybrid`、`hybrid_free_ratio`、`hybrid_die_info` sysfs 存在，
  `f2fs_hw_support_hybrid()` 固定 false，`hybrid=1` 返回 `-EOPNOTSUPP`。
- 已从 stock BTF 恢复 `f2fs_hybrid_info` 192B 和 `f2fs_die_info` 72B 布局，
  但缺 ext LUN 映射、die 分区发现和 GC 分配策略；不能安全伪造地址映射。
- 详见 [UFS_HYBRID_EVIDENCE.md](UFS_HYBRID_EVIDENCE.md)。

#### SCSI fastdiscard

- stock config 有 `CONFIG_SCSI_DISCARD`/`CONFIG_SCSI_FASTDISCARD`，当前缺。
- stock 的 `xiaomi_fastdiscard_info` 是 SCSI disk 层的多 descriptor UNMAP；
  当前 `sd.c` 只有单 descriptor `sd_setup_unmap_cmnd()`，
  `max_discard_segments=1`（实测），无法批量 UNMAP。
- 通用 discard 仍可用（`discard_max_bytes`/`discard_granularity` 正常），
  但 fastdiscard 的吞吐优化未实现；`persist.sys.stability.fastdiscard` 为空。

#### UFS 官方 core

- MTK 官方 37 文件源已取到并被核对，且做了真实编译探针：
  `ufs-mediatek.c` 可在 AOSP 6.6.118 头文件下编译，但 modpost 缺
  `ufs_mtk_init_sysfs`、`ufs_mb_init` 等 sibling/vendor 符号；它是
  device_modules 模块形态，依赖 `DEVICE_MODULES_PATH`、MTK block/clk/power
  头文件，不能直接替换 AOSP core。
- stock 的 `ufs_mediatek_mod_ise.ko` 在当前 AOSP core 上可加载，因此没有把
  “整体替换 core”作为当前交付。
- 仍需在独立变体上做 UFS 初始化、monitor、电源/时钟路径 A/B。

#### 7 个 export-only hook

已在 0008/0009 补上调用点：MMC attach/reset/cd、sdhci get_cd、dma-heap
alloc latency、lazy resched restore；`restore_curr_resched` 按 OnePlus 公开
lazy-resched 路径接入。剩余差异是这些调用点是否与 stock 私有 MTK 调用点
完全同序，当前 638 模块没有引用它们。

### 6. 有意保留的差异

- `CONFIG_VENDOR_KO_COMPAT=y` 跳过模块签名/vermagic/CRC/namespace/GKI
  protected-export 校验。这是为了加载 stock 厂商模块，不是 stock 行为；
  安全性低于原厂。
- 关闭 `LOCALVERSION_AUTO`/`MODULE_SCMVERSION` 是为了可复现构建；
  只影响版本元数据。
- `SUSFS`、内建 KSU、`vip_inode_count` 等是额外能力/调试 ABI，不是 stock
  原厂特性。

### 7. 仍未验证

- 长时压力、suspend/resume、异常进程退出下的 KCFI/模块稳定性。
- fsck、power-loss、F2FS/EROFS 故障注入。
- hybrid、fastdiscard、UFS core 变体的硬件 A/B。
- 性能/功耗 A/B（zram、node_cache、QoS、启动时延）。

### 8. 核对命令

```bash
# config 差异
python3 - <<'PY'
from pathlib import Path
def parse(p):
    d={}
    for l in Path(p).read_text().splitlines():
        if l.startswith('CONFIG_') and '=' in l:
            k,v=l.split('=',1); d[k]=v
    return d
s=parse('dash/configs/stock.config'); c=parse('dash/out/dash/.config')
for k in sorted(s):
    if k not in c and s[k] in ('y','m'): print('missing',k,s[k])
PY

# tracepoint 差集（stock kallsyms 非模块行）
python3 - <<'PY'
import re
from pathlib import Path
def names(p, core=False):
    s=set()
    for line in Path(p).read_text(errors='replace').splitlines():
        if core and re.search(r'\[[^\]]+\]\s*$', line): continue
        m=re.search(r'\b(__traceiter_[A-Za-z0-9_]+)', line)
        if m: s.add(m.group(1))
    return s
s=names('dash/out/device-audit/stock.kallsyms', True)
c=names('dash/out/dash/System.map')
print(len(s), len(c), sorted(s-c))
PY
```

### 9. 结论

当前实机与 stock 的主要剩余差异集中在 **F2FS hybrid / fastdiscard / EROFS
多桶粒度 / UFS core 变体**，而不是启动、模块加载、tracepoint 或基本
F2FS/EROFS 功能。`node_cache`、`os_cpu_qi`、`fault_report`、`io_monitor`
等 stock 模块链已实测工作；不能把 hybrid、fastdiscard 的“开关存在”误报为
“功能等价”。

---

<a id="src-08"></a>
## 8. 参考仓库工作笔记核对

> 来源：[`docs/kernel/UPSTREAM_NOTES_REVIEW.md`](UPSTREAM_NOTES_REVIEW.md) · 21445 字节 · SHA256 `5490c60de070d859c885eaba75c62a6bc03b189f9cb8f5b385bd606c7d583503`
> 类别：当前交付 · 状态：当前交付（优先相信）

范围：先读导航中每个带工作笔记/AGENTS 的仓库，再补读一批小米 MTK/OS3/OS4
内核构建仓库的 README、build guide、context/perf 笔记。目的不是照搬，而是找
**我们文档/实现中需要纠正或可优化**的点。

### 1. 已读的仓库内笔记

| 仓库/文档 | 类型 | 与本项目的关系 | 结论 |
|---|---|---|---|
| [BakaSU/manager/AGENTS.md](../../BakaSU/manager/AGENTS.md) | Agent 规范 | Manager UI/Koin/Compose | 只约束 Manager App；本仓库不构建 Manager，无可直接改动。记录：UI 改动需 `spotlessCheck`/`assembleRelease`，字符串必须资源化 |
| [dash-droidspaces/README.md](../../third_party/dash-droidspaces/README.md) | 同机型内核笔记 | dash 6.6.118 + DroidSpaces/SukiSU | 高价值；确认 KMI `android15-8`、`LTO_NONE`、CFI、boot v4；但它的 stock 版本是另一 OS4 build，不能覆盖我们的设备事实 |
| [dash-droidspaces/patches/README.md](../../third_party/dash-droidspaces/patches/README.md) | OS4 hooks/构建笔记 | 13 hooks、KCFI、CRC | 与我们的实现一致：原型不能改、declaration-only TU 修 CRC、分组 call site；本机全量 call site 启动成功，未复现其 bootloop |
| [dash-droidspaces/docs/gz-erased-changeset.md](../../third_party/dash-droidspaces/docs/gz-erased-changeset.md) | gz/pKVM/vendor_boot | 同机型但不同安全状态 | 仅在其 gz 擦除 + nvhe + vendor_boot 修补场景适用；本机未擦 gz、未改 vendor_boot，不能照搬 |
| [dash-droidspaces/docs/vendor-boot-v15-changeset.md](../../third_party/dash-droidspaces/docs/vendor-boot-v15-changeset.md) | vendor_boot 字节级 | 同上 | Mali/log_store DTB/ko 修补是 gz 擦除专属；本机不动 vendor_boot |
| [hyperos-lz4kd/README.md](../../third_party/hyperos-lz4kd/README.md) + 实战指南 | 通用 GKI/LZ4KD | LZ4KD、AVB、CFI | 核心认知正确：用 stock config、LZ4KD built-in、CFI 会拦孤立 .ko；本机 stock zram 实际算法是 lz4，lz4kd 不是 stock 特性，继续不引入 |
| [susfs4ksu/README.md](../../third_party/susfs4ksu/README.md) | SUSFS 集成 | SUSFS/KSU | 提醒删除 `abi_gki_protected_exports_*` 以免 WiFi 模块被拦；本机用 `CONFIG_VENDOR_KO_COMPAT` 绕过 protected-export 检查，无需删除。版本串/`-dirty` 建议不适用于我们的 Make 构建 |
| [cc-dash-build/abi/README.md](../../third_party/cc-dash-build/abi/README.md)、gki/kleaf READMEs | ABI/Kleaf 工具 | 构建/ABI | 通用工具文档；本仓库用 Make + clang r510928，不切 Kleaf。无直接改动 |
| [cc-dash-mtk-modules/mtkcam/README.md](../../third_party/cc-dash-mtk-modules/mtkcam/README.md) | MTK camera 模块 | out-of-tree Kleaf | 只说明相机模块构建；不属于 GKI core，无直接改动 |
| `cc-dash-device-modules`、`cc-dash-bazel-rules`、`sukisu-patch` | 无工作笔记 | — | 仓库内没有 README/AGENTS/工作笔记；只作为源码/构建规则参考，不纳入“笔记核对” |

### 2. 补读的小米 MTK/OS3/OS4 仓库

优先热度 + 小米 + 可能 MTK + OS3/OS4；没有工作笔记的仓库只做交叉验证，不照搬。

#### 2.1 [Re-s/Mi15-Droidspaces-Kernel](https://github.com/Re-s/Mi15-Droidspaces-Kernel)

- 设备：Xiaomi 15（SM8750，非 MTK），但 stock 与我们**完全相同**：
  `6.6.118-android15-8-gb9cc6ec16bc8-abogki536571621-4k`。
- 关键实证：KMI 字符串是 **`android15-8`**（不是 `android15-6.6`）；GKI 分支是
  `android15-6.6`；4K；clang r510928；`android15-6.6-2026-01_r1` == 6.6.118。
- OS4/Android 17 不改变 KMI，只是 vendor 安全补丁更新；其 Mi15 dump 显示
  `security_patch=2026-08-01`，本机 dash 实测是 `2026-10-01`（更晚，以本机为准）。
- 结论：**需要纠正我们文档中的 KMI 表述**，已把“KMI `android15-6.6`”改为
  “GKI 分支 `android15-6.6`，KMI 字符串 `android15-8`”。
- 另发现：我们的源 tag 是 2026-01，本机 stock 安全补丁是 2026-10-01；这是
  一个**未补的安全/LTS 差距**（见 §4）。

#### 2.2 [omajili-manbu/Xiaomi_Rodin_Kernel_Enhance](https://github.com/omajili-manbu/Xiaomi_Rodin_Kernel_Enhance)

- 设备：Redmi Turbo 4 / POCO X7 Pro（rodin，MT6899，HyperOS 3/Android 16）。
- 有价值笔记：`BUILD-GUIDE.md`、README。
- 可借鉴：
  - `.config` 必须从 `gki_defconfig` 生成（其 BSP 树经验）；我们用 stock.config
    + olddefconfig，已实测，不能直接套用，但其“不要混 defconfig”原则一致。
  - `Image.lz4` 必须是 **legacy LZ4**：magic `0221 4c18`，不是标准帧
    `0422 4d18`；我们已把该检查加入 `make-boot.sh`。
  - 性能选项：ThinLTO、AutoFDO、BBRv3、ZSTD 1.5.7、Cortex-A725 编译优化。
    ThinLTO 已应用并实机启动；AutoFDO 因缺少 profile 未启用；BBRv3/ZSTD
    等仍未应用；见 §4。
  - 防格机 Baseband-guard LSM、vendor 模块兼容修复；我们已有 vendor-ko 兼容，
    BBG 不是 stock 特性，未引入。
- 其 `dash-w-oss` 分支没有可用的额外笔记（README 是 AOSP 通用补丁指南）。

#### 2.3 [ZxAlif-ID/Flavenz-Kernel-Peridot](https://github.com/ZxAlif-ID/Flavenz-Kernel-Peridot)

- 设备：POCO F6 / Redmi Turbo 3（peridot，SM8635，HyperOS 3/Android 16）。
- 有价值笔记：`docs/kernel-context.en.md`、`docs/perf_analysis.md`、README。
- 可借鉴：
  - **构建时间戳漂移**会被 Duck Detector 类完整性检查识别；建议把
    `KBUILD_BUILD_TIMESTAMP` 同步到 ROM `ro.build.date`。我们当前 `#1 SMP ...
    Oct 30 2026`，设备 ROM 是 `Oct 20 2026`，存在 10 天漂移。**未应用**：
    会改变 `/proc/version` 和构建元数据，需决定是否追求 stealth/stock 外观。
  - AnyKernel3 在 OrangeFox 下用 `block=boot` + `is_slot_device=auto`，并用
    `/proc/bootconfig` 兜底 slot；我们不用 AK3，走完整 boot 分区继承 + dd，
    不受影响。
  - DroidSpaces 需要 SYSVIPC/PID_NS/IPC_NS/kABI 6/7/8 等；我们 stock 配置没有
    SYSVIPC/namespace 容器集，所以当前内核**不是 DroidSpaces 内核**。若目标是
    容器，需要单独变体和 kABI 补丁，不应混入 stock parity 构建。
  - 某些 config（CGROUP_DEVICE/PIDS、BRIDGE_NETFILTER、NF_TABLES）在 peridot
    上被报告 bootloop；我们的 stock dash 配置包含这些，未改动；不要照搬到 dash。
- Perf 笔记的调参（X4 cap、uclamp、BCL、GPU cap、zstd）是 ROM/thermal 层问题，
  不是 GKI 内核缺失；不纳入 stock parity。

#### 2.4 [2824799/droidspaces-xiaomi-17-kernel](https://github.com/2824799/droidspaces-xiaomi-17-kernel)

- 设备：Xiaomi 17（pudding，SM8850，**Android 17 / HyperOS 4**），非 MTK，但 OS4
  和 GKI 方法论可直接对照。
- 关键结论：
  - stock 是 `6.12.69-android16-6-...-4k`；KMI 字符串 `android16-6`，再次证明
    Android 平台版本 ≠ KMI。
  - 其 stock 属性包含 `CONFIG_GKI_TASK_STRUCT_VENDOR_SIZE_MAX=1024` 和
    `android_arch_task_struct_size=1024`；我们的 dynamic task_struct 实现与该方向
    一致，但我们的 stock 没传 early param，默认 4800B，不能假设 1024 扩展已启用。
  - 审计 569 个 stock 模块（466 vendor + 103 system_dlkm）和 28,290 个 import，
    发现 `rust_binder.ko` 这个 system_dlkm consumer 容易被漏审；我们目前的 638
    模块静态检查覆盖了 handoff 的模块集合，但没有 rust_binder 这类 Rust/C++ 绑定
    的运行时 ABI 验证，属于验证缺口。
  - 修改 kernel 后 boot 镜像没有有效 Xiaomi AVB 签名，只能 `fastboot boot`/研究，
    不能当通用刷机包；与我们的 hidden-unlock 约束一致。
  - DroidSpaces 需要 SYSVIPC/PID/IPC namespace 和 kABI SYSVIPC 布局；我们 stock
    配置没有这些，不是 DroidSpaces 内核。
- 可借鉴：模块 consumer 审计要覆盖 `system_dlkm`，不要只审 vendor；KMI/CRC
  静态通过不等于启动/suspend/IMS 正常。

#### 2.5 其他

- [XagaForge/android_kernel_xiaomi_mt6895](https://github.com/XagaForge/android_kernel_xiaomi_mt6895)
  与 [JuanArton/xiaomi_peridot_kernel](https://github.com/JuanArton/xiaomi_peridot_kernel)
  的 README 基本是 AOSP 通用补丁提交指南，没有设备工作笔记，无直接改动。
- [degas-developers/android_device_xiaomi_degas-kernel](https://github.com/degas-developers/android_device_xiaomi_degas-kernel)
  是 MT6897（Xiaomi 14T）**预编译 stock GKI**，没有构建；其 DTB 增加 GPU/CPU
  thermal backstop 是为 LineageOS 无 mi_thermald 场景，HyperOS stock 不需要。
  它也确认 MTK `mediatek_v2` DRM/mi_disp/panel 没有公开源码，和我们的 UFS/hybrid
  结论同类。
- `xiaomi-mediatek-devs/android_kernel_xiaomi_mt6877` 没有 README/工作笔记，
  仅作为 lineage-21 参考，无直接改动。

### 3. 已应用的纠正/优化

1. **KMI 表述纠正**：文档从“KMI `android15-6.6`”改为“GKI 分支 `android15-6.6`，
   KMI 字符串 `android15-8`”。依据：我们的 stock `uname -r` 与 Mi15 研究一致。
2. **LZ4 legacy 检查**：`make-boot.sh` 在打包前检查 `Image.lz4` magic 必须是
   `0221 4c18`；当前产物通过。这是 Rodin 构建笔记中很有价值的一条。
3. **UFS monitor 路径纠正**：stock 内核/模块字符串只有 `monitor`，当前
   `/monitor/monitor_enable` 与模块一致；`/ufs_monitor` 只在 vendor_file_contexts，
   不再列为已确认缺口。
4. **7 个 export-only hook** 已补调用点（0008/0009），不再悬空。
5. **F2FS fault report** 增加 task-context 异步上报；同步路径保留。

### 4. 建议但未应用的优化（含风险）

| 优化 | 收益 | 不应用的原因 |
|---|---|---|
| 升级到 6.6.143（2026-10_r2 tag） | 补 2026-02..10 LTS/安全修复 | **已应用并启动**；KMI 仍 android15-8；仍需用新基线复跑完整 stock parity |
| ThinLTO / AutoFDO | 3-5% 级内核路径优化 | ThinLTO **已开启并实机启动**（`-flto=thin`，pid.o 为 bitcode）；AutoFDO 未启用，缺 profile；仍缺 A/B |
| BBRv3 / ZSTD 1.5.7 / zstd zram 默认 | 网络/压缩吞吐 | 不是 stock 默认（stock zram 运行 lz4）；会改变行为，需 A/B |
| `KBUILD_BUILD_TIMESTAMP` 同步 ROM | 降低完整性检测/时间漂移异常 | 改变 `/proc/version` 和可复现构建；是否追求 stealth 需设备所有者决定 |
| dash-droidspaces `pid_max` clamp 32768 | 规避 0x8000 掩码类 bug | **已应用并实机验证**：pid_max=32768，写 40000/100000 均失败；不是 stock 行为 |
| DroidSpaces SYSVIPC kABI 6/7/8 + namespace 配置 | 容器支持 | 不是 stock 配置；会改变 kABI/启动行为，应做独立变体 |
| Baseband-guard LSM | 防格机 | 额外 LSM，非 stock；需要白名单和设备验证 |
| SUSFS README 删除 protected exports | 避免 WiFi 模块被拦 | 我们已用 `CONFIG_VENDOR_KO_COMPAT` 绕过；删除会降低/改变 ABI 保护，不必要 |

### 5. 已验证无需改动

- stock 基线 `android15-6.6-2026-01_r1` == 6.6.118；当前自编已同步到
  `2026-10_r2`（6.6.143），clang r614150、4K、ThinLTO、CFI、boot v4 已在
  实机验证。
- stock zram 默认算法是 `lz4`；lz4kd 通过 crypto API 可被 stock zram 选中，
  不需要替换 zram 模块；ExtM 内存扩展保留，见
  [ZRAM_EXTM.md](ZRAM_EXTM.md)。
- `SUSFS`/内建 KSU 的集成方式与 BakaSU/上游说明一致；SUSFS 版本 **v2.4.0**（pin `f98f082`；§1 快照曾误记 2.3.0，见 [STATUS.md](../STATUS.md)）。
- 我们的 boot 封装是完整 64MB 继承 + OEM vbmeta/footer，不使用 AK3；Flavenz 的
  slot/bootconfig 修补不适用。

### 6. 下一步优先级

1. **安全/LTS**：基线已升到 2026-10_r2（6.6.143）；仍需按新基线复核
   `ro.build.version.security_patch` 与 token 差异，并重跑完整 stock parity。
2. **性能 A/B**：ThinLTO 已实测可启动，但尚无收益/功耗数据；AutoFDO 需先采集
   profile；BBRv3/ZSTD 仍待 A/B。
3. **DroidSpaces**：若确实需要容器，单独变体加 SYSVIPC kABI 6/7/8 + namespace
   配置，不混入 stock parity。
4. **hybrid/fastdiscard/UFS core**：继续按 [OPEN_ISSUES.md](OPEN_ISSUES.md) §2 表格（E1–E3 行）
   的证据路线推进。

### 7. 全部来源仓库总清单（截至 2026-11-28；覆盖上文各节及本仓库所有调查）

> §1–§6 是 2026-10-30 快照，仅覆盖当时读过笔记的仓库。本节补充此后以及本轮
> （2026-11-28 小米特性调查 + 最后一轮全关键词搜索）读到/参考/取用过的**全部**外部
> 来源。用途分类：**子模块**=已纳入 `third_party/`（pin 见 `dash/versions.env`、表见
> [NAVIGATION.md](../project/NAVIGATION.md)）；**API 取用**=按需 API 取单文件，
> 未入库；**阅读参考**=读过源码/笔记用于判断或交叉验证。§7.5 为 2026-11-28
> 最后一轮搜索新增。

#### 7.1 已纳入子模块的仓库（本地完整副本）

- `Baka-SU/BakaSU`（`BakaSU/`）— KSU 内核源码
- `SukiSU-Ultra/SukiSU_patch`（`third_party/sukisu-patch`）— lz4k/lz4kd 参考
- `simonpunk/susfs4ksu`（GitLab，`third_party/susfs4ksu`）— SUSFS（v2.4.0）
- `lakitu12/kernel_dash_droidspaces`（`third_party/dash-droidspaces`）— dash OS4 hooks/boot 笔记
- `2108282/hyperos-lz4kd`（`third_party/hyperos-lz4kd`）— LZ4KD/AVB/CFI 参考
- `Content-Creation-Club/android_kernel_xiaomi_dash`（主内核，LineageOS 6.6.144 方向）、`Content-Creation-Club/android_kernel_xiaomi_dash_build`、`Content-Creation-Club/android_kernel_xiaomi_dash_device_modules`（DTS/触摸/热管理/millet/mi_memory/UFS 重实现）、`Content-Creation-Club/android_kernel_xiaomi_dash_bazel_mgk_rules`、`Content-Creation-Club/android_kernel_xiaomi_dash_mtk_modules`（4 个 `third_party/cc-dash-*` + 主内核）— 构建脚本/设备模块/MTK 模块；注意 2026-11-21 起私有化 404
- `HyNetworks/tcp-brutal`（`third_party/tcp-brutal`）— TCP Brutal
- `maxsteeel/nomount`（`third_party/nomount`）— NoMount
- `klarnet2009/dada-closed-modules`（`third_party/xiaomi-dada-closed-modules`）— Xiaomi 15/SM8750 闭源模块逆向重建（146 模块，等价性核验方法）
- `donothavename/opt_gki_kernel_android13-5.15`（`third_party/xiaomi-opt_gki_kernel_android13-5.15`）— OS4 内存/调度 `sew_*` 移植
- `NikoRurQwQRuaaMeow/chirunoneko_gki_android13-5.15_kernel_module_opensource`（`third_party/xiaomi-chirunoneko-gki-5.15-modules`）— 小米特性 Kconfig 清单（源码被挖空）
- `Project-Hikari-Liella/MTK_kernel_device_modules-50da8b3c19a331c676dcaa1334fa3b49e4b1a531`（`third_party/mtk-device-modules-hikari`）— **dash 实际厂商 zram/内存后端源码（XRING zgroup/mctrl/xswapd/smart_cache）+ `kernel/configs/dash.config`**
- `hushangda/android_kernel_xiaomi_sm8350_venus`（`third_party/xiaomi-venus-memcg`）— 小米 memcg 策略 + 官方 `xiaomi-memcg.rst` 协议文档

#### 7.2 按需 API 取用（未入库，pin 见 `dash/versions.env` 末段）

- `android-kernels/xiaomi-bixi-v-oss`（MiCode 6.6.56 开源镜像，~30 GB）— **MFZ / `mi_wmark` 权威来源**，取 `drivers/block/zram/zram_drv.c`、`drivers/staging/mi-perf/mi_wmark/`
- `OneFeiFan/gki-kernel-5.10-xiaomi-pad6max`（~200 MB）— `patches/xiaomi/0047-zram-xiaomi-extm.patch`、`0048-zram-xiaomi-memory-freeze.patch` + `docs/features.md`、`docs/notes/extm-research.md`
- `xiaomi-dash-dev/redmi_dash_dump` — 本机 stock `ikconfig`（用于确认 `MI_MEMORY_FREEZE=n` + XRING 配置）

#### 7.3 阅读/交叉验证参考（读过 README/笔记/源码/配置用于判断）

- 特性调查来源（[FEATURES_SURVEY.md](FEATURES_SURVEY.md)）：`WildKernels/GKI_KernelSU_SUSFS`、`WildKernels/OnePlus_KernelSU_SUSFS`、`WildPlusKernel/kernel_patches`、`ahmed-alnassif/GKID-Kernels`、`NEESCHAL-3/EVONIX-Kernel`、`zen-kernel/zen-kernel`
- 上游笔记核对（§2，2026-10-30）：`Re-s/Mi15-Droidspaces-Kernel`、`omajili-manbu/Xiaomi_Rodin_Kernel_Enhance`、`ZxAlif-ID/Flavenz-Kernel-Peridot`、`2824799/droidspaces-xiaomi-17-kernel`、`XagaForge/android_kernel_xiaomi_mt6895`、`JuanArton/xiaomi_peridot_kernel`、`degas-developers/android_device_xiaomi_degas-kernel`、`xiaomi-mediatek-devs/android_kernel_xiaomi_mt6877`
- 缺口调研（[GAP_RESEARCH.md](../project/GAP_RESEARCH.md)）：`MiCode/Xiaomi_Kernel_OpenSource`（`mist-w-oss`/`dada-v-oss`/`dash-w-oss`）、`MiCode/MTK_kernel_device_modules`（`dash-w-oss` UFS 37 文件）、`MiCode/MTK_kernel_modules`、`android-kernels/xiaomi-dash-w-oss`、`Content-Creation-Club/android_kernel_xiaomi_dash`、`donyanchen/android_kernel_xiaomi_sm8850`、`hgn284/xiaomi_17pro_max_sm8850`、`Apr-YT/gg-rwproc33-driver`、`wfqefwqf/share-poc-XRing-O1`、`YuKongA/ghostlock-app`、`oss-dash/poco_dash_dump`、`xiaomi-mt6991/poco_dash_dump`、`HexaUnion/redmi_dash_dump`
- 运行/生态：[Asterisk4Magisk/AsteriskMETA](MIHOMO_ANDROID.md)（mihomo 客户端）；`tiann/KernelSU`、`5ec1cff/KernelSU`、`Dominium-Apum/kernel_xiaomi_chime`（DEV_NOTES 内附带的第三方 README 署名，非我们主动研究）
- 自建：[NuoFang6/dash-kernel](https://github.com/NuoFang6/dash-kernel)（本仓库 CI/Release）

#### 7.4 已确认无价值 / 仅一次性查证

- `piano-LAB/android_kernel_xiaomi_sm8750-modules`、`lrqtech/android_kernel_xiaomi_warsaw_lineage24`：本轮搜索命中但无所需特性源码（仅 extmem 无关文件），未采用。
- `NikoRurQwQRuaaMeow` 名下其余 30+ 仓库（ROM 移植/SM8250 老内核/Action）与本机 MT6991/6.6 无关，未展开。

#### 7.5 2026-11-28 最后一轮全关键词搜索新增来源

> 7 轮关键词族搜索（`gh search code`/`repos`/`commits`/`issues`，详见
> [FEATURES_SURVEY.md §2026-11-28 最后一轮](FEATURES_SURVEY.md)）。结论：**XRING
> 源码面无遗漏，无需新增子模块**；新增以下**只读/取码**来源。

**取码（唯一公开的 XRING 补全源码）**

- `Pzqqt/android_kernel_xiaomi_marble`（Melt Kernel，Redmi Note 12 Turbo / MT6878）—
  **唯一同时带 XRING `lib/lz4p/`（12 文件，含 `lz4p_encode.S`/`lz4p_decode.S`）与
  `drivers/staging/kshrink_slabd/` 完整源码的公开树**；`lib/lz4p/lz4p.h` 头注明
  `X-Ring technologies Inc.`。按需 `gh api` 取单文件，不整仓克隆（2.4 GB）。
- `ShriHari33/mt6991-ufs-gear-lane`（MT6991 UFS gear/lane 实机工程，4.7 MB）—
  `power_mode` debugfs + W-LUN 唤醒修复（Linux 5.14 起 W-LUN 独立 resume）+ G5 时钟分析；
  `current_vs_proposed/proposed/000{1,2,3}*.patch` 附源码副本与 PDF。

**交叉验证（证明 XRING 是小米专有）**

- `OnePlusOSS/android_kernel_oneplus_mt6991`（`oneplus/mt6991_b_16.0.0_oneplus_ace5_ultra`，
  6.6.118，2.3 GB）与 `oppo-source/android_kernel_oppo_mt6991`（6.6.30，2.2 GB）—
  `drivers/block/zram` 均为纯 AOSP（无 XRING/lz4p）。
- MiCode `Xiaomi_Kernel_OpenSource` 的 `yili-w-oss`（6.12.38）/`piano-w-oss`（6.6.57）—
  zram 均为上游形态，无 XRING。旁证：MiCode issue **#41194**（2026-11-21）仍在请求
  公开 `turner-w-oss`（K Pad，MT6991/OS4），**尚未发布**。
- 字节核验：`third_party/mtk-device-modules-hikari/drivers/ufs/ufs-mediatek.c` 与
  MiCode `MTK_kernel_device_modules` `dash-w-oss` 分支 **`diff -q` 完全一致** →
  我们的 XRING/UFS 源码是官方 stock，非逆向重实现。

**读思路（非 dash 适用）**

- `DreamLin114514/KylinKernel_android_GKI5.15_kernel_common_Public`（Xiaomi 13 / 5.15.223）—
  **唯一给出 `lz4asm` 完整实现的地方**：`drivers/module/xiaomi/lz4asm/lz4.c`（547 行）
  + `lib/lz4/lz4armv8/{lz4armv8.S,lz4accel.c,lz4accel.h}`。该模块是 **EROFS LZ4 解压的
  NEON 加速**（挂 `android_vh_lz4_decompress_bypass`），**不是 zram 加速**。我们树该 hook
  已导出且已在 `fs/erofs/decompressor.c:250` 调用、EROFS 确实用 LZ4
  （`available_compr_algs=0x01`），但模块本机四个模块目录均无 → 见
  [OPEN_ISSUES.md](OPEN_ISSUES.md) F3。自建 `drivers/module/` 另有
  `kshrink_slabd`(634)/`vip_sched`(1130)/`touch_boost`(661)/`unionpower`(605)/
  `mi_sw_sync`(418)/`mi_rmap_efficiency`(239)/`kylin_used_engine`(827)/
  `oplus/kshrink_lruvecd`(405) 与自定义 early LSM
  `security/r3_audit_lsm.c`（按文件名拦截 `binder_prio.ko`）——**均不引入**
  （stock 已有 / 后端不同 / 属 ROM 策略）。同一作者的
  `Xiaomi-13-Series_AutoBuild_HyperOS_Public`（ROM 移植构建）、
  `HyperOS_AOD_AON_Fix`（用户态亮度守护）、
  `NonGKI_Kernel_Build_2nd`（JackA1ltman 项目 fork）、
  `Alipay-vulnerability-test-DreamKylin` **与本机无关**。
- `bocchi810/mt6991-kernel-ci` — OnePlus Ace 5 Ultra MT6991 6.6.118 CI；
  `hybridswap_lpc` NULL-deref 的 kprobe 守卫思路（OPLUS hybridswap 后端，dash 不适用）。
- `dongyanchen-dev/android_kernel_xiaomi_sm8850` — 小米 17/K90 Pro Max GKI 构建器，
  含约 60 个 f2fs/ufs/fscrypt/erofs/mglru 安全 backport 补丁（SM8850 6.12，非 dash）。
- `liudaoziwa/mainline-mt6991`（Linux 7.3 主线 MT6991）、
  `localhosts-A/UniXNU-MT6991-Common`（MT6991 硬件输入 + dtsi，XNU 方向）、
  `SHuiTU68/android_kernel_oplus_common`（OPLUS f2fs `DEDUP`/`COMPRESS_FIXED_OUTPUT`/
  `lz4armv8`，6.6.114）— 均观察，暂不使用。

---

<a id="src-09"></a>
## 9. UFS/hybrid/fastdiscard 缺口证据与安全边界

> 来源：[`docs/kernel/UFS_HYBRID_EVIDENCE.md`](UFS_HYBRID_EVIDENCE.md) · 5569 字节 · SHA256 `40b17b16dee1d3a2df5eb3ecdb57a0afb4cf9f6e9fdbec083a21b15b66ce3056`
> 类别：当前交付 · 状态：当前交付（优先相信）

本文记录三项无法在“无原厂源码、无硬件故障注入”条件下安全完成全部实现的工作，
以及已经完成的源码核对和可复现证据。结论是：**不伪造功能，不替换已验证的启动链**。

### 1. UFS 官方源码：可用，但不能直接替换 AOSP core

#### 已获取

MiCode `MTK_kernel_device_modules`（`dash-w-oss`）的
`drivers/ufs` 已 sparse checkout 到：

```text
dash/src/MTK_kernel_device_modules/drivers/ufs/
```

内容：25 个顶层文件 + `vendor/` 13 个文件，共约 720 KiB，包括
`ufs-mediatek.c/.h`、`ufs-mediatek-ise.c`、`ufs-mediatek-mbrain.c`、
`ufs-mediatek-mimic.c`、`ufs-mediatek-perf.c`、`ufs-mediatek-rpmb.c`、
`ufs-mediatek-sysfs.c`、`vendor/ufsfeature.c`、`ufshid.c`、`ufsringbuf.c`、
`ufsshpb.c`、`ufstw.c` 等。

复现：

```bash
cd dash/src/MTK_kernel_device_modules
git sparse-checkout set drivers/ufs
git checkout
```

#### 为什么没有并入 `drivers/ufs`

原厂源码是 **device_modules 形态**，不是 AOSP core 的 drop-in：

- `Kconfig` 使用 `DEVICE_MODULES_SCSI_UFS_MEDIATEK`，
  依赖 `SCSI_UFSHCD_PLATFORM && ARCH_MEDIATEK`，
  并 select `DEVICE_MODULES_PHY_MTK_UFS`、`DEVICE_MODULES_RESET_TI_SYSCON`。
- `Makefile` 依赖 `DEVICE_MODULES_PATH`，需要
  `drivers/misc/mediatek/include`、`blocktag`、`power_throttling`、
  `drivers/ufs/vendor`、`drivers/devfreq` 等外部头文件。
- 源码直接 include `../../../block/blk.h`、`../../clk/mediatek/clk-fmeter.h`、
  `../scsi_priv.h`、`ufshcd-crypto.h` 等内部头，不能作为普通模块独立编译。
- 如果整体替换 AOSP `drivers/ufs`，会同时替换 core/host UFS 初始化链；当前
  bootloader/内核命令行把 stock UFS 初始化路径列入 blacklist，替换会扩大
  启动失败风险，且无法在本机无写入条件下验证。

#### 编译探针

2026-10-30 用当前 AOSP 6.6.118 的 `O=out/dash` 对
`ufs-mediatek.c` 做了独立 `M=` 编译：

- 加上 `drivers/ufs`、`vendor`、AOSP `drivers/ufs/core`/`host` 和 CC 的
  `include` 路径后，`ufs-mediatek.o` 可以编译；
- modpost 失败于 sibling/vendor 符号：
  `ufs_mtk_init_sysfs`、`ufs_mtk_remove_sysfs`、`ufs_mb_init`、
  `ufs_mb_queue_error`、`ufsm_disable_intr`、`mt_irq_dump_status`。
- 这说明官方源码的 C 代码与 6.6.118 头文件基本兼容，但必须把
  `ufs-mediatek-sysfs.c`、`ufs-mediatek-mbrain.c`、`ufs-mediatek-ise.c` 和
  MTK 私有 core 一起链接，不能只替换一个文件。

#### 当前结论

stock 把 `ufs_mediatek_mod_ise.ko` 作为模块加载（13,885,440B），本内核已经能
加载这个 stock 模块（`/proc/modules` 可见，依赖 `rpmb_mtk`、`ise_trusty` 等）。
因此“UFS 官方源码”不是当前启动链的必需替换项；要做独立变体，应使用
device_modules 的 out-of-tree 构建和单独的 boot/DT 验证，而不是并入本内核。

### 2. hybrid UFS：布局已恢复，分配契约仍缺失

从 stock BTF 恢复的结构（`stock.btf`）：

```text
struct f2fs_hybrid_info (192B)
  main                    f2fs_die_info
  ext                     f2fs_die_info
  free_ratio              u32
  gc_threshold            u32
  large_file_threshold    u64
  main_new_seg_ratio      u32
  ext_new_seg_ratio       u32
  gc_alloc_mode[5]        u32

struct f2fs_die_info (72B)
  start, start_segno, start_secno, len,
  free, free_segs, dirty_segs,
  gc_selected_count, gc_count,
  wbt, rbt, dbt, gc_type_count
```

stock 的 `device_hybrid_capable` 是 static 函数，`f2fs_hw_support_hybrid`
返回 bool；但没有公开的双区域 allocator、ext LUN 映射或 die 分区发现代码。
当前实现继续返回 `false`、`hybrid=1` 返回 `-EOPNOTSUPP`，不会把写请求重定向到
未知介质。这是安全回退，不是原厂 hybrid。

后续若要实现，至少需要：

1. 从 stock `vmlinux`/`kallsyms` 恢复 `device_hybrid_capable` 的 die 发现条件；
2. 确认 main/ext 两个 LUN 的地址映射和 GC 分配策略；
3. 在双区域设备上做只读校验和故障注入，确认不会写错介质。

### 3. SCSI fastdiscard：只有 ABI 证据，没有公开实现

stock 二进制/BTF 证据：

- 字符串：`[FASTDISCARD debug] fastdiscard_enable=[%d]`、
  `[FASTDISCARD debug] max_segments %d-%d`、`fast_discard_info`、
  `xiaomi_fastdiscard_info`、`multi_unmap_len_max_show`。
- BTF：

```text
struct xiaomi_fastdiscard_info (16B)
  fastdiscard_enable        u32
  max_unmap_descriptors     u32
  multi_unmap_len_max       u64

struct xiaomi_feature_info (8B)
  fast_discard_info         void *

struct scsi_disk (1216B) 内嵌 xiaomi_feature_info
```

说明 fastdiscard 是 SCSI disk 层的 **多 descriptor UNMAP** 逻辑，不是简单的
`CONFIG_SCSI_DISCARD` 开关。AOSP `sd.c` 只有单 descriptor 的
`sd_setup_unmap_cmnd()`；公开源码中没有 `CONFIG_SCSI_FASTDISCARD` 的实现，
GitHub code search 只命中 config/ikconfig。

当前状态：保留通用 `sd` discard；`persist.sys.stability.fastdiscard` 为空，
默认不触发；不添加无效 Kconfig，也不伪造批处理路径。

### 4. 可安全继续的边界

- UFS：只做 device_modules 独立变体；不改当前 core，不写 boot。
- hybrid：先恢复 `device_hybrid_capable`/die 发现，再做只读 A/B；未完成前保持
  `-EOPNOTSUPP`。
- fastdiscard：先实现并验证多 descriptor UNMAP 的命令构造和错误处理，再接入；
  未完成前保持通用 discard。

---

<a id="src-10"></a>
## 10. node_cache 源码评估与 stock 6.6.118 二进制差异

> 来源：[`docs/kernel/NODE_CACHE_SOURCE.md`](NODE_CACHE_SOURCE.md) · 17045 字节 · SHA256 `2afc71c0117a47727c9341f1e722e7a464f0635850a8ff65f51701d0d510e5e9`
> 类别：当前交付 · 状态：当前交付（优先相信）
> 注意：用户提供的源码是 6.12 API 重实现，不是 stock 6.6.118 原始源码；当前仍运行 stock 模块，不要原样编译/加载。

> 2026-11-03。对象是用户提供的 `node_cache.c`（827 行，GPL-2.0-only，
> SHA256 `fa3312097ce21232d5cf9e763a2c753f98c61011bb01eced6b4316d27e987e50`），
> 已原样保存到
> [`dash/vendor-src/node_cache/node_cache.c`](../../dash/vendor-src/node_cache/node_cache.c)。
>
> **结论先行**：这份文件是面向 **6.12 API 的重实现**，不是设备 stock
> `6.6.118` `node_cache.ko` 的原始源码。它把 F2FS `/data` 的 node 页在回收时
> 用 LZ4 压缩进 zsmalloc、再次访问时解压回 page cache；行为方向与 stock 一致，
> 但缺少 stock 二进制里的 4 项保护。当前设备继续运行 stock 模块，本文件没有
> 编译、加载或替换任何东西。

### 1. 它能带来什么

按“立刻可用”到“需要开发”排序：

1. **确认 hook 契约（零风险，已可用）**：模块需要的 5 个 hook 和参数类型与我们
   内核完全一致；其中 4 个是本仓库补的，`android_vh_do_new_mount_fc` 是 AOSP
   自带。调用点也已逐一对上（见 §4）。这为“stock 模块为什么能加载/工作”提供了
   源码级解释，而不只是 KCFI 哈希匹配。
2. **可维护的参考实现（中低风险）**：源码的 refcount + retired work + per-CPU
   压缩缓冲区 + radix tree 结构清晰，适合作为以后自建/内置版本的起点。
3. **运行时观测和调优依据（零风险）**：确认 `/sys/kernel/node_cache/` 每个
   旋钮的含义；stock 实测约 35k 条目、12.6MB 压缩数据、96k 次 swapin，说明它
   确实在高频工作，不应随意关闭（见 §5.B）。
4. **未来替代/内置（较高风险）**：如果 stock 模块在后续内核或 GKI 版本上失效，
   可以按 §6 适配后自建。收益是摆脱对厂商二进制和 hook 的依赖；代价是要补齐
   stock 的保护逻辑并处理“不能和 stock 模块同时跑”的问题。
5. **设计借鉴（间接）**：只缓存 F2FS node 页而不是数据页；压缩前做比例门限；
   用 per-CPU 缓冲区避免回收路径分配；用 shrinker 而不是硬上限。这些都可以
   用在类似“元数据压缩缓存”的场景，但不要直接扩到数据页。

不建议把这份源码原样加载：它有 §4 列出的 **构建阻断** 和 **正确性缺口**。

### 2. 它做什么

源码把 `/data`（F2FS）的 **node mapping** 当作缓存对象：

- 挂载 `/data` 时 attach 一个 `node_cache_instance`（`vh_do_new_mount_fc`，
  [L507](../../dash/vendor-src/node_cache/node_cache.c#L507)）。
- 页回收路径（`android_vh_remove_mapping`，`reclaimed=true`）把即将被移除的
  node folio 用 LZ4 压缩，写入 zsmalloc，并在 radix tree 中以 `nid`
  （`folio->index`）索引
  （[L323](../../dash/vendor-src/node_cache/node_cache.c#L323)）。
- 再次查找同一个 node 页时（`android_vh_filemap_get_folio_end`），如果 folio
  还不是 uptodate，就从 zsmalloc 取出、解压到 folio、标记 uptodate，然后释放
  缓存条目（[L435](../../dash/vendor-src/node_cache/node_cache.c#L435)）。
- 回收失败时（`android_vh_remove_mapping_failed`）删除刚插入的条目
  （[L413](../../dash/vendor-src/node_cache/node_cache.c#L413)）。
- 卸载 `/data` 时（`android_vh_put_super`）detach，并用 refcount + retired list
  + workqueue 延迟释放，避免 hook 正在使用时释放实例
  （[L525](../../dash/vendor-src/node_cache/node_cache.c#L525)）。
- 用 shrinker 在内存压力下按比例回收压缩条目
  （[L232](../../dash/vendor-src/node_cache/node_cache.c#L232)）。
- 通过 `/sys/kernel/node_cache/` 暴露 `stat`、`max_bytes`、`shrink_wmark`、
  `comp_ratio`、`comp_enable`、`trace_enable`
  （[L712](../../dash/vendor-src/node_cache/node_cache.c#L712)）。

默认值：`max_bytes=40MiB`、`shrink_wmark=75%`、`comp_ratio=50%`、
`comp_enable=1`、`trace_enable=0`（[L42](../../dash/vendor-src/node_cache/node_cache.c#L42)）。
`comp_ratio=50` 表示只有压缩后小于 2048 字节的页才值得缓存。

它缓存的是 **元数据**（inode、xattr、dentry 等 F2FS node 内容），不是文件数据；
因此不会改变文件读写带宽，也不会绕过 VFS/SUSFS 的路径隐藏逻辑。

### 3. 源码里的 5 个 hook

| Hook | 我们的调用点 | 源码用途 |
|---|---|---|
| `android_vh_do_new_mount_fc` | [`fs/namespace.c:3548`](../../dash/src/aosp/common/fs/namespace.c#L3548)，AOSP 自带 | 识别 `d_path == "/data"` 后 attach |
| `android_vh_filemap_get_folio_end` | [`mm/filemap.c:2061`](../../dash/src/aosp/common/mm/filemap.c#L2061) | 查找结束后解压缓存条目 |
| `android_vh_remove_mapping` | [`mm/vmscan.c:1430`](../../dash/src/aosp/common/mm/vmscan.c#L1430) | `reclaimed=true` 时压缩并插入 |
| `android_vh_remove_mapping_failed` | [`mm/vmscan.c:1524`](../../dash/src/aosp/common/mm/vmscan.c#L1524) | 回收失败时删除条目 |
| `android_vh_put_super` | [`fs/super.c:700`](../../dash/src/aosp/common/fs/super.c#L700) | 卸载时 detach 并延迟释放 |

本仓库补了 4 个：`filemap_get_folio_end`、`remove_mapping`、
`remove_mapping_failed`、`put_super`；`do_new_mount_fc` 在 AOSP 6.6 树里已有。
头文件原型在
[`third_party/dash-droidspaces/patches/os4-vendor-hooks/0001-trace-hooks-add-dash-os4-vendor-hooks.patch`](../../third_party/dash-droidspaces/patches/os4-vendor-hooks/0001-trace-hooks-add-dash-os4-vendor-hooks.patch)
（上游原始拆分）和 6.6.143 整树补丁中固定。源码里的回调签名与这些原型逐字一致：

```c
void (*)(void *, struct address_space *, struct folio *, bool);
void (*)(void *, struct address_space *, struct folio *);
void (*)(void *, struct path *, struct vfsmount *);
void (*)(void *, struct super_block *);
```

注意 `remove_mapping` 的 hook 是在 `__remove_mapping()` **真正移除之前**调用的；
这正是“先压缩、如果移除失败再 invalidate”的设计基础。`remove_mapping_failed`
只在 `cannot_free` 路径调用，不是所有失败路径。

### 4. 和 stock 6.6.118 二进制的差异

stock 模块在本机的位置是
`dash/out/device-audit/vendor_ramdisk_root/lib/modules/node_cache.ko`
（SHA256 `c1959f1f5943a7bb006294b30419d48d19599fc058bebaaced12ab759e15238b`，
vermagic `6.6.118-android15-8-g8c48da3c6848-4k`，`depends: zsmalloc`）。
以下差异来自 `readelf` / `llvm-objdump` / `strings` 的推断，不是原厂源码：

| 项目 | 提供的源码 | stock 6.6.118 二进制 |
|---|---|---|
| 目标 API | 6.12：`shrinker_alloc()` + `shrinker_register()` + `shrinker_free()` | 6.6：静态 `struct shrinker` + `register_shrinker()` / `unregister_shrinker()` |
| 实例分配 | `kzalloc(sizeof(*inst))`，字段到约 `0x5c` | `kmalloc_trace(..., 0x900, ...)`，实际分配 2304B |
| sysfs | 6 个：`stat/max_bytes/shrink_wmark/comp_ratio/comp_enable/trace_enable` | 8 个：额外 `reclaim_policy`、`avail_low_wmark_mb`；`stat` 还含 `total_ram_mb`、`lowmem_mode` |
| 低内存保护 | 无 | `lowmem_mode && avail_low_wmark_mb > si_mem_available()>>8` 时跳过压缩 |
| 容量上限 | 只在 `compressed_bytes > max_bytes` 时 shrink | 超过 `max_bytes * 80%` 就停止压缩，超过 `max_bytes` 再 shrink |
| 页有效性 | 只查 node mapping、order-0、非 swapcache | 额外要求 `folio_test_uptodate()`，并调用 `node_cache_valid_node_data()` |
| node 校验 | 无 | 读取页内 footer：`page+0xfe8 == nid`（`footer.nid`），并检查 `page+0xff0`（`footer.flag`） |
| 非回收移除 | 直接返回 | `reclaimed=false` 时删除已有缓存条目 |
| 回收策略 | 无 | `reclaim_policy` 0/1/2，默认 0；1/2 按当前任务上下文决定是否压缩 |
| 统计 | `swapin/invalid/shrink` | 同样统计，另加 `total_ram_mb`、`lowmem_mode`、`reclaim_policy` |
| attach 检查 | F2FS + `node_inode` | F2FS magic + `d_path("/data")`；`node_inode` 在 hook 路径里校验 |
| 生命周期 | refcount + retired + work | 同样有 refcount/retired 结构，实例更大 |

#### 4.1 最影响正确性的两点

1. **非回收移除没有 invalidate**：源码的 `vh_remove_mapping` 在
   `reclaimed=false` 时直接返回
   （[L336](../../dash/vendor-src/node_cache/node_cache.c#L336)），
   `vh_remove_mapping_failed` 也要求 `reclaimed=true`。stock 会在
   `reclaimed=false`（如 truncate/invalidate）时删除缓存条目。若直接采用源码，
   旧 nid 的压缩数据可能在截断/复用后残留，存在读到陈旧 node 数据的风险。
2. **没有 uptodate / node footer 校验**：源码的 `node_cache_folio_eligible()`
   只检查 node mapping、order-0、非 swapcache
   （[L310](../../dash/vendor-src/node_cache/node_cache.c#L310)）；stock 还要求
   页是 uptodate，并校验页内 footer 的 nid 与索引一致。缺少这两层会把部分
   初始化或损坏的页也缓存起来。

#### 4.2 最影响内存/CPU 的一点

源码只在 `compressed_bytes > max_bytes` 时调用 shrink，压缩前没有低内存门限，
也没有 80% 上限；stock 在可用内存低于 `avail_low_wmark_mb`（当前 500MB）时
直接跳过压缩，并在达到 80% 上限时停止继续压缩。回收路径里做 LZ4 是有 CPU
成本的，低内存时更应退让；源码的简化策略在高压力下可能增加 direct reclaim
延迟。

#### 4.3 构建阻断

源码的 shrinker 调用是 6.12 API；我们的 6.6.143 只有
`register_shrinker(struct shrinker *, fmt, ...)` / `unregister_shrinker()`，
没有 `shrinker_alloc/register/free`。因此**当前源码不能直接在 6.6.143 编译**。

另一方面，`zs_create_pool(name)` 在我们的 6.6.143 已经是单参数
（`include/linux/zsmalloc.h:43`），`kmap_local_folio()`、`folio_test_large()`、
`folio_test_swapcache()`、`raw_spin_trylock_irqsave()`、radix tree API 都存在，
这些不需要改。

### 5. 建议的收益路径

#### A. 现在：保留 stock 模块，不做替换（推荐）

- 设备已经在跑 stock `node_cache`，sysfs 证明有 35k 条目、96k 次 swapin，
  收益链是真实存在的。
- 我们补的 4 个 hook + AOSP 的 `do_new_mount_fc` 已被源码和二进制双重确认。
- 不需要为这份源码改内核；风险最低。

#### B. 观测与调优 stock 模块（低风险，但必须先 A/B）

`/sys/kernel/node_cache/` 的可写旋钮及含义：

| 旋钮 | stock 当前值 | 含义 | 调整方向 |
|---|---|---|---|
| `max_bytes` | 41943040（40MiB） | 压缩缓存总上限 | 提高可缓存更多 node 页，但多占内存 |
| `comp_ratio` | 50 | 只有压缩后 < 50% 页大小才缓存 | 提高会增加条目/内存/CPU；降低更保守 |
| `shrink_wmark` | 75 | shrinker 目标水位 | 影响压力下的回收积极程度 |
| `comp_enable` | 1 | 总开关 | 关闭会失去缓存收益 |
| `trace_enable` | 0 | 仅调试日志 | 保持 0 |
| `reclaim_policy` | 0 | 压缩策略；1/2 增加任务上下文判断 | 默认 0；未完全恢复语义前不要改 |
| `avail_low_wmark_mb` | 500 | 低内存门限（配合 `lowmem_mode`） | 16GB 设备 `lowmem_mode=0`，当前不生效 |

实测历史值（2026-10-29 stock 运行态）：`cur_cnt≈35051`、
`cur_bytes≈13231761`（约 12.6MB）、`swapin_cnt≈96433`、`invalid_cnt=3`、
`shrink_cnt=0`、`total_ram_mb=15206`、`lowmem_mode=0`。数值见
[`DEVICE_MODULES.md`](../project/DEVICE_MODULES.md)。

**不要在没有 A/B 的情况下改默认值**；目前没有 stock vs 自编的 node_cache
命中率、UFS 读次数或 CPU 时间对比。合理的实验顺序是：只读采样 → 提高
`max_bytes` 观察 `swapin_cnt/cur_bytes` 增量 → 再决定是否值得多占内存。

#### C. 自建/替换（中高风险，按 §6 适配后再说）

如果将来 stock 模块不可用，或需要一个可按内核版本维护的版本：

1. 适配 6.6 shrinker API；
2. 补齐 §4.1/§4.2 的保护；
3. 用不同模块名或先卸载 stock，避免两个缓存同时工作；
4. 保留 `depends: zsmalloc`，或改为 built-in + `CONFIG_ZSMALLOC=y`；
5. 做 §7 的验证。

收益：摆脱厂商二进制、可调、可在新内核上重建。代价：需要自己承担 F2FS
内部结构和回收路径的正确性。

#### D. 内置进内核（仅在未来考虑）

把代码放进 `fs/f2fs/` 并加 Kconfig，可以完全去掉模块签名/vermagic/KCFI 和
vendor hook 依赖。但必须：

- `CONFIG_ZSMALLOC=y`（built-in 不能依赖 `zsmalloc.ko` 的导出符号）；
- 禁用 vendor_boot 里的 stock `node_cache.ko`，否则会双缓存；
- 接受 F2FS 内部结构变化带来的维护成本。

当前没有这个必要；风险高于收益。

### 6. 6.6.143 适配清单（如果决定自建）

#### 6.1 shrinker API

把 [L763-L768](../../dash/vendor-src/node_cache/node_cache.c#L763) 和
[L806](../../dash/vendor-src/node_cache/node_cache.c#L806) 换成 6.6 写法：

```c
static struct shrinker node_cache_shrinker = {
	.count_objects = node_cache_shrink_count,
	.scan_objects = node_cache_shrink_scan,
	.seeks = DEFAULT_SEEKS,
};

/* init */
ret = register_shrinker(&node_cache_shrinker, "f2fs-node-cache");
if (ret)
	goto err_...;

/* exit */
unregister_shrinker(&node_cache_shrinker);
```

6.6 的 `count_objects`/`scan_objects` 返回 `unsigned long`，与源码一致；
`SHRINK_EMPTY` 也已存在。`shrinker_free()` 不需要。

#### 6.2 正确性保护

- 在 `node_cache_folio_eligible()` 加 `folio_test_uptodate(folio)`。
- 增加 `node_cache_valid_node_data()` 等价逻辑：映射 folio，检查 F2FS node
  footer 的 nid（stock 在页内 `0xfe8`）等于 `folio->index`，并检查
  `0xff0` 处的 `footer.flag`（反汇编里与 `0xfffffff8` 比较）；不匹配就不缓存。
  built-in 可直接用 `fs/f2fs/f2fs.h` 的 `struct f2fs_node`；外部模块需要
  `fs/f2fs` 内部头文件，这是外部模块不干净的地方。
- 在 `vh_remove_mapping` 处理 `reclaimed=false`：查找并删除该 nid 的缓存条目。
- 压缩前加 `compressed_bytes >= max_bytes * 80 / 100` 早退，以及
  `lowmem_mode && avail_low_wmark_mb > si_mem_available() >> 8` 早退（如果要
  完整复刻 stock）。
- 保留 `comp_ratio` 门限；源码的默认 50% 与 stock 一致。

#### 6.3 结构/配置

- `zs_create_pool("node_cache_pool")` 在 6.6.143 已匹配，无需改。
- 外部模块：保留 `MODULE_LICENSE("GPL")` 和 `depends: zsmalloc`；如果要替换
  stock，先 `rmmod node_cache` 再加载自建版本。不要换名后与 stock 并存，否则
  会有两个缓存。
- built-in：`CONFIG_ZSMALLOC=y`，并禁用 stock 模块加载；这一步比代码适配更
  容易出错，需单独方案。
- 如果沿用 `dash` 的 vendor-ko 兼容路径，注意自建模块也要过 KCFI/vermagic；
  不要把兼容绕过当作“已经安全”。

### 7. 验证计划

自建版本至少要做：

1. **编译**：对 6.6.143 树 `make M=...` 或 in-tree 编译；检查
   `modinfo`、`nm -u`、KCFI 原型。
2. **加载**：确认 `lsmod` 只有一个 node_cache；`/sys/kernel/node_cache/stat`
   出现且 `live_instances=1`。
3. **命中**：制造 F2FS node 页回收（大目录遍历、drop_caches、内存压力），
   观察 `cur_cnt`、`cur_bytes`、`swapin_cnt`、`shrink_cnt` 变化。
4. **正确性**：truncate/delete/rename 压力、`drop_caches` 后回读、
   fsck（只读或可回滚）、suspend/resume、模块卸载（若为模块）。
5. **性能**：UFS 读次数、CPU 时间、冷启动/应用切换 A/B；没有数据就不要写
   收益结论。

### 8. 不要做的事

- 不要把提供的源码原样编译/加载到 6.6.143：shrinker API 会编译失败；即使
  改完 API，也缺少 §4 的保护。
- 不要同时运行 stock `node_cache.ko` 和自建版本，否则双份 zsmalloc 和双份
  LZ4 开销，统计也失真。
- 不要根据这份源码声称“与 stock 逐行等价”；它只是行为级重实现。
- 不要在没有 A/B 的情况下改 `max_bytes`/`comp_ratio` 默认值。
- 不要把 node cache 扩展到文件数据页；那是另一类缓存，风险和收益都不同。

### 9. 证据

```bash
sha256sum /home/nuofang/下载/node_cache.c
# fa3312097ce21232d5cf9e763a2c753f98c61011bb01eced6b4316d27e987e50

modinfo dash/out/device-audit/vendor_ramdisk_root/lib/modules/node_cache.ko
# vermagic: 6.6.118-android15-8-g8c48da3c6848-4k ...
# depends: zsmalloc

readelf -sW dash/out/device-audit/vendor_ramdisk_root/lib/modules/node_cache.ko
# register_shrinker / unregister_shrinker / si_meminfo / si_mem_available
# node_cache_valid_node_data / node_cache_try_enter / node_cache_compress_folio

llvm-objdump -dr --no-show-raw-insn --disassemble-symbols=node_cache_compress_folio \
	dash/out/device-audit/vendor_ramdisk_root/lib/modules/node_cache.ko
# lowmem 判断、80% 上限、uptodate/valid_node_data 路径
```

输入源码和 stock 二进制都只用于静态对照；本文件没有产生内核或模块产物。

---

<a id="src-11"></a>
## 11. mihomo Alpha / TCP Brutal / MPTCP 实机结论

> 来源：[`docs/kernel/MIHOMO_ANDROID.md`](MIHOMO_ANDROID.md) · 20482 字节 · SHA256 `66cf8b49cf3b40a83288497ca7453575b94ef5bfd76481fe0a93645dfc992164`
> 类别：当前交付 · 状态：当前交付（优先相信）
> 注意：MPTCP 实测启动失败未启用；tcp-brutal 是外部 GPL-3.0 模块；Android auto-redirect 仅本机 IPv4。

> **2026-11-21 状态更新**：`mihomo_alpha` KSU 模块已移除，代理客户端统一改用
> [AsteriskMETA](https://github.com/Asterisk4Magisk/AsteriskMETA)（Android GUI
> 客户端，自带 mihomo core、asteriskd、bpf2socks/bpfmatcher、AsteriskEnhance）
> 与其增强模块。本文档的**内核能力结论仍然有效**：AsteriskMETA 的
> TUN(root)/TPROXY(root)/auto-redirect 走同一套内核路径；其 BPF2SOCKS 需要
> 的 cgroup_sock_addr/sched_cls/sk_reuseport/socket_filter 程序类型与
> BPF_JIT/CGROUP_BPF/NET_SCH_INGRESS/CLS_BPF/ACT_BPF/XDP_SOCKETS 均已启用。
> §1 的 mihomo pin 表、模块构建/PGO 章节（§6-8 及模块安装说明）已随模块
> 移除而过时，仅作历史参考。

调查日期：2026-10-30。目标不是“能编译”，而是确认 MetaCubeX/mihomo 在
Android 用户态实际用到的内核能力，并用给定 Clash 配置在 dash 上跑通 TUN
代理链路。

### 1. 上游 pin 与运行方式

| 项 | 值 |
|---|---|
| mihomo | `MetaCubeX/mihomo` Alpha，commit `ca8d7c41bf620dbe41c8d221f35dc5435216def5`（2026-10-28） |
| 实测二进制 | 自建 clean Alpha `ca8d7c4`（`v1.19.33-alpha-ca8d7c4`，Go 1.26.10，`with_gvisor`）；官方 `v1.19.33` release 仅用于早期对比 |
| TUN 依赖 | `github.com/metacubex/sing-tun v0.4.28` |
| Android 构建 | `GOOS=android GOARCH=arm64`，release 使用 `with_gvisor` |
| 本机内核 | 见 [STATUS.md](../STATUS.md)（IPv6 NAT + addrtype，MPTCP 关闭） |

mihomo 在 Android 有两条运行路径：

- **CMFA / VpnService 路径**：应用通过 `VpnService` 拿到 TUN fd，没有 root，
  不做自动 iptables；进程匹配受 Android netlink/SELinux 限制。
- **root CLI 路径**（本次实测）：直接打开 `/dev/tun`，通过 netlink 配置
  TUN 地址、MTU、策略路由和 auto-redirect；可读取 `/data/system/packages.xml`
  做包名/UID 规则。`su` 域为 `u:r:ksu:s0`。

### 2. 代码层面确认的 Android 行为

- `listener/sing_tun/server_android.go`：`BuildAndroidRules()` 使用
  `/data/system/packages.xml` 和 netlink，把 include/exclude package 转成
  UID 范围。
- `sing-tun/redirect_linux.go`：Android 分支**硬编码使用
  `/system/bin/iptables`**，并设置 `useNFTables=false`。因此 Android 上
  `auto-redirect` 不依赖 nftables。
- 同一文件的 Android 分支在设置 `nat OUTPUT -> tun REDIRECT` 后直接
  `return nil`：**Android 的 auto-redirect 只处理本机 IPv4 TCP 出站**，不做
  PREROUTING/FORWARD，也不做 IPv6。热点仍由 TUN auto-route 捕获；模块用
  FORWARD 放行规则把它接进 TUN（见 5.6），auto-redirect 本身不覆盖热点。
- `sing-tun/redirect_iptables.go`：完整 iptables 规则会使用
  `-m addrtype`、`-m owner`、`-m socket`、`DNAT/REDIRECT/TPROXY`。
- `sing-tun/redirect_nftables.go`：只有非 Android 才走 nftables；
  `route-address-set` 在 Android 上是 no-op。
- `hub/executor/executor.go`：`iptables.enable` 只在
  `runtime.GOOS == "linux"` 时执行；**Android 的 `tproxy-port` 不会自动装
  iptables**，TProxy 需要外部脚本/手动规则。
- `component/process/process_linux.go`：Android 使用 `NETLINK_INET_DIAG`
  加 `/proc/net/{tcp,tcp6,udp,udp6}` 回退；需要 `CONFIG_INET_DIAG` 和
  `CONFIG_INET_UDP_DIAG`。
- TUN 打开路径：Android 使用 `/dev/tun`；`gso: true` 通过
  `TUNSETOFFLOAD` 打开 `TUN_F_CSUM/TSO4/TSO6/USO4/USO6`。
- mihomo 的 Hysteria2/ShadowQUIC `brutal` 是 **QUIC 用户态拥塞控制**，不使用
  `tcp-brutal` 内核模块；后者只影响 TCP 套接字。

### 3. 内核能力对照与本机结论

| 能力 | 内核配置 | dash 状态 |
|---|---|---|
| TUN / `/dev/tun` | `CONFIG_TUN=y` | 已有，`/dev/tun` + `/dev/net/tun` 均存在 |
| TUN GSO/USO/GRO | `CONFIG_TUN` + TUN offload | 已有，实测 `mtu 9000`、`gso_max_size 65536` |
| 策略路由 / UID 规则 | `CONFIG_IP_MULTIPLE_TABLES`、`CONFIG_IPV6_MULTIPLE_TABLES` | 已有 |
| NAT / REDIRECT / DNAT | `CONFIG_IP_NF_NAT`、`CONFIG_IP_NF_TARGET_REDIRECT`、`CONFIG_NF_NAT` | 已有 |
| TPROXY / socket / owner / mark | `CONFIG_NETFILTER_XT_TARGET_TPROXY`、`..._MATCH_SOCKET`、`..._MATCH_OWNER`、`..._MATCH_MARK` | 已有 |
| **addrtype** | `CONFIG_NETFILTER_XT_MATCH_ADDRTYPE` | **原 stock 关闭；本次启用** |
| BBR / fq | `CONFIG_TCP_CONG_BBR=y`、`CONFIG_NET_SCH_FQ=y` | 已有，可用 `bbr` |
| TCP Fast Open | 无独立内核开关；`net.ipv4.tcp_fastopen` | 已设 `3`（client+server） |
| inet diag / UDP diag | `CONFIG_INET_DIAG`、`CONFIG_INET_UDP_DIAG` | 已有 |
| inotify | `CONFIG_INOTIFY_USER` | 已有；packages.xml watcher 可用 |
| MPTCP | `CONFIG_MPTCP` | **未启用**：实测开启后内核在 userspace 启动前卡死/看门狗复位；addrtype-only 正常启动 |
| nftables | `CONFIG_NF_TABLES` | 未启用；mihomo Android 分支明确不用 |
| IPv6 NAT/REDIRECT | `CONFIG_IP6_NF_NAT` 等 | **#8 已启用并实测**：`ip6tables -t nat` 可用，IPv6 TCP REDIRECT 成功 |
| ipset/xt_set | `CONFIG_IP_SET`、`CONFIG_NETFILTER_XT_SET` | 未启用；mihomo 本身不用，外部分流脚本可能需要 |

#### 3.1 内核改动

- `CONFIG_NETFILTER_XT_MATCH_ADDRTYPE=y`：让 TProxy/redir 脚本的
  `-m addrtype --dst-type LOCAL` / `! --src-type LOCAL` 可用。
- `CONFIG_IP6_NF_NAT=y` + `CONFIG_IP6_NF_TARGET_MASQUERADE=y`：启用
  IPv6 REDIRECT/ip6tables nat；#8 已刷入并实测 `ip6tables -t nat -L` 正常。
- `dash/configs/abi_symbollist.raw` 增加
  `tcp_prot`、`tcpv6_prot`、`tcp_register_congestion_control`、
  `tcp_unregister_congestion_control`，供外部 `tcp-brutal.ko` 链接。
- `CONFIG_MPTCP` 明确保持关闭；`features.fragment` 和 `configure.sh` 有说明。

### 4. TCP Brutal（HyNetworks/tcp-brutal v2.0.1）

上游：`https://github.com/HyNetworks/tcp-brutal`，pin
`d2397ff8bca04a29fd2de01cf7d2d4b825224de8`，v2.0.1，外部内核模块。

- 以 git submodule 放在 `third_party/tcp-brutal`，不并入内核源码树。
- 构建：`make -C dash brutal`（或 `bash dash/scripts/build-tcp-brutal.sh`）。
  脚本会用 dash 的 clang/LLD、正确的 `LOCALVERSION` 构建 `brutal.ko`，
  校验 vermagic，并用本次内核的 build-time key 签名，输出到
  `dash/out/artifacts/brutal.ko`。
- 因为 `TRIM_UNUSED_KSYMS` 会把没有 whitelist 的导出裁掉，必须在
  `abi_symbollist.raw` 保留上述 4 个符号；否则 modpost 报 undefined。
- 实机加载：`insmod /data/local/tmp/brutal.ko`；加载后
  `/proc/sys/net/ipv4/tcp_available_congestion_control` 包含 `brutal`，
  `/proc/net/tcp_brutal/rules` 存在。
- 应用接口：`setsockopt(TCP_CONGESTION, "brutal")`，再用
  `TCP_BRUTAL_PARAMS` 设置 rate/cwnd_gain/group_id。实测
  `getsockopt(TCP_CONGESTION)` 返回 `brutal`。
- v2 destination rules 依赖 `/proc/net/tcp_brutal/rules` 和
  `ip route ... congctl lock brutal`。Android toybox 的 `ip` 不一定支持
  `congctl`；上游 `brutalctl` 也需要 Android/bionic 构建。当前仓库只交付
  `brutal.ko`，没有伪造 `brutalctl` Android 支持。
- **许可**：上游 LICENSE 为 GPL-3.0，模块声明 `MODULE_LICENSE("GPL")`。
  本仓库按外部模块构建/加载，不并入 GPL-2.0 内核源码；再分发前请自行评估
  许可兼容性。

### 5. 实机运行结果（2026-10-30，#8）

配置来源为用户提供的 Clash 订阅（本地 `handoff/mihomo-test/config.yaml`，
不入库）；测试时仅做三处修改：

- `log-level: debug`
- `inbound-mptcp: false`（MPTCP 内核禁用）
- `tun.device: mihomo`（显式接口名）

关键结果：

- `[TUN] Tun adapter listening at: mihomo([198.18.0.1/30],
  [fdfe:dcba:9876::1/126]), mtu: 9000, auto route: true, auto redir: true,
  ip stack: Mips`。
- `ip -d link show mihomo`：`UP,LOWER_UP`，`mtu 9000`，`gso_max_size 65536`，
  `gso_max_segs 65535`。
- `ip rule`：9000/9001/9010 规则 + table 2022 default dev mihomo；
  `iptables -t nat -S OUTPUT` 有 `mihomo-output`：
  `-o mihomo -p tcp -j REDIRECT --to-ports <port>`。
- DNS hijack 生效（日志有 `[DNS] hijack udp:...:53`），进程/包名匹配生效
  （日志有 `bin.mt.plus`、`com.google.android.gms` 等）。
- `busybox wget` 实测：经 TUN 访问 `http://www.gstatic.com/generate_204`
  成功；经 `http://127.0.0.1:7890` 代理成功；HTTPS 经 TUN 成功；mihomo
  健康检查节点 alive（延迟约 70–82 ms）。
- 无 TUN/GSO/TPROXY 内核错误；`dmesg` 无 panic/BUG。
- 唯一 mihomo 错误是 `/data/system/packages.xml` 的 fswatch 被移除
  (`fswatch: watcher removed`)，不影响已建立的 TUN/规则，属于文件替换监听
  问题，不是内核缺失。
- **IPv6 TUN**：`ip -6 rule` 有 9000/9001/9002 规则，`ip -6 route get
  2606:4700:4700::1111` 指向 `dev mihomo table 2022`；`busybox wget
  http://[2606:4700:4700::1111]/` 的日志显示
  `[TCP] [fdfe...] --> [2606...]:80 match PROXY`（HTTP 400 是目标站点对
  IP/Host 的响应，不是链路失败）。

#### 5.2 REDIRECT（IPv4/IPv6 TCP）

- `nat OUTPUT` 规则：IPv4 `1.1.1.1:80`、IPv6 `[2606:4700:4700::1111]:80`
  → `REDIRECT --to-ports 7892`，两条规则安装 rc=0。
- 日志：`[TCP] 172.51.232.88:... --> 1.1.1.1:80 match PROXY`；
  `[TCP] [240e:462:2b40:200::1]:... --> [2606:4700:4700::1111]:80 match PROXY`。
- 结论：**REDIRECT 的 IPv4/IPv6 TCP 均工作**。
- 限制：对 UDP 使用 nat REDIRECT 时，mihomo 的 redir UDP listener 收到的是
  `127.0.0.1:7892`（原始目的地址丢失），会触发 loopback 拒绝；因此
  REDIRECT 模式不能覆盖本机 UDP。UDP 必须用 TPROXY/TUN。

#### 5.3 TPROXY（转发链）

- 用 veth + netns 模拟外部流量，`mangle PREROUTING` 的 `TPROXY` 规则命中。
- **IPv4 UDP 成功**：`[UDP] 10.200.0.2:... --> 1.1.1.1:53 match PROXY`。
- TCP 在该 veth/netns 测试中未完成：TPROXY 计数增长，但 mihomo TCP listener
  未 accept；本地为验证 `IP_TRANSPARENT` 的 bind 顺序构建过 patched mihomo
  （pre-bind + 强制 tcp4），仍未复现。该 netns 环境本身连
  netns→host 的普通 TCP 也不通，因此 **TPROXY TCP 结论暂不确定**，不能
  声称已验证。
- **本机 APP 的 OUTPUT 流量不能直接用 TPROXY target**：内核拒绝
  `OUTPUT -j TPROXY`，需要 TUN（或 REDIRECT 的 TCP）覆盖本机应用。
- IPv6 TPROXY UDP 受同一 netns IPv6 路径影响，未取得有效日志；内核
  `NF_TPROXY_IPV6` 已启用，待真实转发客户端复验。

#### 5.4 TUN（完整覆盖）

- IPv4 `gstatic/generate_204` 成功；IPv6 目标链路成功进入代理（HTTP 400
  为目标响应）。
- TUN 的 IPv6 默认路由、DNS hijack、进程/包名匹配均生效。
- **只有 TUN 能覆盖本机 IPv4/IPv6 TCP/UDP/ICMP**；REDIRECT/TPROXY 的协议
  覆盖不完整，不能宣称“任何流量都不漏”。

其他回归：

- `iptables -t mangle` 的 `-m addrtype`、`-m socket`、`TPROXY`、`MARK`，
  以及 `nat` 的 `REDIRECT`、`DNAT` 规则安装均返回 0。
- `tcp_fastopen=3`；`tcp_available_congestion_control: reno bbr cubic brutal`。
- `brutal` 模块 `insmod` 成功；`/proc/net/tcp_brutal/rules` 可读。
- ExtM：`comp_algorithm` 为 `[lz4kd]`，`backing_dev=/dev/block/dm-71`，
  16 GiB swap；`pid_max=32768`；KCFI 13/13、586 个模块加载。

#### 5.5 标准 KSU 模块

- 模块：`mihomo_alpha`，当前版本见 [STATUS.md](../STATUS.md) 或
  `dash/modules/mihomo_alpha/module.prop`；已安装到
  `/data/adb/modules/mihomo_alpha`，KSU `action=true`。
- 文件：`dash/modules/mihomo_alpha/`；安装脚本
  `bash dash/scripts/install-mihomo-module.sh`。
- 二进制：clean upstream Alpha `ca8d7c4`，**没有源码修改**；构建参数为
  `GOOS=android GOARCH=arm64 CGO_ENABLED=0`, `-tags with_gvisor`,
  `-trimpath`, 版本 ldflags `v1.19.33-alpha-ca8d7c4`。
- 配置文件：`/data/adb/mihomo/config.yaml`，模块不覆盖它；service 只执行
  `mihomo -d /data/adb/mihomo -f /data/adb/mihomo/config.yaml`。
- **最小防火墙规则**：`service.sh` 只在 FORWARD 链顶部幂等插入 4 条
  TUN 转发放行规则（IPv4/IPv6 × 进出 TUN），用于让热点客户端流量穿过
  Android tether 防火墙进入 mihomo TUN（原因见 5.6）；TUN、NAT 和策略路由
  仍完全由 mihomo 与配置决定。`tun.enable: false` 时这些规则不会匹配任何
  流量。TUN 名称从配置的 `tun.device` 读取，缺省为 `mihomo`。
- 启动：等待 `sys.boot_completed=1` 和默认路由 `ip route get 1.1.1.1`
  带 `dev` 后再启动，避免开机过早导致 auto-detect-interface 为空。
- TFO：`post-fs-data.sh` 和 `service.sh` 都执行
  `echo 3 > /proc/sys/net/ipv4/tcp_fastopen`；重启后实测值为 3。
- action.sh 已实测：10 秒无操作自动退出；音量上停止 mihomo（用
  `sendevent` 注入 KEY_VOLUMEUP 验证）；音量下**重启 mihomo**（停止后
  调用 service.sh，实测 PID 变化且 TUN 恢复，不重启设备）。

#### 5.6 热点共享修复（2026-11-07）

- 现象：mihomo TUN 运行时，热点客户端可以连接、DHCP/DNS 正常，但没有
  外网流量。
- 根因：mihomo auto-route 的 IPv4 规则
  `9001: not from all iif lo lookup 2022`（IPv6 为 `9002: from all lookup
  2022`）把 `ap0` 进入的转发流量导入 TUN；而 Android 的
  `tetherctrl_FORWARD` 只放行 `ap0<->ccmniN`，末尾是 `-j DROP`，因此
  `ap0 -> mihomo` 与 `mihomo -> ap0` 都被丢弃。实测客户端请求时该 DROP
  计数从 43 增至 54，`curl` 超时。
- 修复：`service.sh` 在 FORWARD 链顶部幂等插入
  `-o <tun> -j ACCEPT` / `-i <tun> -j ACCEPT`（IPv4+IPv6），使 TUN 转发
  放行先于 tether 链的 DROP；mihomo 的 TUN/NAT/策略路由和配置不变。
  `uninstall.sh` 删除这 4 条规则。
- 验证（真实 Wi-Fi 客户端 `10.147.70.25`，热点上游 `ccmni2`）：
  - IPv4：`curl http://1.1.1.1` 返回 301；`ping 1.1.1.1` 0% 丢包。
  - IPv6：热点下发 `2408:...` 地址；`ping`/TCP 经 TUN 正常。
  - 域名：热点 DNS 返回真实 IP（不是 fake-ip）；`https://www.perl.org`
    返回 200，mihomo 日志为 `[Sniffer] ... www.perl.org` +
    `match ... using PROXY[香港 aws 优化线路]`。
  - 面板：`/connections` 显示 `sourceIP 10.147.70.25`、`type Tun`、
    `inboundName DEFAULT-TUN`。
- 注意：放行规则位于 FORWARD 顶部，tether 计数链不会统计已代理流量；
  只有 TUN 模式覆盖热点转发，REDIRECT/TPROXY 仍不覆盖。

### 6. 运行与清理

```bash
# 主机侧
adb push mihomo config.yaml /data/local/tmp/mihomo-test/
adb shell su -c 'cd /data/local/tmp/mihomo-test && chmod 755 mihomo && \
  nohup ./mihomo -d . -f config.yaml > mihomo.log 2>&1 &'

# Android 侧观察
adb shell su -c 'ip -d link show mihomo; ip rule | head; \
  iptables -t nat -S OUTPUT'
adb shell su -c 'tail -f /data/local/tmp/mihomo-test/mihomo.log'

# 停止（触发 mihomo 清理规则）
adb shell su -c 'pkill -TERM -f /data/local/tmp/mihomo-test/mihomo'
```

如不使用 MPTCP，保持 `inbound-mptcp: false`；如需 TFO，先
`sysctl -w net.ipv4.tcp_fastopen=3`。可选的 BBR/fq：

```bash
sysctl -w net.core.default_qdisc=fq
sysctl -w net.ipv4.tcp_congestion_control=bbr
```

TCP Brutal 不是 mihomo 默认需要的内核模块；如要启用：

```bash
adb push dash/out/artifacts/brutal.ko /data/local/tmp/
adb shell su -c 'insmod /data/local/tmp/brutal.ko'
```

### 7. 未完成/限制

- **MPTCP 未启用**：`CONFIG_MPTCP=y`（含 IPv6 + diag）实测启动失败（花屏后
  看门狗复位），随后已用 `addrtype-only` 内核恢复。没有继续把 MPTCP 作为
  默认项；`mihomo` 配置必须 `inbound-mptcp: false`。如后续要追，建议单独
  做 MPTCP-only / 去 IPv6 子项的隔离构建。
- **Android auto-redirect 仅本机 IPv4 TCP**；IPv6 不覆盖。热点转发由 TUN
  auto-route + `service.sh` 的 FORWARD 放行覆盖（见 5.6），auto-redirect
  本身不处理转发。
- **手动运行 mihomo 时热点仍会被 tether 防火墙丢弃**：需要同样的 FORWARD
  放行规则；标准 KSU 模块已自动添加。
- **REDIRECT 本机 UDP 不可用**：nat REDIRECT 丢失原目的地址，mihomo 会
  收到 127.0.0.1:7892 并拒绝 loopback；UDP 用 TPROXY/TUN。
- **TPROXY TCP/IPv6 尚未形成可信实测结论**：veth/netns 测试环境自身 TCP
  路径异常；需要真实外部客户端（热点/另一台设备）复验。
- **只有 TUN 是完整覆盖模式**；TPROXY/REDIRECT 不能覆盖 ICMP 和所有
  TCP/UDP 场景。
- **TProxy 不会由 mihomo 自动装规则**（executor 的 Linux 判断）；需要手动
  iptables/ip rule。
- **nftables 未启用**：mihomo Android 分支显式选择 iptables；`route-address-set`
  在 Android 无效。
- **ipset/xt_set 未启用**：外部按国家/域名分流脚本可能需要。
- **brutalctl** 没有 Android 构建产物；v2 的 per-destination rules 需要
  `ip route congctl`，Android toybox 不保证支持。
- **自动进 fastboot 不是内核能保证的**：见
  [BOOT_PACKAGING.md](BOOT_PACKAGING.md) 的“启动失败与 fastboot”一节。

### 8. 复现命令

```bash
cd dash
make build                 # 当前 config（无 MPTCP）
make brutal                # 外部 tcp-brutal 模块
bash scripts/finalize.sh   # KCFI/638 模块/boot 封装
```

产物：

- `dash/out/artifacts/Image` `53aef1a9…`
- `dash/out/artifacts/boot.img` `0dc871a5…`
- `dash/out/artifacts/config` `9b586a24…`
- `dash/out/artifacts/brutal.ko` `7832a603…`（签名后 hash）
- KSU 模块：`handoff/mihomo_alpha.zip`（本地构建，不入库）

### 9. Alpha 子模块、应用遍历与 PGO（2026-10-30）

#### 9.1 未修改子模块

- `third_party/mihomo` 已加入为 git submodule，分支 `Alpha`，pin
  `ca8d7c41bf620dbe41c8d221f35dc5435216def5`；工作树干净，没有任何本地源码修改。
- `dash/versions.env` 增加 `MIHOMO_DIR` / `MIHOMO_COMMIT`。

#### 9.2 性能构建参数

`dash/scripts/build-mihomo.sh` 从子模块构建：

```text
CGO_ENABLED=0 GOOS=android GOARCH=arm64 go build \
  -tags with_gvisor -trimpath -buildmode=pie \
  -ldflags "-s -w -X ...Version=v1.19.33-alpha-ca8d7c4 ..."
```

收集 profile 后追加 `-pgo=<merged cpu profile>`。基线二进制
`63,897,896 B`；PGO 二进制 `64,028,968 B`，均已实机启动。

#### 9.3 应用遍历 + pprof 脚本

- 设备脚本：`dash/scripts/mihomo-app-loop.sh`
- 主机编排：`dash/scripts/profile-mihomo-apps.sh`
- 应用顺序：从 `cmd package query-activities` 的 launcher 列表与
  `dumpsys usagestats` 的 ACTIVITY_RESUMED 次数合并，按常用次数降序，
  取前 80 个候选。
- 每个包只启动一次；启动后 1s 检查 `mCurrentFocus`，只有目标包在前台才算
  成功；未前台/无 launcher 的包直接跳过，不重试。
- 成功前台的应用在**同一 5s 窗口内请求一次**
  `debug/pprof/profile?seconds=5`；profile 请求本身就是驻留时间，因此没有
  独立的无动作尾巴。脚本不 force-stop、不关闭应用窗口/小窗。
- 实测：目标 60，70 次尝试，60 成功，wall time 460s；理论
  `60*(5+1)=360s`，实际启动开销约 100s，作为余量。
- 60 个 5s profile 片段合并为 `dash/profiles/mihomo-alpha-cpu.pgo`
  （91 KiB）；合并后 `Duration=300.48s`，CPU samples=`47.25s`（15.72%），
  284 个节点；主要样本在 `rules/wrapper.Match`、进程解析
  (`component/process`)、netlink/syscall、TUN 连接处理，说明 profile 覆盖了
  TUN 代理主路径而不是纯空闲时间。
- `go tool pprof -top` 质量报告见
  `handoff/mihomo-profile-top.txt`；PGO 构建已使用该 profile。

#### 9.4 KSU 模块更新

- 模块版本见 [STATUS.md](../STATUS.md) / `module.prop`；本构建的
  `bin/mihomo` 已验证与 `handoff/mihomo-alpha-pgo` sha256 一致：
  `6486910e6427b7ccd9a4e702feaa8d600f788881ed392368fa8f836a04670ace`。
- 模块仍通过 `/data/adb/mihomo/config.yaml` 自动启动；TUN 开关完全由配置
  决定。service 只额外添加热点转发所需的 FORWARD 放行规则（5.6）。当前
  TUN 运行正常，`tcp_fastopen=3`。
- 当前配置文件 `log-level: silent`；启动时 mihomo 仍会打印少量初始配置
  日志，之后运行期不再增长。pprof 采集时需要临时改为 debug，脚本会恢复。

---

<a id="src-12"></a>
## 12. 仓库导航、子模块 pin 与资源索引

> 来源：[`docs/project/NAVIGATION.md`](../project/NAVIGATION.md) · 19434 字节 · SHA256 `7e1a69d00523f7fc7ae7172742b3104623acf13f17405c090d046f19c4189d93`
> 类别：仓库上下文 · 状态：仓库上下文（可能有过时状态）
> 注意：这是仓库地图，不是实时状态；若与 TEST_REPORT 冲突，以 TEST_REPORT 为准。

本文件是 `mikernel` 的仓库资源导航；文档总入口见
[docs/README.md](../README.md)。详细构建步骤见
[docs/kernel/README.md](README.md)，版本锁定见
[dash/versions.env](../../dash/versions.env)。缺口的逐项搜索结果见
[GAP_RESEARCH.md](../project/GAP_RESEARCH.md)，两个厂商模块的实测行为见
[DEVICE_MODULES.md](../project/DEVICE_MODULES.md)。

目标设备：`dash` / REDMI Turbo 5 Max（MT6991），stock `6.6.118-android15-8-gb9cc6ec16bc8-abogki536571621-4k`，GKI 分支 `android15-6.6`，KMI 字符串 `android15-8`，4K 页。本页只维护资源、pin 和资产位置；当前版本/产物/实机状态见 [docs/STATUS.md](../STATUS.md)，缺口见 [OPEN_ISSUES.md](OPEN_ISSUES.md)。部分章节保留早期调研痕迹，遇到冲突不要沿用旧状态。

> 大源码树（AOSP common、MiCode、CC 主内核）故意没有做成子模块，避免把几 GB 历史带进仓库；它们的浅克隆位置和上游地址在下文单独记录。

### 1. 子模块

以下子模块已加入 `.gitmodules` 和 git 索引。当前 clone 使用 `--depth 1`，但没有把 depth 写进 `.gitmodules`；新机器请用 `git clone --recurse-submodules --shallow-submodules` 或 `git submodule update --init --recursive --depth 1`。

| 路径 | 上游 | 分支 | 当前 pin | 用途 |
|---|---|---|---|---|
| [BakaSU](../../BakaSU) | https://github.com/Baka-SU/BakaSU.git | main | `6a9851e06ef5` | BakaSU/KSU 内核源码（`BakaSU/kernel`），当前内建 + SUSFS |
| [third_party/sukisu-patch](../../third_party/sukisu-patch) | https://github.com/SukiSU-Nova/SukiSU_patch.git | main | `4ee085a39e3c` | SukiSU 补丁集合；`other/zram` 下有 lz4k/lz4k_oplus/lz4kd 参考。**2026-11-30 上游组织从 `SukiSU-Ultra` 更名为 `SukiSU-Nova`**（GitHub 有重定向，`.gitmodules` 已改直链） |
| [third_party/susfs4ksu](../../third_party/susfs4ksu) | https://gitlab.com/simonpunk/susfs4ksu.git | gki-android15-6.6 | `27dd26e169d1` | SUSFS kernel patches；内核侧 SUSFS hook 调用点在 `dash/patches/010-bakasu-susfs/`，susfs.c/h 由本子模块安装 |
| [third_party/dash-droidspaces](../../third_party/dash-droidspaces) | https://github.com/lakitu12/kernel_dash_droidspaces.git | main | `f37e68b7179f` | dash 的 DroidSpaces/SukiSU 参考项目；`patches/os4-vendor-hooks` 在这里；实验性，README 已报告 call site bootloop |
| [third_party/hyperos-lz4kd](../../third_party/hyperos-lz4kd) | https://github.com/2108282/hyperos-lz4kd.git | main | `e58761a19874` | 小米 14 的 LZ4KD/自动切换参考；非 delta zram 实现 |
| [third_party/tcp-brutal](../../third_party/tcp-brutal) | https://github.com/HyNetworks/tcp-brutal.git | master | `d2397ff8bca0` | TCP Brutal v2.0.1 外部内核模块；`make brutal` 构建，GPL-3.0，按需 insmod |
| [third_party/nomount](../../third_party/nomount) | https://github.com/maxsteeel/nomount.git | v2.3.1 | `6849f00a342b` | NoMount VFS 路径重定向子系统；apply 时符号链接进 `fs/nomount`，`CONFIG_NOMOUNT=y` 内建（编译级验证，未实机验证） |
| [third_party/cc-dash-build](../../third_party/cc-dash-build) | https://github.com/Content-Creation-Club/android_kernel_xiaomi_dash_build.git | dash-w-oss | `627ef9ba0d31` | CC dash 的 repo manifest / Kleaf 构建脚本 |
| [third_party/cc-dash-device-modules](../../third_party/cc-dash-device-modules) | https://github.com/Content-Creation-Club/android_kernel_xiaomi_dash_device_modules.git | dash-w-oss | `94914f6bc83f` | dash DTS、`kernel/configs/dash*.config`、重实现的触摸/热管理/millet/mi_memory/UFS 模块源码 |
| [third_party/cc-dash-mtk-modules](../../third_party/cc-dash-mtk-modules) | https://github.com/Content-Creation-Club/android_kernel_xiaomi_dash_mtk_modules.git | dash-w-oss | `d3e32dcf9f67` | MediaTek camera/connectivity/GPU/等模块源码 |
| [third_party/cc-dash-bazel-rules](../../third_party/cc-dash-bazel-rules) | https://github.com/Content-Creation-Club/android_kernel_xiaomi_dash_bazel_mgk_rules.git | lineage-23.2 | `1573a08b7d6b` | CC dash Kleaf/MGK 构建规则 |
| [third_party/xiaomi-dada-closed-modules](../../third_party/xiaomi-dada-closed-modules) | https://github.com/klarnet2009/dada-closed-modules.git | main | `3c6328d3485a` | Xiaomi 15/SM8750 约 630 个闭源模块的**逆向重建源码**（146 模块，EQUIVALENT 103/PARTIAL 43，每模块带 `STATUS.md`）；`mi_wmark`/`mi_reclaim`/`dynamic_readahead`/`fault_report`/`vip_sched` 等接口与判定参考；大量模块标 DO NOT LOAD，仅读不刷（见 [FEATURES_SURVEY](FEATURES_SURVEY.md) 2026-11-28 节） |
| [third_party/xiaomi-opt_gki_kernel_android13-5.15](../../third_party/xiaomi-opt_gki_kernel_android13-5.15) | https://github.com/donothavename/opt_gki_kernel_android13-5.15.git | main | `4662b82f6205` | 5.15 GKI 的 OS4 内存/调度移植（`sew_mi_reclaim`/`sew_unfairmem`/`sew_scene_swappiness`/`sew_dynamic_readahead`/`kshrink_slabd`/`mi_rmap_efficiency`/`unionpower`/`ssg`）；本树已导出其所需 vendor hook |
| [third_party/xiaomi-chirunoneko-gki-5.15-modules](../../third_party/xiaomi-chirunoneko-gki-5.15-modules) | https://github.com/NikoRurQwQRuaaMeow/chirunoneko_gki_android13-5.15_kernel_module_opensource.git | chirunoneko_5.15-lts_vendor_modules_opensource | `96dd2f7849a8` | 小米特性**清单/命名情报**（Kconfig/defconfig 为主，源码被挖空，README 仅“滚木”）；用于按特性名反查真源码 |
| [third_party/mtk-device-modules-hikari](../../third_party/mtk-device-modules-hikari) | https://github.com/Project-Hikari-Liella/MTK_kernel_device_modules-50da8b3c19a331c676dcaa1334fa3b49e4b1a531.git | main | `430688007431` | **dash 实际的厂商 zram/内存后端源码（XRING）**：`drivers/block/zram/{zgroup,zgroup_wb,mctrl,xswapd,smart_cache}.c`，是 `zgroup_enable`/`memory.mctrl.*`/`memory.xswapd.*` 的真源码；`kernel/configs/dash.config` 也在此（`XRING_ZRAM_MEMCG(_WRITEBACK)/XSWAPD=y`，`MI_MEMORY_FREEZE=n`） |
| [third_party/xiaomi-venus-memcg](../../third_party/xiaomi-venus-memcg) | https://github.com/hushangda/android_kernel_xiaomi_sm8350_venus.git | main | `412a1fcc196a` | 小米 memcg 策略参考实现 + **官方 `Documentation/admin-guide/mm/xiaomi-memcg.rst` 协议文档**，精确解释 `mctrl.*` 与 `xswapd.*` 的取值/单位/协议（`mm/mi_memcg*.c`、`mm/mi_smart_cache.c`） |

> 小米官方 6.6 开源（`MiCode` bixi-v-oss，~30 GB）与 OneFeiFan pad6max（~200 MB）
> **不做子模块**，按需用 GitHub API 取单文件（MFZ/ExtM/mi_wmark 权威来源），pin 见
> `dash/versions.env` 末段。

#### 1.1 按需取码来源（不入子模块，2026-11-28 最后一轮搜索新增）

| 仓库 | 用途 | 规模 |
|---|---|---|
| [Pzqqt/android_kernel_xiaomi_marble](https://github.com/Pzqqt/android_kernel_xiaomi_marble) | **唯一公开的 XRING 补全源码**：`lib/lz4p/`（12 文件，含 NEON `.S`）+ `drivers/staging/kshrink_slabd/`；`lz4p.h` 头注明 X-Ring technologies | 2.4 GB，只取单文件 |
| [ShriHari33/mt6991-ufs-gear-lane](https://github.com/ShriHari33/mt6991-ufs-gear-lane) | MT6991 UFS `power_mode`/gear-lane 运行时切档 + W-LUN 唤醒修复 + G5 时钟分析（源码副本/PDF） | 4.7 MB，可取 `proposed/*.patch` |
| [OnePlusOSS/android_kernel_oneplus_mt6991](https://github.com/OnePlusOSS/android_kernel_oneplus_mt6991) | **官方 MT6991 6.6.118**（`mt6991_b_16.0.0_oneplus_ace5_ultra`），AOSP-vs-厂商对照；证明 XRING 非 MTK 通用 | 2.3 GB，按文件比对 |
| [oppo-source/android_kernel_oppo_mt6991](https://github.com/oppo-source/android_kernel_oppo_mt6991) | 官方 MT6991 6.6.30（Find X8 Pro），同上 | 2.2 GB，按文件比对 |
| [bocchi810/mt6991-kernel-ci](https://github.com/bocchi810/mt6991-kernel-ci) | MT6991 6.6.118 CI；`hybridswap_lpc` NULL-deref 的 kprobe 守卫思路（OPLUS 后端，dash 不适用） | 19 KB |
| [dongyanchen-dev/android_kernel_xiaomi_sm8850](https://github.com/dongyanchen-dev/android_kernel_xiaomi_sm8850) | 小米 17/K90 Pro Max GKI 构建器 + 约 60 个 f2fs/ufs/fscrypt/erofs/mglru 安全 backport | 1.2 MB |
| [liudaoziwa/mainline-mt6991](https://github.com/liudaoziwa/mainline-mt6991) | Linux 7.3 主线 MT6991 支持（观察） | 382 GB 量级源码，不克隆 |
| [localhosts-A/UniXNU-MT6991-Common](https://github.com/localhosts-A/UniXNU-MT6991-Common) | MT6991 硬件输入整理 `docs/hardware-inputs.md` + `dts/mt6991.dtsi`（XNU 方向） | 10 KB |
| [SHuiTU68/android_kernel_oplus_common](https://github.com/SHuiTU68/android_kernel_oplus_common) | OPLUS F2FS 移植（`F2FS_FS_DEDUP`/`COMPRESS_FIXED_OUTPUT`/`lz4armv8` NEON），6.6.114 | 255 GB 量级，按文件比对 |
| [DreamLin114514/KylinKernel_android_GKI5.15_kernel_common_Public](https://github.com/DreamLin114514/KylinKernel_android_GKI5.15_kernel_common_Public) | **唯一给出 `lz4asm`（EROFS LZ4 解压 NEON 加速）完整实现**：`drivers/module/xiaomi/lz4asm/` + `lib/lz4/lz4armv8/`；另有自建 kshrink_slabd/vip_sched/touch_boost/unionpower 与 `r3_audit` LSM | 2.5 GB；`--depth 1 --filter=blob:none` 仅 2.6 MB，稀疏取 `drivers/module lib/lz4` |

> 详见 [FEATURES_SURVEY.md](FEATURES_SURVEY.md) 末节与
> [UPSTREAM_NOTES_REVIEW.md](UPSTREAM_NOTES_REVIEW.md) §7.5。

注意：CC 的 device modules 中很多厂商模块是**反汇编/逆向重实现**，不是原厂源码；README 明确写“it compiles doesn't mean it works”，且**不要直接刷到 HyperOS 上**。只作为接口/实现参考。

> **2026-11-21：Content-Creation-Club 全部仓库（4 个子模块 + 主内核树）已
> 404/私有化，无法重新获取。** 上表 pin 的 commit 与本地浅克隆是唯一副本，
> `scripts/upstream-check.sh` 会持续报告 (unreachable)。如需异地备份，对
> `third_party/cc-dash-*` 子模块做 git bundle。

### 2. 大源码树（非子模块，浅克隆/本地）

| 路径 | 上游 | pin / 分支 | 用途 |
|---|---|---|---|
| [dash/src/aosp/common](../../dash/src/aosp/common) | https://android.googlesource.com/kernel/common | 跟随 `android15-6.6` 分支，pin `a5c942b8c5be461264ec25e7893e53fda4144a3a`（6.6.144-r01） | 当前自编内核源码；`dash/versions.env` 固定 commit，`AOSP_UPDATE=1 make source` 刷新 |
| [dash/src/micode-kernel](../../dash/src/micode-kernel) | https://github.com/MiCode/Xiaomi_Kernel_OpenSource.git | `2d28e280ea36` / `dash-w-oss`（6.6.89） | 官方公开 dash 参考源码；`mm/memfd-ashmem-shim*` 来源 |
| [dash/src/MTK_kernel_device_modules](../../dash/src/MTK_kernel_device_modules) | https://github.com/MiCode/MTK_kernel_device_modules.git | `9c62564` / `dash-w-oss` | 官方公开 dash DTS/device modules 参考 |
| [dash/src/MTK_kernel_modules](../../dash/src/MTK_kernel_modules) | https://github.com/MiCode/MTK_kernel_modules.git | `8c88cf7` / `dash-w-oss` | 官方公开 MTK camera/WiFi 等模块参考 |
| [dash/toolchains/clang-prebuilt](../../dash/toolchains/clang-prebuilt) | https://android.googlesource.com/platform/prebuilts/clang/host/linux-x86 | `main-kernel` @ `74fa19d5` | AOSP clang r614150（23.0.1，2026-11-23 快照），当前构建链；`CLANG_UPDATE=1 make toolchain` 刷新 |
| `/tmp/cc_dash_tree`（临时） | https://github.com/Content-Creation-Club/android_kernel_xiaomi_dash.git | `86b65f8476c7` / `dash-w-oss`（6.6.144） | CC 主内核参考；2.8GB。**上游已 404（2026-11-21），无法再取** |

大源码树的更新方式：

```bash
# AOSP common（脚本）
cd dash
bash scripts/sync-aosp.sh
# 或手工
git -C src/aosp/common fetch --depth=1 origin android15-6.6
git -C src/aosp/common checkout --detach <commit>

# MiCode 参考树（不要拉完整历史）
git clone --depth=1 --filter=blob:none --no-checkout \
  -b dash-w-oss https://github.com/MiCode/Xiaomi_Kernel_OpenSource.git dash/src/micode-kernel

# CC 主内核：上游已 404（2026-11-21），无法再克隆；本地浅克隆若已丢失，
# 参考价值只能靠 third_party/cc-dash-* 子模块的 bundle 备份。
```

### 3. 原厂设备审计资产

全部在 [dash/out/device-audit](../../dash/out/device-audit)。手机侧只在 `/data/local/tmp/dash-audit` 写文件；分区只读 `dd`，没有写分区。

| 路径 | 内容 |
|---|---|
| [phone-dump](../../dash/out/device-audit/phone-dump) | 201MB 原厂审计包：`boot_b.img`、`init_boot_b.img`、`vendor_boot_b.img`、`dtbo_b.img`、`vbmeta_b.img`、`stock.config.gz`、`stock.kallsyms`、`getprop.txt`、`lsmod.txt`、`dmesg.txt`、模块 tar；[SHA256SUMS](../../dash/out/device-audit/phone-dump/SHA256SUMS) |
| [stock.config](../../dash/out/device-audit/stock.config) | 原厂完整 config（2259 项） |
| [config.diff](../../dash/out/device-audit/config.diff) | 原厂 config 与当前产物 config 的差异 |
| [stock.kallsyms](../../dash/out/device-audit/stock.kallsyms) | 原厂符号/导出名（地址被 kptr 限制为 0） |
| [vendor_ramdisk_root](../../dash/out/device-audit/vendor_ramdisk_root) | `vendor_boot` 解包：275 个厂商模块 + DTB 等 |
| [vendor_modules](../../dash/out/device-audit/vendor_modules) | `vendor_dlkm` 的 289 个模块 |
| [system_modules](../../dash/out/device-audit/system_modules) | `system_dlkm` 的 78 个模块 |
| [micode-memfd](../../dash/out/device-audit/micode-memfd) | MiCode `memfd-ashmem-shim` 源码副本 |

当前原厂 boot 布局（`_b`）：`boot_b` 64MB/header v4/kernel 17,317,780B；`init_boot_b` ramdisk 3,301,406B；`vendor_boot_b` vendor ramdisk 63,506,233B + DTB 536,161B。只备份了 active `_b`；`boot_a`/`init_boot_a`/`vendor_boot_a`/`dtbo_a`/`vbmeta_a` 及 `vbmeta_system/vendor` 尚未收集。

### 4. 构建、补丁、产物

| 路径 | 用途 |
|---|---|
| [docs/kernel/README.md](README.md) | dash 构建/更新流程 |
| [docs/kernel/DEV_NOTES.md](DEV_NOTES.md) | 仓库开发笔记合并版（自动生成，给 LLM 的避坑包；`make notes` 重新生成） |
| [dash/versions.env](../../dash/versions.env) | AOSP / BakaSU / SUSFS / clang 版本锁定 |
| [dash/Makefile](../../dash/Makefile) | `deps/toolchain/source/patches/config/build` 入口 |
| [dash/scripts](../../dash/scripts) | 源码同步、补丁、配置、构建脚本 |
| [dash/patches](../../dash/patches) | 按特性分目录的补丁系列（`series` 是唯一应用顺序；bakasu-susfs / vendor-ko-compat / vendor-hooks-os4 / memfd-shim / lz4kd-zram / f2fs / erofs / dash-misc）；SUSFS 文件 apply 时从 `third_party/susfs4ksu` 安装，仓库不存副本 |
| [dash/out/artifacts](../../dash/out/artifacts) | 构建产物目录（本地生成，gitignored）：`Image`、`Image.lz4`、`boot.img`、`vmlinux`、`System.map`、`config`、`brutal.ko`、`BUILD_INFO`、`SHA256SUMS`；当前实际版本/哈希见 [docs/STATUS.md](../STATUS.md)，本页不固定版本 |

当前产物版本、哈希和验证结论见 [docs/STATUS.md](../STATUS.md)；证据见
[docs/kernel/TEST_REPORT.md](TEST_REPORT.md)，本页不重复。

### 5. 按任务导航

- 想让 agent/LLM 接手：先读根目录 [AGENTS.md](../../AGENTS.md) 和 [docs/STATUS.md](../STATUS.md)；`DEV_NOTES.md` 是生成物，不是当前状态的权威来源。
- 想构建/更新内核：从 [docs/kernel/README.md](README.md) 开始，版本改 [dash/versions.env](../../dash/versions.env)。
- 想恢复原厂 boot/kernel：用 [phone-dump](../../dash/out/device-audit/phone-dump) 里的 `boot_b.img` 等；不要碰 `lk`。
- 想改 BakaSU/KSU：看 [BakaSU/kernel](../../BakaSU/kernel)；6.6.118 时代的拆分补丁已删（git 历史保留）。
- 想改 SUSFS：看 [third_party/susfs4ksu](../../third_party/susfs4ksu)（`kernel_patches/`，apply 时直接安装）；BakaSU 三参数 `ksu_handle_sys_read` 的适配在 `dash/patches/010-bakasu-susfs/`。
- 想研究 lz4kd/zram：看 [third_party/sukisu-patch/other/zram](../../third_party/sukisu-patch/other/zram)、[third_party/hyperos-lz4kd](../../third_party/hyperos-lz4kd)；当前结论是 delta 未真正接入 zram。
- 想找 dash DTS / 原厂模块接口：看 [third_party/cc-dash-device-modules](../../third_party/cc-dash-device-modules)，尤其是 `arch/arm64/boot/dts/mediatek/dash*`、`kernel/configs/dash*.config`、`drivers/ufs/`、`drivers/input/touchscreen/`、`drivers/misc/xiaomi/`。这些是逆向重实现，不是 stock 源码。
- 想找 OS4 vendor hooks：看 [third_party/dash-droidspaces/patches/os4-vendor-hooks](../../third_party/dash-droidspaces/patches/os4-vendor-hooks)；上游 README 报告过 full call site bootloop，但本仓库完整 13-hook + 全调用点镜像已实机启动，冲突时以 [docs/kernel/TEST_REPORT.md](TEST_REPORT.md) 为准。
- 想走 CC 的 Kleaf 构建：看 [third_party/cc-dash-build/default.xml](../../third_party/cc-dash-build/default.xml) 和 [third_party/cc-dash-bazel-rules](../../third_party/cc-dash-bazel-rules)。

### 6. 更新与 clone 规则

```bash
# 新机器拉本项目 + 子模块（浅）
git clone --recurse-submodules --shallow-submodules <mikernel-url>
# 或已有仓库
git submodule update --init --recursive --depth 1

# 只更新某个子模块到其分支（会移动 pin，需手动 review）
git submodule update --remote --merge third_party/susfs4ksu
```

- 子模块 pin 以 `git submodule status` 为准；不要在生产构建里随意 `--remote`。
- AOSP、MiCode、CC 主内核等大源码树用浅克隆，不放进子模块；只保留路径和 pin。
- `dash/src`、`dash/toolchains`、`dash/out` 已在 `dash/.gitignore` 中忽略。

### 7. 缺口与安全边界

- 当前缺口、风险和性能排序只在 [OPEN_ISSUES.md](OPEN_ISSUES.md) 维护；本页不复制状态。
- 原厂精确源码不存在：stock `6.6.118` commit `b9cc6ec16bc8` 不是 AOSP tag；MiCode 公开分支是 `6.6.89`，CC 树是 LineageOS 方向的逆向重实现。不要把它们当 stock 等价源码，也不要把 CC 产物直接刷到 HyperOS。
- 只备份了 active `_b` boot 链；全机救砖资产（`lk`、`super`、system/vendor 等）没有收集；不要写 `lk`/`super`/用户数据。
- `node_cache` 的 6.12 API 重实现不是 stock 原始源码，当前不参与构建；详见 [NODE_CACHE_SOURCE.md](NODE_CACHE_SOURCE.md)。

### 8. 上游参考

- AOSP kernel common：https://android.googlesource.com/kernel/common
- AOSP 6.6.118 tag：https://android.googlesource.com/kernel/common/+/refs/tags/android15-6.6-2026-01_r1
- BakaSU：https://github.com/Baka-SU/BakaSU
- SUSFS4KSU：https://gitlab.com/simonpunk/susfs4ksu
- SukiSU patches：https://github.com/SukiSU-Ultra/SukiSU_patch
- dash DroidSpaces 参考：https://github.com/lakitu12/kernel_dash_droidspaces
- HyperOS LZ4KD 参考：https://github.com/2108282/hyperos-lz4kd
- CC dash 主内核：https://github.com/Content-Creation-Club/android_kernel_xiaomi_dash （已 404，2026-11-21）
- MiCode dash：https://github.com/MiCode/Xiaomi_Kernel_OpenSource/tree/dash-w-oss
- MiCode 6.6.118（其他设备）：https://github.com/MiCode/Xiaomi_Kernel_OpenSource/tree/mist-w-oss
- Mi15 6.6.118 参考（含 stock config/构建脚本）：https://github.com/Re-s/Mi15-Droidspaces-Kernel
- dash 6.6.118 完整 dump（参考，不下载）：https://github.com/oss-dash/poco_dash_dump
- AOSP clang prebuilt：https://android.googlesource.com/platform/prebuilts/clang/host/linux-x86

---

<a id="src-13"></a>
## 13. 缺口调研台账：公开源码/近似来源/结论

> 来源：[`docs/project/GAP_RESEARCH.md`](../project/GAP_RESEARCH.md) · 11213 字节 · SHA256 `a95c3f64dba715f00b9fe08f38b2f9eeea3250f7a19fa9e638d0048e438088d3`
> 类别：仓库上下文 · 状态：仓库上下文（可能有过时状态）
> 注意：这是检索台账，不是构建状态；2026-10-30 状态追加在文末，部分链接只记录未下载。

目标：逐个查清 stock 6.6.118 相关缺口，优先找可直接使用的源码；沾边但不精确的链接只记录，不下载。检索时间：2026-10-29；实现状态更新：2026-10-30（见文末）。

检索方式：WebSearch（多组中英文关键词）、GitHub repo/code/commit search、Sourcegraph、GitLab API、Gitee API、MiCode 分支扫描、本地源码树核对。

### 1. 原厂 6.6.118 精确源码

#### 结论

**没有找到 dash 的精确厂商 6.6.118 源码。** 公开的最佳替代是 AOSP `android15-6.6-2026-01_r1`（6.6.118），再叠加原厂 config 和可获得的补丁。

#### 找到的精确/近似基线

| 来源 | 内容 | 判断 |
|---|---|---|
| [AOSP android15-6.6-2026-01_r1](https://android.googlesource.com/kernel/common/+/refs/tags/android15-6.6-2026-01_r1) | 6.6.118 GKI 源基线 | 精确 6.6.118 上游，不是 dash 厂商树 |
| [Re-s/Mi15-Droidspaces-Kernel](https://github.com/Re-s/Mi15-Droidspaces-Kernel) | 明确写 stock `6.6.118-android15-8-gb9cc6ec16bc8-abogki536571621-4k`；含 stock config、boot 构建脚本、DroidSpaces 补丁 | **高价值参考**，不是 dash 源码 |
| [MiCode `mist-w-oss`](https://github.com/MiCode/Xiaomi_Kernel_OpenSource/tree/mist-w-oss) | Xiaomi 6.6.118 源，另一个设备（REDMI Note 17/POCO M8 Power 5G） | 6.6.118 源候选，但不是 dash，也没有 Xiaomi F2FS 特性 |
| [MiCode `dada-v-oss`](https://github.com/MiCode/Xiaomi_Kernel_OpenSource/tree/dada-v-oss) | 6.6.30，Xiaomi 15/15 Pro | 版本太旧，不适用 |
| [android-kernels/xiaomi-dash-w-oss](https://github.com/android-kernels/xiaomi-dash-w-oss) | MiCode `dash-w-oss` 的镜像，6.6.89 | 旧版本镜像，不是 6.6.118 |
| [MiCode `dash-w-oss`](https://github.com/MiCode/Xiaomi_Kernel_OpenSource/tree/dash-w-oss) | 6.6.89，dash 官方公开源 | 公开版本落后于设备实际 6.6.118 |

#### 沾边线索（只记录，不下载）

- [ghostlock-app README_ZH](https://github.com/YuKongA/ghostlock-app/blob/main/README_ZH.md)：把 `6.6.118-android15-8-gc44b714366cc` 映射到 REDMI K80 Pro / Turbo 5 Max / POCO X8 Pro Max / Xiaomi Pad 7 Ultra；只是版本映射，不是源码。
- [CC dash 主内核](https://github.com/Content-Creation-Club/android_kernel_xiaomi_dash)：6.6.144 LineageOS 方向，不是 stock 6.6.118。
- [donyanchen/android_kernel_xiaomi_sm8850](https://github.com/donyanchen/android_kernel_xiaomi_sm8850)：6.12 设备配置/补丁，不是 6.6.118 源。

### 2. Xiaomi F2FS/EROFS/hybrid 实现

#### 结论

**没有找到公开源码。** 只找到配置项、符号和二进制，找不到 `XIAOMI_ENHANCED_IOSTAT`、`XIAOMI_EROFS_IOSTAT`、`F2FS_VIP_FILE`、`F2FS_FS_HYBRID_UFS`、`BLOCK_HYBRID_UFS` 的实现。

#### 已确认的配置存在

- [Re-s stock 6.6.118 config](https://github.com/Re-s/Mi15-Droidspaces-Kernel/blob/main/docs/stock-6.6.118-android15-8.config)：全部包含上述选项。
- 我们设备 dump 的 [stock.config](../../dash/out/device-audit/stock.config) 同样包含。
- CC device modules 和 MiCode 分支的 Kconfig 里没有这些选项，说明实现不在这些公开树的当前分支。

#### 检索结果

- GitHub code search：只命中 `ikconfig`/`*.config`、DroidSpaces 配置、CC 配置；没有源码。
- Sourcegraph（含 forks/archived）：`f2fs_hw_support_hybrid`、`f2fs_vip_bsearch`、`erofs_iostat_update`、`device_hybrid_capable` 均无匹配。
- GitHub code search 的 `erofs_iostat_update` 只命中 OnePlus/LineageOS 的 `vendor_hooks.c`、`fs/erofs/zdata.c`，不是 Xiaomi IOSTAT 实现。
- MiCode 全分支扫描：`dash-w-oss`、`dada-v-oss`、`mist-w-oss` 等都没有这些 Kconfig/源码；`mist-w-oss` 虽然 SUBLEVEL=118，但 F2FS/EROFS 特性为 0。
- 中文搜索只命中 F2FS/EROFS 通用介绍，没有 Xiaomi 私有实现。

#### 沾边链接（只记录，不下载）

- [Re-s config](https://github.com/Re-s/Mi15-Droidspaces-Kernel/blob/main/docs/stock-6.6.118-android15-8.config)
- [donyanchen sm8850](https://github.com/donyanchen/android_kernel_xiaomi_sm8850)（6.12 配置/补丁）
- [klarnet2009/dada-closed-modules](https://github.com/klarnet2009/dada-closed-modules)（closed-module/struct-layout 文档）
- [hgn284/xiaomi_17pro_max_sm8850](https://github.com/hgn284/xiaomi_17pro_max_sm8850)、[Apr-YT/gg-rwproc33-driver](https://github.com/Apr-YT/gg-rwproc33-driver)、[wfqefwqf/share-poc-XRing-O1](https://github.com/wfqefwqf/share-poc-XRing-O1)：只有 stock config/日志。

### 3. node_cache.ko / os_cpu_qi.ko 源码

#### 结论

**没有公开的原厂 6.6.118 源码。** 只有 stock 二进制、符号依赖和 OS4 hooks 补丁；没有找到厂商实现或等价重写。

2026-11-03 用户提供了一份 827 行、面向 6.12 API 的 `node_cache.c` 重实现，已原样保存到
[`dash/vendor-src/node_cache/node_cache.c`](../../dash/vendor-src/node_cache/node_cache.c)。
它与 stock 6.6.118 二进制存在低内存保护、node 校验、非回收失效等差异，
**不是原厂源码**；对照和 6.6.143 适配清单见
[NODE_CACHE_SOURCE.md](NODE_CACHE_SOURCE.md)。当前设备仍运行 stock 模块。

#### 已确认

- 设备 stock 模块：`node_cache.ko`（F2FS node cache，依赖 5 个 tracepoint + LZ4）、`os_cpu_qi.ko`（QoS，依赖 40 个 tracepoint）。
- `node_cache` 的 5 个 hook 为 `do_new_mount_fc`、`filemap_get_folio_end`、`put_super`、`remove_mapping`、`remove_mapping_failed`；用户提供的重实现与这些原型一致。
- [dash-droidspaces os4-vendor-hooks](https://github.com/lakitu12/kernel_dash_droidspaces/tree/main/patches/os4-vendor-hooks) 只补 hook 注册/调用点，不含这两个模块源码；作者报告 full call site bootloop。
- MiCode/CC/DroidSpaces 源码树中没有 `node_cache`/`os_cpu_qi` 路径。

#### 沾边链接（只记录，不下载）

- [lakitu 的 os4-vendor-hooks](https://github.com/lakitu12/kernel_dash_droidspaces/tree/main/patches/os4-vendor-hooks)
- [CC device_modules](https://github.com/Content-Creation-Club/android_kernel_xiaomi_dash_device_modules)：有 touch/thermal/millet/UFS 等重实现，没有这两个模块。
- 我们设备的 [node_cache.ko](../../dash/out/device-audit/vendor_ramdisk_root/lib/modules/node_cache.ko) 和 [os_cpu_qi.ko](../../dash/out/device-audit/vendor_modules/modules/os_cpu_qi.ko)：stock 二进制，仅用于 ABI/依赖分析。

### 4. UFS 与固件/设备 dump

#### 4.1 UFS 官方源码：找到

[MiCode/MTK_kernel_device_modules `dash-w-oss`](https://github.com/MiCode/MTK_kernel_device_modules/tree/dash-w-oss) 的 `drivers/ufs/` 有 37 个文件，包括：

- `ufs-mediatek-ise.c/.h`
- `ufs-mediatek-dbg.c/.h`
- `ufs-mediatek-mbrain.c`
- `ufs-mediatek-mimic.c`
- `ufs-mediatek-perf.c`
- `ufs-mediatek-rpmb.c`
- `ufs-mediatek-sysfs.c`
- `ufs-mediatek.c/.h`
- `vendor/ufsfeature.c`、`ufshid.c`、`ufsringbuf.c`、`ufsshpb.c`、`ufstw.c` 等

这是**官方公开 UFS 源码**，可替代 CC device modules 里的逆向版 `ufs-mediatek-ise`。本地位置：[dash/src/MTK_kernel_device_modules](../../dash/src/MTK_kernel_device_modules) 下的 `drivers/ufs`（当前 blobless，按需 sparse checkout）。

#### 4.2 dash 完整 dump：找到，未下载

以下是**同代号 dash 的完整设备 dump**，不是源码；可作为 boot_a、stock kernel、DTB、kallsyms、vendor/system 模块的补充。都只记录，不下载。

| 仓库 | 系统/内核 | 内容 |
|---|---|---|
| [oss-dash/poco_dash_dump](https://github.com/oss-dash/poco_dash_dump) | OS3.1 / **6.6.118** / POCO dash | `boot/kernel` 36.8MB、`boot.elf` 42MB、`boot/dtb`、`boot/dts`、`ikconfig`、`kallsyms.txt`、`boot.img.aa/.ab`、`init_boot`、`vendor_boot`、`system_dlkm`、`vendor_dlkm`、`aosp-device-tree` |
| [xiaomi-mt6991/poco_dash_dump](https://github.com/xiaomi-mt6991/poco_dash_dump) | OS3.1 / 6.6.118 | 同上结构（另一个 dump） |
| [HexaUnion/redmi_dash_dump](https://github.com/HexaUnion/redmi_dash_dump) | OS3.1 / 6.6.118 | boot/init_boot/vendor_boot/dtbo、ikconfig、kallsyms、system/vendor |
| [xiaomi-dash-dev/redmi_dash_dump](https://github.com/xiaomi-dash-dev/redmi_dash_dump) | OS3.0 / **6.6.89** | 旧版完整 dump；含 boot/vendor_boot 分卷、ikconfig、kallsyms |
| [ONFIX dash 教程/ROM](https://onfix.cn/course?bid=1&mid=30095) | OS3.0.x | boot/init_boot 资源索引；需付费下载 |

`oss-dash` 的 `aosp-device-tree/BoardConfig.mk` 还确认了 dash boot 布局：header v4、kernel base `0x7fff8000`、页大小 4096、boot 64MB、init_boot 8MB、vendor_boot 64MB、super 9.1GB；这和我们从手机读到的布局一致。

#### 4.3 固件/完整 dump 的价值

- 可补 active `_b` 之外的 `boot_a`/`init_boot_a`/`vendor_boot_a` 等资产；
- `boot.elf`/`kallsyms.txt` 可补 stock ABI/符号分析（不提供源码）；
- `boot/dtb`、`boot/dts` 可补 dash 设备树；
- `vendor_dlkm`/`system_dlkm` 可补另一版 stock 模块；
- **不能**补 F2FS/EROFS/hybrid 源码或 `node_cache`/`os_cpu_qi` 源码。

### 5. 仍缺 / 下一步

仍然缺失：

- dash 精确 6.6.118 **厂商源码**（公开只有 AOSP tag、MiCode 6.6.89、mist 6.6.118 其他设备）。
- `XIAOMI_ENHANCED_IOSTAT`、`XIAOMI_EROFS_IOSTAT`、`F2FS_VIP_FILE`、`F2FS_FS_HYBRID_UFS`、`BLOCK_HYBRID_UFS` 实现源码。
- `node_cache.ko`、`os_cpu_qi.ko` 源码。
- boot_a/另一槽位、lk/super、完整固件（dump 仓库可补部分，但未下载）。

建议：

1. 以 AOSP `android15-6.6-2026-01_r1` + 设备 stock config 为主基线；`mist-w-oss` 可作为 6.6.118 源参考。
2. 从 MiCode `MTK_kernel_device_modules` sparse 取 `drivers/ufs`，替代 CC 逆向 UFS。
3. 如必须补 boot_a/stock kernel/DTB，优先只拉 `oss-dash/poco_dash_dump` 的 `boot/`、`boot/dtb`、`ikconfig`、`kallsyms.txt`，不要拉整个 6.8GB 仓库。
4. F2FS/EROFS/hybrid 和 `node_cache`/`os_cpu_qi` 没有公开原厂源码；当前是行为级/接口级实现，不能声称与 stock 逐行等价。`node_cache` 另有一份用户提供的 6.12 API 重实现可用于对照，但不是原厂 6.6.118 源码。剩余差异需要原厂源码、二进制反推或接受功能缺失。

#### 2026-10-30 实现状态更新

- **已做**：AOSP 6.6.118 + stock config + BakaSU/SUSFS + 13 个 OS4 hooks；
  真机启动；F2FS 增强 iostat 单开关语义；`f2fs_fault_report`；
  `fs/f2fs/lock.c`、`f2fs_lock_elapsed_time`、`f2fs_priority_uplift/restore`
  和 4 个 lock sysfs；F2FS VIP 的 hook + 保守 fallback。真机已验证
  uplift/restore、lock elapsed、VIP 计数增删和开关清零。
- **已补**：stock core tracepoint 1860/1860 对齐（51 个 hook、44 个调用点、
  2 个 LZ4 事件）；GKI dynamic task_struct；F2FS `gc_lock` 全部调用点接入
  lock trace wrapper。
- **仍缺**：hybrid UFS、EROFS per-device iostat、SCSI fastdiscard、UFS
  官方 37 文件源。`/proc/iostat_enhance` 经复核不是 dash stock ABI。
- **仍无**：dash 精确 6.6.118 厂商源码；上述实现是行为级/等价路径，不是原厂
  源码逐行复刻。当前运行状态以 [TEST_REPORT](TEST_REPORT.md) 和
  [OPEN_ISSUES](OPEN_ISSUES.md) 为准。

---

<a id="src-14"></a>
## 14. node_cache / os_cpu_qi 的 stock 行为调查

> 来源：[`docs/project/DEVICE_MODULES.md`](../project/DEVICE_MODULES.md) · 6425 字节 · SHA256 `be88517535c691389f2557ad66716512252613486940ddbfee186a5f481914af`
> 类别：仓库上下文 · 状态：仓库上下文（可能有过时状态）
> 注意：数值是 stock 运行态历史值；当前自编内核的实测值见 TEST_REPORT §8。

> **定位：stock 运行态观察（2026-10-29），不是当前自编内核的实时快照。**
> 文中的 `cur_cnt/cur_bytes` 等是 stock 启动后的历史值；当前 #29 内核的实测值见
> [TEST_REPORT §8](TEST_REPORT.md#8-真机运行验证)。公开的原厂
> 6.6.118 源码仍未找到；2026-11-03 用户提供了一份 827 行、面向 6.12 API 的
> `node_cache` 重实现，已保存到
> [`dash/vendor-src/node_cache/node_cache.c`](../../dash/vendor-src/node_cache/node_cache.c)，
> 它**不是** stock 原始源码。静态对照和 6.6.143 适配清单见
> [NODE_CACHE_SOURCE.md](NODE_CACHE_SOURCE.md)。

调查方式：设备 `adb shell su` 只读检查（sysfs/proc/tracefs、模块状态、slab、dmesg）+ 电脑侧模块 ELF 的符号/字符串分析。没有写任何分区。以下仍是对 stock 二进制和运行时状态的推断；用户提供的重实现只用于对照，当前设备继续运行 stock 模块。

### node_cache

#### 运行时状态

- 已加载，`refcnt=0`，无 holders；依赖 `zsmalloc`。
- `/sys/kernel/node_cache/` 实测：
  - `max_bytes = 41943040`（40MB 上限）
  - `cur_cnt = 35051`
  - `cur_bytes = 13231761`（约 12.6MB 压缩数据）
  - `comp_enable = 1`
  - `comp_ratio = 50`
  - `swapin_cnt = 96433`
  - `invalid_cnt = 3`
  - `shrink_cnt = 0`
  - `reclaim_policy = 0`
  - `total_ram_mb = 15206`
  - `lowmem_mode = 0`
  - `avail_low_wmark_mb = 500`
  - `shrink_wmark = 75`
  - `trace_enable = 0`
- slab：`node_cache_entry` 35637/50560 objects，object size 32B；约 1.1MB 活跃元数据（加 slab 约 1.6MB）。
- 模块自身 coresize 36KB。

#### 从符号/字符串可确认的行为

- 模块描述：`node cache for f2fs`，作者 `qiwenjie@xiaomi.com`，GPL v2，依赖 zsmalloc。
- 关键函数：`node_cache_attach`、`node_cache_lookup_locked`、`node_cache_compress_folio`、`node_cache_decompress_folio`、`node_cache_valid_node_data`、`node_cache_shrink_*`、`node_cache_put`。
- 使用 hook：`do_new_mount_fc`、`filemap_get_folio_end`、`put_super`、`remove_mapping`、`remove_mapping_failed`。
- 依赖 LZ4（模块未定义 `LZ4_compress_default` / `LZ4_decompress_safe` 等），以及 zsmalloc pool。

#### 实际作用判断

它是一个 **F2FS node 页的压缩缓存层**：

1. 在 F2FS 挂载时 attach；
2. 当 node folio 即将从 page cache 移除/回收时，压缩后放进 zsmalloc 池，而不是直接丢弃；
3. 再次访问 node 页时从压缩池解压回 page cache；
4. 有 shrinker、低内存水位、压缩比例、回收策略和 trace 开关；
5. 当前 35k 条目、约 12.6MB 压缩数据、96k 次 swapin，说明它确实在工作，而不是空模块。

收益是**节省 F2FS 元数据占用的物理内存/减少重新读 UFS**；代价是压缩/解压 CPU 开销。它不直接提升文件读写带宽。

### os_cpu_qi

#### 运行时状态

- 已加载，`refcnt=4`；holders：`cpq`、`mi_reclaim`、`os_cpu_qs`、`task_turbo`。
- 依赖：`os_cpu_perf_actuator`、`vip_sched`、`plat_common`。
- `/sys/kernel/qos_inherit/inherit_enable = QI_ENABLE: 1`
- `/sys/kernel/qos_sched/sched_enable = QS_ENABLE: 1`
- `/sys/kernel/qos_sched/rt_prio`：`ui prio: 98`、`render prio: 98`
- `/proc/sys/kernel/xr_qos/`：
  - `mutex_normal_opt_spin_time_ns = 60000`
  - `mutex_qos_opt_spin_time_ns = 100000`
- `qos_inherit_events` 下的 tracepoint 当前全部 `enable=0`（未开启采样）。

#### 从符号/字符串可确认的行为

- 模块描述：`MI QOS inherit Driver`，作者 `Shaohua Fan <fanshaohua@xiaomi.com>`，GPL v2。
- 关键函数：`qi_set_qos`、`qi_get_qos_by_tid/pid`、`get_static_qos_lvl`、`get_proc_static_qos_lvl`、`get_qos_lvl`、`is_qos_task`、`kern_qi_set_qos`。
- 继承路径：`binder`、`mutex`、`rwsem`、`percpu-rwsem`、`futex`、`fuse`、`rcu`；每个都有 `inherit/uninherit`、`iter_*`、`do_*` 逻辑。
- tracepoint：`qos_inherit_events` 下有 `qi_set_qos`、`qi_get_qos_by_tid/pid`、binder set/restore/proc transaction/buffer release、mutex/rwsem/futex/fuse/rcu inherit/uninherit、iter、GPU blocked/unblocked、free task 等。
- 依赖 `os_cpu_perf_actuator` / `vip_sched` / `plat_common`，说明它不是单独调频，而是把 QoS 等级交给 Xiaomi/MTK 的 CPU 性能控制链。

#### 实际作用判断

它是一个 **QoS 继承与调度提升引擎**：

1. 用户态（Xiaomi 框架/服务）通过 `qi_set_qos` 给任务设置 static/dynamic QoS 等级；
2. 任务在 binder、mutex、rwsem、percpu-rwsem、futex、fuse、RCU 上阻塞/被唤醒时，把 QoS 临时继承给锁持有者或对端任务；
3. 通过 `os_cpu_perf_actuator`、`vip_sched`、`plat_common` 提升 CPU 调度/频率/优先级；
4. `qos_sched` 给 UI/render 设置 RT 优先级 98，`qos_inherit` 开关当前都启用；
5. 任务释放/唤醒/退出时 uninherit，避免永久提升。

它优化的是**锁竞争、binder/FUSE 跨进程、UI/render 的尾延迟**，不是通用省电机制；boost 会消耗额外 CPU/功耗。当前 `refcnt=4`、多个 holder 说明系统里有实际使用链。

### 对我们自编内核的意义

- 两者都不是开机必需；但缺失对应 hook 会让 stock 模块加载失败（`node_cache` 需要 4 个新 hook + LZ4；`os_cpu_qi` 需要 9 个新 hook，以及大量 AOSP 已有 hook）。
- 当前 6.6.118 + BakaSU 构建已导出 13 个 hook 和 LZ4，KCFI
  13/13 通过，真机加载 `node_cache`/`os_cpu_qi`；完整 hook 调用点仍需在压力、
  suspend/resume 和异常退出路径持续验证。
- 公开的原厂源码仍未找到；2026-11-03 用户提供的重实现只用于静态对照，不能据此声称与 stock 等价重写。
- 如果只想保证开机和基本功能，可以先不带这两个模块的厂商 hook；如果要在 HyperOS 下保留它们的性能/内存行为，必须保证 hook 原型和调用点安全，且注意 `node_cache` 的压缩 CPU 成本与 `os_cpu_qi` 的 boost 功耗。

### 证据位置

- 模块二进制：[node_cache.ko](../../dash/out/device-audit/vendor_ramdisk_root/lib/modules/node_cache.ko)、[os_cpu_qi.ko](../../dash/out/device-audit/vendor_modules/modules/os_cpu_qi.ko)
- 设备原始审计：[phone-dump](../../dash/out/device-audit/phone-dump)
- 缺口调研：[GAP_RESEARCH.md](../project/GAP_RESEARCH.md)
- 导航：[NAVIGATION.md](../project/NAVIGATION.md)

---

<a id="src-15"></a>
## 15. 交接任务书与验收标准（历史输入）

> 来源：[`docs/handoff/TASK_BRIEF.md`](../handoff/TASK_BRIEF.md) · 12697 字节 · SHA256 `6cc641eb2f82e514c9160832cbd8f49fe9a051b3c8a3221c6ec30bafbbe543b2`
> 类别：需求 · 状态：需求/验收（设备操作受约束）
> 注意：任务书写于 2026-10-29 交接时（文中“当前 6.6.144/只生成 Image”是旧状态）；本仓库已完成 6.6.118 并实机启动。保留原文追溯，不作为当前执行指令。

> **历史交接输入（2026-10-29），不是当前状态。** 文中的“当前 6.6.144/只生成
> Image”和包内 `project/dash/versions.env` 都是交接时状态；接收方后来已完成
> 6.6.118 构建、真机启动和部分 stock parity 修复。当前状态以
> [kernel/TEST_REPORT.md](TEST_REPORT.md)、
> [kernel/OPEN_ISSUES.md](OPEN_ISSUES.md) 和
> [handoff/PACKAGE.md](../handoff/PACKAGE.md) 为准。本文保留原文用于追溯需求，不再按它
> 重新执行或覆盖当前实现。

本包是 dash 内核工作的完整交接材料。目标、设备事实、输入、原厂资产、模块、配置、boot 镜像、UFS/memfd 源码和外部 pin 都在包内或链接中。

**实现路径不限**：原厂源码恢复、等价重写、兼容 shim、行为级实现、上游 backport、二进制接口适配、重新设计或其他能达到目标的方案都可以。请在报告中说明所选方案、与 stock 行为的差异、验证结果和性能/能效影响；鼓励采用比现状更完整、更稳健的实现。

### 0. 执行环境默认（避免阻塞）

- 接收方可能**没有真机**，也**不能向用户提问**。不需要等待设备或询问确认。
- 无真机时：完成源码、补丁、配置、构建、静态 ABI/KCFI/符号检查和 boot 镜像生成；不做 fastboot、不写分区。实机启动可由设备所有者后续执行，不阻塞本任务。
- 网络可用时：按 `links/SOURCES.md` 获取 AOSP 6.6.118、BakaSU、SUSFS、clang r510928；网络不可用时：先用包内资产完成源码分析、补丁设计、配置/构建脚本和静态验证；如果因此无法实际编译，直接交付补丁/设计/分析并在报告中标记“构建未执行”，不因此中止。
- 默认决策（除非有更强证据）：AOSP `android15-6.6-2026-01_r1`（6.6.118）、设备 `device/stock.config`、BakaSU `d5e9e025b8b4`、SUSFS `0606e19afae9`、clang `r510928`；第一版不把 lz4kd 作为阻塞项；UFS/memfd 优先用包内源码。
- 遇到私有源码缺失、设备不可用、网络失败或测试环境缺失时，选择最合理的等价/替代路径继续交付，并在 `DESIGN.md`、`TEST_REPORT.md` 或 `OPEN_ISSUES.md` 说明边界；不要因此中止。
- 交付物可以在“仅构建/静态验证”的情况下完成；实机结果作为加分项，不作为唯一验收条件。

### 1. 交付目标

在 **AOSP `android15-6.6-2026-01_r1`（6.6.118）** 基线上，交付一套可应用的内核改动和可测试 boot 镜像，使 dash 的 stock 厂商模块（尤其 `node_cache.ko`、`os_cpu_qi.ko`）能够加载并工作，同时尽可能补齐缺失的 Xiaomi F2FS/EROFS/hybrid 功能；保留 BakaSU（内建）+ SUSFS + 厂商 `.ko` 兼容能力。

优先级：

1. **构建与镜像交付**：6.6.118 构建、boot 镜像、静态可验证性。
2. **厂商模块兼容**：638 个 stock 模块可加载；`node_cache`、`os_cpu_qi` 可 probe/工作；KCFI/ABI/vermagic/CRC/namespace/签名/符号问题被处理。
3. **BakaSU + SUSFS**：内建 KSU、SUSFS inline、BakaSU 读 hook 适配。
4. **Xiaomi F2FS/EROFS/hybrid 功能**：按 stock 行为实现或给出等价方案。
5. **可选**：UFS 官方源码替换、lz4kd/zram 研究。

### 2. 设备/原厂事实（实测）

| 项 | 值 |
|---|---|
| 设备 | `dash` / 2602BRT18C / REDMI Turbo 5 Max / MT6991 |
| 系统 | Android 17 / SDK 37；`ro.product.first_api_level=36` |
| stock 内核 | `6.6.118-android15-8-gb9cc6ec16bc8-abogki536571621-4k` |
| KMI | `android15-6.6` / generation 8 |
| 页大小 | 4K；`CONFIG_ARM64_4K_PAGES=y` |
| boot | header v4；`boot_b` 64MB，kernel 17,317,780B，ramdisk_size=0 |
| init_boot | 8MB，ramdisk 3,301,406B |
| vendor_boot | 64MB，vendor ramdisk 63,506,233B + DTB 536,161B |
| dtbo/vbmeta | 各 8MB |
| zram | stock 当前 `lz4`，16GB disksize；`ZRAM=m`，默认 `lzo-rle` |
| 当前 root | stock 上 `kernelsu` LKM；`su` 上下文 `u:r:ksu:s0` |
| bootloader | 属性显示 locked/green，但设备所有者说明是隐藏解锁；`lk` 不在本次操作范围 |

安全配置：`CFI_CLANG=y`、`SHADOW_CALL_STACK=y`、`MODVERSIONS=y`、`MODULE_SIG_PROTECT=y`、`LTO_NONE=y`。

### 3. 当前工作状态与输入

- 已有 6.6.144 自编内核：BakaSU 内建 + SUSFS inline + `CONFIG_VENDOR_KO_COMPAT`；0 error/0 warning；只生成 Image，未生成 boot，未实机验证。
- `project/dash/`：当前补丁、脚本、配置、6.6.144 artifact config/BUILD_INFO。
- 当前补丁：
  - `0001-vendor-ko-compat.patch`：模块加载兼容；
  - `0002-bakasu-integration.patch`：BakaSU 接入；
  - `0003-susfs-gki-android15-6.6.patch`：SUSFS；
  - `0004-susfs-bakasu-hooks.patch`：BakaSU `ksu_handle_sys_read` 适配。
- 模块符号核对：把 vendor ramdisk 的 275 个模块纳入后，638 个 stock 模块没有硬缺失符号；`leds-mtk-disp.ko` 对 `mtk_drm_gateic_set_backlight` 只有 weak 引用。CFI/ABI 尚未实机验证。
- `node_cache`/`os_cpu_qi` 的运行时行为见 `docs/DEVICE_MODULES.md`；二进制在 `modules/`。

### 4. 需要补齐的功能

#### A. Xiaomi F2FS/EROFS/hybrid

目标配置和行为：

- `CONFIG_XIAOMI_ENHANCED_IOSTAT=y`：F2FS iostat 增强；`en_iostat_enable`、`iostat_window_period_s`、`iostat_latency_threshold_ms`、iostat daily/window latency sysfs；`f2fs_iostat`/`f2fs_iostat_latency` tracepoints。
- `CONFIG_XIAOMI_EROFS_IOSTAT=y`：EROFS iostat/sysfs；`erofs_iostat_*`。
- `CONFIG_F2FS_VIP_FILE=y`：F2FS VIP file；`f2fs_vip_bsearch/insert/remove`、`vip_file_enable`。
- `CONFIG_F2FS_FS_HYBRID_UFS=y` + `CONFIG_BLOCK_HYBRID_UFS=y`：F2FS/block hybrid UFS；`f2fs_hw_support_hybrid`、`f2fs_disable_hybrid`、`f2fs_hw_hybrid_get_avail`、`device_hybrid_capable`、`hybrid_*` sysfs。

公开源码没有找到；可通过原厂源码恢复、等价实现、兼容层、行为级实现或其他方案完成。报告中请说明：

- 选择了什么实现路径；
- 与 stock sysfs/统计/策略的对应关系；
- 数据正确性、性能、能效和失败回退；
- 与原厂行为的差异和未覆盖部分。

#### B. `node_cache.ko` / `os_cpu_qi.ko`

目标：

- 让 stock 模块可加载、probe 和工作；
- 13 个 `android_vh_*` tracepoint 的定义、导出、KMI 白名单和调用点正确；
- KCFI 原型 hash 匹配；
- `node_cache` 需要 LZ4 和 4 个新 hook；`os_cpu_qi` 需要 9 个新 hook + 已有 binder/futex 等 hook；
- 运行时按 `docs/DEVICE_MODULES.md` 核对 sysfs/行为。

可使用 `third_party/dash-droidspaces/patches/os4-vendor-hooks` 作为参考。该系列作者报告 full call site 会 bootloop；可以采用分组调用点、替代 hook 方案、等价实现或重新设计调用点。请报告方案和验证结果。

#### C. `MEMFD_ASHMEM_SHIM`

包内 `source/memfd-ashmem-shim/` 是 MiCode 6.6.89 实现；移植到 6.6.118，启用配置，并验证对现有 memfd 无回归。也可采用更新的等价实现。

#### D. UFS

包内 `source/ufs/` 是 MiCode `MTK_kernel_device_modules/dash-w-oss` 的官方 UFS 源（37 文件）。可将其作为官方 UFS 实现使用；也可选择其他经过验证的 UFS 方案。CC 的 UFS 实现是逆向重实现，可作为参考，使用时请标注来源和验证状态。

#### E. 可选

- lz4kd/zram：可研究普通 lz4kd 或真正的 delta zram；在报告中区分“算法注册”和“delta 实际调用”。
- 性能/能效 A/B：建议覆盖 zram、F2FS node cache、QoS 继承和启动时延。

### 5. 交付物

1. `patches/`：相对 clean AOSP `android15-6.6-2026-01_r1` 的 unified diff 系列，按顺序可应用；包含 6.6.118 适配、BakaSU/SUSFS/vendor-ko 兼容、memfd、F2FS/EROFS/hybrid、vendor hooks。
2. `configs/`：基于 `device/stock.config` 的 config fragment 或脚本。
3. `build/`：使用 AOSP clang `r510928` 的构建脚本/命令，能生成 `Image`/`Image.lz4`。
4. `boot.img`：从 `boot/boot_b.img` 继承 header/DTB/ramdisk/cmdline，仅替换 kernel；`init_boot_b`/`vendor_boot_b`/`dtbo_b`/`vbmeta_b` 保持不动；附 `SHA256SUMS`。
5. `TEST_REPORT.md`：构建配置、命令、启动、模块加载、KCFI、sysfs、F2FS/EROFS、性能/功耗 A/B、失败日志。
6. `DESIGN.md`（建议）：每个缺口的实现路径、与 stock 的差异、风险、回退。
7. `OPEN_ISSUES.md`（建议）：未覆盖项、替代方案和后续建议。

### 6. 验收目标

- 补丁应用到 clean AOSP 6.6.118；build 0 error。
- 生成 Image/boot；boot 镜像结构正确（header v4、页大小 4096、DTB/ramdisk 保留），附 `SHA256SUMS`。
- **无真机环境**：以 clean apply + build + 静态 ABI/KCFI/符号检查 + boot 镜像结构检查为验收；实机启动不是阻塞条件。
- 有真机/设备访问时：优先 `fastboot boot`；启动后 `/proc/version` 为 6.6.118 基线。
- 有真机时：stock 638 个模块加载；重点 `node_cache`、`os_cpu_qi` 加载；无 KCFI `brk`/panic/未知符号/vermagic/CRC 拒载。
- 有真机时：`node_cache` sysfs 出现 `max_bytes/cur_cnt/cur_bytes/...`；`os_cpu_qi` 的 `qos_inherit/qos_sched` 可读。
- F2FS/EROFS 可正常挂载；实现的功能 sysfs 可读；数据不损坏（有设备时实测，无设备时做代码/静态验证）。
- BakaSU manager 可识别 root；SUSFS 工作；内建 KSU 与旧 `kernelsu` LKM 冲突被处理（有设备时验证）。
- 报告中明确区分“编译通过”“离线/静态验证”“实机验证”和“性能/功耗结果”。

### 7. 设备与操作约束

- 本次工作环境可能没有真机；不需要设备即可完成源码、补丁、构建和静态验证。
- `lk` 分区不在本次操作范围；不执行 fastboot/flash/分区写入。
- 如设备所有者后续测试，优先 `fastboot boot`；不要在无授权时写 `boot`/`boot_a`/`lk`/`super`。
- 测试文件放在 `/data/local/tmp`，结束清理。
- 包内 `boot_b`/`vbmeta_b` 等是备份/参考，不是写入指令。

### 8. 构建路径参考

```bash
git clone --depth=1 --single-branch -b android15-6.6 \
  https://android.googlesource.com/kernel/common aosp-6.6.118
git -C aosp-6.6.118 fetch --depth=1 origin \
  refs/tags/android15-6.6-2026-01_r1
git -C aosp-6.6.118 checkout --detach FETCH_HEAD
cp device/stock.config out/.config
# 应用补丁；目标为 6.6.118，不是 6.6.144
# 使用 AOSP clang r510928、ARCH=arm64、LLVM=1、LLVM_IAS=1
# 生成 Image；再用 stock boot_b 继承式替换 kernel 生成 boot.img
```

`dash/scripts` 当前按 6.6.144 的组织方式编写，可按需要改造或替换。

### 9. 包内文件

```text
TASK_BRIEF.md
docs/{NAVIGATION,GAP_RESEARCH,DEVICE_MODULES}.md
project/dash/{README,versions.env,Makefile,configs,patches,scripts,artifacts}
device/{stock.config,config.diff,stock.kallsyms.gz,getprop,lsmod,cmdline,bootconfig,dmesg,
        module-list,module_manifest.tsv,module_hook_deps.tsv,stock_exports,our_exports,PHONE_DUMP.sha256}
boot/{boot_b,init_boot_b,vendor_boot_b,dtbo_b,vbmeta_b}.img
modules/{vendor_ramdisk,vendor_dlkm,system_dlkm,node_cache.ko,os_cpu_qi.ko}
source/ufs/ (37 个官方 MTK UFS 文件)
source/memfd-ashmem-shim/
links/SOURCES.md
MANIFEST.sha256
```

### 10. 关键背景与参考

- AOSP tag：`android15-6.6-2026-01_r1`（6.6.118）
- Re-s/Mi15-Droidspaces-Kernel：同 stock `b9cc6ec16bc8` 的 6.6.118 参考
- MiCode `mist-w-oss`：6.6.118 公开源（其他设备，无 Xiaomi F2FS 特性）
- MiCode `dash-w-oss`：6.6.89
- `oss-dash/poco_dash_dump`：dash 6.6.118 完整 dump（链接记录，未下载；可补 boot_a/stock kernel/DTB/kallsyms）
- CC dash：6.6.144 LineageOS 参考，逆向模块请标注来源
- `dash-droidspaces`：os4 vendor hooks 参考，作者报告 full call site bootloop
- SUSFS/BakaSU/SukiSU：见 `links/SOURCES.md` 的 pin

### 11. 已记录的注意点（供方案设计参考）

- KCFI 原型/调用点与 stock 模块的匹配决定运行时是否触发 `brk`；如采用不同原型，请同步提供匹配的 hook 适配和验证。
- `SHADOW_CALL_STACK`/`CFI_CLANG`/`MODVERSIONS`/`MODULE_SIG_PROTECT` 保持 stock 行为更利于厂商模块。
- 内建 KSU 需要与设备当前 `kernelsu` LKM 协调，避免重复 root。
- `node_cache` 是 F2FS node 页压缩缓存（zsmalloc/LZ4），当前 35k 条目/13MB 压缩数据；会消耗 CPU 换内存。
- `os_cpu_qi` 是 QoS 继承引擎（binder/mutex/rwsem/percpu-rwsem/futex/fuse/RCU + UI/render RT 98）；会提升延迟表现，也有 boost 功耗。
- 公开源码未找到不等于唯一路径；可以用等价实现、行为级实现或重新设计，只需在报告中说明差异和验证。

---

<a id="src-16"></a>
## 16. dash-droidspaces 项目说明（上游参考）

> 来源：[`third_party/dash-droidspaces/README.md`](../../third_party/dash-droidspaces/README.md) · 7089 字节 · SHA256 `8c505afdca43019255d932f87705282b549a84db031fd08b99284e42cf6f2a63`
> 类别：上游参考 · 状态：上游参考（版本可能漂移）
> 注意：上游基线 commit 与本机 stock 不完全相同；其 DroidSpaces 配置不是本交接目标。

Redmi Turbo 5 Max（dash，MT6991Z，天玑 9500s）的 Android 15 GKI 内核，带 DroidSpaces
容器支持、SukiSU Nova root（SUSFS + KPM），以及擦除 gz 之后相机链的自救驱动。

内核源码整个在仓库根目录，CI 只同步构建基建（kleaf + prebuilts），编译的就是仓库里的提交。
构建期从外部拉 SukiSU、SUSFS、KernelPatch 三样，都按 commit 钉死，不入库。

### 内容

- 基底：小米 `dash-w-oss`（MTK `t-alps-release-v0.mp1.rc-V13.94`，6.6.89 = ACK
  `android15-6.6-2025-06_r1`）三方合并 ACK `android15-6.6-2026-10_r3`（6.6.143）。
  设备 stock 是 6.6.118（`6.6.118-android15-8-gc44b714366cc-abogki519650608-4k`），
  同步只换上游源码基底，KMI 仍按 OS4 模块的白名单维护
- 树内 delta：kABI padding、trusty-rescue + `kvm-arm.mode=nvhe`、pid 钳制、
  `dash_gki.fragment`；13 个 OS4 vendor hook 自 2026-10 起由 ACK 基底自带
  （见 [docs/in-tree-deltas.md](../../third_party/dash-droidspaces/docs/in-tree-deltas.md)）
- SukiSU Nova `builtin` + susfs4ksu `gki-android15-6.6`：构建期注入
- KernelPatch：构建期把 kpimg 预补丁进 Image，KPM 才能用

为什么用小米树而不是 AOSP ACK：stock 版本串带 `-abogki-` 前缀，说明 MTK 是在 AOSP GKI
上改过的 fork，纯 AOSP 编出来的镜像与 `vendor_dlkm` 的 KMI 对不上（当初要补 13 个
vendor hook 就是这件事的表征）。仓内树保留 MTK 的 vendor hook、ABI 符号表、`Makefile.ext`、
IRQ 回退，再把 AOSP 89→143 的修复合在上面。

### 仓库结构

| 路径 | 内容 |
|---|---|
| 仓库根 | 完整内核树（6.6.143），与 `.github/`、`docs/` 并列 |
| `arch/arm64/configs/dash_gki.fragment` | 全部配置增量，经 `BUILD.bazel` 的 `defconfig_fragments` 在 `make defconfig` 后合并；`gki_defconfig` 保持上游原样 |
| `include/linux/sched.h`、`sched/user.h` | DroidSpaces kABI padding |
| `drivers/trusty_rescue/` | gz 擦除后的相机链自救驱动 |
| `.github/scripts/verify-tree.sh` | 源码自检：基底身份、vendor 基底还在、delta 完整 |
| `.github/scripts/verify-os4-kcfi.py` | 构建后核对 13 个 OS4 hook 的 KCFI 哈希与 stock 一致 |

6.6.118 那次合并保留了 ACK 侧 5,357 个上游 commit（6.6.89 → 6.6.118）与 vendor 侧
15,627 个（MTK/AOSP 原作者），18 个冲突的取舍见
[docs/base-merge-6.6.118.md](../../third_party/dash-droidspaces/docs/base-merge-6.6.118.md)。2026-11 的 118 → 143 同步用
树快照提交（`kernel/common` 的 fetch 在本机会卡在协商阶段），9 个冲突的取舍见
[docs/base-merge-6.6.143.md](../../third_party/dash-droidspaces/docs/base-merge-6.6.143.md)。

vendor 链是浅拉取导入的，图上有几个额外 root（commit 对象、作者、日期都是对方的）。
上游还有 1.2M commit 的 Linux 全史，故意不入库；需要时按需拉：

```bash
git fetch https://github.com/MiCode/Xiaomi_Kernel_OpenSource dash-w-oss
git fetch https://android.googlesource.com/kernel/common
```

### 构建

CI 在 push 到 `main` 或手动 `Run workflow` 时跑，矩阵两个变体：

- `ksu`：SukiSU Nova builtin + SUSFS + KernelPatch 预补丁
- `bypass`：同一棵树，KSU 关掉

产物是 `Image` 和 AnyKernel3 zip，版本串 `6.6.143-android15-8-lakitu`。

CI 的构建方式：`repo sync` 只拉 `build/kernel`、prebuilts、`kernel/configs`，`kernel/common`
用 local_manifest 摘掉，再把本仓 checkout 拷成 `common/` 交给 kleaf。不要改回跟踪
`common-android15-6.6` 的 branch HEAD——它会漂，vermagic/CRC 一变，vendor 模块加载不上就是
bootloop。

本地复现照 `.github/workflows/build.yml` 走；纯编译验证可以直接用 plain make（见
[docs/base-merge-6.6.143.md](../../third_party/dash-droidspaces/docs/base-merge-6.6.143.md) 末尾）。

### 刷入

dash 是 GKI 3.0：boot 分区只含内核，generic ramdisk 在 `init_boot`，vendor ramdisk 在
`vendor_boot`。所以 AK3 只换内核，`init_boot` / `vendor_boot` 不动。

```bash
fastboot getvar current-slot           # 记住当前槽
fastboot flash boot_<当前槽> boot.img   # 只刷当前槽
# 开机验证 uname -r；异常时 fastboot --set-active <另一槽> 回滚
```

解锁后镜像未签名，若卡在第一屏，刷 `vbmeta_<槽>`：
`fastboot flash vbmeta_<槽> --disable-verity --disable-verification vbmeta.img`。

### 注意事项

**KPM 必须预补丁 KernelPatch**。`CONFIG_KPM=y` 只编出一座桥，probe 调的是 KernelPatch 的
supercall；内核里没有 KP 时 probe 返回 `-EOPNOTSUPP`，管理器 KPM 能力位为 0，`ksud kpm`
一律 `os error 95`。workflow 在 ksu 变体上多一步 `kptools -p`，产物带 `-KP` 后缀才代表
KPM 可用。

**版本串靠改 kleaf 的 `stamp.bzl`**。`.scmversion` 在 6.x 已不再被读取，kleaf 无 stamp
构建时会输出字面量 `-maybe-dirty`；workflow 直接把该文件里的这段改成
`-lakitu`（KMI 尾巴 `-android15-8` 也由同一个文件携带）。不要用
`CONFIG_LOCALVERSION`，它会拼在文件内容之后。

**擦 gz 之后必须有 trusty-rescue**。gz 被抹除给内核 EL2 跑 pKVM 时，`gz_trusty_mod` 的
SMC 握手失败，`/trusty/trusty-virtio` 不生成，secure-cmdq mailbox 一路 defer，相机链
起不来、`camerahalserver` 崩溃循环。驱动在健康 gz 启动下是 no-op，配套把
`CONFIG_CMDLINE` 的 `kvm-arm.mode=protected` 改成 `nvhe`。

**DroidSpaces 的配置缺口**：stock 缺 SYSVIPC、POSIX_MQUEUE、IPC_NS、PID_NS、DEVTMPFS、
USER_NS、TMPFS_XATTR/POSIX_ACL、NETFILTER_XT_MATCH_ADDRTYPE、IP_SET，以及 7.1 检查项里的
macvlan 和 IPv6 NAT（NAT66），由 `dash_gki.fragment` 补齐；UTS_NS、OVERLAY_FS、SECCOMP、
VETH、CGROUP_FREEZER、MEMCG stock 已有，swap limit 随 MEMCG 自动可用。
`CONFIG_CFS_BANDWIDTH` 和 `CONFIG_CGROUP_PIDS` 没开：前者给 `struct cfs_rq`（进而
`struct rq`）加字段，后者改变 `struct css_set::subsys[]` 的数组大小（`CGROUP_SUBSYS_COUNT`），
两者都会让 `rq` / `task_struct` 相关的导出符号换 genksyms CRC，MTK 预编译的 sched/QoS 模块
会拒载；`--cpus` 和 `--pids-limit` 因此不可用。

### 来源

- 基底（vendor）：<https://github.com/MiCode/Xiaomi_Kernel_OpenSource>（`dash-w-oss`）
- 基底（upstream）：<https://android.googlesource.com/kernel/common>（`android15-6.6-2026-10_r3`）
- DroidSpaces：<https://github.com/ravindu644/Droidspaces-OSS>
- SukiSU Nova：<https://github.com/SukiSU-Nova/SukiSU-Nova>（`builtin` 分支；原名 SukiSU-Ultra，2026-11 改名并切到 3.x 版本线）
- SUSFS：<https://gitlab.com/simonpunk/susfs4ksu>（`gki-android15-6.6`）
- KernelPatch：<https://github.com/bmax121/KernelPatch>
- kpimg：<https://github.com/SukiSU-Nova/SukiSU_patch>
- AnyKernel3 模板：<https://github.com/Numbersf/AnyKernel3>
- 基底合并过程：[docs/base-merge-6.6.118.md](../../third_party/dash-droidspaces/docs/base-merge-6.6.118.md)、[docs/base-merge-6.6.143.md](../../third_party/dash-droidspaces/docs/base-merge-6.6.143.md)
- 树内 delta 的来历：[docs/in-tree-deltas.md](../../third_party/dash-droidspaces/docs/in-tree-deltas.md)
- 版本冻结：[docs/version-pins.md](../../third_party/dash-droidspaces/docs/version-pins.md)

---

<a id="src-17"></a>
## 17. 树内 delta：kABI padding / OS4 vendor hooks / pid 钳制（上游参考）

> 来源：[`third_party/dash-droidspaces/docs/in-tree-deltas.md`](../../third_party/dash-droidspaces/docs/in-tree-deltas.md) · 6041 字节 · SHA256 `b82ac066c227594672c6a6bfe64795df25408b438490db7cf198c237b458d1d6`
> 类别：上游参考 · 状态：上游参考（版本可能漂移）
> 注意：上游 2026-10-30 起把补丁改成直接入库（原 patches/README.md 已删除，本条目替代它）；上游 full-call-site bootloop 与本仓库实测不同；详见 docs/kernel/TEST_REPORT.md §10。

2026-10-30 之前，dash 的内核改动以补丁文件维护、CI 构建时应用；之后改成直接作为提交
烘进树里（`git log --oneline 537ebbfb..HEAD`），补丁文件和应用器都已删除。下面记录每个
改动为什么这么做。

| 提交 | 内容 |
|---|---|
| `2cefe8eac` | DroidSpaces kABI padding |
| `4513908e6` | 13 个 OS4 vendor hook |
| `5a0528e72` | trusty-rescue + `kvm-arm.mode=nvhe` |
| `5846e03c7` | pid 空间钳到 32768 |
| — | `arch/arm64/configs/dash_gki.fragment` |

### kABI padding

`sysv_sem` / `sysv_shm` 挪进 `ANDROID_KABI_RESERVE(6..8)`，于是开 `CONFIG_SYSVIPC` 也不改
`task_struct` 布局，stock 编的 vendor 模块照旧能加载。

### DroidSpaces 7.1 的检查项

7.1 的 `droidspaces check` 新增 macvlan、IPv6 NAT、swap/CPU/进程限制五项探测。fragment 补齐
`MACVLAN`、`IP6_NF_NAT`、`IP6_NF_TARGET_MASQUERADE`；swap limit 在 6.6 上随 `MEMCG` 自动可用
（5.8 起 memcg swap accounting 并入 MEMCG，`memory.swap.max` 直接存在）。

`CFS_BANDWIDTH` 和 `CGROUP_PIDS` 故意不开。前者给 `struct cfs_rq` 加字段，而 `struct rq` 内嵌
cfs_rq；后者改变 `CGROUP_SUBSYS_COUNT`，即 `struct css_set::subsys[]` 的数组大小，而
task_struct 经指针可达 css_set。两者都会让 rq/task_struct 相关的 genksyms CRC 变化。在本树用
clang 22 对 `kernel/sched/core.o` 做单变量对比：任一选项单独打开，都会改变该对象 123 个导出
符号里的 57 个（runqueues、root_task_group、activate_task、resched_curr、全部
`__traceiter_sched_*`）。Droidspaces 的 GKI 文档也把这两项列为不可开。MTK 预编译的 sched/QoS
模块（vip_sched、mi_game、cpq）会以 `disagrees about version of symbol` 拒载，所以 `--cpus`
与 `--pids-limit` 保持不可用。证据等级：本地单对象实测 + 上游文档，尚未在 dash 上做刷机 A/B。

### OS4 vendor hook（13 个）

dash OS4 的 `node_cache.ko` 要 4 个 `android_vh_*` tracepoint，`os_cpu_qi.ko` 要 9 个。
ACK `android15-6.6-2026-10_r3` 起已经把这 13 个全收进树（`vmscan.h`、`mm.h`、`fs.h`、
`fuse.h`、`sched.h`、`dtask.h`、`rcu.h`），`TP_PROTO` 与 stock Image 的 KCFI 哈希一致，
所以本地不再有 `dash_os4_stub.h`，`vendor_hooks.c` 也不再有那 11 条 export。

`TP_PROTO` 不能改。`CONFIG_CFI_CLANG=y` 下 `__traceiter_*` 会核对探针类型哈希，与原厂不一致
会在 hook 第一次触发时 `brk #0x8228`。构建后 `.github/scripts/verify-os4-kcfi.py` 再核对
一次哈希。调用点以 stock Image 反汇编为准（例如 `rcu_boost_end` 在 `rt_mutex_unlock` 之前、
`fuse_request_fetch` 在 `spin_unlock` 之后），`verify-tree.sh` 断言每个 hook 都还有调用点。

### trusty-rescue

gz / Trusty 固件被抹除（给内核 EL2 跑 pKVM）之后，`gz_trusty_mod` 的 SMC 握手失败，
`/trusty/trusty-virtio` 不生成，secure-cmdq mailbox → imgsys / IMGSCP 相机链永久 defer，
`camerahalserver` 崩溃循环。

驱动在 3 秒后起 delayed work，轮询三个条件——`trusty-virtio` 驱动已注册、对应 platform
device 缺失、`/trusty` 父设备未绑定——连续成立 15 秒才动作，总窗口 90 秒：pin 住
`gz_virtio_mod` 防 rmmod 双注销，摘掉 `trusty_virtio_driver`（它的 probe 会对 NULL 解引用
直接 ipanic），再造一个 `trusty-virtio` marker 设备让 secure-cmdq 的 probe 能过。
gz 正常在位时是 no-op。

配套把 `CONFIG_CMDLINE` 里的 `kvm-arm.mode=protected` 改成 `nvhe`。gz 在位时 LK 把内核起在
EL1，KVM 初始化整体跳过，这个字符串无害。

### pid 钳制

`PID_MAX_LIMIT` 与 `pid_max_max` 都钳到 32768，让 0x8000 掩码类 bug 不可达（stock 的 id
空间约 8% 会踩到）。两处都要改：头文件宏可被重新定义，`kernel/pid.c` 的 `pid_max_max`
才是硬钳制。

### modversions CRC：为什么只有两个 hook 对不上

13 个 hook 里，`android_vh_mmap_lock_init/_free` 的 `__tracepoint_*` genksyms CRC 与 stock
不一致，其余 11 个以及全部 `__traceiter_*` / `__SCK__*` 都逐位相同（stock 与自编 Image 的
8988 个公共导出符号里只有这 2 个不同）。后果是 `os_cpu_qi.ko` 被以
`disagrees about version of symbol ... (err -22)` 拒载，连带 `os_cpu_qs` / `task_turbo` /
`mi_game` / `cpq` / `mi_reclaim` 整条 QoS 模块链起不来（实测 556 → 584 个模块）。

genksyms 对 `__tracepoint_X` 的 CRC 取自 EXPORT 语句所见的声明文本：若该 TU 里还见过
`DEFINE_TRACE_FN` 的定义（带 `__used __section("__tracepoints")` 属性 tokens），CRC 会把
属性算进去；只见过 `extern struct tracepoint __tracepoint_X;` 则不算。stock 把这两个 hook
的 EXPORT 放在一个只声明 tracepoint、没有 `CREATE_TRACE_POINTS` 的 TU 里，我们原来把 13 个
export 全塞在 `drivers/android/vendor_hooks.c`（该 TU 有 `CREATE_TRACE_POINTS`），所以只有
这两个的 CRC 变了。

修法是照抄 stock 的布局：`drivers/android/dash_os4_decl_exports.c` 只
`#include <linux/tracepoint.h>` + `<trace/hooks/sched.h>` + 两条
`EXPORT_TRACEPOINT_SYMBOL_GPL`，这两个 export 不走 `vendor_hooks.c`。`__tracepoint_*`
对象仍由 `vendor_hooks.c` 的 `CREATE_TRACE_POINTS` 定义。这样编出来的 Image 里两个 CRC 是
`0x615d194b` / `0xa301bcc9`，`os_cpu_qi.ko` 直接加载。

`.github/scripts/patch-kcrctab.py` 保留为诊断工具（CI 不再调用）：先全量 diff kcrctab 定位
符号，再用它临时钉值验证是不是这个 CRC 的问题。

### 合并小米树时要注意的两处

- `drivers/Makefile` 末尾是 MTK 的 `include $(srctree)/$(KCONFIG_EXT_PREFIX)Makefile.ext`，
  往这个文件加内容时不要锚在末尾，锚在那行 include 之前。
- 小米树自带的 `EXPORT_TRACEPOINT_SYMBOL_GPL(android_vh_mm_free_page)` 与 AOSP 118 就地
  新增的同名 export 会被 git 合并成两条，报 `__export_symbol_... is already defined`，
  注意去重。

---

<a id="src-18"></a>
## 18. vendor_boot v15 逐字节变更记录（上游参考）

> 来源：[`third_party/dash-droidspaces/docs/vendor-boot-v15-changeset.md`](../../third_party/dash-droidspaces/docs/vendor-boot-v15-changeset.md) · 6261 字节 · SHA256 `53f41b1906fc4c56a73f02cd0d05cb86f92398ee2659652ef380ba13bd09b57a`
> 类别：上游参考 · 状态：上游参考（版本可能漂移）

对象：v15 版 vendor_boot 镜像（`vendor_boot_a_nogz_patched_v15_devapc_on.img`）
md5 `449da7a8221bc220532d70b8c4b9620c` / sha256 `6093b684…c8d4`
基线：原厂 `vendor_boot_a.img`

### 0. 验证方法与两个易误导的现象

对原厂与 v15 做过三重取证：全文件逐字节 diff、两版 vendor_ramdisk 解包后
cpio **逐文件 md5 对比**、header 字段结构解析。结论与现象：

- 全文件 diff 有 8942 字节/90 段——**绝大部分不是修改**。构建链把 platform
  vendor_ramdisk 整段解压→（微改 cpio）→按 8 MiB 定长重新 LZ4-legacy 分块压缩，
  压缩器匹配选择与原厂不同，导致压缩流字节大面积变化，但 `RAMDISK_SZ` 与原厂
  **逐字节相等**（两侧均为 `0x3adc52f`）——是"同长度不同编码"，不是位移也不是改大。
- cpio 逐文件比对的结果才是真相：**整个 ramdisk 里只有 1 个文件被改**
  （`lib/modules/log_store.ko`，原厂 md5 `86a6b7a3…` → v15 内 `b6d90b1c…`），
  其余全部与原厂逐字节一致。
- 逻辑修改共 4 项（1 个 header 字段 + 1 个 .ko 两条指令 + 1 处 DTB 改名 +
  1 处 DTB 改名已回滚）；AVB 全程零触碰：ramdisk/dtb 尺寸不变，
  vbmeta struct/footer 不动，实测 `verifiedbootstate=green`。

### 1. header.cmdline 字段

- 偏移：header 页 `0x30` 起 256B 定长字符串区（vendor_boot v4 格式）。
  stock：`bootopt=64S3,32N2,64N2`；v15：`bootopt=64S3,32N2,64N2 nogzpatch=1 dapcdt=1`
  （magiskboot 复核一致）。
- 谱系：`nogzpatch=1` 自 v8 起就是"容器标记"（当时配套补丁就叫 nogz 补丁，
  供我们自己的 repack 脚本/校验认版本用）；`dapcdt=1` 是 v12 用 DTB skip 方案
  替代旧 `nodapc=1` 参数时一并改的。vendor 侧消费者未逐一定位，也无删除回归
  ——**存疑保留项**（两种态实测带着都正常）。

### 2. vendor_ramdisk: `/lib/modules/log_store.ko`（唯一被改的文件）

改在 `pl_lk_log_show()`（符号 0xe74 起）之内，`.text` 段文件偏移两处、共 5 字节，
全部等长替换。BuildID 锚定：`271867de…2cdf006`（脚本有断言）。

#### 2a. 功能补丁：`0x1000 + 0xb88`（ko 内偏移 0x1b88）
```
stock:  81 02 00 54   b.eq  <panic分支>      ; SRAM 区头 magic 校验失败
v15   : 00 00 00 91   add x0, x0, #0         ; 即 nop
```
作用：gz 擦除态下 LK 写入 log_store SRAM 区的头/数据不存在或不合法，原厂此处
`b.eq` 跳入的处理路径会拿 NULL `sram_header` 继续往下走 → 早期实测
（boot 时代 ramoops）表现为 panic；NOP 后失败分支被吞掉，模块照常工作
（console-ramoops 导出功能不受影响，实测可拉）。
这条 NOP 从 v8 起一路沿用到 v12，产物是打过补丁的 `log_store.ko`
（md5 `b6d90b1c…`）。更早一轮实验打在 `0x1be4` 的另一条 `str xzr,[x19]`→NOP
（产物 md5 `1b83ddc7…`），没有进入 v12→v15 线上链，以 cpio 实物为准。

#### 2b. 伪装性字符串微调：`0x207d`（同文件，rodata）
```
"  log_store: sram header address 0x%p."  → "  … header Address 0x%p."
```
（a→A，1 字节）。这是 v9/v10 的压缩尺寸配平手法：重压缩流的输出字节数
受内容熵微扰影响，加一个无害大写让被改块压回与原厂**完全相同**的压缩长度，
从而不动 header、不挪后续任何偏移。属于工程手段，无运行时语义。

### 3. DTB：Mali 属性等长改名（v14 引入，现行存活）

- FDT strings 块一处，stock 内容（实测上下文）：
  `protected-memory-allocator\0` → `protected-memory-allocatoX\0`
  （27B 等长，仅末字节 `r`(0x72)→`X`(0x58)；v15 相对原厂 **FDT 差异仅此 1 字节**，
  FDT 内偏移 `0x79204`，两侧 FDT 总长同为 535899B）。
- 语义：`/soc/mali@48000000` 节点的 `protected-memory-allocator = <&gpu_protected_memory_allocator>`
  属性名变未知 → kbase `of_parse_phandle` 查不到 → 不走 protected memory 分配 →
  绕开 gz 擦除态 `mtee_assign_buffer_v2` SMC 返 -22 后 NULL deref 的 ipanic
  （v13 时代崩溃签名）。
- 唯一性保障：改的时候断言 strings 块全局命中恰 1 处、不与
  `arm,protected-memory-allocator` 前缀混淆、struct 块节点名不动；产物 v14 与 v12
  全文件差异恰 1 字节。**内核管不到，长期必须保留**。

### 4. DTB：devapc compatible（v12 改过 → v15 回滚，净效果为零）

- v12 曾把 strings 块 `mediatek,mt6991-devapc` → `mediatek,skip69-devapc`
  （等长改名跳过 AP devapc 驱动，当时用于相机问题隔离）。
- v15 回滚：6 字节写回 `mt6991-`（文件偏移
  `0x3b15521–0x3b15526`，v15 与 v14 全文件差异恰此 6 字节）。
- 判别实验结论：devapc 恢复后相机症状不变（`driver registered` 日志实证）→
  无罪保留原厂值。当前镜像此项**与原厂一致**。

### 5. 版本谱系速查

```
stock(2e755ef8) ─v8: log_store NOP@0xb88(+Address 配平) + cmdline nogzpatch=1
              ─v9/v10/v11: 沿用，试验 kvmnvhe/nodapc 变体
              ─v12: DTB devapc→skip69，cmdline 定稿 "nogzpatch=1 dapcdt=1"
              ─v14: DTB Mali 改名
              ─v15: DTB devapc 还原   ← 现行
```
自校验惯例：每版脚本"写后回读 + 与上一版逐字节 diff 断言差异恰 N 字节"。

### 6. 与内核侧修改的分工边界

| 需求 | 归属 | 载体 |
|---|---|---|
| 内核拿 EL2 / nVHE | 内核 | CONFIG_CMDLINE（CI） |
| 相机链 rescue | 内核 | drivers/trusty_rescue（CI） |
| Mali 不撞 mtee_assign | vendor_boot | §3 DTB 改名（kbase 是 vendor 模块） |
| LK log 区缺失不 panic | vendor_boot | §2a log_store NOP（vendor 模块） |
| gz↔EL2 切换 | 分区 | 只动 gz_a |

v15 的 §1/§2/§3 三处改动在 **gz 在位态同样存在且实测无害**（8 月 lakitu-1
基线的同款改动带 gz 正常开过机）；理论上 gz 恢复后 §2/§3 属"冗余但安全"。
未验项（DRM 受保护流退化、nogzpatch/dapcdt 可删性、三件套回滚矩阵）见
`gz-erased-changeset.md` 与本节的记录，动手前不要当已证事实引用。

---

<a id="src-19"></a>
## 19. gz/Trusty 被擦除与 nvhe 启动变更（上游参考）

> 来源：[`third_party/dash-droidspaces/docs/gz-erased-changeset.md`](../../third_party/dash-droidspaces/docs/gz-erased-changeset.md) · 6904 字节 · SHA256 `e7ac672a8380b90b2f9a9f064b51db186ad927c39ed077dba3203428f89e1576`
> 类别：上游参考 · 状态：上游参考（版本可能漂移）
> 注意：本仓库使用 stock cmdline（kvm-arm.mode=protected），未合入 trusty-rescue/nvhe。

状态截至 2026-10-03，分区指纹为当次 dd 校验。

### 0. 设备当前分区状态

| 分区 | 内容 | md5（dd 校验） |
|---|---|---|
| boot_a | CI 构建内核（nvhe + trusty_rescue 内置），AK3 直刷 | `09011fc0…`（≠ 任何字节手术 boot） |
| vendor_boot_a | v15（见 §2） | `449da7a8221bc220532d70b8c4b9620c` |
| gz_a | 擦除（GenieZone/Trusty 固件置零，让内核拿 EL2） | 全零区 |

运行事实：EL2 + nVHE KVM（/dev/kvm 在）、AVB green、WiFi/BT/充电/指纹正常、
三摄拍照录像正常、开机 18.9s trusty_rescue 自动完成相机链救援。

### 1. 内核侧（本仓库，CI 注入）

历史既有（DroidSpaces/SukiSU 线，非本文重点）：SYSVIPC/kABI 补丁、pid_max clamp、
KSU+KPM+SUSFS（ksu variant）、MODULE_SIG_PROTECT off、LTO_NONE+CFI 对齐 stock。

本次新增（commit 6f1fd6e + fix）：

#### 1.1 CONFIG_CMDLINE: kvm-arm.mode protected → nvhe
- 位置：`arch/arm64/configs/gki_defconfig` 的 `CONFIG_CMDLINE="…"`，由
  `arch/arm64/configs/gki_defconfig`（`kvm-arm.mode=nvhe` + `CONFIG_TRUSTY_RESCUE=y`，
  ikconfig 双向断言（必须见 nvhe、必须无 protected）。
- 原理：`kvm-arm.mode=protected` 是编译进内核的内置 cmdline（DTB/ramdisk 里都没有），
  原厂时代只能对 boot 做字节手术；自研内核直接在源码改，零 AVB 风险。
  `CMDLINE_EXTEND` 下该串就是实际生效值（实测 /proc/cmdline）。
- gz 正常态安全性：gz 在位 → LK 把内核起在 EL1 → KVM init 整体跳过
  （`KVM is not available. Ignoring kvm-arm.mode`），nvhe 字符串无害。

#### 1.2 drivers/trusty_rescue（CONFIG_TRUSTY_RESCUE=y，bool 内置）
- 源文件：本仓库 `drivers/trusty_rescue/` + `drivers/{Kconfig,Makefile}`（2026-10-30 起
  delta 已烘进树，不再用 patches 目录）。
- 要解决的问题：gz 擦除 → trusty SMC 版本握手失败 → gz_trusty_mod 的
  trusty_probe 返回 -22 → 其尾部 of_platform_populate("/trusty") 未执行 →
  /trusty/trusty-virtio 设备不存在 → gce-mbox-sec/-m-sec（secure cmdq mailbox）
  supplier 断链 deferred → camera-imgsys-cmdq 不完整 → 34000000.imgsys-fw 永不
  绑定 → IMGSCP 不上电 → camisp media 拓扑 0 实体 → camerahalserver 崩溃循环。
- 行为：3s 后起 delayed work，1s 粒度轮询三段指纹——
  ① bus 上存在名为 `trusty-virtio` 的 driver ② 其 DT 对应 platform device 缺失
  ③ `/trusty` 父设备未绑定驱动；三者连续成立 ≥15s 才动作（grace），总窗口 90s：
  a. `bus_for_each_drv` 迭代锁内 `try_module_get(owner)` 永久 pin gz_virtio_mod
     （防 rmmod 双注销 UAF；pin 失败则放弃动作）；
  b. `driver_unregister` 摘除 trusty_virtio_driver——它的 probe 会对 NULL
     trustye 解引用直接 ipanic（v1 实测炸过，pstore 有档案）；
  c. `of_platform_device_create` 造 trusty-virtio marker 设备（secure-cmdq 的
     probe 只做 of_find_compatible_node + device_link_add，设备"存在"即可解锁，
     无驱动可 bind → 无 probe → 无雷）；
  d. `driver_deferred_probe_trigger()` 唤醒整条 deferred 链。
- 自守卫：gz 完好时 trusty_probe 毫秒级绑父设备+造子设备，指纹 ②③ 永远不成立
  → 纯 no-op。任何异常/外平台/DT 缺节点 → 不动作。
- 已知且预期：开火前 init 拉起的首个 camerahalserver（~6.7s）会崩一次，
  重启后的 HAL 赶上救援完成的窗口，之后永稳。
- 工程红线（CI run #1 教训）：禁止 `driver_find()`+`put_device(&drv->p)`——
  `device_driver.p` 是私有 `struct driver_private *`，其配对 `put_driver()` 不导出。
  只用公开 API。
- 同名雷排除：ise 栈驱动在 bus 上注册名是 `ise-trusty-virtio`（sysfs 实证），
  精确 strcmp 不会误摘。

### 2. vendor_boot 侧（当前 v15 = 原厂 vendor_boot 之上的净修改）

版本谱系：v12（log_store 补丁 + devapc skip + cmdline）→ v14（+Mali 闸门）→
v15（devapc 撤销回原厂，判别实验定案 devapc 无罪）。v15 净差异 = 下表三项，
其余逐字节等长、AVB struct/footer 零变动：

| # | 位置 | 改动 | 作用 | 新内核下是否仍需 |
|---|---|---|---|---|
| 1 | vendor_ramdisk 内 `log_store.ko` | `.text(0x1000)+0xbe4` 一条 `str xzr,[x19]` → NOP（等长） | 修 gz 擦除态下该模块的 NULL 写崩溃（早期 ramoops `set_boot_phase+0x3c` panic） | 是。vendor 模块，内核管不到 |
| 2 | DTB strings 块 | Mali 节点属性名 `protected-memory-allocator`→`protected-memory-allocatoX`（等长改名） | 关 kbase protected-memory 路径：gz 擦除时 `mtee_assign_buffer_v2` SMC 返 -22 → mali prot alloc NULL deref ipanic | **是，且长期是**。DT 级闸门，graphicsengine 加载 CSF 固件即触发，与救援无关 |
| 3 | vendor_boot header `cmdline` 字段 | 追加 `nogzpatch=1 dapcdt=1` | v12 遗留开关，消费者未逐一定位（疑 vendor 侧） | **存疑保留**——相机链已由内核救援解决，理论上可能可删；未做删除回归前不动 |

字节级细节（实际偏移、指令、取证方法）见同目录
[vendor-boot-v15-changeset.md](../../third_party/dash-droidspaces/docs/vendor-boot-v15-changeset.md)：那份以 cpio 逐文件 md5
对比与 header 结构解析为准。

这些改动都是等长二进制编辑，不做整块重打包——magiskboot v31 的 repack 会改动
AVB 的 `image_size`，历史上有过教训。改法是按上表的文件偏移直接改字节，改完回读，
再与上一版做全文件 diff，断言差异恰为预期字节数。

### 3. 分层职责速查

```
EL2/内核模式 (nvhe)        → 内核 CONFIG_CMDLINE          （本仓库 CI）
trustey-virtio 链救援      → 内核 drivers/trusty_rescue   （本仓库 CI）
Mali protected 闸门        → vendor_boot DTB              （v15）
log_store 崩溃             → vendor_boot vendor_ramdisk   （v15）
gz↔EL2 互换               → 只动 gz_a 分区              （fastboot flash/erase，由人执行）
```

日常↔VM 一体后不再需要双模式镜像组；恢复"全原厂含 gz"路径 = flash 回原厂
gz_a + 原厂 vendor_boot + 原厂 boot（v15 的三处改动理论上也兼容 gz 在位态，
Mali 闸门最多使受保护视频通路退化，未实测，标注为待验）。

### 4. 未验证项

- gz 恢复 + 新内核 + v15 组合的开机回归（预期：rescue 静默、KVM 报 not
  available、其余如原厂）——未实测。
- DRM 受保护流媒体在 gz 擦除态（widevine L1 类）：预期失败（真 SMC 依赖），未测。
- v15 cmdline `nogzpatch/dapcdt` 能否删除：消费者未定位，未做单变量实验。
- HAL 开火前那一次崩溃是否可消除（如 settle 提前）：当前判定为无必要。

---

<a id="src-20"></a>
## 20. GKI / LZ4KD 通用避坑指南（外部通用指南）

> 来源：[`third_party/hyperos-lz4kd/Android_GKI_通用内核定制与LZ4KD实战避坑全指南.md`](../../third_party/hyperos-lz4kd/Android_GKI_通用内核定制与LZ4KD实战避坑全指南.md) · 19197 字节 · SHA256 `24a08fae5abc330bb7304dbd66732a11c6b1e9131c8a58a740410932c1478624`
> 类别：通用参考 · 状态：通用指南（设备差异处不适用）
> 注意：通用指南的 AVB/解锁结论不适用于本机 hidden-unlock；boot 封装以 docs/kernel/BOOT_PACKAGING.md 为准。

> **版本**：v2.0 (工业级最终归档版)  
> **适用机型范围**：搭载 Android 13 / 14 / 15 / 16、Linux 5.10 / 5.15 / 6.1 / 6.6+ 的所有 GKI 2.0 架构设备（包括但不限于高通骁龙 8G2 / 8G3 / 8 Gen 4、天玑 9200 / 9300 / 9400 等全系旗舰与主流机型）。  
> **实测验证平台**：小米 14（代号 `houji`，高通骁龙 8 Gen 3 / SM8650 纯 64 位平台，Xiaomi HyperOS / Android 14，基线内核 `6.1.138-android14-11-g0c3d559bcd85`）。

---

### 目录
- [一、 核心认知与 GKI 架构基本盘](#一-核心认知与-gki-架构基本盘)
- [二、 目标设备“核心四要素”精准锁定 SOP](#二-目标设备核心四要素精准锁定-sop)
- [三、 华为 LZ4KD 算法核心原理与源码适配准备](#三-华为-lz4kd-算法核心原理与源码适配准备)
- [四、 正统工业级云端构建流水线 (GitHub Actions + ACK)](#四-正统工业级云端构建流水线-github-actions--ack)
- [五、 全生命周期 12 大血泪踩坑复盘与根本原因剖析](#五-全生命周期-12-大血泪踩坑复盘与根本原因剖析)
- [六、 本地 Boot 镜像继承式缝合全流程 (纯血防翻车指南)](#六-本地-boot-镜像继承式缝合全流程-纯血防翻车指南)
- [七、 开机验收、Scene 界面接管与性能验证](#七-开机验收scene-界面接管与性能验证)

---

### 一、 核心认知与 GKI 架构基本盘

从 Android 12 / 13 起，Google 全面推行 **GKI 2.0（Generic Kernel Image）** 规范：
1. **内核本体解耦**：核心调度、虚拟内存管理、Crypto 算法库统一集成在核心 `Image`（存放在 `boot.img` 分区）中。
2. **厂商驱动外挂**：主板时钟树、SMMU、总线互联、GPU、声卡以及部分平台组件（如 `zram.ko`）作为动态加载驱动，存放在 `vendor_dlkm` 或 `system_dlkm` 分区中。
3. **AVB 签名与 Bootloader**：在 Bootloader 解锁（Orange State）后，AVB 允许引导非原厂签名的内核，**绝不需要关闭 vbmeta 验证，更严禁抹除用户数据（Wipe Data）！**

---

### 二、 目标设备“核心四要素”精准锁定 SOP

在为任何目标 Android 设备编译/移植内核前，**必须且只能在真机终端**读取并保存以下四大要素：

```bash
# 1. 抓取内核主版本、小版本与精准 Commit 哈希 (最核心基线)
uname -r
# 示例输出：6.1.138-android14-11-g0c3d559bcd85-ab14529422
# -> 内核分支：android14-6.1
# -> 局部版本后缀：-android14-11
# -> 精准提交 Commit：0c3d559bcd85 (后接 c64dae9c9c9687abbe5347fff3ad)

# 2. 确认当前运行的 A/B 槽位
getprop ro.boot.slot_suffix
# 回显：_a 或 _b

# 3. 提取原装 Boot 镜像 (救砖底线资产，严禁使用裁剪包！)
# 可直接通过 Root 提取当前槽位的完整物理镜像（例如 64MB 或 96MB）
dd if=/dev/block/by-name/boot$(getprop ro.boot.slot_suffix) of=/sdcard/stock_boot.img

# 4. 反解内核满血真实运行配置 (IKCONFIG)
# 现代内核均内置了压缩配置流，可在终端使用 Python 直接还原：
python3 -c '
import zlib
with open("/sdcard/stock_boot.img", "rb") as f:
    data = f.read()
pos = data.find(b"\x1f\x8b\x08")
while pos != -1:
    try:
        decomp = zlib.decompress(data[pos:], 16 + zlib.MAX_WBITS)
        if b"CONFIG_" in decomp:
            with open("/sdcard/device_stock_full.config", "wb") as out:
                out.write(decomp)
            print("成功提取出 100% 满血原厂配置！")
            break
    except:
        pass
    pos = data.find(b"\x1f\x8b\x08", pos + 1)
'
```

---

### 三、 华为 LZ4KD 算法核心原理与源码适配准备

#### 1. LZ4KD 优势
* **LZ4K（4KB 页剪裁）**：针对移动端 OS 内存按 4KB 页面分配的特点，精简传统 LZ4 的冗余查找窗口与哈希表，压缩时延大幅降低，功耗极小。
* **Delta（跨页差分增量）**：对于连续内存页，计算当前页与上一页的字节异或/差分序列，在后台高密度冷数据压缩场景下，压缩比显著超越原生 LZ4。

#### 2. 源码结构规范（必须放置在独立子目录）
必须将算法组织为独立模块，杜绝污染内核原生根目录：
```text
lz4kd_module/
├── Kconfig               # Kconfig 描述文件 (带 default y)
├── Makefile              # 驱动 Makefile (必须使用 obj-$(CONFIG_...) 模式)
├── lz4kd.h               # 核心算法头文件
├── lz4kd_crypto.c        # Crypto API 与 scomp 同步压缩注册接口
├── lz4kd_encode.c        # 编码核心
├── lz4kd_decode.c        # 解码核心
├── lz4kd_encode_delta.c  # 差分增量编码
├── lz4kd_decode_delta.c  # 差分增量解码
└── include/linux/lz4kd.h # 暴露给内核 include 的系统级头文件
```

#### 3. `lz4kd_crypto.c` 关键实现规范 (Linux 6.1+ 必须支持 `scomp`)
```c
#include <linux/init.h>
#include <linux/module.h>
#include <linux/crypto.h>
#include <linux/vmalloc.h>
#include <crypto/internal/scompress.h> // 必须是 scompress.h，绝对不能简写为 scomp.h！
#include "lz4kd.h"

// 上下文与压缩/解压实现 ...

static struct scomp_alg scomp = {
	.alloc_ctx		= lz4kd_alloc_ctx,
	.free_ctx		= lz4kd_free_ctx,
	.compress		= lz4kd_scompress,
	.decompress		= lz4kd_sdecompress,
	.base			= {
		.cra_name		= "lz4kd",
		.cra_driver_name	= "lz4kd-scomp",
		.cra_module		= THIS_MODULE,
	}
};

static int __init lz4kd_mod_init(void) {
	int ret = crypto_register_alg(&alg_lz4kd);
	if (ret) return ret;
	ret = crypto_register_scomp(&scomp);
	if (ret) {
		crypto_unregister_alg(&alg_lz4kd);
		return ret;
	}
	return 0;
}
```

---

### 四、 正统工业级云端构建流水线 (GitHub Actions + ACK)

本工作流基于官方 AOSP ACK（Android Common Kernel）和 TWRP 核心维护者 YukongA 的工业级标准构建，并在全流程中完整吸收了全部避坑补丁：

```yaml
name: Build Universal GKI LZ4KD Kernel from ACK

on:
  workflow_dispatch:
    inputs:
      TAG:
        description: 'ACK 分支 (例如 android14-6.1 / android15-6.6)'
        required: true
        default: 'android14-6.1'
      KERNEL_COMMIT:
        description: '精准锁定 Commit (与真机 uname -r 严格对齐)'
        required: false
        default: '0c3d559bcd85c64dae9c9c9687abbe5347fff3ad'
  push:
    branches:
      - main

jobs:
  build:
    name: Build LZ4KD Kernel
    runs-on: ubuntu-latest
    env:
      CCACHE_COMPILERCHECK: "%compiler% -dumpmachine; %compiler% -dumpversion"
      CCACHE_NOHASHDIR: "true"
      CCACHE_HARDLINK: "true"
    steps:
      # 1. 扩充磁盘空间 (释放 30GB+，将挂载区分离到大卷)
      - name: Maximize Build Space
        uses: easimon/maximize-build-space@master
        with:
          swap-size-mb: 8192
          root-reserve-mb: 16384
          temp-reserve-mb: 2048
          remove-dotnet: 'true'
          remove-android: 'true'
          remove-haskell: 'true'
          remove-codeql: 'true'

      # 2. 检出仓库代码 (必须在扩容后检出，避免路径漂移)
      - name: Checkout Repository
        uses: actions/checkout@v4

      # 3. 致命坑修复：将所有编译缓存重定向至 90GB+ 工作区大分区
      - name: Redirect Cache to High Capacity Partition
        run: |
          mkdir -p $GITHUB_WORKSPACE/.cache/bazel
          rm -rf /home/runner/.cache 2>/dev/null || true
          ln -sf $GITHUB_WORKSPACE/.cache /home/runner/.cache
          df -h

      # 4. 同步 Google 官方密封编译环境与精准源码基线
      - name: Download Kernel Source via Repo
        run: |
          sudo apt-get remove firefox -y 2>/dev/null || true
          sudo apt-get update
          sudo apt-get install -y repo ccache git zip unzip python3
          cd $GITHUB_WORKSPACE
          git config --global user.name "KernelBuilder"
          git config --global user.email "builder@kernel.local"
          mkdir -p android-kernel && cd android-kernel

          TARGET_TAG="${{ github.event.inputs.TAG || 'android14-6.1' }}"
          repo init --depth=1 -u https://android.googlesource.com/kernel/manifest -b "common-$TARGET_TAG" --repo-rev=v2.16
          repo --trace sync -c -j$(nproc --all) --no-tags

          TARGET_COMMIT="${{ github.event.inputs.KERNEL_COMMIT || '0c3d559bcd85c64dae9c9c9687abbe5347fff3ad' }}"
          if [ -n "$TARGET_COMMIT" ]; then
            cd common
            git fetch --depth=1 https://android.googlesource.com/kernel/common "$TARGET_COMMIT"
            git checkout FETCH_HEAD
            cd ..
          fi

      # 5. 算法注入与内核 Kbuild / 菜单注册
      - name: Inject LZ4KD Algorithm
        run: |
          GKI_ROOT=$GITHUB_WORKSPACE/android-kernel
          LZ4KD_SRC=$GITHUB_WORKSPACE/lz4kd_module

          mkdir -p $GKI_ROOT/common/crypto/lz4kd
          cp -rf $LZ4KD_SRC/* $GKI_ROOT/common/crypto/lz4kd/
          cp -rf $LZ4KD_SRC/include/linux/* $GKI_ROOT/common/include/linux/

          DRIVER_MAKEFILE=$GKI_ROOT/common/crypto/Makefile
          DRIVER_KCONFIG=$GKI_ROOT/common/crypto/Kconfig
          grep -q "lz4kd" "$DRIVER_MAKEFILE" || printf "\nobj-\$(CONFIG_CRYPTO_LZ4KD) += lz4kd/\n" >> "$DRIVER_MAKEFILE"
          grep -q "lz4kd" "$DRIVER_KCONFIG" || sed -i '/endmenu/i\source "crypto/lz4kd/Kconfig"' "$DRIVER_KCONFIG"

          # 注册到 ZRAM 静态菜单 (Scene / 性能调节 App 识别的关键)
          python3 -c '
          zcomp_file = "'$GKI_ROOT'/common/drivers/block/zram/zcomp.c"
          with open(zcomp_file, "r") as f:
              content = f.read()
          target = """#if IS_ENABLED(CONFIG_CRYPTO_ZSTD)\n\t\"zstd\",\n#endif"""
          replacement = target + """\n#if IS_ENABLED(CONFIG_CRYPTO_LZ4KD)\n\t\"lz4kd\",\n#endif"""
          if target in content and "CONFIG_CRYPTO_LZ4KD" not in content:
              content = content.replace(target, replacement, 1)
              with open(zcomp_file, "w") as f:
                  f.write(content)
              print("[+] Successfully registered lz4kd into zcomp.c backends[]")
          '

      # 6. 移除符号保护，全量导出符号支持厂商闭源驱动
      - name: Symbol and ABI Protection Removal
        working-directory: android-kernel
        run: |
          rm -f common/android/abi_gki_protected_exports_* || true
          sed -i '/^[[:space:]]*"protected_exports_list"/d' common/BUILD.bazel 2>/dev/null || true

      # 7. 清理工作树，防止版本号被打上 -dirty 导致驱动拒载
      - name: Clean Working Directory to Avoid -dirty Version
        working-directory: android-kernel
        run: |
          cd common
          git add -A
          git commit -a -m "Add LZ4KD compression algorithm" || true

      # 8. 编译 Image
      - name: Build ACK Kernel Image
        working-directory: android-kernel
        run: |
          if [ -e build/build.sh ]; then
            BUILD_BOOT_IMG=1 SKIP_VENDOR_BOOT=1 KERNEL_BINARY=Image LTO=thin build/build.sh CC="/usr/bin/ccache clang"
          else
            tools/bazel run --cache_dir=$GITHUB_WORKSPACE/.cache/bazel --config=fast --config=stamp --lto=thin //common:kernel_aarch64_dist -- --dist_dir=dist
          fi

      # 9. 产物上传 (归档 Image 与全套制品)
      - name: Upload Raw Kernel Image & Dist
        uses: actions/upload-artifact@v4
        with:
          name: Kernel_Dist_Artifacts
          path: |
            android-kernel/dist/Image
            android-kernel/dist/boot.img
```

---

### 五、 全生命周期 12 大血泪踩坑复盘与根本原因剖析

在实际推进过程中，任何一个细节的偏差都会直接导致编译中断、死机断电或无法生效。以下 12 大致命坑是全机型定制的核心教训：

#### 1. 通用 AOSP `make gki_defconfig` 裸编卡米断电
* **致命原因**：官方 `gki_defconfig` 仅有 ~660 项基础配置，而实际真机运行时拥有 **2100+ 项配置**。裸编会彻底丢弃高通/联发科平台的硬件时钟树（CLK）、总线互联（Interconnect）、SMMU 保护等驱动，CPU 上电前几毫秒连主板总线都访问不了，触发 Hard Fault 死循环复位。
* **规避原则**：必须使用官方密封 ACK + Kleaf / Bazel 编译，或者基于反解的真机满血 `.config` 编译。

#### 2. 源码拉取未锁定 Commit 导致驱动拒绝加载 (CRC Mismatch)
* **致命原因**：若只 clone `android14-6.1` 分支最新 HEAD，代码会滚动到如 `6.1.177`，而手机系统的 400+ 个闭源驱动是严格绑定在出厂 Commit（如 `6.1.138 0c3d559bcd85`）上的。函数符号 CRC 校验错位，驱动被内核集体拒载。
* **规避原则**：通过 `uname -r` 提取精准 Commit，`git fetch` 时精准锁定该 Commit。

#### 3. 外挂 `lz4kd.ko` 动态加载瞬间黑屏断电死机 (kCFI 拦截)
* **致命原因**：高通 8 Gen 3 等新平台开启了硬件级 **kCFI（内核控制流完整性保护）**。外部单独编译的模块函数指针前缺失 4 字节类型哈希，函数指针一被内核调用，CPU 直接触发硬件 `BRK` 保护，PMIC 瞬间切断供电。
* **规避原则**：**LZ4KD 必须同源内置编译（Built-in）进内核本体 `Image`**，绝不能作为孤立外挂模块加载。

#### 4. 误信“更换内核必须关闭 vbmeta 签名与抹除数据”
* **致命真相**：Bootloader 解锁（Orange State）后，AVB 验证级别已经放开，**允许引导第三方内核**！无论更换内核还是缝合 boot，**绝不需要关闭 vbmeta，更绝不需要清空用户数据（Wipe Data）！**

#### 5. 直接覆盖 `crypto/Makefile` 导致构建系统整体崩溃
* **致命原因**：文档若简写为 `cp -rf lz4kd_module/* common/crypto/`，模块自有的简易 Makefile 会直接冲掉 Linux 原生包含几十种加密算法的核心 `Makefile`，导致整个 crypto 目录编译报错停机。
* **规避原则**：建立独立子目录 `common/crypto/lz4kd/`，在原厂 Makefile 尾部通过 `obj-$(CONFIG_CRYPTO_LZ4KD) += lz4kd/` 引入。

#### 6. Makefile 写死 `obj-m` 导致无法打入内核镜像
* **致命原因**：Makefile 若固定写为 `obj-m += lz4kd.o`，Kbuild 只会在编译外部模块时生成 `.ko`，根本不会将其符号链接进 `Image`。
* **规避原则**：必须遵循 Kconfig 动态编译语法：`obj-$(CONFIG_CRYPTO_LZ4KD) += lz4kd.o`。

#### 7. 未声明 Kconfig 导致配置被 Kbuild 静默剔除
* **致命原因**：仅在 defconfig 写入 `CONFIG_CRYPTO_LZ4KD=y`，但没有在 `Kconfig` 中声明该符号，Kbuild 在执行配置收敛时会作为未知杂质**直接静默丢弃**。
* **规避原则**：规范编写 `Kconfig` 文件，并将其声明为 `default y`。

#### 8. Linux 6.1 ZRAM 依赖的 `scompress` 头文件拼写陷阱
* **致命原因**：原代码若 include `<crypto/internal/scomp.h>`，Clang 会直接报 `file not found`。在 Linux 6.1 GKI 中，官方头文件名严格为 **`<crypto/internal/scompress.h>`**（带完整 `ress` 后缀）。

#### 9. Bazel / Kleaf 构建设施的 `savedefconfig` 强校验拦截
* **致命原因**：在构建脚本中若手动追加改动了 `gki_defconfig`，Kleaf 在运行中会调用 `savedefconfig` 对比，一旦字段顺序或格式未对齐，直接中断报：`ERROR: savedefconfig does not match`。
* **规避原则**：在 `lz4kd_module/Kconfig` 中直接声明 `default y`，保持原厂 `gki_defconfig` 原汁原味，彻底规避校验拦截。

#### 10. CI 虚拟机根分区仅剩 2GB 导致 Bazel 缓存塞满强杀 Runner
* **致命原因**：GitHub 扩容插件将 92GB 挂载在工作区，但根分区 `/dev/root` 仅剩 2GB。Bazel 默认缓存路径 `/home/runner/.cache` 处在根分区，整核编译产生巨量缓存后根分区迅速撑爆，CI 守护进程因无法写磁盘直接崩溃中断。
* **规避原则**：在检出源码后立即执行 `ln -sf $GITHUB_WORKSPACE/.cache /home/runner/.cache`，并将 Bazel cache 参数显式指定为工作区路径。

#### 11. 骁龙 8 Gen 3 纯 64 位 CPU 硬件断代导致的 `Busybox setup failed`
* **致命原因**：骁龙 8 Gen 3 硬件级砍掉了 AArch32 架构支持。官方老版 AnyKernel3 默认携带的 `busybox` / `magiskboot` 是 32 位 ARM (ELF32) 二进制文件。在 Recovery 或系统执行时，CPU 硬件因不支持 32 位指令集直接报错退出。
* **规避原则**：必须全量替换为 **ELF64 AArch64 纯 64 位静态编译**工具链。

#### 12. 开机状态下直接 `swapoff` / `reset` 触发 `Device or resource busy` (EBUSY)
* **致命原因**：Android 开机进入桌面后，系统内存守护进程（`perfd`/`lmkd`）会常驻打开 `/dev/block/zram0` 句柄。Linux 内核具有死锁保护：`if (disk_openers(disk)) return -EBUSY;`，开机后再尝试 `reset` 必被内核拒绝！
* **规避原则**：必须采用**本地继承式缝合单 Boot 镜像**或在开机早期（`post-fs-data`）由模块自动接管，严禁在开机桌面状态下强行重置。

---

### 六、 本地 Boot 镜像继承式缝合全流程 (纯血防翻车指南)

无论针对什么机型，最优雅、对系统零破坏且 100% 保留原有 TWRP 与开机引导的方案，就是在本地通过 **64 位 `magiskboot`** 进行继承式缝合：

```bash
# 1. 准备独立缝合目录与资产
mkdir -p /tmp/repack_workspace && cd /tmp/repack_workspace
cp /path/to/stock_boot.img ./stock_boot.img   # 96MB 原厂底包 (内置 TWRP)
cp /path/to/magiskboot_64 ./magiskboot        # 纯 64 位 magiskboot 工具
chmod 755 ./magiskboot

# 2. 解包原装底包 (提取 Header v4 引导结构、Cmdline 和 VBMETA 签名链)
./magiskboot unpack stock_boot.img
# 回显应显示：HEADER_VER [4], KERNEL_SZ [...], VBMETA

# 3. 将云端编译出的新内核二进制覆盖 kernel
cp -f /path/to/Image ./kernel

# 4. 继承原厂所有结构重新封包
./magiskboot repack stock_boot.img final_lz4kd_boot.img
# 回显应显示：Repack to boot image: [final_lz4kd_boot.img]

# 5. 校验字节尺寸 (必须与原装 100,663,296 字节完全一致)
stat -c "%s %n" stock_boot.img final_lz4kd_boot.img
```

刷入方式：
* 在 TWRP 中切换为【安装镜像】-> 选择 `final_lz4kd_boot.img` -> 勾选【Boot】滑动刷入；
* 或在电脑 Fastboot 下直敲：`fastboot flash boot_a final_lz4kd_boot.img && fastboot reboot`。

---

### 七、 开机验收、Scene 界面接管与性能验证

#### 1. 内核生效验证
开机后在终端执行：
```bash
cat /proc/version
# 确认显示自编的时间戳与构建账号

grep -A 8 "lz4kd" /proc/crypto
# 确认 lz4kd-scomp 与 lz4kd-generic 自检状态均为 selftest : passed
```

#### 2. Scene / 性能调节 App 一键接管
由于方案中已将 `lz4kd` 注册到内核 ZRAM 的静态菜单数组 `backends[]`：
1. 打开 **Scene** App（或微调工具箱），授予 Root 权限；
2. 导航至【功能】->【Swap / ZRAM 调节】；
3. 下拉菜单中将原生出现 **`lz4kd`**，直接点选并勾选【开机自动应用】；
4. 以后每次手机开机，系统全自动接管为华为 LZ4KD 4KB 差分增量压缩模式！

---

<a id="src-21"></a>
## 21. hyperos-lz4kd 项目说明（上游参考）

> 来源：[`third_party/hyperos-lz4kd/README.md`](../../third_party/hyperos-lz4kd/README.md) · 18119 字节 · SHA256 `02074aa9cd5a5d3fea9a035988b6bf2ede5ef8295d114b523203f25f8d5d14bb`
> 类别：上游参考 · 状态：上游参考（版本可能漂移）
> 注意：该 README 在“七、开机”处截断，内容与完整避坑指南重复；保留仅用于记录上游现状。
> 注意：源文件末尾代码围栏未闭合，生成器已补上关闭围栏；源文件本身可能被截断。

> **版本**：v2.0
> **适用机型范围**：搭载 Android 13 / 14 / 15 / 16、Linux 5.10 / 5.15 / 6.1 / 6.6+ 的所有 GKI 2.0 架构设备（包括但不限于高通骁龙 8G2 / 8G3 / 8 Gen 4、天玑 9200 / 9300 / 9400 等全系旗舰与主流机型）。  
> **实测验证平台**：小米 14（代号 `houji`，高通骁龙 8 Gen 3 / SM8650 纯 64 位平台，Xiaomi HyperOS / Android 14，基线内核 `6.1.138-android14-11-g0c3d559bcd85`）。

---

### 目录
- [一、 核心认知与 GKI 架构基本盘](#一-核心认知与-gki-架构基本盘)
- [二、 目标设备“核心四要素”精准锁定 SOP](#二-目标设备核心四要素精准锁定-sop)
- [三、 华为 LZ4KD 算法核心原理与源码适配准备](#三-华为-lz4kd-算法核心原理与源码适配准备)
- [四、 正统工业级云端构建流水线 (GitHub Actions + ACK)](#四-正统工业级云端构建流水线-github-actions--ack)
- [五、 全生命周期 12 大血泪踩坑复盘与根本原因剖析](#五-全生命周期-12-大血泪踩坑复盘与根本原因剖析)
- [六、 本地 Boot 镜像继承式缝合全流程 (纯血防翻车指南)](#六-本地-boot-镜像继承式缝合全流程-纯血防翻车指南)
- [七、 开机验收、Scene 界面接管与性能验证](#七-开机验收scene-界面接管与性能验证)

---

### 一、 核心认知与 GKI 架构基本盘

从 Android 12 / 13 起，Google 全面推行 **GKI 2.0（Generic Kernel Image）** 规范：
1. **内核本体解耦**：核心调度、虚拟内存管理、Crypto 算法库统一集成在核心 `Image`（存放在 `boot.img` 分区）中。
2. **厂商驱动外挂**：主板时钟树、SMMU、总线互联、GPU、声卡以及部分平台组件（如 `zram.ko`）作为动态加载驱动，存放在 `vendor_dlkm` 或 `system_dlkm` 分区中。
3. **AVB 签名与 Bootloader**：在 Bootloader 解锁（Orange State）后，AVB 允许引导非原厂签名的内核，**不需要关闭 vbmeta 验证**

---

### 二、 目标设备“核心四要素”精准锁定 SOP

在为任何目标 Android 设备编译/移植内核前，**必须且只能在真机终端**读取并保存以下四大要素：

```bash
# 1. 抓取内核主版本、小版本与精准 Commit 哈希 (最核心基线)
uname -r
# 示例输出：6.1.138-android14-11-g0c3d559bcd85-ab14529422
# -> 内核分支：android14-6.1
# -> 局部版本后缀：-android14-11
# -> 精准提交 Commit：0c3d559bcd85 (后接 c64dae9c9c9687abbe5347fff3ad)

# 2. 确认当前运行的 A/B 槽位
getprop ro.boot.slot_suffix
# 回显：_a 或 _b

# 3. 提取原装 Boot 镜像 (救砖底线资产，严禁使用裁剪包！)
# 可直接通过 Root 提取当前槽位的完整物理镜像（例如 64MB 或 96MB）
dd if=/dev/block/by-name/boot$(getprop ro.boot.slot_suffix) of=/sdcard/stock_boot.img

# 4. 反解内核满血真实运行配置 (IKCONFIG)
# 现代内核均内置了压缩配置流，可在终端使用 Python 直接还原：
python3 -c '
import zlib
with open("/sdcard/stock_boot.img", "rb") as f:
    data = f.read()
pos = data.find(b"\x1f\x8b\x08")
while pos != -1:
    try:
        decomp = zlib.decompress(data[pos:], 16 + zlib.MAX_WBITS)
        if b"CONFIG_" in decomp:
            with open("/sdcard/device_stock_full.config", "wb") as out:
                out.write(decomp)
            print("成功提取出 100% 满血原厂配置！")
            break
    except:
        pass
    pos = data.find(b"\x1f\x8b\x08", pos + 1)
'
```

---

### 三、 华为 LZ4KD 算法核心原理与源码适配准备

#### 1. LZ4KD 优势
* **LZ4K（4KB 页剪裁）**：针对移动端 OS 内存按 4KB 页面分配的特点，精简传统 LZ4 的冗余查找窗口与哈希表，压缩时延大幅降低，功耗极小。
* **Delta（跨页差分增量）**：对于连续内存页，计算当前页与上一页的字节异或/差分序列，在后台高密度冷数据压缩场景下，压缩比显著超越原生 LZ4。

#### 2. 源码结构规范（必须放置在独立子目录）
必须将算法组织为独立模块，杜绝污染内核原生根目录：
```text
lz4kd_module/
├── Kconfig               # Kconfig 描述文件 (带 default y)
├── Makefile              # 驱动 Makefile (必须使用 obj-$(CONFIG_...) 模式)
├── lz4kd.h               # 核心算法头文件
├── lz4kd_crypto.c        # Crypto API 与 scomp 同步压缩注册接口
├── lz4kd_encode.c        # 编码核心
├── lz4kd_decode.c        # 解码核心
├── lz4kd_encode_delta.c  # 差分增量编码
├── lz4kd_decode_delta.c  # 差分增量解码
└── include/linux/lz4kd.h # 暴露给内核 include 的系统级头文件
```

#### 3. `lz4kd_crypto.c` 关键实现规范 (Linux 6.1+ 必须支持 `scomp`)
```c
#include <linux/init.h>
#include <linux/module.h>
#include <linux/crypto.h>
#include <linux/vmalloc.h>
#include <crypto/internal/scompress.h> // 必须是 scompress.h，绝对不能简写为 scomp.h！
#include "lz4kd.h"

// 上下文与压缩/解压实现 ...

static struct scomp_alg scomp = {
	.alloc_ctx		= lz4kd_alloc_ctx,
	.free_ctx		= lz4kd_free_ctx,
	.compress		= lz4kd_scompress,
	.decompress		= lz4kd_sdecompress,
	.base			= {
		.cra_name		= "lz4kd",
		.cra_driver_name	= "lz4kd-scomp",
		.cra_module		= THIS_MODULE,
	}
};

static int __init lz4kd_mod_init(void) {
	int ret = crypto_register_alg(&alg_lz4kd);
	if (ret) return ret;
	ret = crypto_register_scomp(&scomp);
	if (ret) {
		crypto_unregister_alg(&alg_lz4kd);
		return ret;
	}
	return 0;
}
```

---

### 四、 构建流水线 (GitHub Actions + ACK)

本工作流基于官方 AOSP ACK（Android Common Kernel）和 TWRP 核心维护者 YukongA 的标准构建并完善补丁：

```yaml
name: Build Universal GKI LZ4KD Kernel from ACK

on:
  workflow_dispatch:
    inputs:
      TAG:
        description: 'ACK 分支 (例如 android14-6.1 / android15-6.6)'
        required: true
        default: 'android14-6.1'
      KERNEL_COMMIT:
        description: '精准锁定 Commit (与真机 uname -r 严格对齐)'
        required: false
        default: '0c3d559bcd85c64dae9c9c9687abbe5347fff3ad'
  push:
    branches:
      - main

jobs:
  build:
    name: Build LZ4KD Kernel
    runs-on: ubuntu-latest
    env:
      CCACHE_COMPILERCHECK: "%compiler% -dumpmachine; %compiler% -dumpversion"
      CCACHE_NOHASHDIR: "true"
      CCACHE_HARDLINK: "true"
    steps:
      # 1. 扩充磁盘空间 (释放 30GB+，将挂载区分离到大卷)
      - name: Maximize Build Space
        uses: easimon/maximize-build-space@master
        with:
          swap-size-mb: 8192
          root-reserve-mb: 16384
          temp-reserve-mb: 2048
          remove-dotnet: 'true'
          remove-android: 'true'
          remove-haskell: 'true'
          remove-codeql: 'true'

      # 2. 检出仓库代码 (必须在扩容后检出，避免路径漂移)
      - name: Checkout Repository
        uses: actions/checkout@v4

      # 3. 致命坑修复：将所有编译缓存重定向至 90GB+ 工作区大分区
      - name: Redirect Cache to High Capacity Partition
        run: |
          mkdir -p $GITHUB_WORKSPACE/.cache/bazel
          rm -rf /home/runner/.cache 2>/dev/null || true
          ln -sf $GITHUB_WORKSPACE/.cache /home/runner/.cache
          df -h

      # 4. 同步 Google 官方密封编译环境与精准源码基线
      - name: Download Kernel Source via Repo
        run: |
          sudo apt-get remove firefox -y 2>/dev/null || true
          sudo apt-get update
          sudo apt-get install -y repo ccache git zip unzip python3
          cd $GITHUB_WORKSPACE
          git config --global user.name "KernelBuilder"
          git config --global user.email "builder@kernel.local"
          mkdir -p android-kernel && cd android-kernel

          TARGET_TAG="${{ github.event.inputs.TAG || 'android14-6.1' }}"
          repo init --depth=1 -u https://android.googlesource.com/kernel/manifest -b "common-$TARGET_TAG" --repo-rev=v2.16
          repo --trace sync -c -j$(nproc --all) --no-tags

          TARGET_COMMIT="${{ github.event.inputs.KERNEL_COMMIT || '0c3d559bcd85c64dae9c9c9687abbe5347fff3ad' }}"
          if [ -n "$TARGET_COMMIT" ]; then
            cd common
            git fetch --depth=1 https://android.googlesource.com/kernel/common "$TARGET_COMMIT"
            git checkout FETCH_HEAD
            cd ..
          fi

      # 5. 算法注入与内核 Kbuild / 菜单注册
      - name: Inject LZ4KD Algorithm
        run: |
          GKI_ROOT=$GITHUB_WORKSPACE/android-kernel
          LZ4KD_SRC=$GITHUB_WORKSPACE/lz4kd_module

          mkdir -p $GKI_ROOT/common/crypto/lz4kd
          cp -rf $LZ4KD_SRC/* $GKI_ROOT/common/crypto/lz4kd/
          cp -rf $LZ4KD_SRC/include/linux/* $GKI_ROOT/common/include/linux/

          DRIVER_MAKEFILE=$GKI_ROOT/common/crypto/Makefile
          DRIVER_KCONFIG=$GKI_ROOT/common/crypto/Kconfig
          grep -q "lz4kd" "$DRIVER_MAKEFILE" || printf "\nobj-\$(CONFIG_CRYPTO_LZ4KD) += lz4kd/\n" >> "$DRIVER_MAKEFILE"
          grep -q "lz4kd" "$DRIVER_KCONFIG" || sed -i '/endmenu/i\source "crypto/lz4kd/Kconfig"' "$DRIVER_KCONFIG"

          # 注册到 ZRAM 静态菜单 (Scene / 性能调节 App 识别的关键)
          python3 -c '
          zcomp_file = "'$GKI_ROOT'/common/drivers/block/zram/zcomp.c"
          with open(zcomp_file, "r") as f:
              content = f.read()
          target = """#if IS_ENABLED(CONFIG_CRYPTO_ZSTD)\n\t\"zstd\",\n#endif"""
          replacement = target + """\n#if IS_ENABLED(CONFIG_CRYPTO_LZ4KD)\n\t\"lz4kd\",\n#endif"""
          if target in content and "CONFIG_CRYPTO_LZ4KD" not in content:
              content = content.replace(target, replacement, 1)
              with open(zcomp_file, "w") as f:
                  f.write(content)
              print("[+] Successfully registered lz4kd into zcomp.c backends[]")
          '

      # 6. 移除符号保护，全量导出符号支持厂商闭源驱动
      - name: Symbol and ABI Protection Removal
        working-directory: android-kernel
        run: |
          rm -f common/android/abi_gki_protected_exports_* || true
          sed -i '/^[[:space:]]*"protected_exports_list"/d' common/BUILD.bazel 2>/dev/null || true

      # 7. 清理工作树，防止版本号被打上 -dirty 导致驱动拒载
      - name: Clean Working Directory to Avoid -dirty Version
        working-directory: android-kernel
        run: |
          cd common
          git add -A
          git commit -a -m "Add LZ4KD compression algorithm" || true

      # 8. 产物上传 (只交付纯血核心与一键缝合工具，剔除无用 64MB 假 boot 和鸡肋 AnyKernel3)
      - name: Prepare Kernel Image and Repack Tool Artifacts
        run: |
          mkdir -p release_kernel
          cp -f $OUTDIR/Image release_kernel/
          cp -f $OUTDIR/zram.ko release_kernel/ 2>/dev/null || true
          cp -f tools_arm64/magiskboot release_kernel/
          cp -f repack_boot.sh release_kernel/
          chmod +x release_kernel/magiskboot release_kernel/repack_boot.sh

      - name: Upload Kernel Image and Repack Tool
        uses: actions/upload-artifact@v4
        with:
          name: Kernel_Image_and_Repack_Tool
          path: release_kernel/

      - name: Upload LZ4KD Auto Switch Module
        uses: actions/upload-artifact@v4
        with:
          name: LZ4KD_ZRAM_Auto_Switch
          path: LZ4KD_ZRAM_Auto_Switch.zip
```

---

### 五、 复盘与原因剖析

在实际推进过程中，任何一个细节的偏差都会直接导致编译中断、死机断电或无法生效。以下 12 大致命坑是全机型定制的核心教训：

#### 1. 通用 AOSP `make gki_defconfig` 裸编卡米断电
* **致命原因**：官方 `gki_defconfig` 仅有 ~660 项基础配置，而实际真机运行时拥有 **2100+ 项配置**。裸编会彻底丢弃高通/联发科平台的硬件时钟树（CLK）、总线互联（Interconnect）、SMMU 保护等驱动，CPU 上电前几毫秒连主板总线都访问不了，触发 Hard Fault 死循环复位。
* **规避原则**：必须使用官方密封 ACK + Kleaf / Bazel 编译，或者基于反解的真机满血 `.config` 编译。

#### 2. 源码拉取未锁定 Commit 导致驱动拒绝加载 (CRC Mismatch)
* **致命原因**：若只 clone `android14-6.1` 分支最新 HEAD，代码会滚动到如 `6.1.177`，而手机系统的 400+ 个闭源驱动是严格绑定在出厂 Commit（如 `6.1.138 0c3d559bcd85`）上的。函数符号 CRC 校验错位，驱动被内核集体拒载。
* **规避原则**：通过 `uname -r` 提取精准 Commit，`git fetch` 时精准锁定该 Commit。

#### 3. 外挂 `lz4kd.ko` 动态加载瞬间黑屏断电死机 (kCFI 拦截)
* **致命原因**：高通 8 Gen 3 等新平台开启了硬件级 **kCFI（内核控制流完整性保护）**。外部单独编译的模块函数指针前缺失 4 字节类型哈希，函数指针一被内核调用，CPU 直接触发硬件 `BRK` 保护，PMIC 瞬间切断供电。
* **规避原则**：**LZ4KD 必须同源内置编译（Built-in）进内核本体 `Image`**，绝不能作为孤立外挂模块加载。

#### 4. 不需要关闭 vbmeta”
* **致命真相**：Bootloader 解锁（Orange State）后，AVB 验证级别已经放开，**允许引导第三方内核**！无论更换内核还是缝合 boot，**不需要关闭 vbmeta**

#### 5. 直接覆盖 `crypto/Makefile` 导致构建系统整体崩溃
* **致命原因**：文档若简写为 `cp -rf lz4kd_module/* common/crypto/`，模块自有的简易 Makefile 会直接冲掉 Linux 原生包含几十种加密算法的核心 `Makefile`，导致整个 crypto 目录编译报错停机。
* **规避原则**：建立独立子目录 `common/crypto/lz4kd/`，在原厂 Makefile 尾部通过 `obj-$(CONFIG_CRYPTO_LZ4KD) += lz4kd/` 引入。

#### 6. Makefile 写死 `obj-m` 导致无法打入内核镜像
* **致命原因**：Makefile 若固定写为 `obj-m += lz4kd.o`，Kbuild 只会在编译外部模块时生成 `.ko`，根本不会将其符号链接进 `Image`。
* **规避原则**：必须遵循 Kconfig 动态编译语法：`obj-$(CONFIG_CRYPTO_LZ4KD) += lz4kd.o`。

#### 7. 未声明 Kconfig 导致配置被 Kbuild 静默剔除
* **致命原因**：仅在 defconfig 写入 `CONFIG_CRYPTO_LZ4KD=y`，但没有在 `Kconfig` 中声明该符号，Kbuild 在执行配置收敛时会作为未知杂质**直接静默丢弃**。
* **规避原则**：规范编写 `Kconfig` 文件，并将其声明为 `default y`。

#### 8. Linux 6.1 ZRAM 依赖的 `scompress` 头文件拼写陷阱
* **致命原因**：原代码若 include `<crypto/internal/scomp.h>`，Clang 会直接报 `file not found`。在 Linux 6.1 GKI 中，官方头文件名严格为 **`<crypto/internal/scompress.h>`**（带完整 `ress` 后缀）。

#### 9. Bazel / Kleaf 构建设施的 `savedefconfig` 强校验拦截
* **致命原因**：在构建脚本中若手动追加改动了 `gki_defconfig`，Kleaf 在运行中会调用 `savedefconfig` 对比，一旦字段顺序或格式未对齐，直接中断报：`ERROR: savedefconfig does not match`。
* **规避原则**：在 `lz4kd_module/Kconfig` 中直接声明 `default y`，保持原厂 `gki_defconfig` 原汁原味，彻底规避校验拦截。

#### 10. CI 虚拟机根分区仅剩 2GB 导致 Bazel 缓存塞满强杀 Runner
* **致命原因**：GitHub 扩容插件将 92GB 挂载在工作区，但根分区 `/dev/root` 仅剩 2GB。Bazel 默认缓存路径 `/home/runner/.cache` 处在根分区，整核编译产生巨量缓存后根分区迅速撑爆，CI 守护进程因无法写磁盘直接崩溃中断。
* **规避原则**：在检出源码后立即执行 `ln -sf $GITHUB_WORKSPACE/.cache /home/runner/.cache`，并将 Bazel cache 参数显式指定为工作区路径。

#### 11. 骁龙 8 Gen 3 纯 64 位 CPU 硬件断代导致的 `Busybox setup failed`
* **致命原因**：骁龙 8 Gen 3 硬件级砍掉了 AArch32 架构支持。官方老版 AnyKernel3 默认携带的 `busybox` / `magiskboot` 是 32 位 ARM (ELF32) 二进制文件。在 Recovery 或系统执行时，CPU 硬件因不支持 32 位指令集直接报错退出。
* **规避原则**：必须全量替换为 **ELF64 AArch64 纯 64 位静态编译**工具链。

#### 12. 开机状态下直接 `swapoff` / `reset` 触发 `Device or resource busy` (EBUSY)
* **致命原因**：Android 开机进入桌面后，系统内存守护进程（`perfd`/`lmkd`）会常驻打开 `/dev/block/zram0` 句柄。Linux 内核具有死锁保护：`if (disk_openers(disk)) return -EBUSY;`，开机后再尝试 `reset` 必被内核拒绝！
* **规避原则**：必须采用**本地继承式缝合单 Boot 镜像**或在开机早期（`post-fs-data`）由模块自动接管，严禁在开机桌面状态下强行重置。

---

### 六、 本地 Boot 镜像继承式缝合全流程 (纯血防翻车指南)

无论针对什么机型，最优雅、对系统零破坏且 100% 保留原有 TWRP 与开机引导的方案，就是在本地通过 **64 位 `magiskboot`** 进行继承式缝合：

#### 1. 使用仓库自带脚本一键缝合（最推荐）

仓库已内置开箱即用的自动缝合脚本 `repack_boot.sh`，内部已集成全部解包、替换、重封包与 100,663,296 字节校验逻辑：

```bash
# 只要将原装救砖底包 boot.img 放在同一目录下，直接运行即可：
sh repack_boot.sh

# 也支持指定任意路径：
sh repack_boot.sh /path/to/stock_boot.img /path/to/Image /path/to/final_boot.img
```
脚本将自动调用 64 位 `magiskboot`，在 1 秒内输出结构严谨对齐的 `final_lz4kd_boot.img`！

#### 2. 分步缝合 (SOP)

刷入方式：
* 在 TWRP 中切换为【安装镜像】-> 选择 `final_lz4kd_boot.img` -> 勾选【Boot】滑动刷入；
* 或在电脑 Fastboot 下直敲：`fastboot flash boot_a final_lz4kd_boot.img && fastboot reboot`。

---

### 七、 开机

#### 1. 刷入配套的magisk模块，开机自动切换zram压缩方案
开机后在终端执行：
```bash
cat /proc/version
或使用配套sh脚本测试
```

---

<a id="src-22"></a>
## 22. SUSFS 上游集成说明（上游参考）

> 来源：[`third_party/susfs4ksu/README.md`](../../third_party/susfs4ksu/README.md) · 7058 字节 · SHA256 `e5b8c8a2cdeefb99a075a863b9cb33236e33dd50a357caa85e0b3960d5047a57`
> 类别：上游参考 · 状态：上游参考（版本可能漂移）

### Introduction ##
- An addon root hiding kernel patches and userspace module for KernelSU.

- The userspace tool `ksu_susfs`, as well as the ksu module, require a susfs patched kernel to work.

### Warning #
- This is only experimental code, that said it can harm your system or cause performance hit, **YOU ARE !! W A R N E D !!** already

### Compatibility ##
- The susfs kernel patches may differ for different kernel version or even on the same kernel version, you may need to create your own patches for your kernel.

### Patch Instruction (For GKI Kernel only and building from official google artifacts) ##
**- Prerequisite -**
1. All susfs patches are mainly based on the **original official KernelSU (the one from weishu)**, since KernelSU updates frequently and susfs needs to sync up with it, so it is now suggested to just clone the KernelSU and susfs repo without tag/release tag. If the applied susfs patches fails on KernelSU, you need to rollback KernelSU version to a specific commit and apply the patches again.
2. Since v2.0.0, SUSFS does not rely on kernel features like KPROBES, KRETPROBES and HAVE_SYSCALL_TRACEPOINTS, which means it will patch all the sucompat code in KernelSU, fs/exec.c, fs/open.c, and fs/stat.c.
3. Do NOT apply custom manual hooks for sucompat unless you implement your own one instead of the susfs one.


**- Apply SUSFS patches -**
1. Make sure you follow the offical KSU guild here to clone and build the kernel with KSU: `https://kernelsu.org/guide/how-to-build.html`, the kernel root directory should be `$KERNEL_REPO/common`, you should run script to clone KernelSU in `$KERNEL_REPO`, **make sure you clone with a tag version.**
2. Clone this susfs branch with a **tag / release tag** or up to a commit message containing **"Bump version to vX.X.X"**, as they are more stable in general.
3. Run `cp ./kernel_patches/KernelSU/10_enable_susfs_for_ksu.patch $KERNEL_REPO/KernelSU/`
4. Run `cp ./kernel_patches/50_add_susfs_in_kernel-<kernel_version>.patch $KERNEL_REPO/common/`
5. Run `cp ./kernel_patches/fs/* $KERNEL_REPO/common/fs/`
6. Run `cp ./kernel_patches/include/linux/* $KERNEL_REPO/common/include/linux/`
7. Run `cd $KERNEL_REPO/KernelSU` and then `patch -p1 < 10_enable_susfs_for_ksu.patch`
8. Run `cd $KERNEL_REPO/common` and then `patch -p1 < 50_add_susfs_in_kernel.patch`, **if there are failed patches, you may try to patch them manually by yourself.**
9. If you want to make your kernel support other KSU manager variant, you can add its own hash size and hash in `ksu_is_manager_apk()` function in `KernelSU/kernel/apk_sign.c`
10. Make sure again to have `CONFIG_KSU` and `CONFIG_KSU_SUSFS` enabled before building the kernel, some other SUSFS feature may be disabled by default, you may enable/disable them via `menuconfig`, `kernel defconfig`, or change the `default [y|n]` option under each `config KSU_SUSFS_` option in `$KernelSU_repo/kernel/Kconfig` if you build with a new defconfig every time.
11. For `gki kernel android14` or above, if you are building from google artifacts, it is necessary to delete the file `$KERNEL_REPO/common/android/abi_gki_protected_exports_aarch64` and `$KERNEL_REPO/common/android/abi_gki_protected_exports_x86_64`, otherwise some modules like WiFi will not work. Or you can just remove those files whenever they exist in your kernel repo.
12. If you want to flash the fresh built gki boot.img, then before you build the kernel, first you need to fix or hardcode the `local spl_date` in function `build_gki_boot_images()` in `$KERNEL_REPO/build/kernel/build_utils.sh` to match the current boot security patch level of your phone. Or you can just use magiskboot to unpack and repack the built kernel for your stock boot.img.
13. Build and flash the kernel.
14. For other building tips, please refer to the section **[Other Building Tips]** below.

### Build ksu_susfs userspace tool ##
1. Run `./build_ksu_susfs_tool.sh` to build the userspace tool `ksu_susfs`, and the arm64 and arm binary will be copied to `ksu_module_susfs/tools/` as well.
2. Now you can also push the compiled `ksu_susfs` tool to `/data/adb/ksu/bin/` so that you can run it directly in adb root shell or termux root shell, as well as in your own ksu modules.

### Build susfs4ksu module ##
- The ksu module here is just a demo to show how to use it.
- It will also copy the `ksu_susfs` tool to `/data/adb/ksu/bin/` as well when installing the module.

1. ksu_susfs tool can be run in any stage scripts, post-fs-data.sh, services.sh, boot-completed.sh according to your own need.
2. Run `./build_ksu_module.sh` to build the susfs KSU module.

### Usage of ksu_susfs and supported features ##
- Run `ksu_susfs` in root shell for detailed usages.
- See `$KernelSU_repo/kernel/Kconfig` for supported features after applying the susfs patches.

### Other Building Tips ##
- To only remove the `-dirty` string from kernel release string, open file `$KERNEL_ROOT/scripts/setlocalversion`, then look for all the lines that containing `printf '%s' -dirty`, and replace it with `printf '%s' ''`
- Alternatively, If you want to directly hardcode the whole kernel release string, then open file `$KERNEL_ROOT/scripts/setlocalversion`, look for the last line `echo "$res"`, and for example, replace it with `echo "-android13-01-gb123456789012-ab12345678"`
- To hardcode your kernel version string, open `$KERNEL_ROOT/scripts/mkcompile_h`, and look for line `UTS_VERSION="$(echo $UTS_VERSION $CONFIG_FLAGS $TIMESTAMP | cut -b -$UTS_LEN)"`, then for example, replace it with `UTS_VERSION="#1 SMP PREEMPT Mon Jan 1 18:00:00 UTC 2024"`. But for kernel 6.1+, you need to edit `${KERNEL_ROOT}/init/Makefile`, and look for line `build-timestamp = $(or $(KBUILD_BUILD_TIMESTAMP), $(build-timestamp-auto))`, replace it with your own timestamp, like `build-timestamp = "Wed Jan 30 12:00:00 UTC 2025"`
- To hardcode your kernel version string which can be seen from /proc/version, open `$KERNEL_ROOT/scripts/mkcompile_h`, then search for variable name `LINUX_COMPILE_BY` and `LINUX_COMPILE_HOST`, then for example, append `LINUX_COMPILE_BY=build-user` and `LINUX_COMPILE_HOST=build-host` after line `UTS_VERSION="$(echo $UTS_VERSION $CONFIG_FLAGS $TIMESTAMP | cut -b -$UTS_LEN)"`
- To spoof the `/proc/config.gz` with the stock config, 

   1. Make sure you are on the stock ROM and using stock kernel.
   2. Use adb shell or root shell to pull your stock `/proc/config.gz` from your device to PC.
   3. Decompress it using `gunzip` or whatever tools, then copy it to `$KERNEL_ROOT/arch/arm64/configs/stock_defconfig`
   4. Open file `$KERNEL_ROOT/kernel/Makefile`.
   5. Look for line `$(obj)/config_data: $(KCONFIG_CONFIG) FORCE`, and replace it with `$(obj)/config_data: arch/arm64/configs/stock_defconfig FORCE`

### Credits ##
- KernelSU: https://github.com/tiann/KernelSU
- KernelSU fork: https://github.com/5ec1cff/KernelSU
- @Kartatz: for ideas and original commit from https://github.com/Dominium-Apum/kernel_xiaomi_chime/pull/1/commits/74f8d4ecacd343432bb8137b7e7fbe3fd9fef189

### Telegram ##
- @simonpunk

---

## 附录 A. 生成器与维护

- 脚本：[`dash/scripts/collect-notes.py`](../../dash/scripts/collect-notes.py)
- 清单：脚本顶部的 `SOURCES`（按顺序合并；新增笔记请同时更新 README 和本清单）。
- 幂等：同一组源文件内容/时间不变时，重复运行输出相同；`--check` 只在输出过期时失败。
- 安全：可用 `DASH_SECRET_GUARD` 环境变量指定敏感串做拒合检查；不会读取设备、不会写源文件。
