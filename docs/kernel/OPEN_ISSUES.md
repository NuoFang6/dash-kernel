# 未完成项、风险与验证缺口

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

## 1. 结论摘要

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

## 2. 缺口总览（唯一表格）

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

### 2.1 判定分类（先看这里判断哪些仍然 OPEN）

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


## 3. 已证伪 / 保持 stock 的证据链（供复核）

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

### 3.1 「不可补齐」的证据链（K1–K6、K8，2026-11-29 复核）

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

## 4. 待决策项的执行预案（机主定后按此做）

### 4.1 XRING 后端（A3/A4）——已收口，不需对齐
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

### 4.2 blkio（B1/B2）
- [ ] `weight` → `blkio.bfq.weight` alias 评估；`group_idle` 在 BFQ 无对应，明确记「不适用」，
      不改 cgroup 子系统编号。
- [ ] 先决策 cpq 与 ADIOS 取舍；确定恢复才实现 `cpq.level`。

### 4.3 MGLRU（G1）
- [ ] SmartCache 关闭、仅改 MGLRU 的受控 A/B（meminfo/vmstat/文件页/swap/OOM/lockup/功耗）。
      未完成前 MGLRU 日常构建保持关闭。

### 4.4 验证缺口（H1–H6）
- [ ] 逐项补实测；结果追加 TEST_REPORT，STATUS 只留摘要。
- [x] BBR3 ECN 5ms 门槛属上游策略、丢包吞吐短板已有受控链路实测（TEST_REPORT §43），不作兼容缺陷。

### 4.5 新增可选性能项（F3/F4/F5，2026-11-28 搜出的真实缺口）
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

### 4.6 KylinKernel 移植候选（J1/J2，2026-11-28 提交历史深挖）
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

## 5. 必须保持的兼容约束（硬门禁，非决策项）

- `CONFIG_RSEQ`/`SCHED_MM_CID` 必须关；否则 `task_struct` 与厂商 `mi_game.ko` 硬编码偏移漂移。
- `CONFIG_CGROUP_DEVICE`、`CONFIG_CGROUP_HUGETLB` 必须关；否则 cgroup 子系统编号与
  `struct cgroup` 布局漂移。七项 v1 controller 保持
  `cpuset/cpu/cpuacct/blkio/memory/freezer/net_prio` 顺序。
- writeback 回移 0004 暂不启用；新增字段只放允许的 KABI/OEM reserve 槽。
- 每次改配置/结构必跑 `python3 dash/scripts/check-abi.py <vmlinux>`，并核对厂商模块加载/
  KCFI/dmesg/OS4 启动日志。
- MGLRU 默认关、MPTCP 关（`inbound-mptcp: false`）。
- 不关 SELinux，不写 `lk`/`super`/用户数据，不清 AVB footer、不改 vbmeta flags。

## 6. 已关闭或不再列为缺口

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
