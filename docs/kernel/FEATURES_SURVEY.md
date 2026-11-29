# 特性调查:WildKernels / GKID / EVONIX vs dash

调查日期:2026-11-21(当日完成补丁级核查与决策定案)。来源(均为当日浅克隆
核对源码/补丁签名):

- `WK-GKI` = [WildKernels/GKI_KernelSU_SUSFS](https://github.com/WildKernels/GKI_KernelSU_SUSFS)
- `WK-OP13` = [WildKernels/OnePlus_KernelSU_SUSFS](https://github.com/WildKernels/OnePlus_KernelSU_SUSFS)
- `WK-P` = [WildPlusKernel/kernel_patches](https://github.com/WildPlusKernel/kernel_patches)(WK 通用补丁本体,已逐个通读)
- `GKID` = [ahmed-alnassif/GKID-Kernels](https://github.com/ahmed-alnassif/GKID-Kernels)
- `EVONIX` = [NEESCHAL-3/EVONIX-Kernel](https://github.com/NEESCHAL-3/EVONIX-Kernel)(同域:POCO X7 Pro/Turbo 4 `rodin`/MT6899,HyperOS,GKI 6.6.144,同 root 栈,同款 clang r614150+ThinLTO)
- 本仓内核树 `dash/src/aosp/common`(android15-6.6 @ e6c23f621,**6.6.143**)

> **2026-11-24 更新**：仓库已改为跟随 `android15-6.6` 分支 tip
> `a5c942b8c`（6.6.144-r01）；EVONIX ADIOS 已更新到 `901a0cf`，WK-P/GKID
> 快照无变化。同日新增 `180-stable-backports`（UDP/IPv6/DAMON/writeback）
> 与运行时配置补充（DroidVM/Wine/Docker/Landlock/大页），详见文末
> “2026-11-24 运行时能力与 EVONIX 落地盘点”。本文其余调查与决策记录保持
> 2026-11-21 快照，不逐条重写。

**验证等级**:全部为静态核查(补丁通读 / 代码逐行比对 / changelog 比对),未实测。

## 使用方式

**性质图例**（以正文行内图标标注，不单独列表）：

- 🔧 纯 Kconfig 开关——上游已有特性，零源码风险
- 🏷️ 官方/上游——主线内核、Google backport、知名独立上游
- 🏭 厂商补丁——Motorola / OnePlus OSS 导出
- ✍️ 仓库作者自研（fatalcoder524 / Ahmed Al-Nassif）
- 👤 社区知名作者——Sultan(kerneltoast)/ Panchajanya1999 等
- ❓ 来源不明——无签名，社区流传
- 外部来源代号：DADA / OPT / BIXI / ONEFEI（见文末 2026-11-28 小米调查节）

**决策语义**:`✅ 已落地(实机生效)` = 已在真机 `6.6.144-4k #1` 实测运行
（见「2026-11-28 特性状态实机复核」）；`部分落地` = 只完成部分能力；`不做(原因)` =
定案不做；`待决策` = 等机主决定；`未做` = 已记录本轮不做；`已证伪` = 经核实不是缺口；
`保持 stock` = 用厂商模块不自研；`观察` = 仅监控；`待定` = 需进一步调查/实测。

**结构**:§决策总表 是唯一权威台账(每行一项);细节机制集中在文末
**调查纪要 R1–R8**,行内以 `→ R#` 指向。各「做」项的实施落点见文末
**实施状态(2026-11-21)**。

## 决策总表（合并单一表）

> 本表是**唯一权威台账**，每行一项。「性质/来源」沿用上文图例（🔧 🏷️ 🏭 ✍️ 👤 ❓）
> 或外部来源代号（DADA/OPT/BIXI/ONEFEI，见文末 2026-11-28 小米调查节）。「决策」取
> ✅已落地/实机生效、不做、待决策、未做、已证伪、保持 stock、观察。
> 原分表（网络/性能/文件系统/电池/安全/容器）的 72 行与文末小米对比表已合并于此；
> 正文 R1–R8 调查纪要、实机记录保留为叙述，其附表已改写为项目符号以避免第二个表。

| 分类 | 特性 | 性质/来源 | 说明 | dash 现状 | 决策 |
|---|---|---|---|---|---|
| 网络 | BBR v1 / CUBIC / WireGuard / IPsec ESP / FQ / FQ-CoDel / SCH_INGRESS | 🔧 | 上游自带 | ✅ | — |
| 网络 | BBRv3 | 🏷️+✍️ | ACK 6.6 现存 TCP_CONG_BBR 是 v1;采用 WK android15-6.6 KABI 版 → R1 | ⚠️ | **✅ 已落地(实机生效)**——`110-net-bbrv3`(WK android15-6.6 KABI 版);静态已核→构建 CRC 零漂移见 TEST_REPORT §24;实机 ss -i/mihomo 回归待刷后 |
| 网络 | Westwood+/BIC/HTCP | 🔧 | 上游 Kconfig,CC 状态全存 icsk_ca_priv,不触 ABI,默认仍 cubic | ⚠️ 仅 CUBIC+BBR | **✅ 已落地(实机生效)**——批次1 config,默认仍 cubic |
| 网络 | CAKE / PIE / FQ-PIE qdisc | 🔧 | 上游 Kconfig(stock 未开;`NET_SCH_FQ_PIE` 可同批) | ⚠️ | **✅ 已落地(实机生效)**——批次1 config,均内建,不设默认 |
| 网络 | IP Set 全家桶 | 🔧 | 16 种 set 类型,现仅 HASH_IP/HASH_NET → 补齐其余 14 种 | ⚠️ | **✅ 已落地(实机生效)**——批次1 config,补齐其余 14 种(含 bitmap:ipmac/list:set) |
| 网络 | TTL / HL target | 🔧 | iptables 改 TTL/Hop-Limit(热点共享检测对抗用) | ⚠️ | **不做**——无此需求,要时再开 |
| 网络 | CIFS(SMB) | 🔧 | 上游 Kconfig | ❌ | **不做**——手机无场景,体积/攻击面 |
| 网络 | IPv6_NAT_FIX | ✍️ | 实为 config_data 伪装(藏 config.gz 里的 IP6_NF_NAT)→ R5 | ❌ | **不做**——正常启用无需藏;单条伪装无意义 |
| 网络 | force_tcp_nodelay | 👤 | 实为 setsockopt 劫持 → R5 | ❌ | **不做**——吞掉合法 TCP 选项;Go/mihomo 已默认 nodelay |
| 网络 | TCP 重传生命周期/urgent data 修复 | 🏷️ | 主线修复;urgent data 已进 stable 6.6.157,重传生命周期仍不在 → R7 | ❌ | **✅ 已落地(实机生效)**——重传生命周期 = `tcp: fix use-after-free of retransmit_skb_hint`(fe99bbeee5c5,EVONIX d450c2a2dadf 同源,入 110-net-bbrv3);urgent data 部分仍批次0 |
| 网络 | UDP tunnel segmentation UAF 修复 | 🏷️ | 主线内存安全修复;UDP tunnel/GSO 组已进 6.6.151–161(大概率覆盖) → R7 | ❌ | **✅ 已合入(实机生效)**——EVONIX `efef513`（udp: fix potential use-after-free in tunnel segmentation），入 `180-stable-backports/0001` |
| 网络 | IPv6 checksum bounds/ext 扩展头/SR 校验修复 | 🏷️ | 主线解析加固;checksum bounds 已进 6.6.158 → R7;IP6_NF_NAT=y 在用 | ❌ | **✅ 已合入(实机生效)**——EVONIX `180b3a5`（ipv6_find_hdr 越界）、`5780267`（SEG6_ATTR_DST 长度）、`9ff62f1`（skb_checksum_setup_ipv6 pull 下溢），入 `180-stable-backports/0002` |
| 性能 / 调度 | HMBIRD SCX(sched_ext 移植) | 🏭 | OnePlus fengchi;HyperOS 无 hmbird daemon → R6 | ❌ | **不做**——零收益,与 MTK EAS/HyperOS 冲突 |
| 性能 / 调度 | CPU 扫描顺序修正 | 🏷️ | Hao Jia 上游提交,1 行;stable 6.6 已含,ACK 树未含 = 补齐上游 → R2 | ❌ | **✅ 已落地(实机生效)**——WK-P 原版(=上游 20e508d375c0),入 100-sched-eevdf |
| 性能 / 调度 | CACHE_HOT_BUDDY 关闭 | 👤 | Sultan 1 行(features.h);DSU 同簇迁移不掉局部性 → R2 | ❌ | **✅ 已落地(实机生效)**—— Sultan 原版,SCHED_FEAT(false);与 MTK EAS 叠加实测待刷后 |
| 性能 / 调度 | PREEMPT_SHORT backport | 🏷️ | 上游 v6.12 EEVDF 特性:短 slice eligible 任务可抢占长任务 → R2 | ❌ | **✅ 已落地(实机生效)**——上游 85e511df3cec 适配(did/do_preempt_short + vlag 保护取消),保留 android_rvh_update_deadline/android_vh_resched_curr_lazy;feature 默认 true |
| 性能 / 调度 | mem_opt_prefetch | 🏭 | Motorola 2015:copy_template.S +2 条 prfm(=GKID 0007 同补丁) → R3 | ❌ | **✅ 已落地(实机生效)**——WK-P 原版,入 120-arm64-perf |
| 性能 / 调度 | arm64 memcmp(0008) | 🏷️+👤 | 直接取自 WK-P/GKID 补丁;代码本体是 Arm optimized-routines 用户态库 7a9fd1603e 的 SIMD 实现,不是 Linux 内核上游补丁 → R3 | ❌ | **✅ 保留(未检查、待验证)**——WK-P 原版;≥160B SIMD 路径无 kernel_neon_begin 保护,内核 FPSIMD 上下文安全性尚未完成专项检查;按机主决策保留,刷机前后需做调用上下文审计与压力回归,当前不宣称安全性已验证 |
| 性能 / 调度 | arm64 clear_page 16B 对齐(0017) | 👤 | Sultan 1 行 `.p2align 4`;INIT_ON_ALLOC=y 故为热路径 → R3 | ❌ | **✅ 已落地(实机生效)**——适配为 GKI 的 `__pi_clear_page` 符号前 .p2align 4 |
| 性能 / 调度 | int_sqrt 3x | 👤 | StatixOS 起源,微基准 3x → R3 | ❌ | **✅ 已落地(实机生效)**——WK-P 原版(lib/math/int_sqrt.c) |
| 性能 / 调度 | file_struct 8B 对齐 / fs cache pressure | ✍️ | → R3 | ❌ | **不做**——收益趋零 + CRC 风险 / 运行时 sysctl 即可 |
| 性能 / 调度 | 300Hz timer | 🔧 | stock 250Hz | ⚠️ | **不做**——收益边际,功耗回归风险大 |
| 性能 / 调度 | Fake config | ✍️ | 伪装 /proc/config* | ❌ | **不做**——已有 SUSFS spoof_cmdline |
| 性能 / 调度 | hide_adb_jdwp_sockets | ❓/✍️ | 对 app-UID 四层隐藏 adbd/jdwp-control → R5;依赖 helper 已自带 | ❌ | **✅ 已落地(实机生效)**——readdir/avc 半入 010-bakasu-susfs,af_unix 半入 115-hide-appsockets;fs/susfs.c+SUSFS_FILLDIR_SKIP 经 `patches/susfs-overrides/`(apply-patches.sh 安装后套用);shell(2000)/root 调试不受影响,adb 回归待实机 |
| 性能 / 调度 | 模块强制加载(fail signature) | 👤 | Pzqqt | ✅ 超集 | **不做**——vendor-ko-compat 更全 |
| 性能 / 调度 | LTO Full | 🔧 | `CONFIG_LTO_CLANG_FULL`(arch/Kconfig:770;stock 本身 LTO_NONE) | ✅ ThinLTO | **配置/阻塞修复已落地,完整构建未完成**——默认生产配置为 LTO_CLANG_FULL;日常编译/CRC/KMI 验证统一 FAST=1 NoLTO;本轮已修 OpenSSL 4 host-tool 与 arm64 idmap KCFI 阻塞,最终重链接因耗时由机主要求停止,不宣称构建通过 |
| 性能 / 调度 | RCU lazy callbacks | 🔧 | 上游 Kconfig;批量延后 RCU callback 以争取 idle/省电 | ⚠️ stock 有能力但 DEFAULT_OFF | **✅ 已落地(实机生效)**——`CONFIG_RCU_LAZY=y`,并关闭 `RCU_LAZY_DEFAULT_OFF`;异常时 `rcutree.enable_rcu_lazy=0` 回退 |
| 性能 / 调度 | Power-efficient workqueue 默认启用 | 🔧 | 上游 Kconfig;把标记为 power-efficient 的工作导向 unbound 队列 → R6 | ❌ | **✅ 已落地(实机生效)**——`CONFIG_WQ_POWER_EFFICIENT_DEFAULT=y`;`workqueue.power_efficient=0` 回退 |
| 性能 / 调度 | KFENCE deferrable timer | 🔧 | 上游 Kconfig;允许 KFENCE sample timer 在 idle 时延后 → R6 | ❌ | **✅ 已落地(实机生效)**——`CONFIG_KFENCE_DEFERRABLE=y`;等价运行时参数 `kfence.deferrable=1`,本仓未开会与该模式冲突的 KFENCE KUnit 自测 |
| 性能 / 调度 | ARM64 `-mtune` | 🔧+✍️ | 只改指令调度/延迟模型,不改 ISA/ABI;实机 4×A720+3×A725+1×X925 | ❌ | **✅ 已落地(实机生效)**——自加 `DASH_ARM64_TUNE` choice,默认保守选最大同构能效簇 A720;可切 A725/X925/无 |
| 性能 / 调度 | AutoFDO 构建支持 | 🏷️+🔧 | LLVM sample-profile 优化,与 MLGO 相互独立;arm64 profile 可由 SPE 或 ETM/ETE 采集 | ❌ | **✅ 已落地——直接用 pinned ACK 自带预制 profile**——取仓库内 `android/gki/aarch64/afdo/kernel.afdo`(6.6.142 采集,4.0MiB),SHA256 写入 `versions.env` 并由 `verify_autofdo_profile` 每次构建前校验;`CONFIG_AUTOFDO_CLANG=y`+`CLANG_AUTOFDO_PROFILE` 自动接线,NoLTO 全量构建实测 3188 个 TU 带 `-fprofile-sample-use`。自采(SPE/ETE)降为可选项,不再阻塞;未刷机、未做性能 A/B |
| 性能 / 调度 | MGLO(=LLVM MLGO) | 🏷️/🔧 | WK 实际仅加 LLVM MLGO regalloc release advisor;本仓 AOSP clang r614150 已带 MLGO 模型 → R4 | ⚠️ | **✅ 已落地(实机生效)**——新增 `CONFIG_DASH_MLGO_REGALLOC`(默认 y)经 `KBUILD_CFLAGS` 与 `KBUILD_LDFLAGS`(Full LTO 的 LLD 后端)注入 `-regalloc-enable-advisor=release`;`configure.sh` 以真实 NoLTO/LTO 双路径探针断言 advisor 可创建,全量构建实测 3230 个 TU 带该参数。AutoFDO 已拆为独立一行 |
| 性能 / 调度 | schedutil 限流溢出/policy init 修复 | 🏷️ | 主线修复;限流溢出已进 stable 6.6.157,policy init 不在 → R7 | ❌ | **✅ policy init 已落地(实机生效)**——`cpufreq: initialize policy rwsem before sysfs publication`(3e5d1bf4bd68)+`zero-initialize policy cpumask`(54d37bcf2f49);限流溢出仍批次0 |
| 性能 / 调度 | uclamp DVFS 通知/EAS carryover 修复 | 🏷️ | 主线修复,不在 stable;MTK EAS 高相关 | ❌ | **✅ uclamp DVFS 通知已落地(实机生效)**——EVONIX cf8010f36cdb(`uclamp_update_active` 尾部比较 rq min/max 变化后 `cpufreq_update_util`);**更正**:「EAS carryover」在 EVONIX/主线均无对得上号的 commit,无实装对象(见落地批次注) |
| 性能 / 调度 | misfit 迁移/CPU-group 选择修复 | 🏷️ | 主线 EAS 修复;同族已进 6.6.158 → R7 | ❌ | **✅ 已落地(实机生效)**——`58eeb2d79b54`(misfit 失败不入 backoff)+`0fbd428d0788`(dst CPU 无容量收益时不计 misfit);同族 6.6.158 部分仍批次0 |
| 性能 / 调度 | RT push-IPI livelock 修复 | 🏷️ | 主线 RT 均衡修复,不在 stable | ❌ | **✅ 已落地(实机生效)**——`sched/rt: Have RT_PUSH_IPI be default off for non PREEMPT_RT`(dd29c017aed6) |
| 性能 / 调度 | POSIX CPU-timer 竞态/PID 泄漏修复 | 🏷️ | 6.12+ 重构系列;CVE-2026-98260 同族,exec cleanup 已进 6.6.158 → R7 | ❌ | **不做**——不手动管理:等 stable 自行下发(公开利用族系 stable 会追),重构主体审计面过大 |
| 性能 / 调度 | timer slack RT 继承修复 | 🏷️ | 主线修复,不在 stable | ❌ | **✅ 已落地(实机生效)**——stable e8bbcc00760d + chenguanyou RT 父继承修正(EVONIX 84b614906274 同源,init_task/fork/core) |
| 性能 / 调度 | arm64 per-cpu write 修复 | 🏷️ | 主线 arch/arm64 修复,零 ABI,不在 stable | ❌ | **✅ 已落地(实机生效)**——`this_cpu_and` 掩码(44274c657256)+`this_cpu_write` 括号(885bff055a0f) |
| 性能 / 调度 | OPP/EM 解析修复 | 🏷️ | 主线修复;OPP 竞态已进 6.6.160,EM 不在 → R7 | ❌ | **✅ 已落地(实机生效)**——`opp: fix memory leak in supply parsing`(f0776d142e53)+`prevent frequency calculation overflow`(dcaa77d10ea1);竞态(932ebfad767b)仍批次0 |
| 性能 / 调度 | MGLRU suspend 可中断 | 🏷️ | 主线修复,不在 stable;MGLRU 已启用 | ❌ | **✅ 已落地(实机生效)**——上游 dc37771a43d4(经 ACK b61e79936c0b),memcg fairness guard 前查取消,mm/memcontrol.c+mm/vmscan.c(后者与 030 hooks 交错归 030) |
| 性能 / 调度 | DAMON 修复组(6.6.145 收录) | 🏷️ | stable 官方下发 → R7 | ❌ | **✅ 已合入(实机生效)**——EVONIX 8 个剩余修复（区间校验/合并边界/sysfs 错误路径等）入 `180-stable-backports/0003`；另有 4 个已由 6.6.144 基线收录 |
| 性能 / 调度 | TLB/writeback 修复组(6.6.145 收录) | 🏷️ | stable 官方下发;此前误写含 PSI,复核 6.6.145 changelog 未见 PSI 条目 → R7 | ❌ | **✅ 已合入(实机生效,2026-11-28)**——TLB `b6bb0e7` 已由 6.6.144 基线收录；writeback 竞态/UAF/list_lock 组与 ext4 writeback 入 `180-stable-backports/0004-0005`。`bdi_writeback` 新字段已移到已有 union 之后以避免移动既有字段偏移，仍标记为 GKI KMI 观察项 |
| 文件系统 / I/O | F2FS GC 50ms / uncongestion 6ms / min_fsync_blocks 20 | ✍️/👤 | 三件套 → R5;OPPO/Huawei 量产同款 | ❌ | **✅ 已落地(实机生效)**——gc.h/segment.h 入 130-f2fs-perf,f2fs.h 的 6ms 与 file.c move-range 修复并入 060 文件块;060 回归=构建级通过,运行时待实机 |
| 文件系统 / I/O | ext4 commit age 5→30s | ✍️/👤 | Arjan distro tweak → R5 | ❌ | **不做**——rw ext4 少;可用挂载参数 `commit=` 调 |
| 文件系统 / I/O | SK_MEM_PACKETS 256→1024 | ✍️ | 即 net.core.wmem/rmem_max 默认 ×4 → R5 | ❌ | **不做**——运行时 sysctl 可调(同 cache pressure 立场) |
| 文件系统 / I/O | ADIOS I/O 调度器 | 🏷️ | 独立上游(Masahito Suzuki 2025);EVONIX 用于 UFS 4.0 MCQ 默认 | ❌ | **✅ 已落地(实机生效)**——EVONIX `901a0cf` 版入 `160-block-adios`，`CONFIG_MQ_IOSCHED_ADIOS=y` + `CONFIG_EVONIX_IO_PRIO=y`（前台同步读保护，上游 default y）；并设为默认（`MQ_IOSCHED_DEFAULT_ADIOS=y`）；刷入后仍可手动与 mq-deadline A/B |
| 文件系统 / I/O | zRAM LZ4 回写 / mq-deadline / schedutil | 🔧 | stock | ✅ 超集 | —(lz4kd+ExtM 实跑) |
| 文件系统 / I/O | ext4 orphan 泄漏/DIO fallback 修复 | 🏷️ | 主线修复;orphan 已进 6.6.157 → R7 | ❌ | **⛔ orphan 部分批次0;DIO fallback 无已合并主线修复(2026-09 RFC 仅 atomic write,6.6 无该路径)且 EVONIX 亦未实装——无对象,不再追** |
| 文件系统 / I/O | F2FS move-range 校验/writeback 报错修复 | 🏷️ | 主线修复,不在 stable;HyperOS 文件管理走 move-range | ❌ | **✅ 已落地(实机生效)**——`f2fs: reject overlapping move range after len expansion`(28c1ef094e7c,fs/f2fs/file.c 归 060) |
| 文件系统 / I/O | swap readahead ceiling 修复 | 🏷️ | 主线修复,不在 stable;swap=zRAM | ❌ | **✅ 已落地(实机生效)**——EVONIX ca0a0229886b(mm/swap_state.c;作者自述为本地 policy-bound 修正,非上游 cherry-pick) |
| 电池 / 电源 | Freezer timeout 20s→1s | 👤 | Sultan;还锁死 sysfs 写入口 → R5 | ❌ | **不做**——与厂商冻结策略交叉,收益仅死锁场景 |
| 电池 / 电源 | alarmtimer 唤醒窗口收敛 | ✍️ | 固定 2s → 最近到期+1ms → R5 | ❌ | **✅ 已落地(实机生效)**——WK-P minimise_wakeup_time 原版 |
| 电池 / 电源 | s2idle 单次唤醒 | 👤 | Sultan:pm_abort_suspend 到 1 才调 s2idle_wake → R5 | ❌ | **✅ 已落地(实机生效)**——WK-P avoid_extra_s2idle_wake_attempts 原版(drivers/base/power/wakeup.c) |
| 电池 / 电源 | wakelock 全局 500ms cap | 👤 | 无超时 wake_lock 强制过期 → R5 | ❌ | **不做**——HyperOS critical 路径依赖无超时 wake_lock |
| 电池 / 电源 | SDP 900mA 充电 | ✍️ | 纯 oplus/高通方案(DT 属性) → R5 | ❌ | **不做**——MTK 充电栈不可移植 |
| 安全 / 隐藏 | SUSFS 全套 | 🏷️ | simonpunk;pin f98f082 实为 **v2.4.0**(STATUS 曾误标 v2.3.0 已订正) | ✅ v2.4.0;实机 10 项 enabled_features(含 priority-uid filter) | — |
| 安全 / 隐藏 | SUSFS priority-uid filter | 🏷️ | f98f082 门控,apply-patches.sh 注入 Kconfig | ✅ 2026-11-21 启用 | — |
| 安全 / 隐藏 | maps 伪装(maphide) | 👤 | backslashxx,WK-P 归档 → R8 | ✅ SUSFS sus_map 已启用(`SUS_MAP=y`) | **不做**——sus_map 覆盖同域 |
| 安全 / 隐藏 | Baseband Guard(BBG LSM) | 🏷️ | vc-teahouse 上游(EVONIX 按 commit `a54e0dc6cf0a` 集成) | ❌ | **✅ 已落地(实机生效)**——LSM 本体通用(allowlist=boot/dtbo/userdata/super/vbmeta 等 Android 分区,无高通依赖;efisp 为 WK 另发的高通向补丁,未采用);`CONFIG_BBG=y`+CONFIG_LSM 末尾追加 baseband_guard(与 EVONIX 相同);BBG_BLOCK_BOOT/RECOVERY 保持 n,不影响刷机 |
| 安全 / 隐藏 | Unicode bypass fix(零宽字符) | ❓/✍️ | casefold 空分解边界修复;上游从未采纳 → R5 | ❌ | **✅ 已落地(实机生效)**——WK-P unicode_bypass_fix_6.1+(fs/unicode/utf8-norm.c);casefold 回归待实机 |
| 安全 / 隐藏 | AVC log spoofing | ✍️ | KSU 触发路径 avc 日志伪装 | ❌ | **✅ 已有(SUSFS v2.4.0 自带,无需移植)**——avc.c audit 回调已按 `susfs_ksu_sid→priv_app_sid` 伪装,sid 由 KSU susfs 集成注入;开关=`ksu_susfs enable_avc_log_spoofing`,当前 `.susfs.json` 为 `false`(默认关);gkid 版为其 KSU fork 专属实现,与 SUSFS 上游同域,不重复移植 |
| 安全 / 隐藏 | throne_tracker kthread / supercall pull-list | ✍️ | gkid KSU fork 专属 → R5 | ❌ | **不做**——跟 BakaSU 上游 |
| 安全 / 隐藏 | Multiple Managers | ✍️/🔧 | BakaSU 已带 | ✅ | — |
| 安全 / 隐藏 | ptrace leak fix(<5.16) / vendor modules blacklist / uname 自定义伪装串 | ✍️/🏷️ | — | ❌ | **不做**(6.6 不适用 / dash 无对应模块 / 我们伪装 stock 串更优) |
| 容器 / 驱动 / 生态 | DroidSpaces | 🏷️ | 官方配方(与我们 090 同源) | ✅ 内核 + 用户态 v7.2.0；`droidspaces check` 全绿；Alpine NAT 容器冒烟通过 | — |
| 容器 / 驱动 / 生态 | NoMount / Mountify | 🏷️ | 上游 metamodule | ✅ 内建 v2.3.1 | —(已选型 NoMount) |
| 容器 / 驱动 / 生态 | ZeroMount(NoMount 替代) | 🏷️ | 自研 VFS 驱动+Rust,3 策略回退+WebUI+bootloop guard → R8 | ❌ | **不做**——只用 NoMount;bootloop guard/策略回退仅作思路参考 |
| 容器 / 驱动 / 生态 | NTSync | 🏷️+🔧 | 主线驱动(Wine)backport,/dev/ntsync | ❌ | **✅ 已落地(实机生效)**——WK-P ntsync_base+compat_android15-6.6(主线 v6.14 驱动),`CONFIG_NTSYNC=y` 内建 |
| 容器 / 驱动 / 生态 | NetHunter + WirelessKSU | 🔧+✍️ | 渗透驱动 + monitor-mode patch | ❌ | **不做**——维护面大,需要时单独评估 |
| 容器 / 驱动 / 生态 | ReSuSFS / apply_kernel_compat.py / usbadb_gate | ✍️ | 用户态/反纪律/自写驱动 | ❌ | **不做**(管理器生态 / 与"补丁可审"相反 / 无场景) |
| 容器 / 驱动 / 生态 | 多 Root 变体 | 🏷️ | 各上游 fork | ✅ 已选 BakaSU | — |
| 小米(外部来源) | MFZ 内存冻结（`mfz_*`+`anno_writeback_*`） | BIXI(6.6 高通)/ONEFEI 0048 | bixi 机型 zram 侧冻结 cgroup 页打标；**dash 不用 MFZ** | stock dash `MI_MEMORY_FREEZE=n`，故无此节点（正常） | **已证伪(对 dash)**——是 bixi/高通特性，dash 走 XRING；不移植 |
| 小米(外部来源) | **ExtM 写回**（`backing_dev`/`bd_stat`/`idle_stat`/`writeback_limit`） | BIXI/ONEFEI 0047 | ExtM 写回后端；我们已有 `backing_dev`/`bd_stat` | ✅ 部分已有（dm-71 回写生效） | **未做**——dash 已可用，不追加 MFZ sysfs（MFZ 对 dash 不适用） |
| 小米(外部来源) | `mi_wmark`（extra_free_kbytes 替代） | BIXI/dada | 提供 `/sys/kernel/mi_wmark/extra_free_kbytes` | ❌ 无该节点；但 userspace shim 已写 watermark_scale_factor=50 | **已证伪(非必需)**——userspace 已兜底 |
| 小米(外部来源) | `min_free_order_shift` | 6.x 已删 | 老接口 | ❌ 不存在；stock 亦无效 | **已证伪**——伪缺口，不做 |
| 小米(外部来源) | **XRING `zgroup_enable`/`zgroup_wb`** | HIKARI(mt6991 厂商源码) | dash 真正的 zram 分组/按 memcg 回写开关；源码 `drivers/block/zram/zgroup{,_wb}.c` | ✅ 节点存在（值 0），`[zram]` 含 `zgroup_enable_show` | **待决策**——是否启用/对齐 stock；禁伪造空节点 |
| 小米(外部来源) | **XRING `memory.xswapd.*`**（后台换出线程） | HIKARI(mt6991) | stock `CONFIG_XRING_ZRAM_XSWAPD=y`；源码 `xswapd.c` | ✅ `/dev/memcg/memory.xswapd.*` 节点在 | **待决策**——是否对齐 stock xswapd 行为 |
| 小米(外部来源) | **XRING `LZ4P` zram 压缩算法**（`CONFIG_XRING_ZRAM_LZ4P`） | MARBLE(mt6878, 唯一公开完整源码) | X-Ring 自研 LZ4 变体 + NEON 汇编（`lib/lz4p/`，含 `lz4p_encode.S`/`lz4p_decode.S`）；`zcomp.c` 注册为 `"lz4p"` | ❌ **dash 没有**：设备 `comp_algorithm` 只有 `lzo lzo-rle lz4 zstd [lz4kd]`；vendor `zram.ko` 中 `lz4p` 字符串计数 **0** | **未做**——可选性能项；需先确认 dash 厂商后端是否预留该算法名 |
| 小米(外部来源) | **XRING `SMART_CACHE` 配置位**（`CONFIG_XRING_SMART_CACHE`） | HIKARI(`turner.config`) | `turner`(K Pad) 有 `XRING_SMART_CACHE=y`，而 `dash.config` **无**该行；但 dash 运行态确有 `smart_cache_attr_group`+`SmartCacheEnable=true` | ⚠️ 节点生效但非 dash 配置位声明 → 由 vendor `zram.ko`/ExtM 自带 | **观察**——不要凭 `turner.config` 给 dash 加该符号 |
| 小米(外部来源) | `vip_sched` | dada（SM8750） | XRING QoS 调度模块，hook binder/rwsem/pi | ✅ stock `vip_sched.ko` 已加载（依赖 5 个模块） | **未做**——保持 stock；dada 版标 DO NOT LOAD（PARTIAL） |
| 小米(外部来源) | `mi_reclaim` | dada | 内存回收优化模块 | ✅ stock 已加载且工作（refill_total 15567） | **未做**——保持 stock（dada 版 DO NOT LOAD） |
| 小米(外部来源) | `rss_monitor` | dada | RSS 监控 | ✅ stock 已加载 | **未做**——保持 stock |
| 小米(外部来源) | `mi_mempool` / `mi_memory` | dada | 内存池/内存管理 | ✅ stock 已加载 | **未做**——保持 stock |
| 小米(外部来源) | `dynamic_readahead` | dada/BIXI | 动态预读（cgroup/EROFS 感知） | ✅ stock `dynamic_readahead.ko` 已加载且 `enable=Y` | **未做**——保持 stock；dada 版 EQUIVALENT |
| 小米(外部来源) | `fault_report` | dada | f2fs 故障上报（`/proc/fault_report`） | ✅ stock 已加载，`/proc/fault_report=1` | **未做**——保持 stock；checkpoint 路径已静态核对 |
| 小米(外部来源) | `unfairmem`（mi_mem_engine） | OPT/dada | 重要任务降低分配水位 | ❌ 未加载 | **未做**——性能项，非兼容必需 |
| 小米(外部来源) | `kshrink_slabd`（异步 shrink_slab） | OPT/dada/**MARBLE**(完整源码) | 把 failed trylock 的 slab 回收到 kthread；源码 `drivers/staging/kshrink_slabd/kshrink_slabd.c`（230 行，仅用 `android_vh_shrink_slab_bypass` hook，我们树已导出） | ❌ 未加载；`/proc/kallsyms` 无 `shrink_async`，设备无该模块 | **未做**——性能项；**源码可直接取用**（本树 hook+`EXPORT_SYMBOL_GPL(shrink_slab)` 已具备） |
| 小米(外部来源) | **MT6991 UFS `power_mode`/`gear_lane` 运行时切档** | GEARLANE(MT6991 实测工程) | debugfs `power_mode` 端口；修复 Linux 5.14 起 W-LUN 独立 resume 导致的 PMC timeout（需先 `ufs_debugfs_get_user_access()` 唤醒 W-LUN） | ❌ 我们的 6.6 树 `ufs-debugfs.c` 只有 `exception_event_mask`/`exception_event_rate_limit_ms` | **未做**——研究/调试价值高（对应 E1–E3）；非 stock 特性 |
| 小米(外部来源) | `mi_rmap_efficiency` | OPT/dada | 共享页 rmap 走查抑制（6.6 已部分上游） | ❌ 未加载 | **未做**——6.6 上游已有部分逻辑 |
| 小米(外部来源) | `sew_mi_reclaim` / `sew_scene_swappiness` / `sew_dynamic_readahead` | OPT | 5.15 版 observe-only 移植 | — | **未做**——仅参考实现，对应 stock 模块已在跑 |
| 小米(外部来源) | `unionpower` / `ssg` 调度器 / `boottime` / `binder_sched_opt` | **hikari 官方源码** + OPT/dada | 负载监控/IO 调度/开机优化/binder 调度 | **`unionpower` 已加载**（33056 B；`/sys/module/unionpower/parameters/{FRAME_MONITOR_ENABLE=0,JANK_TIMEOUT=83000,NICE_MORE_LIMIT=3,VSYNC_GAP=10000,VSYNC_TIMEOUT=10}`，`=0` 故惰性）。**官方源码在我们已有子模块**：`hikari:drivers/mihw/unionpower/`（435+83+86 行，`dash.config:16 CONFIG_MI_UNION_POWER=m`）；Kylin 版与之逐行同源，仅 `FRAME_MONITOR_ENABLE` 0→1 + `CONFIG_COMPAT` 保护 | **未做**——保持 stock；`ssg`/`boottime`/`binder_sched_opt` 未见 |
| 小米(外部来源) | `touch_boost`（XRING 触摸升频，源自 `xring dijun-v-oss`） | stock vendor_dlkm + Kylin 5.15 移植 | `touch_boost.ko` 66536B，依赖 `__tracepoint_touch_boost`；触控 IRQ 时防深睡 + schedutil 拉满 policy max | **已加载**（真机 `lsmod`；tracefs 有 `touch_boost_trace_event`） | **未做**——保持 stock |
| 小米(外部来源) | `mi_game` / `mi_low_lat_mem` / `xr_qi` / `xr_qs` / `matt` | dada | 游戏/低延迟/网络加速 | ✅ `mi_game` stock 已加载；其余未加载 | **未做**——dada 版均 DO NOT LOAD |
| 小米(外部来源) | `lz4asm`（**EROFS** 解压 NEON 加速，非 zram） | KYLin(KylinKernel 5.15) / 小米原厂 | 内核模块挂 `android_vh_lz4_decompress_bypass`，在 EROFS lz4 解压前用 `_lz4_decompress_asm`（312 行 NEON 汇编 + `lz4armv8.S`）解密主体，尾部 `LZ4_FAST_MARGIN=128` 字节回退 C 软件解压；校验不符则 `*bypass=false` 交回 EROFS | ❌ 模块不存在（四个模块目录 `lz4asm=0`；`kallsyms` 无符号）。但**前提齐备**：我们树已导出该 hook、已在 `fs/erofs/decompressor.c:250` 调用、EROFS `available_compr_algs=0x01`（LZ4）在用 | **未做**——真实可选性能项；完整源码见 KylinKernel（含 `lib/lz4/lz4armv8/` 依赖） |
| 小米(外部来源) | zstd 1.5.7 升级 | OPT | zram/f2fs/btrfs/initramfs 解压 | ❌ 内核 zstd 版本未升级 | **未做**——可选（需评估） |
| 小米(外部来源) | `le9uo`（工作集保护） | ONEFEI | 回收时保护文件缓存 | ❌ | **未做**——性能项 |
| 小米(外部来源) | `Kcompressd` | ONEFEI | kswapd 匿名页压缩异步化 | ❌ | **未做**——性能项 |
| 小米(外部来源) | `bbg` / `landlock` 等 | — | 已在 dash 生效 | ✅ | 见上「实机复核」 |
| Kylin(外部来源) | **rtmutex `__waiter_prio` fair-task clamp** | KYLin `050a782f1`（原创修复） | Kylin 的 `__waiter_prio()` 去掉 clamp 后，每个 CFS waiter 的 nice 派生 prio 互不相同，每次入队都翻转 top-waiter，连带把无关任务拖进 `rt_mutex_adjust_prio_chain()` 与 PI reweight。修法：非 RT 任务统一返回 `DEFAULT_PRIO` | ❌ **我们缺**：`kernel/locking/rtmutex.c:335` 仍是裸 `return task->prio;` | **待决策**——纯逻辑修复、零 ABI 影响，建议做；需 A/B（lockstat/PI 链长度） |
| Kylin(外部来源) | **`CONFIG_HZ` 250 → 300** | KYLin `3bcb468a6`（实机验证） | 作者按机型逐项 bisect 后确认 **HZ 是唯一能改且不改 ABI 的编译期常量**，其余改 struct 布局的 config 全导致 vendor 模块启动失败。300Hz 降低帧调度/输入响应延迟 | ⚠️ 我们 `CONFIG_HZ_250=y`（stock 与真机 `/proc/config.gz` 均为 250） | **待决策**——纯编译期常量、不影响 struct。代价：tick 开销 +20%、功耗略增；需 A/B（帧率/待机电流） |
| Kylin(外部来源) | `CONFIG_LOCK_EVENT_COUNTS` | KYLin `8d95c18b1` | 锁事件计数器，配合 lockstat 观测 rwsem/rtmutex | ❌ stock 无 | **未做**——纯观测项，日常构建可不开 |
| Kylin(外部来源) | `RMAP_RWSEM_HACK`（rmap rwsem 读快路径） | KYLin `8d95c18b1`（自建大补丁） | 给 `struct rw_semaphore` 加 `rmap_class` 字段 + `task_struct` 加 `rmap_rwsem_ctx`，rmap 读路径走有界 `cpu_relax()` 自旋 + 读者窃取；`/sys/kernel/rmap_rwsem_hack/{enabled,spin_count,defer_contended,stats}` | ❌ 我们完全没有 | **不做**——**改 struct 布局 = 破坏 KABI**，与厂商模块硬约束直接冲突；且收益未证实 |

## 实施状态(2026-11-21;构建落地与等待项分层,实机验证待刷)

> 本轮原台账 67 行候选曾全部定案(38 行「做」+21 行「不做」+8 行
> 调查前已具备);实施时另发现并补入 5 个实际落地项(RCU_LAZY、WQ、KFENCE、
> ARM64_TUNE、AutoFDO),故当前总表共 72 行。原 38 行「做」中:29 行自有部分
> 已完成、4 行整行等待 ACK tag、5 行已处置自有/无对象部分但 stable 子项仍等待。
> `memcmp` 已按机主决策保留,标记为未检查、待专项验证;Full LTO 的最终链接
> 未完成(配置与已知阻塞修复已完成);MLGO 与 AutoFDO 已接入构建并跑通 NoLTO
> 全量构建。补丁级静态核查和 NoLTO 开发构建已完成,9102 个历史公共
> 导出 CRC 零漂移;**调查阶段未刷机——原「未实机」标注指当时运行时行为未经
> 真机回归**。
>
> **2026-11-21 首刷后更新**:NoLTO `6.6.143-4k #2` 已实机启动(含 NTSync
> 2026 修复),逐项核对、DroidSpaces 安装、供应链审计与源码新鲜度记录统一见
> 本文末「实机核对与运行记录」。表中行内「未实机」是调查时状态,现以该节为准;
> 已确认运行项包括 BBRv3、CACHE_HOT_BUDDY、PREEMPT_SHORT、RCU_LAZY、WQ、
> KFENCE、hide_adb_jdwp、ADIOS、F2FS 默认值、BBG LSM、NTSync 与
> DroidSpaces。

- **批次 0:随基线 bump 自动到货(继续等待,勿手动 backport)**:
  DAMON 组、TLB/writeback 组(6.6.145 整行);schedutil 限流溢出(157)、
  TCP urgent data(157)、IPv6 checksum bounds(158)、misfit 同族(158)、
  ext4 orphan(157)、OPP 竞态(160)、UDP tunnel/GSO 组(151–161)、
  posix-timer exec cleanup(158)。`git ls-remote` 确认 AOSP android15-6.6
  最新仍为 2026-10_r4(6.6.143)。
- **批次 1:纯 config(已全部落地,configs/features.fragment 为唯一权威输入,
  scripts/configure.sh 负责 fragment 合并 + required 断言)**:
  Westwood+/BIC/HTCP、CAKE/PIE/FQ-PIE、IP Set 全家桶、
  RCU_LAZY(`rcutree.enable_rcu_lazy=0` 回退;DEFAULT_OFF 显式关闭)、
  WQ_POWER_EFFICIENT_DEFAULT(`workqueue.power_efficient=0` 回退)、
  KFENCE_DEFERRABLE(`kfence.deferrable=1` 等价)、LTO Full(生产配置
  LTO_CLANG_FULL;日常验证按策略统一 NoLTO)、ARM64_TUNE(实机 MIDR:
  cpu0-3 = A720 @2.4GHz,cpu4-6 = A725 @3.3GHz,cpu7 = X925 @3.73GHz →
  默认以最大同构簇/能效簇的 `-mtune=cortex-a720` 为保守模型;
  `DASH_ARM64_TUNE` choice 可切 a725/x925/无)、AutoFDO(直接使用 pinned
  ACK 自带预制 profile,见批次 3)、DASH_MLGO_REGALLOC
  (`-regalloc-enable-advisor=release` 同时进 `KBUILD_CFLAGS` 与
  `KBUILD_LDFLAGS`;`configure.sh` 双路径探针断言 advisor 可创建)。
- **批次 2:一行/小型补丁(全部落地,零 ABI)**:CPU 扫描顺序
  (100-sched-eevdf)、CACHE_HOT_BUDDY(100-sched-eevdf)、mem_opt_prefetch/
  memcmp/clear_page 16B/int_sqrt(120-arm64-perf)、alarmtimer 唤醒窗口/
  s2idle 单次唤醒(140-power-mm)。
- **批次 3:中型 backport/移植(全部落地,除注明的两项)**:
  BBRv3(WK android15-6.6 KABI 版 → 110-net-bbrv3)、PREEMPT_SHORT
  (85e511df3cec 适配)、ADIOS(EVONIX HEAD 版 → 160-block-adios,
  并设为默认)、uclamp DVFS 通知(EVONIX cf8010f36cdb)、misfit ×2
  (58eeb2d79b54+0fbd428d0788)、RT push-IPI(dd29c017aed6)、timer slack
  (e8bbcc00760d+lore 继承修正,rt_or_dl_task_policy 以 6.6 policy 检查
  等价替换)、arm64 per-cpu write(44274c657256+885bff055a0f)、
  OPP/EM 解析(f0776d142e53+dcaa77d10ea1)、TCP retransmit_skb_hint UAF
  (fe99bbeee5c5)、F2FS 三件套(130-f2fs-perf + 060 文件块)、
  F2FS move-range(28c1ef094e7c)、swap readahead(EVONIX ca0a02)、
  MGLRU suspend(dc37771a43d4)、Unicode bypass(WK-P)、hide_adb_jdwp
  (010+115+susfs-overrides)、NTSync(WK-P 主线 backport)、BBG(LSM 本体
  通用,无 MTK 适配负担)、AutoFDO(使用 pinned ACK 自带
  `android/gki/aarch64/afdo/kernel.afdo`,SHA256 钉死,替代自采 profile)。
  **未实装(无对象,行内已注)**:「EAS carryover」无对得上号的主线/EVONIX
  commit;ext4 DIO fallback 无已合并主线修复(2026-09 RFC 仅 atomic write,
  6.6 无该路径)。

## 不做——原因速查

- TTL/HL target；无对抗需求
- CIFS；手机无场景
- IPv6_NAT_FIX；config_data 伪装,无意义
- force_tcp_nodelay；setsockopt 劫持;Go 已默认 nodelay
- HMBIRD SCX；HyperOS 无 daemon 零收益 + EAS 冲突
- file_struct 8B 对齐；收益趋零 + genksyms CRC 风险
- fs cache pressure 50；运行时 sysctl 即可
- 300Hz timer；收益边际,功耗风险
- Fake config；已有 SUSFS spoof_cmdline
- 模块强制加载；vendor-ko-compat 更全
- POSIX CPU-timer 重构；不手动管理,等 stable 下发;审计面过大
- ext4 commit age 30s；掉电窗口大,rw ext4 少
- SK_MEM_PACKETS；运行时 sysctl
- Freezer timeout 1s；与厂商冻结策略交叉 + 锁 sysfs
- wakelock 500ms cap；破坏框架 critical 路径
- SDP 900mA；oplus/高通栈不可移植
- maps 伪装(maphide)；SUSFS sus_map 已覆盖
- throne_tracker / supercall pull-list；gkid fork 专属,跟 BakaSU 上游
- ptrace leak fix / vendor blacklist / uname 串；不适用 / 无对应模块 / 已有更优
- ZeroMount；只用 NoMount(思路仅参考)
- NetHunter + WirelessKSU；维护面大
- ReSuSFS / apply_kernel_compat.py / usbadb_gate；生态 / 反纪律 / 无场景


## 待定

无待机主决策行——原台账 67 行均已定案:38 行「做」、21 行「不做」、8 行调查前
已具备。`arm64 memcmp(0008)` 经实施复核提示 SIMD 上下文风险后,机主于
2026-11-21 决定保留并标记「未检查、待验证」。实施阶段另发现并补入总表 5 行
实际落地项,故当前总表共 72 行;新增行不倒改原调查决策计数。完成状态按上节
分层,不得再概括为「38 项全部落地」。

**仍需研究/专项验证(非决策项,按优先级)**:

1. **arm64 memcmp SIMD 上下文审计(高)**:≥160B 路径直接使用 `q0–q5` 且没有
   `kernel_neon_begin/end`;`memcmp` 是全局弱别名,理论调用面覆盖整个内核,
   需确认不会从 hardirq/atomic 等禁止 FPSIMD 的上下文进入。静态穷举困难;
   若不能给出可信边界,生产版本应换回无 SIMD 实现,不能只靠实机正确性测试。
2. **PREEMPT_SHORT 非 1:1 backport 语义复核(中)**:对照上游 85e511df3cec
   逐段核对 `did/do_preempt_short`、vlag 保护取消与 Android
   `android_rvh_update_deadline`/`android_vh_resched_curr_lazy` 的交互;目前
   只有适配记录与构建级验证。
3. **AutoFDO 自采路线(低,可选)**:pinned 预制 profile 已解除阻塞;只有需要
   针对 dash 真实负载重新训练时,才另做启用 CoreSight/ETE 的实验构建,验证
   `cs_etm` 可用性与 trace→profile 转换链。该路线需要刷机,不影响当前生产
   构建。
4. **ACK stable 批次 0 跟踪(例行)**:定期 `git ls-remote` 检查
   android15-6.6 是否出现含 6.6.145+ 的新 tag;到货后按行删除/更新,不主动
   backport。

Full LTO 整链构建不属于研究项:它是需要机主本次明确授权的构建动作,日常与
验证一律 `FAST=1`(NoLTO),规则见 `AGENTS.md` 与 `docs/kernel/README.md`。

## 调查纪要

以下为决策总表的细节依据;验证等级均为静态核查。

### R1 BBRv3 兼容性:根源与三层确认

**"BBRv3 与原厂模块不兼容"的技术根源**:BBRv3 `struct bbr` 约 140B,超出
GKI 预留 `icsk_ca_priv`(104B)。两种实现路线:

- **google/bbr 原系**(GKID `kernel-patches/bbrv3/bbrv3.patch`,0ctobot 自
  google/bbr@cb31f3d 的 backport):`inet_connection_sock.h` 直接
  `#define ICSK_CA_PRIV_SIZE (144)`(13→18×u64)。`tcp_sock` 首成员就是
  `inet_connection_sock`,其后字段全部 +40 偏移 → 引用 tcp_sock 的 genksyms
  CRC 全变 → **厂商 .ko 全部加载失败**。这就是传闻的根源(同类讨论:
  [zen-kernel#406](https://github.com/zen-kernel/zen-kernel/issues/406))。
- **WK android15-6.6 版**(fatalcoder524,KABI compliance):`struct bbr3`
  (实测 sizeof=152B)由 `kmalloc(GFP_ATOMIC)` 外置,ca_priv 只存指针;
  tcp_sock 唯一改动是把 `unused:5` 位域填入 fast_ack_mode/
  tlp_orig_data_app_limited(同一 u8,size/offset 不变)并以
  `#ifndef __GENKSYMS__` 保 CRC;**未触碰 ICSK_CA_PRIV_SIZE/ANDROID_KABI_USE**。
  依赖 `proc_dou8vec_minmax`,6.6 已自带。

**旁证**:EVONIX 的 BBRv3 走 inline 144 路线且无 guard,其"100% KMI
compatibility"说法在源码层面不成立(rodin 厂商模块恰好少引用 tcp 符号才没炸);
本仓 KMI 清单含 **286 条 tcp 相关符号** → 必须走 WK KABI 版路线。

**确认三层(做之前按序)**:①静态——查未 guard 的 struct 实布局变化 /
ICSK_CA_PRIV_SIZE / ANDROID_KABI_USE(WK 6.6 版已核:均无);②构建——复用
090-droidspaces CRC 零漂移流程;③实机——对照 `device-audit/lsmod.txt` 全量
加载 + dmesg 无 ABI 报错 + `ss -i` 看 bbr3 状态机 + mihomo 回归。

**残余风险**:WK 版仍改 tcp_input/output/rate 行为(PLB、fast_ack、
TCP_USEC_TS、RTAX_FEATURE_ECN_LOW、丢包响应),作用于全部 TCP 连接;
每连接额外 kmalloc ~152B。

### R2 调度补丁:扫描顺序 / CACHE_HOT_BUDDY / PREEMPT_SHORT

- **CPU 扫描顺序**(GKID 0018/WK-P):实为 Hao Jia(字节)上游提交
  ([lore](https://lore.kernel.org/r/20221216062406.7812-3-jiahao.os@bytedance.com),Peter Zijlstra 签收):`select_idle_capacity()`
  的 `for_each_cpu_wrap` 从 `target+1` 起扫(target 已查过)。stable 6.6.143
  已含(fair.c:7462),ACK 树未含(:7549)→ 补齐上游,零风险。
- **CACHE_HOT_BUDDY**(GKID 0020/WK-P):Sultan 一行 `SCHED_FEAT(...,false)`。
  该 feature 把"buddy 任务"视为 cache-hot 阻止迁移;关闭后 buddy 可迁往
  idle CPU。DSU 同簇 L2/L3 共享,同簇迁移不掉局部性 → 唤醒延迟↓、idle
  利用率↑;跨簇迁移仍有其他 gate。与 MTK EAS/scheduler.ko 叠加需实测。
- **PREEMPT_SHORT**(上游 v6.12,stable 6.6 无):EEVDF 唤醒抢占——请求
  slice 更短的 eligible 唤醒任务可取消当前任务的 slice 保护并抢占
  (`do_preempt_short`;被 SHORT 抢占的任务不按"未运行"惩罚,
  `did_preempt_short`)。上游默认 true。零结构/KABI;6.6 无 RESPECT_SLICE,
  backport 非 1:1 需审;与 MTK EAS 叠加实测。

### R3 fs/性能杂项:file_struct / cache pressure / arm64 mem / int_sqrt

- **file_struct 8B 对齐**(Sultan):`struct file` aligned(4)→(8)。4.x 时代
  收益(hackbench +5%)来自 slab 对象落 4 mod 8;6.6 上尾部 ANDROID_KABI_RESERVE×2
  保证 sizeof≡0 mod 8,收益消失;而 fs.h 属性改动可能变 genksyms CRC。
- **fs cache pressure**(Tyler Nijmeh):默认 100→50,本就是运行时 sysctl
  (`/proc/sys/vm/vfs_cache_pressure`),不需要改内核。
- **0004**(=WK optimized_mem_operations):Matteo Croce 上游 lib/string.c
  系列——**arm64 上 no-op**(arm64 定义 `__HAVE_ARCH_MEM*` 走汇编,generic
  版不编译)。签名齐全(并非"无签名")。
- **0007**(=WK mem_opt_prefetch):Motorola(Hong-Mei Li 2015)copy_template.S
  +2 条 `prfm pldl1strm`(入口 + 64B 主循环)。prfm 是 hint 不 fault,零 ABI;
  2015 实测 +15%,现代硬件预取下收益缩水。
- **0008**:本仓直接采用 WK-P/GKID 的内核补丁;其函数体来自 Arm 官方
  optimized-routines 用户态库 commit 7a9fd1603e(Wilco Dijkstra,2021):<16B
  用 ldr/ldp+ccmp,≥160B 走 Advanced SIMD 64B/迭代(eor+umaxp)。Arm 原仓长期
  维护且有自动测试/半年发布,算法来源成熟;WK-P/GKID 也有社区采用史,但两者都
  **不能证明内核上下文安全**。用户态原作无需 `kernel_neon_begin/end`,移入
  通用内核 `memcmp` 后可能从 hardirq/atomic 等禁止 SIMD 的上下文进入;普通
  正确性测试或量产使用史无法排除 FPSIMD 状态破坏。机主已决定保留该实现,当前
  明确标为「未检查、待验证」;后续只记录专项审计/压力回归证据,不预先宣称安全。
- **0017**:Sultan 一行,`__pi_clear_page` 前 `.p2align 4`;我们
  `INIT_ON_ALLOC_DEFAULT_ON=y`,clear_page 确为热路径。
- **int_sqrt**:StatixOS(Vaisakh Murali)起源,WK(FlyFrog)/GKID(Ahmed)同一
  补丁:固定 BITS_PER_LONG 循环二位开方,微基准 3x,内核调用点少。

### R4 编译优化:MGLO=MLGO 实测 + AutoFDO 分界

WK-OP13 所称 "MGLO = Machine Learning-Guided Optimization" 实际实现只有一条
`KCFLAGS`: `-mllvm -regalloc-enable-advisor=release`,即 LLVM **MLGO** 的
register-allocation eviction advisor;没有内核 patch,也没有启用 ML inliner。
此前用旧参数 `-mlgo-regalloc-forcing-model` 测 r614150 并据此判断「不支持」是
错误的:该参数已过时,不能代表现行 advisor 能力。

对本仓固定的 AOSP clang r614150 已作三层核对:①工具链自带
`clang_source_info.md` 明示构建选项 `+mlgo`;② hidden help 列出
`regalloc-enable-advisor={default,release,development}`;③在有实际寄存器分配的
样例上 `release` 成功创建预编译 advisor,没有触发 LLVM 在缺模型时必报的
`Requested ... could not be created. Using default`。因此**不需换编译器或自训模型**。

**已接入构建(2026-11-21)**:新增 `CONFIG_DASH_MLGO_REGALLOC`(默认 y),
`arch/arm64/Makefile` 同时写 `KBUILD_CFLAGS += -mllvm -regalloc-enable-advisor=release`
与 `KBUILD_LDFLAGS += --mllvm=-regalloc-enable-advisor=release`。两者都要:
NoLTO/ThinLTO 的寄存器分配在 clang 里跑,而 **Full LTO 的寄存器分配在 LLD 后端**,
只用 `KCFLAGS` 覆盖不到链接期。`configure.sh` 用真实编译+链接探针断言两条路径
都能创建 advisor(缺模型时 LLVM 会硬报错)。全量构建实测:3230 个编译单元带该
参数,`.vmlinux.o.cmd`(LTO 链接)带 `--mllvm=-regalloc-enable-advisor=release`。
剩余工作是刷机后的性能 A/B。若想再启用 ML inliner,那是另一模型与 selector,
不属于 WK 当前 MGLO 范围,也不建议在未验证前捆绑。

**AutoFDO 与 MLGO 无替代关系**:AutoFDO 是基于运行时 sample profile 的 PGO。
同款 r614150+ThinLTO+`AUTOFDO_CLANG=y` 已由 EVONIX 实证;本仓现已直接使用
ACK 自带的 6.6.142 预制 profile(`android/gki/aarch64/afdo/kernel.afdo`,
SHA256 钉死)接通 NoLTO/生产构建,自采 profile 降为可选实验路线。此前只记录到
「无 `arm_spe_*`」并误写成 arm64 必须 SPE;内核文档实际支持 **SPE 或 ETM/ETE**。
进一步静态核查发现 stock 同时关闭 `CONFIG_ARM_SPE_PMU` 与 `CONFIG_CORESIGHT`,
且 MT6991 厂商 DTS 没有 SPE 节点,却已提供 8 个 CPU 的 ETE 节点和
funnel→ETF→ETR 完整 CoreSight 拓扑。因此将来若要自采,优先路线不是猜测
SPE PPI/修改 DT,而是先构建启用 `CORESIGHT`、`CORESIGHT_SOURCE_ETM4X`、
`CORESIGHT_LINK_AND_SINK_TMC`(及依赖),刷入后验证 `cs_etm`/ETE trace 能否
采集并转换 AutoFDO profile。只有 ETE 路线被固件权限或驱动阻断时,才继续调查
SPE:先读 CPU `ID_AA64DFR0_EL1.PMSVer`、确认 EL2 未占用 PMB、取得真实
per-CPU PPI,然后再决定是否加 `ARM_SPE_PMU` 和 DT 节点;不能凭空补一个节点。

**不推荐全局 O3**:本仓实际全局为 `-O2 -mtune=cortex-a720`,仅 lz4/lz4kd
等少数自带 Makefile 热点使用 O3。r614150 的 ML inliner 模型明确只为 `-Oz`
训练,不适合拿来弥补 O2/O3;同域 EVONIX 最终也使用 O2。除非有 profile 与整机
A/B 证明,不把全内核切到 O3,避免镜像/I-cache 膨胀和早期启动/BPF 回归面。

### R5 补丁级核查:网络 / fs / 电源 / KSU 系(机制与兼容性)

- **IPv6_NAT_FIX**:不是功能修复——kernel/Makefile 注入 sed,把 IKCONFIG
  config_data 的 `CONFIG_IP6_NF_NAT=y` 改显示为 `=n`(功能保留),反"读
  config.gz 判内核"检测。我们 IKCONFIG_PROC=y 且正常启用,不跟。
- **force_tcp_nodelay**(Panchajanya1999):do_tcp_setsockopt 开头
  `optname=TCP_NODELAY`——**所有 SOL_TCP setsockopt**(CONGESTION/KEEPIDLE/
  MSS/FASTOPEN_CONNECT 等)被静默改写。Go/mihomo 默认已 SetNoDelay(true)。
- **hide_adb_jdwp_sockets**(无签名):对 app-UID 四层隐藏 ADB/JDWP:
  ①readdir 三个 filldir 回调跳过名为 `adbd` 的 socket 目录项;②
  `susfs_is_inode_sus_path` 把 `/dev/socket/adbd` 的 socket inode 标记
  sus_path(连 stat/access 一起挡);③af_unix bind/connect 包装——app 连
  `/dev/socket/adbd` 或抽象 `@jdwp-control` 返回 EACCES/ENOENT/ECONNREFUSED
  (抽象 jdwp-control 的 bind 假装成功返回 0);④/proc/net/unix 过滤这两类
  地址行。零结构/KABI(静态 ops 指针替换);依赖的 `susfs_is_current_app_uid()`
  我们 SUSFS v2.4.0 已自带(susfs_def.h:114);仅影响 app UID,shell(2000)/
  root 调试不受影响。
- **F2FS 三件套**:①GC urgent sleep 500→50ms(0012,Panchajanya1999,基于
  topjohnwu Magisk PR#5462——vold IdleMaint 本会运行时设 50ms,未设成的设备
  默认 500ms 太慢);②congestion wait 20→6ms(0014,Park Ju Hyung +
  Danny Lin/kdrag0n,IO 关键路径少等,250Hz 下 8ms);③min_fsync_blocks 放大
  20(0016,OPPO/Huawei 量产同款,fsync 攒批减次数)。
- **ext4 commit age**(0021):JBD2 默认 5→30s(Arjan van de Ven,distro
  tweak);掉电丢 30s 窗口(原 5s)。
- **SK_MEM_PACKETS**(0022):`_SK_MEM_PACKETS` 256→1024(Colin Ian King)
  = SK_WMEM/SK_RMEM_MAX ×4 = sysctl 默认。
- **Freezer timeout**(gkid 0015=Sultan 原作):20s→1s + **锁死
  pm_freeze_timeout sysfs 写入口**;理由=Android 冻结通常 <100ms,拖到超时
  的都是死锁。
- **alarmtimer**(0009,Andrzej Perczak):suspend 失败路径强制唤醒窗口从固定
  2s → 最近到期+1ms(实测均值 2s→1.5s)。
- **s2idle**(0019=Sultan):`pm_system_wakeup()` 仅在 `pm_abort_suspend`
  增到 1 时调一次 `s2idle_wake()`(免重复唤醒尝试;s2idle 机制自带同步)。
- **wakelock cap**(Panchajanya1999):无超时 `pm_wake_lock` 从 stay-awake
  改 500ms 自动过期(动机=卡死 wakelock 如 tx_swr_ctrl)。
- **SDP 900mA**(fatalcoder524):纯 oplus/高通——early_initcall 用
  of_update_property 把 DT `qcom,input_current_usb_ma` 500→900,oplus_chg.ko
  自读,不 kprobe。
- **throne_tracker kthread**(gkid):其 KSU fork 的 throne_tracker 加
  `KSU_THRONE_TRACKER_ALWAYS_THREADED`——kthread 运行(含首跑)+packages.list
  打开重试;FDE/FBEv1 下 crowning 可能略延迟。
- **supercall pull-list**(gkid):其 KSU fork 的 supercall dispatch 加
  `KSU_UMOUNT_GETSIZE/GETLIST`,userspace 可读回 umount 列表。
- **Unicode bypass fix**:casefold UTF-8 归一化对"分解结果为空(零宽字符)"
  的游标状态处理;本仓/stable 6.6.144/mainline v6.12 逐字一致(上游未采纳,
  社区自研);`CONFIG_UNICODE=y` 路径存在。

### R6 EVONIX(rodin)对比要点

同域(MT6899 vs MT6991,HyperOS MTK 4K GKI 6.6,同 root 栈)。除已列行项外:

- **EVONIX rodin 自研**(`CONFIG_EVONIX_*`:增强 schedutil/动态 headroom/UI
  线程识别/SCHED_RESPONSIVE/MM_ADAPTIVE/PM_WQ 等):设备专属调参,
  动调度与 VM 行为 → **不做**。`IO_PRIO` 于 2026-11-24 按机主要求单独启用
  （仅 ADIOS 前台同步读保护；ADIOS 已设为默认）。
- 其 NoMount(fs/nomount 内建)与我们选型一致;BakaSU SELinux 桥
  (`ksu_security_context_to_sid`)我们 pin 已含——**无缺口**。
- **MTE 分歧**:EVONIX 关 MTE 规避 Dimensity 8400 vendor 冲突;我们 stock
  `CONFIG_ARM64_MTE=y` 实机正常——按设备实况,不动。
- **WQ/KFENCE/RCU_LAZY/PREEMPT_SHORT/ARM64_TUNE 的机制细节**已并入
  总表与 R2;`WQ_POWER_EFFICIENT` 受影响面=本仓仅
  `system_power_efficient_wq`/`system_freezable_power_efficient_wq`
  两队列(81 个 .c 驱动使用),`workqueue.power_efficient=0` 可回退;
  `KFENCE_DEFERRABLE` 在 lib/Kconfig.kfence:48(上游自带,KUnit 自测在该
  模式必失败);RCU_LAZY stock 已有仅 `DEFAULT_OFF=y`。

### R7 stable 6.6.144–162 分类与 bump 跟踪(2026-11-21 二次复核)

对 EVONIX 发行日志(v1.0→V4.6)全量核对 + 与 stable changelog
(**截至 2026-11-21 最新 6.6.162**,6.6.163 已 404)逐项比对。注:EVONIX v3.5
自述"cherry-pick kernel.org stable 6.6.143–6.6.156",其区间与实际节奏存疑,
以逐项核对为准。

- **已进 stable(官方下发,bump 即得)**:DAMON 修复组(6.6.145,以 sysfs
  错误路径、区间边界和极端 interval 正确性为主)、TLB/writeback 组(6.6.145;
  含 deferred TLB 在释放 large folio 前 flush、inode wb 切换 UAF/竞态与
  `wb->list_lock` 竞争优化;此前写入的 PSI 经 changelog 复核无对应项,已删除)、
  `cpufreq: schedutil: Fix rate limit overflow`(6.6.157;仅 32-bit 系统且
  rate_limit_us 写到约 4295s 才溢出,dash arm64 正常值不受影响)、
  `tcp: fix corruption of urgent data on multi-segment retransmit`(6.6.157)、
  `net: skbuff: fix pull-bound underflow in skb_checksum_setup_ipv6()`(6.6.158)、
  misfit 同族 `Reject misfit pulls onto busy SMT siblings on
  asym-capacity`(6.6.158;dash 无 SMT,不影响本机调度性能)、
  `exec: Cleanup POSIX timers right after de_thread()`(6.6.158)、ext4 orphan
  组(6.6.157;坏 orphan 元数据错误路径的 buffer_head 泄漏等)、动态加 OPP
  竞态(6.6.160)、UDP tunnel/GSO 组(6.6.151–161;UAF/内存泄漏、checksum 与
  特定 SCTP/GTP/act_csum 丢包正确性)。
- **等待对性能的影响**:正常手机负载下基本无可感知性能损失;未到货项绝大多数
  是安全/正确性和罕见错误路径。仅 writeback 组含锁竞争与无关 RCU callback
  等待的性能修正,主要影响 cgroup inode wb 切换/卸载;不是日常 UI、游戏或
  mihomo 的核心性能增益。
- **仍不在 stable(EVONIX 自行挑选的主线 backport)**:uclamp DVFS 通知/
  EAS carryover、schedutil policy init、TCP 重传生命周期、POSIX CPU-timer
  重构主体、swap readahead、MGLRU suspend、timer slack RT 继承、ext4 DIO
  fallback、F2FS move-range、arm64 per-cpu write、EM 解析、RT push-IPI。
- **跟踪规则**:纯 stable 项整行列行(标"ACK tag 含 6.6.145 后删除此行");
  混合行(部分在 stable)到货后更新行说明,不删整行。writeback 组曾评估主动
  backport,但其性能重构后串联两项竞态修复及清理提交,且新增 `bdi_writeback`
  字段需 GKI KMI sidecar 适配;机主定案不做,继续等待 ACK。
- **EVONIX v2.0/v1.0 早期项**(conntrack 超时、TCP buffer、hung_task、PELT x4、
  HZ=300 等):多为 sysctl 或已被其 v1.5 自回退,均不新增。

### R8 gh 热门 GKI 项目扫描(2026-11-21)

gh 搜索(topic=android-kernel/susfs、"GKI KernelSU SUSFS"/"kernel patches
android"/"gki kernel",star 排序)结论:**除已调查的 WildKernels/GKID/EVONIX
外,无遗漏的高星特性源**。记录:

- **Enginex0/zeromount**(146★,beta):NoMount 从零重写替代(VFS 驱动+Rust
  用户态+3 策略回退+WebUI+bootloop guard)——机主定案**不做,只用 NoMount**。
- **Lw5959/xring-cve-2026-98260**(20★):fs/exec.c POSIX CPU timer UAF 公开
  利用研究(XRING O1/6.18)——证实族系现实威胁,POSIX 行维持"等 stable"。
- **rrr333nnn333/BRENE**(442★):用户态 ksu_susfs 工具(藏 /data/local/tmp、
  Android/data|obb、字体/Zygisk 痕迹、spoof su tcontext)——管理器生态,内核
  侧无新特性;AVC tcontext 伪装与 SUSFS 已有的 AVC log spoofing 同方向。
- **nullptr-t-oss/Dragonw1nd-Kernels**(106★):特性集与我们决策一致;其
  docs/a16_fix.md(A16 超长开机修复)留作将来升 A16 参考。
- 不列行:Konoha-kernel-gki(34★)、NoMount-Suite(28★)、MakoSU(22★,KMI-aware
  LKM root)、RootShield(27★,LSM 防护与 BBG 同方向)、构建基建(JackA1ltman
  373★、Super-Builders 95★、lemniskett 85★)、旧 GKI1 5.15、
  rogxo/kernel_hack(195★,内存读写,方向相反)。

## HMBIRD SCX 与 HyperOS(结论记录)

- fengchi patch 把 sched_ext(6.12 主线)backport 到 6.6/6.12 ACK + OPPO 私有
  proc 接口;调度策略本体在**用户态 hmbird daemon + BPF 调度器**(ColorOS
  内置,闭源)。
- 内核侧:MT6991 配方仅 A16/6.12(`fengchi_OP-PAD-2-MT6991_A16.patch`);我们
  KABI 槽 1/2 已被 AOSP 占用(用了 6/7/8),需重排;patch 含高通专属改动
  (`msm_drv.c`)需剔除。工程量中等,动 `sched.h`/`vmlinux.lds`。
- HyperOS **无 hmbird daemon**:装内核只得 SCX 能力,无 BPF 调度器运行,
  零收益;社区调度器(scx_lavd 等)可跑但与 MTK EAS / `scheduler.ko` /
  `os_cpu_qi` / HyperOS miqi 冲突,功耗温控回归风险大。
- **决策(2026-11-21 机主定案):不做。**

## 实机核对与运行记录(2026-11-21,NoLTO `6.6.143-4k #2`)

本节是本轮实机结果、供应链审计和源码新鲜度的**集中记录**;行内状态以本节为准。
设备 dash / serial `9XIBH6KJPFS4IZGQ`,激活槽 `_a`;当前刷入镜像 SHA256
`3d0d4245…7a50dba`,`#2` 含 NTSync 2026 修复;只写 `boot_a`,未触碰
`lk`/`vbmeta`/`super`/`boot_b`。首刷 `#1` 的镜像哈希为 `1b5af31a…7d05ef`。

> 2026-11-22 更新:生产 Full LTO `#1`(镜像 `d0cdd6ad…9b6be2`)已写入 `boot_a`
> 并一次启动成功;同套功能复检通过(BBRv3/fq_codel、ADIOS、zram+lz4kd+ExtM、
> SUSFS 10 项、KSU root、DroidSpaces required 全绿、UFS health `0x01` 未变)。
> 详见 [TEST_REPORT.md](TEST_REPORT.md) §29。以下 NoLTO `#2` 记录继续作为
> 逐项功能核对依据。

### 启动与日志

- 真实启动行来自 `/dev/kmsg`:`Linux version 6.6.143-4k ... #2`;`uname` 显示
  stock 是 SUSFS `SPOOF_UNAME`,不能作为版本依据。
- `sys.boot_completed=1`,SELinux `Enforcing`,root 正常;`/proc/config.gz`
  关键项与构建配置一致。
- 机主操作 WiFi/蓝牙/移动数据后,`/dev/kmsg` 增量 80,518 条:新增
  `WARNING: CPU`/`BUG:`/panic/`brk #0x8228` 均为 0;Android crash buffer 为空。
- 唯一内核 WARNING 是 `mtk_cmdq_debug` 重复注册,历史 #3 日志同样存在。
- BT 固件报错 819 条 vs 历史 831 条,`ready_retry` 25 vs 27,同一既有行为。
- 移动数据 10.0.158.101 可用,ping 1.1.1.1 0% 丢包;蓝牙 ON;WiFi 当时关闭。

### 原厂模块兼容

- `#2` 实机加载 584 个模块。与历史 stock 清单 585 行逐名比较:仅少了
  `kernelsu`/`nomount` 两个 LKM(KSU/NoMount 已内建),多了 `mkp`;
  没有厂商模块缺失。
- 全量 `/dev/kmsg` 无 `Unknown symbol`、`disagrees about version`、
  `invalid module format`、`module verification failed`、CRC/vermagic 类报错。
- 关键厂商链均在:`node_cache`、`os_cpu_qi`(cpq/mi_reclaim/task_turbo/
  os_cpu_qs)、`zram`、`zsmalloc`、`mtk_cmdq_drv_ext`、`mtk_iommu_util`、
  `mtk_disp_sec`、`cam_fs`、`btmtk_uart_unify`、`wlan_drv_gen4m_6991`。
- KCFI 无 `brk #0x8228`;`tainted=4609` 来自厂商 out-of-tree 模块、强制加载
  和既有 cmdq WARNING,不是新增 oops。
- `CONFIG_VENDOR_KO_COMPAT=y`、`CONFIG_MODVERSIONS=y`、`CONFIG_MODULE_SIG=y`
  但 `MODULE_SIG_FORCE=n`:加载成功是行为级兼容,不等于签名有效。CRC/KMI
  静态门禁仍以历史 9102 个公共导出零漂移、task_struct 4800B 为准。

### 逐项核对

- BBRv3；✅ 实机；`tcp_available_congestion_control` 含 bbr3;bbr3/cubic 切换成功
- Westwood+/BIC/HTCP；✅ 实机；三种 CC 均切换成功,最终恢复 cubic
- CAKE/PIE/FQ-PIE；✅ 实机；`tc qdisc add dev lo root {pie,fq_pie,cake}` 均成功
- IP Set 全家桶；✅ 配置；14 种 set 类型全部 `=y`;设备无 `ipset` 工具
- TCP 重传 UAF；✅ 静态；补丁/符号在树;未做故障注入
- CPU 扫描顺序；✅ 静态；`for_each_cpu_wrap` 从 target+1 起扫
- CACHE_HOT_BUDDY；✅ 实机；`sched/features` 含 `NO_CACHE_HOT_BUDDY`
- PREEMPT_SHORT；✅ 实机；`sched/features` 含 `PREEMPT_SHORT`
- mem_opt_prefetch；✅ 静态；`copy_template.S` 两处 `prfm pldl1strm`
- arm64 memcmp；⚠️ 可用未审计；运行正常;FPSIMD 上下文审计未完成
- clear_page 16B；✅ 静态；`__pi_clear_page` 地址 16B 对齐
- int_sqrt 3x；✅ 静态；符号存在;未做微基准
- hide_adb_jdwp；✅ 实机；app UID 10249 看 `/proc/net/unix` 无 adbd/jdwp、`/dev/socket` 无 adbd;shell/root 正常
- RCU_LAZY；✅ 实机；`enable_rcu_lazy=Y`
- WQ power-efficient；✅ 实机；`power_efficient=Y`
- KFENCE deferrable；✅ 实机；`deferrable=Y`;KFENCE 已初始化
- ARM64 -mtune；✅ 构建；3188 TU `-mtune=cortex-a720`;未 A/B
- AutoFDO；✅ 构建；3188 TU `-fprofile-sample-use`;未 A/B
- MLGO regalloc；✅ 构建；3230 TU advisor;未 A/B
- schedutil policy init；✅ 静态；补丁在树;未触发错误路径
- uclamp DVFS；✅ 静态；EVONIX 补丁在树;需调度压力
- misfit ×2；✅ 静态；补丁在树;需调度压力
- RT push-IPI；✅ 实机；`sched/features` 含 `NO_RT_PUSH_IPI`
- timer slack RT 继承；✅ 静态/实机代码；`sched_fork` 恢复 `timer_slack_ns` 在树
- arm64 per-cpu write；✅ 静态；两个补丁在树
- OPP/EM 解析；✅ 静态；两个补丁在树;6.6 代码路径不含上游 2026 UAF 重构
- MGLRU suspend；⚠️ 未验证；补丁在树;suspend 未完成
- F2FS GC/min_fsync；✅ 实机；`gc_urgent_sleep_time=50`、`min_fsync_blocks=20`;64 MiB 写入 + drop_caches 后 SHA256 一致
- ADIOS；✅ 实机；已注册且出现在 scheduler 列表;当前 `cpq`,未 A/B
- F2FS move-range；⚠️ 未验证；函数在树;未做 HyperOS 大文件移动
- swap readahead；⚠️ 部分；16 GiB zram swap 已启用;未测 readahead
- alarmtimer；⚠️ 未验证；补丁在树;suspend 未完成
- s2idle；⚠️ 未验证；门控在树;suspend 未完成
- BBG LSM；✅ 实机；LSM 含 `baseband_guard`;BLOCK_BOOT/RECOVERY 均 n;未做实际拦截
- Unicode bypass；⚠️ 未验证；补丁在树;F2FS features 无 `casefold`
- AVC log spoofing；✅ 代码；`enable_avc_log_spoofing` 存在;`.susfs.json` 当前 false
- NTSync；✅ 实机；`/dev/ntsync` 存在;已补 2026 time-namespace/零-owner 修复,并在 `#2` 启动验证
- DroidSpaces；✅ 实机；用户态 v7.2.0;check 全绿;Alpine PID ns + NAT ping/DNS 通过


### DroidSpaces 用户态

- 官方 `Droidspaces v7.2.0` APK(SHA256
  `b1499be2448641ffd6fc7305fd2f60fb5266fef4845c39263714f6e74568d1d2`)已安装;
  后端在 `/data/local/Droidspaces/bin`,启动模块已注册,`.daemon_mode=1`。
- `droidspaces check`:MUST HAVE/RECOMMENDED 全过;仅 `CPU limit`
  (`CFS_BANDWIDTH`)与 `Process limit` (`CGROUP_PIDS`)不支持,属永久限制。
- Alpine 3.24.4 容器:`--net=none` 的 PID 1/主机名/rootfs 正常;`--net=nat`
  的 veth、`udhcpc` 172.28.77.67/16、ping 1.1.1.1、DNS 解析均通过。
- 测试容器已停止,无残留运行实例。

### 供应链与恶意 I/O 审计

- 补丁新增行扫描:`filp_open`/`kernel_write`/`vfs_write`/`call_usermodehelper`/
  `request_module`/`do_execve`/`commit_creds`/`override_creds`/
  `kallsyms_lookup_name`/`submit_bio` 写路径/`set_memory_*`/`ioremap`/
  `request_mem_region` 均为 0。
- 唯一块设备访问是 BBG 的 `blkdev_get_no_open`/`blkdev_get_by_dev(FMODE_READ)`
  读取分区元数据用于 allowlist;BBG 自身只拒绝 `BLKDISCARD`/`BLKZEROOUT`/
  `BLKPG`/`BLKRRPART` 等破坏性 ioctl,不执行写/擦除。
- 网络调用仅 AF_UNIX `hide_adb_jdwp` 包装;无 AF_INET/connect/sendmsg 外联。
  补丁中的 URL 均为注释/出处(BBG repo、ARM optimized-routines、BBR 论坛)。
- DroidSpaces 静态二进制:`file` 为 stripped aarch64;字符串只有自身 GitHub
  地址、DNS 默认 1.1.1.1/8.8.8.8、NAT 172.28.0.0/16、`/dev/block/loop%ld`;
  无 `curl`/`wget`/`lk`/`super`/`vbmeta`/`boot_a` 访问。
- 未发现后门、隐蔽外联或越界设备写。

### 上游补丁与源码新鲜度

- **组件 pin 全部为最新**:AOSP `android15-6.6-2026-10_r4`;BakaSU
  `7b65bde` = HEAD;SUSFS `f98f082` = `gki-android15-6.6` HEAD;
  NoMount `v2.3.1` = 最新 tag;tcp-brutal `d2397ff` = HEAD;DroidSpaces
  `v7.2.0` = 最新 release。
- **参考仓库**:WK-P `70c394f` 最新(新提交仅 usbadb_gate);WK-GKI
  `439c573` 最新(相对本地 `383de65` 仅 CI);EVONIX `3aca65c` 最新(相对
  `4dfb129` 仅 FUNDING);GKID `ef6c99d` 最新。
- **dash-droidspaces**:本地 `6039943`(10-29),上游 main `70f67cc`
  (11-17)。上游已改为树内 delta;我们已具备 kABI padding、13 hooks、
  `dash_os4_decl_exports.c` 的 2 条 decl-only export、pid 32768、
  DroidSpaces 7.1/7.2 探测项与 `CFS_BANDWIDTH`/`CGROUP_PIDS` 关闭。
  **未采用**:trusty-rescue + `kvm-arm.mode=nvhe`(仅 gz/Trusty 被擦除时
  需要,本机 gz 在位)、KernelPatch/KPM 实验项。无必需补丁缺失。
- **ADIOS**:3.3.0,与 Pzqqt/firelzrd 最新一致。
- **BBG**:我们基于 EVONIX `a54e0dc6-evonix1`(标准 LSM cred blob、policy
  代际 SID、拒绝日志限流、双槽 allow),上游 vc-teahouse HEAD `028ff7f`
  另有 dev 缓存与 cmdline slot 解析。两者不是字节相同;当前实现工作正常,
  未发现缺失的安全修复,记录为**有意分叉**。
- **memcmp**:算法与 ARM optimized-routines 最新 `20859d3` 的
  `string/aarch64/memcmp.S` 一致;文件头仍引用 2021 的 `7a9fd1603e`。
- **主线上游新修复核查**:NTSync 的 2026 两项适用修复
  (`timens_ktime_to_host`、零 owner 拒绝)已补入并随 `#2` 实机启动;
  PREEMPT_SHORT 的 2026 buddy 修复、RT pushable、cache-aware misfit、
  swap cache memcg、OPP `clk_get_optional` UAF 均针对 6.12+/新重构,
  6.6 树无对应代码路径,不适用;schedutil 限流溢出已进 stable 6.6.157,
  按批次 0 等待 ACK。
- Full LTO 未运行;按 `AGENTS.md` 需机主单次授权。

## 2026-11-24 运行时能力与 EVONIX 落地盘点

> 本节记录本轮 `180-stable-backports`（35 补丁/156 文件）与运行时配置补充。
> **只做了 configure 验证，未重编、未刷机**；行为级结论仍以真机为准。

### EVONIX 已合并 / 默认启用

- 块 I/O；ADIOS 调度器（含 901a0cf 三个并发/饥饿修复）；`160-block-adios`；内建且**默认**
- 块 I/O；`CONFIG_EVONIX_IO_PRIO`（前台同步读 tier-1 保护）；`160` + features.fragment；**y**（仅 ADIOS 生效）
- 容器；DroidSpaces kABI padding + 官方 GKI 配置；`090-droidspaces`；y
- 安全；Baseband Guard LSM；`170-security-bbg`；y
- 调度；uclamp DVFS 通知、misfit×2、schedutil policy init、RT timer slack；`100` / `140`；y
- 电源/MM；MGLRU suspend/memcontrol、swap readahead、OPP/EM 解析；`140`；y
- 安全/正确性；TCP 重传 UAF、UDP tunnel 分段 UAF、IPv6 解析加固；`110` / `180`；y
- MM；DAMON 修复组、TLB 单条（基线已有）、writeback 竞态/UAF、ext4 writeback；`180`；y
- 兼容；arm64 per-cpu/percpu 修复；`120`；y


### EVONIX 未启用（有意）

- EVONIX 增强 schedutil / governor enforce / 动态 headroom / UI 线程识别 / SCHED_RESPONSIVE；设备专属调参，改默认调度行为，与 MTK EAS/HyperOS 策略冲突
- `CONFIG_EVONIX_MM_OPTIMIZE`（watermark boost 抑制）、自适应内存回收、UI responsiveness engine；改内存/回收策略，收益未验证，回归风险高
- trusty-rescue + `kvm-arm.mode=nvhe`；仅 Trusty/gz 被擦除时需要；本机 gz 在位
- EVONIX inline-144 BBRv3；破坏 GKI KCSK `icsk_ca_priv`，采用 WK android15-6.6 KABI 版
- EVONIX SELinux 手动 hook；新 BakaSU 已改为 `ksu_patch_text` auto hook，手动 hook 已移除


### 新增运行时能力（configure 级）

- DroidVM；支持：MTK GenieZone + KVM 两条后端；`gzvm.ko` 在 stock manifest 中；TUN/bridge/veth/NAT 齐备。新增 vhost-net 加速；`CONFIG_MTK_GZVM=m`（已有）、`CONFIG_KVM=y`（已有）、`CONFIG_VHOST_NET=y`（新增）
- Wine / Proton；支持：NTSYNC、FUTEX(+PI)、COMPAT、USERFAULTFD、memfd、FUSE、BINFMT_MISC、SECCOMP、IO_URING 均在；补 rseq；`CONFIG_RSEQ=y`（新增）
- Docker / 容器；基本齐备；新增 device cgroup、VXLAN。**按机主要求不引入 nftables/BRIDGE_NETFILTER**，Docker 走 iptables-legacy/xtables；`CGROUP_DEVICE`、`VXLAN` 均 y；`NF_TABLES`/`BRIDGE_NETFILTER` 保持关闭
- Docker 限制；硬规则关闭：`CFS_BANDWIDTH`、`CGROUP_PIDS` → `--cpus`/`--pids-limit` 不可用；`CHECKPOINT_RESTORE` 未开。未引入 nftables → 只能用 iptables-legacy/xtables（iptables-nft 用户态不可用）；未开 BRIDGE_NETFILTER → L2 桥接过滤受限；—
- 网络默认；BBR3 拥塞控制 + fq 队列设为内核默认；附加模块检测到已生效时跳过，并写入 4 个 TCP sysctl；`DEFAULT_BBR3=y`、`NET_SCH_DEFAULT=y`、`DEFAULT_FQ=y`（新增）
- Landlock；启用；LSM 链首，ABI v3（6.6 上限）；`CONFIG_SECURITY_LANDLOCK=y`（新增）
- 内存大页；THP 原有（madvise）；新增 HugeTLB + 容器 hugetlb 控制器；`HUGETLBFS=y`、`CGROUP_HUGETLB=y`（新增）；使用需 `nr_hugepages`/`hugetlb` mount
- sing-box；内核侧满足 TUN、xt TPROXY/socket/mark、IP/IPv6 mangle、策略路由、WireGuard、BPF/tc、netns。**nftables 未启用**：auto-redirect 需走 iptables/TPROXY 路径或直接用 TUN 模式；sing-box 通过 netlink 下发规则，本身不需要 `nft` 二进制；无新增 nft 项；xt/TPROXY 链路原本已具备
- zram 默认；内核自建 zram.ko 默认压缩改为 lz4kd；实机 vendor zram 仍由附加模块恢复；`ZRAM_DEF_COMP_LZ4KD=y`（新增）
- 第三方调度 Scene / YC；支持其观测/调参接口：`SCHED_DEBUG`（`/proc/sched_debug`、sched 可调项）、`SCHEDSTATS`（`/proc/schedstat`）、`DEBUG_FS`、taskstats/IO accounting、`CPU_FREQ_STAT`、`PSI`、thermal、uclamp/energy model/schedutil；`SCHED_AUTOGROUP` 保持 Android 默认关闭；现有配置均 `=y`，不作为优化裁剪项
- Re:Kernel；官方支持 GKI 6.6.x（LKM 11.5）；本内核有 MODULES、BTF、BPF、kprobes、netfilter，可加载其 LKM 或 eBPF 变体。**不内建**（它自带 netlink/tombstone 初始化，官方路径是外部模块）；无需内核改动


### 开销评估（本轮新增开关）

- nftables 与 `BRIDGE_NETFILTER`：按机主要求**不引入**，因此没有这两项的
  规则/桥接热路径开销；代价是 Docker 只能用 iptables-legacy，nft 规则不可用。
- `CGROUP_DEVICE`/`CGROUP_HUGETLB`：控制器只在对应 cgroup 启用时生效，普通应用零开销。
- `VXLAN`/`VHOST_NET`：未创建 VXLAN 接口/未运行 VM 时零开销。
- `Landlock`/`RSEQ`：Landlock 无策略时走空快速路径；RSEQ 反而减少 `getcpu` 系统调用。
- `HUGETLBFS`：未配置 hugetlb 池时零开销；池会预留内存。

### nftables 决策（2026-11-24：不引入）

- 机主明确不引入 nftables，`NF_TABLES`/`NFT_*` 保持关闭；同时回退
  `BRIDGE_NETFILTER`，避免桥接热路径开销。
- 内核本身可同时存在 xtables 与 nf_tables，不存在兼容性崩溃；如果将来重新
  启用，风险是规则语义冲突（重复 NAT/redirect/DNS hijack、hook priority 叠加），
  应使用独立 table/chain。
- Android 通常不带 `nft` 二进制；sing-box 使用 netlink 库，不需要 CLI；但在
  当前无 nf_tables 的内核上只能走 iptables/TPROXY 或 TUN 模式。

### 待真机确认

- `/dev/kvm` 是否存在取决于固件是否在 EL2 启动（KVM 已内建）；`/dev/gzvm` 取决于 GenieZone 固件与 `gzvm.ko` 加载。
- DroidVM、Docker、Wine/Proton、Re:Kernel 均**未实机验证**；本轮产物也早于这些回移/配置（未重编）。
- `bdi_writeback` 新增字段已移到既有 union 之后以减少字段偏移变化，但仍是 GKI KMI 观察项。

## 2026-11-28 特性状态实机复核

> 本节把上面「决策总表」里成批的「已落地」按真机 `6.6.144-4k #1`（NoLTO 验证版，
> dash，OS4.0.4.0）实测刷新。逐项结论见 [TEST_REPORT.md](TEST_REPORT.md) 与
> [STATUS.md](../STATUS.md)。**注意**：本轮实机是 NoLTO 验证版，生产 Full LTO `#16`
> 的运行时行为除已记录项外未逐项复测。

- BBRv3；`tcp_congestion_control=bbr3`；`available=bbr bbr3 bic cubic westwood htcp`；✅ 生效且为默认
- Westwood+/BIC/HTCP；`tcp_available_congestion_control` 全部列出；✅ 编译并可选
- ADIOS 默认调度器；`sdc` 调度器 `[adios]`；`CONFIG_MQ_IOSCHED_DEFAULT_ADIOS=y`；✅ 生效且为默认
- EVONIX_IO_PRIO；`CONFIG_EVONIX_IO_PRIO=y`；✅ 编译
- 默认 fq qdisc；`default_qdisc=fq`；`CONFIG_DEFAULT_FQ=y`；✅ 生效
- RCU lazy；`enable_rcu_lazy=Y`；`CONFIG_RCU_LAZY=y`；✅ 生效
- 节能工作队列；`workqueue.power_efficient=Y`；`CONFIG_WQ_POWER_EFFICIENT_DEFAULT=y`；✅ 生效
- NTSync；`/dev/ntsync` 存在；`CONFIG_NTSYNC=y`；✅ 生效
- Landlock；LSM 链 `capability,landlock,selinux,bpf,baseband_guard,ksu`；✅ 生效
- Baseband Guard；同上 LSM 链含 `baseband_guard`；`CONFIG_BBG=y`；✅ 生效
- MLGO/AutoFDO；`CONFIG_DASH_MLGO_REGALLOC=y`、`CONFIG_AUTOFDO_CLANG=y`（构建期生效）；✅ 编译
- VXLAN / VHOST_NET / HUGETLBFS；`CONFIG_VXLAN=y`、`VHOST_NET=y`、`HUGETLBFS=y`；✅ 编译（用时才生效）
- IP Set 全家桶；`/proc/net/ip_tables_targets` 无 `ip_set` 计数、未加使用；Kconfig 已开；✅ 编译（未使用）
- F2FS iostat；`/sys/fs/f2fs/*/iostat_enable=0`（默认关，节点存在）；✅ 节点在（默认未开）
- hide_adb_jdwp_sockets；`/proc/sys/kernel/hide_adb_jdwp_sockets` 不存在；但 SUSFS 侧按目录跳过；⚠️ 未见独立 sysctl 节点；功能体现在 SUSFS filldir，需按 §R5 复核
- KFENCE deferrable；`/sys/module/kfence/parameters/*` 无（生产配置 KFENCE 关闭，按机主要求）；— 未启用（预期）
- Unicode bypass；无 `/proc/sys/fs/unicode`（该修复无 sysctl，编译进 casefold 路径）；✅ 编译（无单独节点）


> 仍需专项验证（非决策项）：`arm64 memcmp` SIMD 上下文审计、PREEMPT_SHORT 逐段
> 语义复核、DroidVM/Docker/Wine/Re:Kernel 行为级实测（见上「待定」节与
> [OPEN_ISSUES.md](OPEN_ISSUES.md)）。

## 2026-11-28 小米闭源/移植特性对比调查（外部来源）

> 目的：用户要求调查外部仓库里的小米特性，判断是否值得引入。资料来源均为浅
> 克隆/按需 API 取（子模块 pin 见 `dash/versions.env` 末段）：
>
> - `DADA` = [klarnet2009/dada-closed-modules](https://github.com/klarnet2009/dada-closed-modules)
>   （Xiaomi 15 / SM8750 约 630 个闭源模块的**逆向重建源码**，146 模块，
>   EQUIVALENT 103 / PARTIAL 43；每个模块带 `STATUS.md`、等价性核验工具）
> - `OPT` = [donothavename/opt_gki_kernel_android13-5.15](https://github.com/donothavename/opt_gki_kernel_android13-5.15)
>   （5.15 GKI 的 OS4 内存/调度移植：`sew_mi_reclaim`/`sew_unfairmem`/
>   `sew_scene_swappiness`/`sew_dynamic_readahead`/`kshrink_slabd`/`mi_rmap_efficiency`/
>   `unionpower`/`ssg` 等）
> - `BIXI` = [android-kernels/xiaomi-bixi-v-oss](https://github.com/android-kernels/xiaomi-bixi-v-oss)
>   （MiCode 官方 6.6.56 开源，**权威 MFZ / mi_wmark 来源**）
> - `ONEFEI` = [OneFeiFan/gki-kernel-5.10-xiaomi-pad6max](https://github.com/OneFeiFan/gki-kernel-5.10-xiaomi-pad6max)
>   （`patches/xiaomi/0047-extm`、`0048-memory-freeze` 完整可用补丁 + 实证笔记）

### 关键认知（先读）

0. **★最重要：dash 的 zram 内存后端是 XRING，不是小米 bixi 的 MFZ。**
   stock dash `ikconfig` 实测：`# CONFIG_MI_MEMORY_FREEZE is not set`，
   而 `CONFIG_XRING_ZRAM_MEMCG=y`、`CONFIG_XRING_ZRAM_MEMCG_WRITEBACK=y`、
   `CONFIG_XRING_ZRAM_XSWAPD=y`、`CONFIG_MI_MEMORY_SYSFS=m`。dash 厂商 zram 源码
   在 `third_party/mtk-device-modules-hikari/drivers/block/zram/{zgroup,zgroup_wb,
   mctrl,xswapd,smart_cache}.c`（MTK mt6991 分支）。真机 `/proc/kallsyms` 里
   `zgroup_enable_show/mctrl_score_read/smart_cache_attr_group` 均归属 `[zram]`。
   → 所以 **`mfz_enable`/`mfz_disk_quota`/`writeback_quota`/`anno_writeback_*`
   不是 dash 的缺口**——那是 bixi（高通）机型的 MFZ，dash 用 XRING zgroup。
   PerfInit 对 dash 报 `mfz_enable not exist` 属正常（stock dash 也没有）。真正要
   确认的是 **XRING zgroup/xswapd/mctrl 路径是否在本内核可用**（下面第 5 条）。
1. **我们设备上这些小米模块本来就在跑。** 实测 dash `lsmod` 已加载
   `mi_reclaim`、`vip_sched`、`rss_monitor`、`dynamic_readahead`、`mi_memory`、
   `mi_mempool`、`mi_game`、`fault_report`（`mi_reclaim` 的 `info` 显示
   `refill_total:15567`，确实在回收）。它们通过 **Android vendor hook** 挂在
   内核上，而我们 6.6 树**已导出全部所需 hook**（`android_vh_get_page_wmark`、
   `android_vh_shrink_slab_bypass`、`android_vh_alloc_pages_slowpath_start`、
   `android_vh_direct_reclaim_end`、`android_vh_tune_swappiness`、
   `android_vh_page_cache_ra_order_bypass`、`android_vh_should_fault_around`）。
   → 结论：这些**不是要"移植"的特性**，而是**保持 stock 模块可加载即可**；
   重写反而引入风险（见 dada 的 DO NOT LOAD 清单）。
2. **`mi_wmark` / `extra_free_kbytes` 对 dash 非必需**：设备真正的水位调节走
   `/system/bin/extra_free_kbytes.sh`，当 `/proc/sys/vm/extra_free_kbytes` 不存在
   时它自动换算写 `watermark_scale_factor`（实测 =50，默认 10，说明已生效）。
   `/sys/kernel/mi_wmark` 不存在。
3. **`min_free_order_shift` 不是缺口**：该 sysctl 在 Linux 5.x 已删除，小米官方
   6.6（BIXI）里也没有，全 GitHub 6.x `page_alloc.c` 搜不到。stock OS4 上这条
   `init.rc` 写入同样无效。
4. ~~`writeback_quota` 是 PerfInit 日志笔误，实际要的是 `mfz_disk_quota`~~
   ——**该说法只适用于 bixi/高通机型**。对 dash（XRING 后端）而言，`mfz_*` 与
   `writeback_quota` 都不存在也不需要；`zgroup_enable` 才是 dash 的 XRING 开关，
   源码在 `mtk-device-modules-hikari`，**但当前内核实测该节点存在且值为 0（ZRAM
   厂商 ko 提供），是否启用以 XRING 设计为准，禁止伪造空节点**。
5. **XRING 后端 = dash 真正的内存特性面**：`zgroup_enable`（cgroup 分组回写）、
   `memory.mctrl.*`（SmartCache 组策略，实测存在）、`memory.xswapd.*`（XRING
   后台换出线程，stock 有 `CONFIG_XRING_ZRAM_XSWAPD=y`）。这些**是否已在本内核
   生效需实测**（见上方总表 XRING 相关行与 [OPEN_ISSUES.md](OPEN_ISSUES.md)）。

### 特性对比总表（外部来源 vs dash，含决策列）

小米特性逐项见**上方合并总表**（分类列「小米(外部来源)」共 23 行）；本节保留背景认知与风险提示。

### XRING 内存协议要点（来自 `xiaomi-venus-memcg` 官方文档 + 设备实测对齐）

> 这是 dash 真正在用的内存后端语义；文档 `Documentation/admin-guide/mm/xiaomi-memcg.rst`
> 与真机 `/dev/memcg/memory.mctrl.*`、`memory.xswapd.*` 实测逐一吻合。

- **mctrl（SmartCache 组策略）**：`mctrl.score` 0..1000（自动回收跳过 ≤100，分数高优先）；
  `comp_ratio` 0..100（额外 swap 预算 = 常驻 anon+压缩页+回写页的百分比）；
  `refault_ratio` 0..100（近期 refault 达阈值则跳过该组）；`wb_ratio` 0..100（对后端实际
  字节强制）；`mctrl.stat` 报真实 comp/wb 字节。**实测**：根 cgroup 各 mctrl 值为
  `18446744073709551615`（=未设），`group_param` 表头 `[level] min_score max_score
  comp_ratio wb_ratio refault_ratio [0] 0 0 0 0 0` 与文档一致。
- **xswapd（XRING 后台换出线程）**：`reclaim` 格式 `type target_MiB window_MiB`（0=inactive
  anon/1=all anon/2=inactive file/3=all file）；`swapin`/`swapout` 百分比 0..100（swapout
  可带 sync 0/1）；`enable`/`umrenable` 0/1（开机复位为禁）；`stop_swap` bit0 取消 anon
  回收、bit1 取消回写。自动 worker 水位 **low/high 2500/3000 MiB**，每轮 ≤100 MiB，
  1000 ms 唤醒。**实测**：`xswapd.watermark: mem_press_watermark: 3000`（与 high 一致），
  `enable=0`、`umrenable=0`、`quota=7516192768`（7 GiB）、`stat: nr_comp: 0`。
- **zgroup_enable**：disksize 之前的真实开关；无 `CONFIG_ZRAM_WRITEBACK` 时回收/记账后端
  仍编译，但回写控制缺失。**实测 `zgroup_enable=0`**。
- **ExtM 原生后端**：`CONFIG_XIAOMI_ZRAM_EXTM` 提供 `/dev/zram-control` ioctl（160B 头、
  16B extent 项、SET=0x40a05c01/GET=0xc0a05c02）；dash 侧已有 `backing_dev=dm-71` 路径。
- **MIMD**：`/sys/module/perf_helper/mimd/mimdtrigger` 事件 FIFO；旧 HIDL1.0 daemon 用
  atoi 而非冒号协议，**对未改 ROM 不要开 MIMD 选项**。
- **结论**：dash 的 `memory.mctrl.*` / `memory.xswapd.*` / `zgroup_enable` 节点**存在且
  工作**（xswapd enable 默认关、watermark 3000 已设）。这些是 stock 行为，不需要移植
  bixi 的 MFZ；是否显式启用 xswapd/zgroup 属**待决策**（见 OPEN_ISSUES A3/A4）。


> **风险提示（务必遵守）**：dada 仓库明确标 `DO NOT LOAD` 的模块
> （`mi_game`/`mi_reclaim`/`mi_low_lat_mem`/`xr_qi`/`xr_qs`/`matt`/`mitee_dlkm`/
> 全部 charging/gauge 家族/`qca_cld3_*` Wi-Fi）均为 PARTIAL 或社区实验代码，
> **未在任何设备运行过**，多数还动了硬件写路径（充电/电池/TEE）——只能读，不能刷。
> 我们要用的是它们的**思路与接口名**，不是它们的 `.ko`。

## 2026-11-28 最后一轮 GitHub 全关键词搜索（7 轮，结论收敛）

> 目的：在已有 5 个新子模块之外，用**不同关键词族**再扫几轮，确认没有遗漏的可用源码。
> 手段：`gh search code`（12+ 关键词族，按 10 req/min 限速节流）、`gh search repos`
> （`mt6991`/`xiaomi dash kernel`/`xring zram` 等）、`gh search commits`、
> `gh search issues`，并对命中仓库用 `gh api` 读 README/Kconfig/源码核实。
> **结论：XRING 源码面已穷尽，无新增可用仓库需入子模块；新增 2 个"只读参考/取码"来源。**

### 关键新发现（均已实测或源码核实）

1. **★ `XRING_ZRAM_LZ4P` — dash 缺失的 X-Ring 压缩算法**
   - 全 GitHub 只有 [Pzqqt/android_kernel_xiaomi_marble](https://github.com/Pzqqt/android_kernel_xiaomi_marble)
     （Redmi Note 12 Turbo / MT6878）带**完整可用源码**：`lib/lz4p/` 12 个文件
     （`lz4p_compress.c` 15.6 KB、`lz4p_decompress.c` 23.7 KB、`lz4p_encode.S` 19.6 KB、
     `lz4p_decode.S` 8.4 KB），`config XRING_ZRAM_LZ4P`（default n），
     `zcomp.c` 里以 `"lz4p"` 注册；`lz4p.h` 头注释为
     `XRING shrink slabd Feature / Copyright (C) 2024, X-Ring technologies Inc.`
   - **dash 实测没有**：`/sys/block/zram0/comp_algorithm` = `lzo lzo-rle lz4 zstd [lz4kd]`；
     厂商 `zram.ko`（269480 B，sha256 `21d0c6c6…`）里 `lz4p` 字符串计数 **0**。
     → 想要就得把 `lib/lz4p/` + Kconfig + `zcomp.c` 注册一起引入；属**可选性能项**。
   - 另注：我们当前的 `[lz4kd]` 来自**本内核 crypto**，不是厂商 ko（ko 里 `lz4kd`
     字符串同样为 0；ko 只带 `lzo-rle`/`zstd`）。这与 [ZRAM_EXTM.md](ZRAM_EXTM.md) 一致。

2. **`kshrink_slabd` 找到了完整源码**（此前只知 OPT 的 5.15 移植）
   - 同在 `marble` 树：`drivers/staging/kshrink_slabd/kshrink_slabd.c`（230 行，
     `config KSHRINK_SLABD` tristate default n）。只依赖一个 hook
     `register_trace_android_vh_shrink_slab_bypass(should_shrink_async, NULL)`
     和 `shrink_slab()`——**我们树两者都已具备**
     （`android_vh_shrink_slab_bypass` 已导出；`mm/vmscan.c:1131 EXPORT_SYMBOL_GPL(shrink_slab)`）。
   - dash 实测：`lsmod` 无该模块，`/proc/kallsyms` 中 `shrink_async` 计数 0。
     → 属**可直接落地**的性能项，但仍是"待决策"。

3. **官方 MT6991 6.6.118 源码已可对照**（重要负结果 + 强证据）
   - [OnePlusOSS/android_kernel_oneplus_mt6991](https://github.com/OnePlusOSS/android_kernel_oneplus_mt6991)
     （`oneplus/mt6991_b_16.0.0_oneplus_ace5_ultra`，Makefile = **6.6.118**，与设备同版）
     与 [oppo-source/android_kernel_oppo_mt6991](https://github.com/oppo-source/android_kernel_oppo_mt6991)
     （6.6.30，Find X8 Pro）。
   - **它们的 `drivers/block/zram` 是纯 AOSP**（`zcomp.c` 只有 lzo/lzo-rle/lz4/lz4hc/842/zstd，
     Kconfig 无 XRING/lz4p）。→ **XRING 是小米专有，不是 MTK 平台通用**；
     dash 的 XRING 只存在于小米 `kernel_device_modules` 树（即我们的 `hikari` 子模块）。

4. **`hikari` 子模块已核验为官方 dash 源码**
   - `third_party/mtk-device-modules-hikari/drivers/ufs/ufs-mediatek.c`（3527 行）与
     MiCode 官方 `MTK_kernel_device_modules` 的 **`dash-w-oss` 分支字节完全相同**
     （`diff -q` → IDENTICAL）。同目录全套 `ufs-mediatek-{btag,dbg,ise,mbrain,mimic,perf,rpmb,sysfs}.c`
     也在。→ 我们引用的 XRING/UFS 源码是**权威 stock**，不是逆向重实现。

5. **`yili-w-oss` / `piano-w-oss` 已核查，无 XRING**
   - MiCode `Xiaomi_Kernel_OpenSource` 的 `yili-w-oss`（REDMI K Pad 2，MT6991）是 **6.12.38**，
     `piano-w-oss` 是 6.6.57；两者 `drivers/block/zram` 均为上游形态，**无 XRING/lz4p**。
     → 公开 GKI 树不携带 XRING，再次印证第 3 条。
   - 旁证：[MiCode issue #41194](https://github.com/MiCode/Xiaomi_Kernel_OpenSource/issues/41194)
     （2026-11-21）正在要求小米公开 `turner-w-oss`（K Pad，MT6991/OS4）源码——**尚未发布**。

6. **UFS `power_mode`/gear-lane（对应 E1–E3）**
   - [ShriHari33/mt6991-ufs-gear-lane](https://github.com/ShriHari33/mt6991-ufs-gear-lane)：
     MT6991 实机工程，debugfs `power_mode` 可运行时切 gear/lane；根因是 **Linux 5.14 起
     W-LUN 与 host controller 独立 runtime-resume**，只唤醒 controller 会让改档打进
     hibernate8 链路 → `PMC timeout` / `exit h8 state fail`；修法
     `ufs_debugfs_get_user_access()` → `ufshcd_rpm_get_sync()` 唤醒 W-LUN。
     另含 `clk_rates` debugfs 与"进 G5 前抬 `ufs_sel`/`ufs_fde` 时钟"的厂商补丁
     （**未编译**）。→ 只读参考，研究价值高，非 stock 特性。
   - 我们的 6.6 树 `ufs-debugfs.c` 目前只有 `exception_event_mask` /
     `exception_event_rate_limit_ms` 两个 debugfs 文件，**没有 `power_mode`**。
   - 设备实测仍为 `max_discard_segments=1`（E3 未变）；`clkscale_control` current=0（free run）。

### 逐轮搜索覆盖（供复核）

- **轮 1** `zgroup_enable`/`memory.mctrl`/`xswapd` → 全部命中已收录源（hikari/venus/onefei
  + 大量 device dump）；新细节：cgroup 侧 `memory.mctrl.level/max` 在
  `/dev/memcg/protect_memcg_N/`。
- **轮 2** `sew_mi_reclaim`/`mi_wmark`/`mfz_enable`/`writeback_quota`/`dynamic_readahead`/
  `fault_report`/`vip_sched` → 新仓库 `dongyanchen-dev/android_kernel_xiaomi_sm8850`（补丁全集）。
- **轮 3** `min_free_order_shift`/`smartfocusio`/`zgroup_wb`/`mi_reclaim`/`protect_memcg`/
  `kshrink_slabd`/`mi_rmap_efficiency`/`tcp_default_init_rwnd`/`dmabuf_hugetlb`/`iostat_enhance`
  → `min_free_order_shift` 命中全是 <5.x 老内核（再次证明 6.x 无此接口）；
  `kshrink_slabd` 首现 `marble`。
- **轮 4** `fastdiscard`/`max_discard_segments`/`gc_pin_file_thresh`/`memfd-ashmem-shim`/
  `lz4kd`/`mi_mempool`/`mi_game`/`baseband_guard` → 无新增可用（多为无关项目）；
  `baseband_guard` = EVONIX/Rodin，已评估过。
- **轮 5** `CONFIG_XRING_ZRAM`/`mt6991`/`XRING_ZRAM_XSWAPD`/`MI_MEMORY_FREEZE`/
  `zram_memcg`/`mi_memcg`/`sew_*` → `CONFIG_XRING_ZRAM` 仅 hikari + **marble**；
  `mt6991` 首现 OnePlus/OPPO 官方树。
- **轮 6** `blkio.cpq.level`/`hybrid_ufs`/`lz4asm`/`android_vh_tune_swappiness`/
  `page_cache_ra_order_bypass`/`perfinit.conf`/`system_perf_init` → `hybrid_ufs` 只在本仓库
  + sm8850；`lz4asm` 未找到独立实现（仅名字出现在 chirunoneko 清单）。
- **轮 7** `gh search repos`（mt6991 / dash kernel / xring zram）+ `gh search issues`
  → `mt6991-ufs-gear-lane`、`mt6991-kernel-ci`、MiCode #41194。

### 新增"只读参考 / 取码"来源（不入子模块）

- `Pzqqt/android_kernel_xiaomi_marble` — **唯一公开的 XRING `lz4p` + `kshrink_slabd`
  完整源码**（MT6878，2.4 GB）：按需 `gh api` 取 `lib/lz4p/*`、
  `drivers/staging/kshrink_slabd/*`；不整仓克隆。
- `ShriHari33/mt6991-ufs-gear-lane` — MT6991 UFS gear/lane 运行时切档 + W-LUN 唤醒修复
  + G5 时钟分析（含 PDF/源码副本，4.7 MB）：取 `current_vs_proposed/proposed/*.patch`
  与 `sources/`；不整仓克隆。
- `OnePlusOSS/android_kernel_oneplus_mt6991`、`oppo-source/android_kernel_oppo_mt6991` —
  **官方 MT6991 6.6.118/6.6.30 源码**，AOSP-vs-厂商对照（证明 XRING 非 MTK 通用）：
  仅 `gh api` 按文件比对；体量 2.2–2.3 GB，不克隆。
- `bocchi810/mt6991-kernel-ci` — OnePlus Ace 5 Ultra MT6991 6.6.118 CI；
  `hybridswap_lpc` NULL-deref kprobe 守卫思路：仅读思路，hybridswap 属 OPLUS 后端，
  dash 不适用。
- `dongyanchen-dev/android_kernel_xiaomi_sm8850` — 小米 17/K90 Pro Max GKI 构建器 +
  **约 60 个安全/FS backport 补丁**（f2fs/ufs/fscrypt/erofs/mglru）：取
  `patches/backport/*.patch` 比对；SM8850 6.12，非 dash。
- `liudaoziwa/mainline-mt6991` — Linux 7.3 主线 MT6991 支持：观察，差异过大暂不用。
- `localhosts-A/UniXNU-MT6991-Common` — MT6991 硬件输入整理
  （`docs/hardware-inputs.md`、`dts/mt6991.dtsi`）：观察，XNU 方向非 Linux。
- `SHuiTU68/android_kernel_oplus_common` — OPLUS F2FS 移植
  （`F2FS_FS_DEDUP`/`COMPRESS_FIXED_OUTPUT`/`lz4armv8` NEON，6.6.114）：
  取 f2fs 部分比对；OPLUS 专有，dash stock 未必有。

### 结论

- **无需新增子模块**：XRING 源码面（zgroup/zgroup_wb/mctrl/xswapd/smart_cache）已由
  `hikari` 覆盖且经官方 `dash-w-oss` 字节比对确认权威；`lz4p`/`kshrink_slabd` 是**唯一实际缺口**，
  且都有可直接取用的公开源码。
- 所有新增候选都指向**同一结论**：dash 的内存后端是小米 XRING（`hikari` 树），
  公开 GKI 树（`yili-w-oss`/`piano-w-oss`/OnePlus/OPPO）不带它。
- 待机主决策的仍是 [OPEN_ISSUES.md](OPEN_ISSUES.md) 的 A3/A4/B1/B2/G1；
  `lz4p`、`kshrink_slabd`、UFS `power_mode` 作为**新增可选行**挂在总表，状态「未做」。

## 2026-11-28 KylinKernel(DreamLin114514) 调查：lz4asm 真相与 unionpower 纠错

> 来源：[DreamLin114514/KylinKernel_android_GKI5.15_kernel_common_Public](https://github.com/DreamLin114514/KylinKernel_android_GKI5.15_kernel_common_Public)
> （KylinKernel 5.15.223，面向小米 13 系列 ishtar/nuwa/fuxi；2.5 GB，`--depth 1
> --filter=blob:none` 克隆仅 2.6 MB）。作者另有 4 个仓库，均非本机适用。
> 该树**唯一 commit** `6070aee add: drivers/module modules`，改动集中在自建
> `drivers/module/` 目录，共 **9 个模块 + 1 个自定义 LSM**。

### ★ lz4asm 到底是什么（此前文档记错，已订正）

**它不是 zram 加速，是 EROFS 解压的 NEON 加速内核模块。**

- 源码：`drivers/module/xiaomi/lz4asm/lz4.c`（547 行，`Copyright (c) 2024 Xiaomi`），
  Kconfig：`config LZ4ASM  tristate  depends on ARM64 && KERNEL_MODE_NEON && CFI_CLANG`
  （`default` 未设，即默认 n）。
- 加速层：`lib/lz4/lz4armv8/` —— `lz4armv8.S`（312 行，`_lz4_decompress_asm` /
  `_lz4_decompress_asm_noprfm` 两个 `SYM_FUNC` 入口）+ `lz4accel.c` + `lz4accel.h`；
  `lib/lz4/Makefile` 里 `obj-$(CONFIG_ARM64) += lz4armv8/`（随 ARM64 无条件编译进 lib/lz4）。
- 工作机制：模块注册 `android_vh_lz4_decompress_bypass`，在 EROFS 解压前接管——
  用 NEON 汇编解前 `inputSize/outputSize - LZ4_FAST_MARGIN(128)` 字节，尾部 128 字节
  交回 C 实现 `__lz4_decompress_safe_partial` 收尾；NEON 结果与 `outlen` 不符时
  `*bypass=false` 并把控制权还给 EROFS 软件路径（不喂坏数据）。A53 走 `noprfm` 变体。
- CFI 适配：`lz4accel.c` 用 `__cfi_lz4_decompress_asm()` 包一层再取地址赋给
  `lz4_decompress_asm_fn[NR_CPUS]` 函数指针表——因为汇编函数没有 kCFI type hash，
  直接放进函数指针会被 CFI 拦。

**对本机的关键判断（前提全部已满足）**：
- 我们 6.6 树**已导出**该 hook：`drivers/android/vendor_hooks.c:221
  EXPORT_TRACEPOINT_SYMBOL_GPL(android_vh_lz4_decompress_bypass)`，
  真机 `kallsyms` 有 `__traceiter_android_vh_lz4_decompress_bypass` +
  `__ksymtab___tracepoint_android_vh_lz4_decompress_bypass`。
- 我们树**已在解压路径调用**：`fs/erofs/decompressor.c:250`，签名与 Kylin 完全一致
  （`in,out,inlen,outlen,dip,ret,bypass`）。
- EROFS **确实在用 LZ4**：superblock `available_compr_algs=0x01`（LZ4）；
  `/ /system_ext /vendor /product /mnt/vendor/mi_product /mi_ext` 六个分区均为 erofs。
- 模块**本机不存在**：`/system/lib/modules`(82)、`/vendor/lib/modules`(289)、
  `/vendor_dlkm/lib/modules`(289)、`/system_dlkm/lib/modules`(82) 里 `lz4asm` 计数全 0；
  ROM 只有 `init.rc:167 on property:persist.sys.stability.lz4asm=off → modprobe -r lz4asm`
  一个"卸载口"，说明 OS4 预留了但本机型未随包提供。
- lz4asm **自包含**（自带 `__lz4_decompress_safe_partial`），只 include `lib/lz4/*.h`；
  我们树 `lib/lz4/lz4_decompress.c` 也已导出 `LZ4_decompress_safe(_partial)`
  （`EXPORT_SYMBOL`，行 709-710）。→ **移植条件齐备**。
- **但注意**：我们 6.6 树 `lib/lz4/` **没有 `lz4armv8/` 目录**（stock AOSP 6.6 也没有），
  必须连同 `lz4accel.c/h` + `lz4armv8.S` 与 `lib/lz4/Makefile` 一行一起引入。

### unionpower / touch_boost 纠错（此前记为"未加载"，实为已加载）

真机 `lsmod`（OS4.0.4.0，585 模块）实测：

- **`unionpower` 已加载**（`unionpower.ko` 33056 B，`vendor_dlkm`）。
  `/proc/unionpower/ioctl` 存在；参数
  `FRAME_MONITOR_ENABLE=0`、`JANK_LIMIT=0`、`JANK_TIMEOUT=83000`、
  `NICE_MORE_LIMIT=3`、`VSYNC_GAP=10000`、`VSYNC_TIMEOUT=10`。
  `FRAME_MONITOR_ENABLE=0` 所以当前**惰性**（不在采集帧事件）。Kylin 自建版把该参数
  做成 `/sys/kernel/kylin_engine` 可调；原厂是 module param。
- **`touch_boost` 已加载**（`touch_boost.ko` 66536 B，`vendor_dlkm`）。
  依赖 `__tracepoint_touch_boost`；tracefs 下可见
  `touch_boost_trace_event/touch_boost`。
- **`vip_sched` 已加载**（69632 B，`[permanent]`，被 `mi_game/task_turbo/scheduler/
  os_cpu_qs/os_cpu_qi` 引用 5 次）——与文档既有记录一致。
- **`lz4asm` / `kshrink_slabd` / `mi_rmap_efficiency` / `mi_sw_sync` 均未加载**。
- `dash.config` 另有 `CONFIG_MI_UNION_POWER=m`，与 unionpower.ko 存在一致。

→ 结论：`unionpower`、`touch_boost` 属 **stock 已加载**，不是缺口；此前总表把
`unionpower` 归为"❌ 未加载"是错的，已就地订正。

### KylinKernel 其余改动（评估后均不引入）

- `drivers/module/xiaomi/kshrink_slabd/`（634 行，比 marble 的 230 行多的部分含
  `/proc` 节点与 LRU 相关统计）——与我们已记录的 `kshrink_slabd` 同源不同实现，
  marble 版更精简。仍属待决策 F5。
- `drivers/module/oplus/kshrink_lruvecd/`（405 行）+ `include/linux/kshrink_lruvecd.h`
  ——OPLUS 的 LRU 向量化回收，非 dash 后端，不适用。
- `drivers/module/xiaomi/vip_sched/`（1130 行）——自建 XRING VIP 调度器，
  **但本机 stock `vip_sched.ko` 已加载且被 5 个模块依赖**，自研版无收益且风险高。
- `drivers/module/xiaomi/touch_boost/`（661 行）、`unionpower/`（605 行）、
  `mi_sw_sync/`（418 行）、`mi_rmap_efficiency/`（239 行）——本机对应 stock 模块
  已在（前者两个）或非必需，不引入。
- `drivers/module/kylin/kylin_used_engine/`（553+274 行）——作者自建
  `/proc/kylin_engine/*` + `/sys/kernel/kylin_engine/*` 调参面；私有工程，
  与我们的 ABI/兼容目标无关，**不引入**。
- **`security/r3_audit_lsm.c`（2897 B，自定义 early LSM `r3_audit`，`default y`）**——
  在 `kernel_read_file(READING_MODULE)` 记录模块读取，并**按文件名拦截
  `binder_prio.ko`**（仅限 `/vendor_dlkm/ /vendor/ /system/ /odm/ /product/ /system_ext/`
  路径，recovery ramdisk 放行）。`init_module()` 内存路径明确不拦。
  → 思路有价值（我们此前也观察到 `binder_prio` 相关问题），但属**主动拦截厂商模块**，
  是 ROM 策略而非内核兼容项，**不引入**。
- `arch/arm64/configs/gki_defconfig` 中除上述外另有
  `CONFIG_MI_RMAP_EFFICIENCY=y`、`CONFIG_MI_UNION_POWER=y`、
  `CONFIG_KSHRINK_SLABD=y`、`CONFIG_KSHRINK_LRUVECD=y`、
  `# CONFIG_XRING_SCHED_VIP is not set`（自建版关闭，用 stock `vip_sched.ko`）、
  `CONFIG_ZRAM_DEF_COMP_LZ4=y` + `CONFIG_ZRAM_WRITEBACK=y`。

### 作者其余 4 个仓库

- `Xiaomi-13-Series_AutoBuild_HyperOS_Public`——小米 13 系列 HyperOS 移植包自动构建
  （基于 `imHawthorne/Build_local_HyperOS`），`mods/` 含 `replace_kernel.sh`/
  `vibrator_fix.sh`/`perfmgr_engine.sh` 等 ROM 侧脚本。**与本机无关**。
- `HyperOS_AOD_AON_Fix`——`aod_fix5.c`（1793 B）用户态守护进程：把 CPU 绑 0-2、
  校验 `uname -r` 含加密串（`decode_kylin()` 解开为某版本标记）后，轮询
  `/sys/class/backlight/panel0-backlight/brightness` 为 0 时写 25（AOD 亮度）。
  纯 ROM 补丁，**与内核无关**。
- `NonGKI_Kernel_Build_2nd`——`JackA1ltman/NonGKI_Kernel_Build_2nd` 的 fork
  （KSU/SUSFS Non-GKI 自动构建模板）。GPLv3，**与本机 GKI 6.6 无关**。
- `Alipay-vulnerability-test-DreamKylin`——支付宝局域网测试页，**无关**。

### 结论

- **lz4asm 是本次唯一有真实价值的新发现**，且与既有 F3 条目完全对应，只是此前
  把作用对象误记为 zram。现已订正为 EROFS，并确认依赖全备、模块缺失。
- `unionpower`/`touch_boost` 纠错为"stock 已加载"，不再算缺口。
- KylinKernel 的自建模块（vip_sched/touch_boost/unionpower/kylin_engine/r3_audit）
  在 dash 上要么 stock 已有、要么后端不同、要么属 ROM 策略，**均不引入**。

### 补充：unionpower 的官方源码就在我们已有子模块（2026-11-28 追加）

上面表格已更新，此处留证据链：

- `third_party/mtk-device-modules-hikari/drivers/mihw/unionpower/`：
  `frame_load_monitor.c`（435 行）、`union_power_ioctl.c`（83 行）、
  `unionpower_main.c`（86 行）、`unionpower.h`（2419 B）、`Makefile`。
- 配置：`kernel/configs/dash.config:16 CONFIG_MI_UNION_POWER=m`——
  **stock dash 明确编该模块**，所以真机 `unionpower.ko`（33056 B）是其产物。
- `drivers/mihw/` 同目录还有 `powersave/`（`CONFIG_MI_POWER_SAVE=m`，`dash.config:18`）。
- Kylin 5.15 移植版 `drivers/module/xiaomi/unionpower/` 与之**逐行同源**，实测 diff：
  `unionpower_main.c` **零差异**；`frame_load_monitor.c` 仅加 `#include <linux/slab.h>`
  与一处空行；`union_power_ioctl.c` 仅 `FRAME_MONITOR_ENABLE` 默认值 **0→1**，
  并给 `.proc_compat_ioctl` 加了 `#ifdef CONFIG_COMPAT` 保护。
  → Kylin 版**没有新东西**，我们要用直接用 hikari 官方版即可。

- **`binder_prio` 对照（Kylin 的 `r3_audit` 专拦它，我们恰好相反）**：真机
  `lsmod` 中 `binder_prio 32768 0` **已加载**，`/proc/kallsyms` 有 146 个
  `binder_prio` 符号，`/vendor_dlkm/lib/modules/binder_prio.ko` 存在，
  `modules.dep:223` 有登记；并且**被系统服务实际使用**——
  `android.hardware.graphics.composer@3.3-service.rc` 写
  `/proc/sys/binder_prio/composer_pid`，
  `android.hardware.graphics.allocator-V2-service-mediatek.rc` 写
  `/proc/sys/binder_prio/gallocator_pid`。
  → Kylin 作者用 LSM 主动**拦截**该模块（推测与其 ROM 策略有关），
  **我们绝不能照做**：本机 composer/gallocator 依赖它，拦截会直接影响图形栈。
  保持 stock 加载，不引入 `r3_audit`。

## 2026-11-28 KylinKernel 提交历史深挖：逐 commit 判定（只读 API，未下载全树）

> 方法：`gh api repos/.../commits`（100 条上限）+ `gh api repos/.../commits/<sha>`
> 取 patch；仅用 `--depth 1 --filter=blob:none` 稀疏检出需要的目录。**未下载 2.5 GB 全树。**

### 提交结构（100 条）

- **82 条是 Android/fork 上游**：`UPSTREAM:` / `BACKPORT:` / `ANDROID:` 前缀，
  含 wrapfd 驱动全集、DAMON、USB gadget UAF、f2fs、wifi/nl80211 等。
  → 这些是 **android13-5.15-lts 的既有内容**，对我们 6.6 无参考价值（6.6 更晚）。
- **18 条作者自写**，其中 4 条是版本号/合并/清理，真正技术改动 6 条。

### 作者自写 commit 逐条判定

- `a41f468cf` — 采纳 android13-5.15-lts 5.15.223 基线。→ 基线合并，无关。
- `84f71cf16` / `6d3465e5b` / `c50ba91ca` — 配置反复试错：关 KASAN/UBSAN/SCHEDSTATS、
  HZ 300、zram lz4、`# CONFIG_SLUB_DEBUG`；**随后回滚 ABI 破坏项**。
  → **最具价值的工程结论**（见下）。
- `3bcb468a6` — `CONFIG_HZ_300=y`（实机验证 F1 可启动）。→ **候选**（见总表 Kylin 行）。
- `8d95c18b1` — `CONFIG_LOCK_EVENT_COUNTS=y` + `CONFIG_RMAP_RWSEM_HACK=y` +
  rwsem `rmap_hack_enabled=1`。→ 前者可选；后者**不做**（破坏 KABI）。
- `050a782f1` — **rtmutex `__waiter_prio()` fair task clamp**。
  → **真实缺陷修复，我们确实缺**。
- `a6620eaa3` — EROFS `z_erofs_pcluster_readmore()` 以 `i_size` 收边
  （上游 936aa701d82d）+ MGLRU 去掉遗留 `while(!inc_min_seq())` retry + Makefile 版本串。
  → **我们两项都已具备**（见下）。
- `5cd412682` / `312ee2ef4` / `955427562` / `12a4a0f73` — `kylin_fas` 帧感知 util floor
  （改 `sched.h`/`sched/core.c`）、`kylin_lb`、`binder_prio` SCHED_FIFO 加速、
  auto fps gear。→ **已被作者自己 revert**（见 `23ece6238`），且模块未公开。
- `23ece6238` — **清理**：revert `kylin_fas` 的 per-task util-floor hook、
  `android_vh_filemap_map_pages_range` launch-boost hook，删除
  `include/linux/kylin_mm_opt.h`，并从 defconfig 摘掉 `kylin_fas`/`kylin_lb`/
  `kylin_mm_opt`/`kylin_rust_opt`/`mi_qos`/`mi_mem_engine`/`mi_wmark`/
  `dynamic_readahead`/`moon`。→ **关键情报**：这些模块作者**未公开**，
  公开树里代码已删干净。
- `8604d8518` — `drivers/module/moon`（moon zram/zsmalloc）移除后，把
  `drivers/block/zram`、`mm/zsmalloc` 恢复为 vanilla 5.15.223。
  → 印证 moon 是私有模块。
- `6070aee7a` — 加入现在的 `drivers/module/`（9 模块 + r3_audit）。
  → 已单独评估，均不引入。
- `a51df2c44` / `bd43e30e2` — **schedutil 向 v6.6 对齐**：`cpu_util_cfs()`→
  `cpu_util_cfs_boost()`；`uclamp_rq_is_capped()` 时跳过 keep-next-freq；
  `sugov_cpu_is_busy()`+`saved_idle_calls` 防过早降频。
  → **我们已是 6.6，三项全有**（见下）。

### ★ 作者最有价值的结论：配置试错的 ABI 边界

`c50ba91ca` 提交信息原文（**直接适用于我们**）：

> On-device single-variable bisect from the merge baseline shows that **any config
> which changes a struct layout or a compile-time constant bricks boot**:
> `/vendor/lib/modules` ships 300 prebuilt, signed modules compiled against the OEM
> layout, so they misread fields and die on the boot path.

作者试过并**回滚**的项：`CONFIG_SLUB_DEBUG`（改 slab 布局）、`CPU_FREQ_TIMES`、
`SCHEDSTATS`、`HZ_300`（最后一次仍保留 HZ_300，但先回滚了前三个）。
→ 与我们的硬门禁完全同源：`CONFIG_RSEQ`/`SCHED_MM_CID`/`CGROUP_DEVICE`/`CGROUP_HUGETLB`
必须关、`task_struct` 4800B 不能动。**HZ 是少数可改的编译期常量**，
因为 `CONFIG_HZ` 不进入任何结构体布局（仅影响 `jiffies` 换算与 tick 频率）。

### 逐项真机/源码核对结果

- **rtmutex clamp：我们缺**。`kernel/locking/rtmutex.c:327-336` 当前为
  `trace_android_vh_rtmutex_waiter_prio(); if (waiter_prio > 0) return waiter_prio;
   return task->prio;` ——无 `rt_prio()` 判断。Kylin 的修法是
  `if (!rt_prio(prio)) return DEFAULT_PRIO;`。
- **EROFS EOF bound：我们已有**。`fs/erofs/zdata.c:1852` 已是
  `while ((cur >= end) && (cur < i_size_read(inode)))`。
- **MGLRU retry：我们已有正确形态**。`mm/vmscan.c:4674-4686`
  只有 `if (inc_min_seq(...)) continue;` + `goto restart`，**没有**那个
  `while (!inc_min_seq())` 双重推进循环。
- **schedutil：我们已是 6.6 行为**。
  `cpufreq_schedutil.c:204 cpu_util_cfs_boost()`、
  `:398 !uclamp_rq_is_capped(...) && sugov_cpu_is_busy(...) && ... && !need_freq_update`、
  `:56 saved_idle_calls` + `:337 sugov_cpu_is_busy()` ——三项齐全。
  `map_util_perf()` 两边定义完全相同（`util + (util >> 2)`）。
- **HZ：我们是 250**。`stock.config:440 CONFIG_HZ_250=y`，真机 `/proc/config.gz`
  同为 250。Kylin 用 300（作者实机验证可启动）。
- **RMAP_RWSEM_HACK：不做**。它给 `struct rw_semaphore` 加 `rmap_class`、
  给 `task_struct` 加 `rmap_rwsem_ctx` —— **直接破坏我们的 KABI 硬门禁**。

### 其他值得记的

- **`drivers/module/moon`** 与 `drivers/module/kylin/kylin_mm_opt` 等私有模块：
  作者明确说 "not published"，代码已从公开树删除。不要去找。
- `kylin_used_engine`（`/proc/kylin_engine` + `/sys/kernel/kylin_engine`）是作者
  自用调参面，与我们的目标无关。
- Kylin 的 `gki_defconfig` 里保留 `CONFIG_MI_MEMORY_FREEZE=y` +
  `CONFIG_MEMORY_FREEZE_LEGACY=y` + `CONFIG_MIUI_ZRAM_MEMORY_TRACKING=y`
  —— 那是**小米 13（SM8550/bixi 系）**的后端，与 dash 的 XRING 不同。
  再次印证：**MFZ 是 bixi 系特性，dash 用不到**。
- `CONFIG_DYNAMIC_READAHEAD=y` 在 Kylin 的 defconfig 里；我们 stock 也有
  `dynamic_readahead.ko` 在跑（D1 行），不需要移植。

### 结论：可并入的可选项

- **建议做** — rtmutex `__waiter_prio` clamp：纯逻辑修复，零 ABI 风险，
  修的是真实过度 PI 链重排。
- **可试** — `CONFIG_HZ_300`：唯一被实机证实的"安全编译期常量"调优；
  需 A/B 帧率 vs 功耗。
- **可选** — `CONFIG_LOCK_EVENT_COUNTS`：仅观测，日常构建可不开。
- **不做** — `RMAP_RWSEM_HACK`：改 struct 布局，破坏 KABI。
- **不需要** — EROFS EOF bound / MGLRU retry / schedutil 对齐：我们已是 6.6，全都有。
- **不需要** — `kylin_fas` / `kylin_lb` / `mi_qos` / `mi_wmark` / `moon` 等：
  作者未公开且已 revert。

## 2026-11-28 原厂内核可还原性评估（逐项实测）

> 问题：以目前收集，还有"无法还原必要原厂内核"的部分吗？
> 方法：对照 stock `/proc/config.gz`（2259 项）、stock `kallsyms`、638 个 stock 模块、
> 官方 `dash.config`，逐项判定源码可得性。结论分三类：**可完全还原** /
> **行为可还原但非逐字等价** / **不可还原（但已有二进制备份）**。

### A. 可完全还原（源码在手，可逐字重建）

- **GKI 内核本体**：`dash/src/aosp/common` 是 AOSP `android15-6.6` 分支
  （当前 pin 6.6.144）。stock 是 6.6.118，同一分支的早期 tag
  `android15-6.6-2026-01_r1`，**可 checkout 该 tag 精确还原**。
- **⚠️ 校正（2026-11-28 复查）**：上一版这里写「`CONFIG_XIAOMI_ENHANCED_IOSTAT`/
  `CONFIG_XIAOMI_EROFS_IOSTAT` 都在 ACK 树里，不是闭源」——**这是错的**。
  这两个符号**是我们自己新增的**，不是 AOSP 自带：
  - `git status` 显示 `fs/f2fs/Kconfig`、`fs/erofs/Kconfig` 均为 `M`（本地已改）；
    在 pin 的 `a5c942b8c`（android15-6.6.144_r01）上**并不存在**这两个 config。
  - 改动规模：f2fs 侧 12 文件 +864/−14（`xiaomi.c` 415 行、`xiaomi.h` 133 行、
    `sysfs.c` +184、`iostat.c` +49）；erofs 侧 8 文件 +390/−3
    （`iostat.c` 258 行、`iostat.h` 58、`sysfs.c` +32）。
  - **性质**：**不是空实现**，是**行为级复刻 + 明确声明不逐字等价**。
    Kconfig help 原文自己就写明：
    「Keep the stock dash sysfs ABI…；no vendor binary is required」
    「The vendor per-device percpu layout is **not** reproduced; statistics are
    aggregated per mounted filesystem」。
  - **覆盖核对**：真机 `/sys/fs/f2fs/*/` 现有 `en_iostat_enable`、`iostat_enable`、
    `iostat_config`、`iostat_window_latency`、`iostat_daily_latency`、
    `iostat_window_period_s`、`iostat_latency_threshold_ms`、`vip_file_enable`、
    `vip_inode_count`。stock `init.rc` 只写 `en_iostat_enable`(1843/1853) 与
    `iostat_enable`(1650) —— **两者都在，OS4 实际用到的接口已满足**。
  - **差异**：stock 另有 `/proc/iostat_enhance/enable`（`init.rc:1844`），
    属 UFS/block 层而非 f2fs sysfs；我们**没有**（见 OPEN_ISSUES F1「观察」）。
  - → 因此「GKI 本体可逐字还原」仍成立（checkout stock tag 即得原厂形态），
    但**当前自编树里的这两个功能是自研复刻**，不能当作 stock 等价物。
- **同类的还有**：`CONFIG_F2FS_VIP_FILE`、`CONFIG_F2FS_FS_HYBRID_UFS`
  也是我们新增的（`fs/f2fs/Kconfig` 同一次 diff）。后者 help 明确写
  「AOSP block layer has no paired-LUN hybrid allocator, so this implementation
  reports the device as **not capable** and safely falls back」——
  **这正是 OPEN_ISSUES E1「`hybrid=1` → `-EOPNOTSUPP`」的由来**：我们只做了
  配置与 sysfs ABI 的壳，真实 hybrid 分配器不存在。
- **厂商设备模块**：`third_party/mtk-device-modules-hikari` 即官方
  `MTK_kernel_device_modules` 的 `dash-w-oss` 分支，已用 `diff -q` 证实与 MiCode
  官方字节一致。含 `drivers/ufs/`（3527 行 `ufs-mediatek.c` 全套）、
  `drivers/gpu/drm/mediatek/mediatek_v2/mi_disp/`、`drivers/mihw/`、
  `drivers/misc/xiaomi/mi_t1_chip/`、`drivers/block/zram/` XRING 扩展等。
- **stock 完整 config**：`dash/configs/stock.config`（2259 项，6.6.118）。
- **stock 符号表**：`handoff/dash-gap-handoff/device/stock.kallsyms.gz`（1.9 MB 压缩）。
- **stock 模块二进制全量**：638 个 `.ko`
  （vendor_ramdisk 275 + vendor_dlkm 285 + system_dlkm 78）。
- **stock boot 链完整备份**：`handoff/dash-gap-handoff/boot/`
  `boot_b.img`(64MB)、`init_boot_b.img`、`vendor_boot_b.img`(64MB)、
  `dtbo_b.img`、`vbmeta_b.img`。

### B. 行为可还原，但非逐字等价（源码可读，需要手工接线）

这些 **Kconfig 定义缺失或源码不在 device_modules 树**，但运行态实现有据可查：

- **XRING zram 三层扩展**（`zgroup` / `zgroup_wb` / `mctrl` / `xswapd` /
  `smart_cache` / `ilist`）：源码 11 个文件全在
  `hikari/drivers/block/zram/`（`xswapd.c` 38.6 KB、`zgroup_wb.c` 46.7 KB 等），
  但该目录**只有扩展源文件，没有 `zram_drv.c` / `Kconfig` / `Makefile`**
  ——因为它是 GKI 树，zram 主体在 `dash/src/aosp/common/drivers/block/zram/`（纯 AOSP，
  无 XRING）。**接线缺口**：
  - `CONFIG_XRING_ZRAM_MEMCG`、`CONFIG_XRING_ZRAM_XSWAPD` 在公开树中
    **只有 `dash.config` 引用，没有 `config` 定义**（全仓 grep 为空）；
  - 只有 `CONFIG_XRING_ZRAM_MEMCG_WRITEBACK` 有定义（`hikari/mm/Kconfig:212`）；
  - `zram_drv.c` 里对 zgroup/xswapd 的调用点、`Makefile` 的 obj-y 行需要自己补。
  → 重建需手工打通，**但所有算法实现在手，不是黑盒**。
- **`CONFIG_MI_MEM_EPOLL=m`**：`dash.config:54` 声明，但公开树**既无 Kconfig 也无源码**，
  真机四个模块目录里也**找不到对应 `.ko`**（只有 `mi_mempool.ko`）。
  → 该项在 stock 上实际未交付，属配置残留，**不影响还原**。
- **`CONFIG_MTK_GZVM=m`**：boot 里为 `m` 形态，源码在 ACK 树
  （`CONFIG_MTK_GZVM` 属 MTK 公共部分），可还原。

### C. 不可还原（源码闭源），但已有二进制或运行态证据

- **厂商闭源 `.ko`**（`mi_game` / `task_turbo` / `vip_sched` / `mi_reclaim` /
  `rss_monitor` / `dynamic_readahead` / `mi_memory` / `mi_mempool` / `fault_report` /
  `unionpower` / `touch_boost` / `binder_prio` 等）——**无源码**，是 stock 已交付的
  二进制。缓解：638 个 `.ko` 已全量备份；本内核通过 vendor-hook +
  `CONFIG_VENDOR_KO_COMPAT` 让其**照常加载运行**（真机 585 模块在跑），
  **不需要源码**。
- **stock `6.6.118` 的精确 commit `b9cc6ec16bc8`**——**不是 AOSP tag**；
  MiCode 公开分支是 6.6.89（`dash-w-oss`），已停更。缓解：用同分支 tag
  `android15-6.6-2026-01_r1`（==6.6.118）重建；残余差异只可能在小米未公开的
  LTS 补丁，可用 `stock.kallsyms` 逐个符号对照。
- **MTK `mediatek_v2` DRM / mi_disp / panel 的完整源码**——部分公开
  （`mi_disp/` 有，深层 panel/binding 无）。缓解：二进制备份 + hikari 的
  `mi_disp` 部分。
- **`drivers/misc/mediatek/` 深层专有驱动**（如 TEE / 相机 ISP 后端）——
  部分无源码。缓解：同上，二进制 + vendor 模块加载路径。

### D. 结论

**没有"无法还原到可用状态"的缺口。** 三类划界：

1. **要精确重建 stock 内核镜像** → **可以**：AOSP `android15-6.6` 的
   `android15-6.6-2026-01_r1` tag（=6.6.118）+ `stock.config` + 官方
   `dash-w-oss` device modules，三者齐备。
2. **要在自编内核里保留全部 stock 行为** → **已验证可行**：依靠 vendor hook
   + `VENDOR_KO_COMPAT` 让 638 个原厂闭源 `.ko` 原样加载（真机 585 个在跑，
   composer/图形栈/相机/UFS/F2FS 正常）。**闭源模块不需要源码**。
3. **唯一需要手工接线的是 XRING zram**：源码全在（11 文件），但
   `CONFIG_XRING_ZRAM_MEMCG`/`XSWAPD` 无 Kconfig 定义、缺 `zram_drv.c` 调用点与
   `Makefile` 接线。**这不是"无源码"，是"无接线"**——可解，工作量中等。
   这也是为什么当前内核的 XRING 由 **vendor `zram.ko`** 提供
   （269480 B，sha256 `21d0c6c6…`），而不是内核内建。

**唯一真正的未知**是 stock `6.6.118` 相对 AOSP 同 tag 是否有小米未公开的 LTS 补丁；
`stock.kallsyms` 提供了逐个符号对照的手段，但逐条 diff 未做（工作量极大，
且现有自编内核已在真机跑通全部关键路径）。

### 自研复刻 vs stock 自带：完整清单（2026-11-28 复查 `git status`）

`dash/src/aosp/common` 在 pin `a5c942b8c` 之上有**本地改动**，来源是本仓库的补丁系列。
逐个 `git status`/`git diff --cached` 判定：

**A. 我们自研的"小米接口复刻"（stock 有 ABI，源码闭源）**

- **`CONFIG_XIAOMI_ENHANCED_IOSTAT`** — f2fs `xiaomi.c` 415 + `xiaomi.h` 133 +
  `sysfs.c` +184 + `iostat.c` +49，共 **+864/−14（12 文件）**。
  **行为级复刻**：从正常 F2FS bio 完成路径采集纳秒延迟，4 个 bucket
  （read/write_sync/write_async/meta），window + daily 双统计。
  差距：stock per-device percpu 布局**未复现**，我们按挂载点聚合（Kconfig help 明说）。
- **`CONFIG_XIAOMI_EROFS_IOSTAT`** — erofs `iostat.c` 258 + `iostat.h` 58 +
  `sysfs.c` +32，共 **+390/−3（8 文件）**。
  **行为级复刻**：度量完成的 folio read。差距同上，percpu 逐设备布局未复现。
- **`CONFIG_F2FS_VIP_FILE`** — `xiaomi.c` 段 + `vip_file_enable`/`vip_inode_count`
  节点。**最小可观测实现**：VIP inode 管理器，默认休眠（无调用者插入则不动作）。
  差距：stock 的 VIP 调度联动（`vip_sched.ko` 侧）不在内核里，由厂商 ko 负责。
- **`CONFIG_F2FS_FS_HYBRID_UFS` + `CONFIG_BLOCK_HYBRID_UFS`** —
  `f2fs_hw_support_hybrid()` 等。**显式降级**：`return false` + `*avail = 0`，
  注释写「report no capability so F2FS always uses the normal allocator」。
  **真实 hybrid 分配器不存在**——这就是 `hybrid=1 → -EOPNOTSUPP`
  （OPEN_ISSUES E1）的根因。

**B. 判定结论**

- 这些**不是"空实现"**：除 hybrid 是刻意 no-op 外，iostat/vip 都是真实测量代码，
  且 Kconfig help 自己就写明与 stock 不等价（"not reproduced" / "conservative
  implementation"）。属**诚实的行为级兼容层**。
- **OS4 实际用到的接口已满足**：stock `init.rc` 对 f2fs 只写
  `en_iostat_enable`(1843/1853) 与 `iostat_enable`(1650)，我们两者都有。
- **仍缺一项**：stock `/proc/iostat_enhance/enable`（`init.rc:1844`），属 UFS/block
  层，我们没做（OPEN_ISSUES F1「观察」）。它由 property 门控，默认路径不受影响。
- **对"可还原性"的含义**：GKI 本体**可逐字还原**（checkout `android15-6.6-2026-01_r1`
  = stock 6.6.118 即得原厂形态，不含我们这些补丁）；而**当前自编树是
  "原厂形态 + 自研兼容层"**，不要把兼容层误当 stock 等价物。

---

## 2026-11-28 原厂 BTF 结构级对齐：推翻"符号名对齐即实现对齐"

**做法**：从原厂 boot（`f8f0de69…`）解出内核 Image → 提取内嵌 BTF
（偏移 24,222,976，6,127,622 B）→ `bpftool btf dump format c` 得到原厂每个
struct 的真实字段与偏移 → 与本编 `vmlinux` BTF 机器化比对。

**结果**：43 个结构大小不符、19 个结构仅原厂有。据此**否证了上一轮的核心判断**：

- 上一轮把 `omajili-manbu/Xiaomi_Rodin_Kernel_Enhance`（MT6878）当成 dash 同源实现移植，
  理由是 EROFS 9 个全局符号与 stock kallsyms 一一对应。
- BTF 证明符号名对上**不等于**实现对上：
  - 原厂 f2fs 用 `enhanced_iostat` + `iostat_stats`（window[20]/daily[10]/delay[10]，带 ab 组）；
    Rodin 用 `mi_iostat_obj` + 二维 `win_all/win_exceed/cum_*/hist`。
  - 原厂 erofs 用 `erofs_iostat` + `erofs_iostat_stats`（10/10/5/5/5）；Rodin 用
    `erofs_iostat_obj` + `erofs_iostat_cpu`（daily[2][5]/window[5]/…）。
  - 原厂 VIP 是 `f2fs_vip_manager{sorted,unsorted,…}` 双表；Rodin 是 `vip_arr`+`vip_map` 槽位表。
- 结论：**符号面对齐只能证明"存在同名实现"，不能证明"实现相同"**。此后凡宣称与
  stock 对齐，必须给出 BTF 字段级证据。

**本轮已按原厂 BTF 重建**（详见 TEST_REPORT §57）：

- **f2fs 增强 iostat**：原厂 `enhanced_iostat` / `iostat_stats`（20/10/10 + ab）→ 本编
  逐字段对齐（64 / 1696 B）。
- **erofs iostat**：原厂 `erofs_iostat` / `erofs_iostat_stats`（10/5/5 + ab）→ 本编
  逐字段对齐（64 / 856 B）。
- **f2fs VIP**：原厂 `f2fs_vip_manager`（sorted + unsorted 环形，48 B）→ 本编对齐。
- **hybrid die/info**：原厂 `f2fs_die_info`(72) / `f2fs_hybrid_info`(192) → 本编对齐。
- **SCSI fastdiscard（E3）**：原厂 `SCSI_DISCARD`+`SCSI_FASTDISCARD` 与
  `xiaomi_fastdiscard_info` → 本编新增实现 + `fastunmap_cmd_count`/
  `multi_unmap_len_max` 两个 sysfs 节点。

结构大小实测（`pahole` vs 原厂 BTF，9 项全中）：`enhanced_iostat` 64=64、
`iostat_stats` 1696=1696、`erofs_iostat` 64=64、`erofs_iostat_stats` 856=856、
`f2fs_die_info` 72=72、`f2fs_hybrid_info` 192=192、`f2fs_vip_manager` 48=48、
`vip_inode_sorted/unsorted` 8/4=8/4、`latency_stats` 24=24。

**兼容性**：上述结构均不出现在任何厂商 `.ko` 的导入符号中，也未 `EXPORT_SYMBOL`，
故对齐只影响内核自身行为，不影响 638 个预编译模块。

**仍不可还原（无公开源码，全 GitHub 代码搜索无结果）**：`mthp_compact`、
`nr_free_mthp`、`nr_free_fraged`、`set_inode_dst_flag`、`__alloc_busy`、
`__blkdev_query_disk`、`f2fs_init_post_read_wq`、`f2fs_update_die_usage`、
`f2fs_inode_set_task_flag`、`f2fs_get_alloc_range`、`f2fs_init_ext_cursegs`、
`f2fs_handle_error_async`；以及 `f2fs_stat_info`(944 vs 800)、
`f2fs_mount_info`(512 vs 384)、`f2fs_bio_info`/`io_info`/`gc_control`/`inode_info`
（各差 8 B）的厂商附加字段。

### 剩余 61 项原厂独有符号的完整定性（2026-11-29）

- **加固/调试守卫（28）**：KFENCE / UBSAN / SLUB_DEBUG / SLAB_FREELIST_HARDENED /
  INIT_ON_ALLOC / slabinfo —— 机主明确要求在日常构建中关闭，**不是缺口**。
- **厂商 MM 私有（11）**：`mthp_compact*`、`mthp_page_percentage`、`nr_free_mthp/fraged`、
  `set_inode_dst_flag`、`__alloc_busy`、`__blkdev_query_disk` —— dash 专属闭源补丁，
  全 GitHub 代码搜索无源码。
- **f2fs 专属（9）**：`f2fs_init/destroy_post_read_wq`、`f2fs_init/destroy_xattr_caches`
  （旧名）、`f2fs_get_alloc_range`、`f2fs_handle_error_async`、`f2fs_init_ext_cursegs`、
  `f2fs_inode_set_task_flag`、`f2fs_update_die_usage` —— 同上。
- **5.x 旧 API 保留（4）**：`ring_buffer_read_prepare(_sync)`、`cpudl_set/clear_freecpu`
  —— 上游已删除，原厂保留了旧实现。
- **上游重命名/删除（5）**：`nf_conncount_add/count`（我们为 `_skb` 后缀）、
  `ip_route_output_tunnel`、`ip6_dst_lookup_tunnel`、`inet_frag_rbtree_purge`。
- **可见性差异（4）**：`xfrm_state_delete_tunnel`、`f2fs_proc_root`、`iostat_array`、
  `destroy_params` —— 我们有同名实现但为 `static`，原厂为全局；无任何厂商模块引用，
  不影响兼容性。

结论：**没有一项是"原厂有功能而我们缺失且可获取源码"的**。剩余差异全部属于
（a）机主主动关闭的加固项、（b）无公开源码的 dash 闭源补丁、（c）上游版本演进造成的
API 增删、或（d）纯符号可见性差异。
