# NW 恢复交接与只读复核 | 2026-12-06

用户交接的当前配置为 A2+B2、DDR5-4000、仅核显，12 月 5 日晚空闲观察，12 月 6 日由用户做同配置冷启动，CST 暂停。工作区为 `D:\work\KU5P_FX_Accelerator`，分支 `codex/host-restart-triage-2026-12-04`，起点 `8a2a68a2e6cfe96d3a25eca5cd03fa0149e5cbeb`。

**12 月 6 日 11:30 更新。** 用户完成重新开机。Windows 在 11:23:09 收到关机请求，11:23:18 记录内核关机，11:25:15.500 完整引导（类型 `0x0`），报告上次关机和引导均成功。日志能验证关机后完整引导，交流侧是否拔掉电源须以现场情况为准。两条 16 GiB DDR5-4000、UHD 770、无 NVIDIA 显示设备、BIOS 1812。到 11:30:51 没有新增 WHEA、41、6008、BugCheck 1001、显示或存储错误。管理员复查确认无新 Minidump 或 LiveKernelReports，`MEMORY.DMP` 仍为 12 月 5 日旧文件。CST 只见开机服务，未启动求解。此轮启动检查通过，观察约 5 分 36 秒，根因待查。等待用户决定下一项单变量测试。

以下时间为北京时间。主机实测为两条 16 GiB DDR5-4000、Intel UHD 770、没有物理 NVIDIA 显示设备枚举，BIOS 1812。用户报告两条分别单插以及双条 MemTest86 通过。该结果无法排除间歇性故障。

## 系统日志

| 时间 | 证据 |
| --- | --- |
| 12-05 10:18:33–36 | 启动记录和 6008，后者指向 10:06:32 的先前异常关闭 |
| 12-05 10:39:16.771 | 两份转储头记录 `0x4E`、参数 1=`0x99`，当时内核运行约 14.43 秒 |
| 12-05 15:53:21–27 | 启动后补报 41、6008、BugCheck 1001，41 为十进制 78，1001 为十六进制 0x4E。6008 将前次异常关机记为 10:39:07。另有 WHEA-Logger 3 |
| 12-05 16:05:34–16:06:06 | Windows 收到正常重启请求并有日志服务停止及内核关闭记录 |
| 12-05 22:02:14.500 | 最近一次已见启动，Kernel-Boot 报告先前关机和引导成功 |
| 12-06 11:05–11:07 | 复核仍为 22:02 这次启动，未见之后的 WHEA、41、6008、BugCheck 或 Display/存储错误。12 月 6 日计划中的冷启动尚无日志证据 |

15:53 的 WHEA 3 原始 CPER 为 316 字节，通知类型 BOOT。记录头与单一厂商段的严重性均为 `3 / Informational`，与 12 月 4 日 20:50 的 Fatal WHEA 1 不同。15:53 的 41 与 BugCheck 属于同一次遇错后补报。系统日志未给出 C 轮之后最初蓝屏的精确时间。

## 12 月 5 日可读的转储

本机的 `C:\Windows\MEMORY.DMP` 为 1450083793 字节，另有 `120526-3421-01.dmp` 为 2523188 字节。两者于 15:53 写出，内含同一宗 10:39:16.771 的故障。先前两份零字节 minidump 仍在。未发现 22:02 之后写入的新转储。两份新证据已复制到 `D:\tmp\host-recovery-20261206` 并核对原件和副本的 SHA-256，原件保留。

Microsoft DbgEng 用匹配的内核 PDB 读取两份转储。BugCheck `0x4E (0x99, 0x27531d, 0x3, 0x1)`，栈由 `dxgmms2.sys` 进入 `MmUnmapViewOfSection → MiDeletePteRun → MiBadShareCount → KeBugCheckEx`。图形内存管理在拆除映射时检测到页表或页帧元数据损坏。转储的已加载模块未见 `nvlddmkm` 或 `XDMA`。两份栈一致，图形模块精确函数的 PDB 下载因 TLS 中断未取得，模块与 Windows 内核路径可读。该栈无法区分此前的软件写坏、内存子系统异常等来源，无法据此指定硬件部件。用户看到的早前 NVIDIA 0x50 和本次 0x4E 分别保留。

## CST C 轮

仅读取 D 盘原件 `D:\DingoKI-TWPA\runs\FT01-WING-MESH-REPAIR-20261204-C`。运行器于 23:35:39 开始，CST 于 23:36:13 开算。第 4 次网格自适应在 23:42:12 报告达到设定精度，All S-Parameters delta 为 0.0183566。此后第 23/68 点 3.02 GHz 的计算行在 23:48:47 截断，`output.txt` 最后一行宣布第 24/68 点 3.03 GHz，没有该点完成证据，也没有全扫频完成、后处理结束或正常退出的回执。`runtime_state.json` 留在 RUNNING，退出码为空，`runner_solve.json` 缺失。C 轮判为中断，四轮网格自适应达到阈值仅能支持局部阶段，完整扫频和科学收敛均未验收。E 盘在复核时未挂载，此前的部分备份状态以用户交接和备份内记录为准。

本轮只读取证、离线调试和本地保存证据。CST 复跑、硬件和 BIOS 变更、驱动处理、修盘均未执行。下一项仅为用户正常完成同配置冷启动后重新读启动时间、事件和转储基线，由用户决定后续单变量动作。

- [Microsoft 0x4E 参数说明](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/bug-check-0x4e--pfn-list-corrupt)
- [Microsoft WHEA 严重性枚举](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntddk/ne-ntddk-_whea_error_severity)
