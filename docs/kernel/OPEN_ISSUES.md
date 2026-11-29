# 未完成项、风险与验证缺口

> 本文件是当前缺口、风险和可执行 todo 的唯一台账。当前版本与实机状态见
> [STATUS.md](../STATUS.md)；原始命令、日志和失败复盘见
> [TEST_REPORT.md](TEST_REPORT.md)；特性取舍见
> [FEATURES_SURVEY.md](FEATURES_SURVEY.md)。
>
> 最后更新：2026-11-29（原厂 BTF 结构级对齐完成；新增 **K 组「不可补齐」定格条目**，
> E3/E4 已关闭）。以 OS4.0.4.0、实机 `6.6.144-4k #6`（dash，NoLTO 验证版）实测为准。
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
| A3 | **XRING `zgroup_enable`** | 是（dash 真正的 zram 分组回写开关） | 节点存在，值 **0**；`[zram]` 含 `zgroup_enable_show`；源码 `mtk-device-modules-hikari`；语义见 venus 文档 | OPEN-待决策——是否启用 XRING zgroup / 与 SmartCache 关系待定 |
| A4 | **XRING `memory.xswapd.*`**（后台换出线程） | 是（stock `XRING_ZRAM_XSWAPD=y`） | 16 个节点全在；实测 `enable=0`、`watermark(mem_press)=3000`、`quota=7GiB`、`stat nr_comp=0`；源码 `xswapd.c` + venus 文档 | OPEN-待决策——是否启用自动 xswapd（stock 默认关） |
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
| F3 | `lz4asm`（**EROFS** LZ4 解压 NEON 加速，非 zram） | 否（ROM 仅留卸载口 `persist.sys.stability.lz4asm=off`） | 四个模块目录 `lz4asm=0`，`kallsyms` 无符号；但**依赖齐备**：`android_vh_lz4_decompress_bypass` 已导出、`fs/erofs/decompressor.c:250` 已调用、EROFS `available_compr_algs=0x01`(LZ4) | OPEN-未做——可选性能项；完整源码 KylinKernel `drivers/module/xiaomi/lz4asm/` + `lib/lz4/lz4armv8/` |
| F4 | **XRING `lz4p` zram 压缩算法**（`CONFIG_XRING_ZRAM_LZ4P`） | 否（stock dash 未编入） | 设备 `comp_algorithm` = `lzo lzo-rle lz4 zstd [lz4kd]`，无 `lz4p`；vendor `zram.ko` 中 `lz4p` 字符串 0 | OPEN-未做——可选性能项；唯一公开源码在 `marble`（`lib/lz4p/` 12 文件 + `zcomp.c` 注册） |
| F5 | **`kshrink_slabd`**（异步 shrink_slab） | 否 | `lsmod` 无；`/proc/kallsyms` 中 `shrink_async` 计数 0 | OPEN-未做——性能项；完整源码两处（`marble:drivers/staging/kshrink_slabd/` 230 行精简版；`KylinKernel:drivers/module/xiaomi/kshrink_slabd/` 634 行），仅需本树已导出的 `android_vh_shrink_slab_bypass` + `shrink_slab` |
| G1 | MGLRU / SmartCache 与 OOM deadlock 因果 | 否（厂商默认关） | `lru_gen=0x0000`，SmartCache 默认开 | OPEN-待决策（隔离 A/B 前保持关） |
| H1 | 性能/功耗 A/B（stock vs 自编） | — | 缺数据 | OPEN-未做 |
| H2 | suspend/resume ≥10 次 | — | 缺数据 | OPEN-未做 |
| H3 | UFS 长时 I/O / 冷缓存回读 / power-loss | — | 缺数据 | OPEN-未做 |
| H4 | mihomo/AsteriskMETA 网络回归（TUN/热点/弱网/30min） | — | 未做 | OPEN-未做 |
| H5 | KSU/SUSFS/BakaSU/DroidSpaces 独立回归 | — | 部分验证，未独立回归 | OPEN-未做 |
| H6 | 隔离 FS 的 checkpoint/end-I/O 故障注入 | — | 静态核对过 | OPEN-未做 |
| I1 | `zram.ko` 文件身份（已澄清） | — | **运行的是 vendor_boot ramdisk 的厂商 zram.ko（269480 B，含 zgroup/mctrl/xswapd，无 mfz；sha256 `21d0c6c6…`）**，不是 `/system_dlkm` 的 85 KB AOSP 版；见 [ZRAM_EXTM.md](ZRAM_EXTM.md) | 已澄清（保持 vendor zram；不得替换） |
| J1 | **rtmutex `__waiter_prio()` fair-task clamp** | 否（内核内部正确性） | 我们 `kernel/locking/rtmutex.c:335` 为裸 `return task->prio;`——每个 CFS waiter 的 nice 派生 prio 不同，每次入队翻转 top-waiter，牵连 `rt_mutex_adjust_prio_chain()` 与 PI reweight | OPEN-待决策——纯逻辑修复、零 ABI 影响，**建议做**；来源 Kylin `050a782f1` |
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

共 **27 个 OPEN**（表内 43 行 − 16 行已收口），分三类：

- `OPEN-待决策`（7）：A3 A4 B1 B2 G1 J1 J2 —— 等机主定夺，**不擅自做**。
- `OPEN-未做`（11）：E5 F3 F4 F5 H1 H2 H3 H4 H5 H6 J4 —— 源码可得、方案已写，
  只是没排期。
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

### 4.1 XRING 后端（A3/A4）
- 源码：`third_party/mtk-device-modules-hikari/drivers/block/zram/{zgroup,zgroup_wb,
  mctrl,xswapd,smart_cache}.c`（mt6991 分支），是该机型 `zgroup_enable`/
  `memory.mctrl.*`/`memory.xswapd.*` 的权威实现。
- [ ] 先只读核对：我们的 AOSP zram 是否已带这些 vendor 扩展；`zgroup_enable=0`
      是否符合厂商预期；`xswapd` 是否需与 `CONFIG_XRING_ZRAM_XSWAPD` 对应开启。
- [ ] 若决定启用：按 stock 语义对齐，跑 `check-abi.py` + 厂商模块/KCFI/dmesg 核对；
      禁止伪造空节点。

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
- **F3 `lz4asm`（EROFS 解压 NEON 加速，非 zram）**：源码 `KylinKernel:
  drivers/module/xiaomi/lz4asm/lz4.c`（547 行）+ 依赖 `lib/lz4/lz4armv8/`
  （`lz4armv8.S` 312 行 + `lz4accel.c/h`）。**前提全备**（hook 已导出且已调用、
  EROFS 用 LZ4），但需同时引入 `lz4armv8` 与 `lib/lz4/Makefile` 一行，且我们树
  `lib/lz4/` 目前无该目录。**收益**：EROFS 解压 CPU 降耗（只影响读压缩页，
  不动 ABI）。风险：CFI 需保留 `__cfi_*` 包装；汇编质量需 A/B。
  → 可与 F5 并列候选，但工作量大于 F5。
- **F4 `lz4p`**（zram 压缩算法，优先级最低）：需引 `lib/lz4p/`（12 文件，含 `.S` NEON 汇编）
  + `lib/Kconfig`/`lib/Makefile` + `zcomp.c` 注册 `"lz4p"`。**风险**：dash 的 zram 是
  厂商 ko，`zcomp.c` 在 ko 内不在内核镜像里 → 内核侧加 `lz4p` 也**不一定**能被厂商
  zram 选中。落地前必须先确认 dash 厂商后端是否预留算法名（当前 `comp_algorithm`
  无 `lz4p` 已说明未预留）。因此**建议 F4 暂缓**。
- **E5 UFS `power_mode`**：只读研究价值；`ShriHari33/mt6991-ufs-gear-lane` 的
  `proposed/0001`+`0002` 对 stock `android15-6.6` 干净应用（其对 stock 6.6 未编译验证）。
  若要动 UFS，必须先在 stock 上 dry-run + 单独验证，不与 F3/F5 混做。

### 4.6 KylinKernel 移植候选（J1/J2，2026-11-28 提交历史深挖）
- **J1 rtmutex `__waiter_prio()` clamp（建议优先做）**：改动 13 行、单文件
  `kernel/locking/rtmutex.c`。把 `return task->prio;` 换成
  `prio = task->prio; if (!rt_prio(prio)) return DEFAULT_PRIO; return prio;`。
  零 ABI 影响（不改任何 struct）。验证：`lockstat`/`perf lock` 看 PI 链长度与
  `rt_mutex_adjust_prio_chain` 调用次数；A/B 桌面流畅度。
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