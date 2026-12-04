# 2026-12-04 主机自行黑屏重启：只读取证

状态：**异常重启已确认；固件报告 Fatal 硬件错误；具体故障部件未定位。**

本次用户授权为“查看最近的重启记录并分析问题”。工作区
`D:\work\KU5P_FX_Accelerator`，进入源
`956f84cea5569ef2c2d1910ce82e468f8bc4b6da`，记录分支
`codex/host-restart-triage-2026-12-04`。仅读取主机/工程日志、复制本次转储并离线解码，
未运行求解、压力测试、BAR/DMA、Vivado，也未更改 BIOS、驱动、安全设置或重启。
原 FPGA HOLD 与旧 XDMA 包拒绝状态保持。当前 FPGA 镜像未查，UNKNOWN。

## 直接测量与用户观察

全部时间为北京时间，2026-12-04。

| 时间 | 证据 |
| --- | --- |
| 20:10:43 | CST 远程 runner 开始 WING-WIDE 求解 |
| 20:11:25 | CST Frequency Domain S-Parameter 2022.5 开始计算 |
| 20:11:39 | WER 对 `Viewer3D_AMD64.exe` 记录 `RADAR_PRE_LEAK_64`；不能等同于内存耗尽或崩溃原因 |
| 20:46:05 | 重启前最后一条 System 日志，为重复 Schannel TLS 凭据错误 |
| 20:47:06 | CST 第 50/68 个频点，4.75 GHz 开始 |
| 20:48:40 | CST 最后有效日志：该频点求解计时，约 243 万自由度、417565 网格；无正常结束记录 |
| 20:50:34.5 | Windows 本次启动 |
| 20:50:36 | Kernel-Power 41，BugcheckCode=0、PowerButtonTimestamp=0、LongPowerButtonPressDetected=false |
| 20:50:39 | 本次 WHEA 与 USBHUB3 LiveKernelReports 创建 |
| 20:50:41 | EventLog 6008、WHEA-Logger 1 |

6008 给出的上次关闭时间是 20:44:03，但其后仍有 System/CST 写入，不能拿它作为精确故障时刻。
故障可约束在最后 CST 写入之后至本次启动之间，而非精确定位到某一秒。
用户确认没有按电源/重启键；未留意到蓝屏，直接黑屏，似乎听见平常关机时的“哒”声。
该声音是供电路径的线索，不能单独认定电源保护或电源损坏。

当前可查的重启事件中，本次之前最后一次为 11 月 2 日 21:22 的人工恢复重启；
本次附近无 1074 正常请求重启、6006 正常日志停止或 WER 系统蓝屏 1001。
没有证据支持 Windows Update 发起本次重启，但日志缺失不能证明某类故障绝无可能。

## WHEA 离线结果

保全 `WHEA-20261204-2050.dmp`，262144 字节。
SHA256：`5E6D2BC0982A585E44F73973771F89441895E701815352550C513BDEF7811397`。

使用已有 Microsoft DbgEng、匹配内核映像及匹配 PDB，未强制接受不匹配符号：
内核 `10.0.19041.6456`，`ntkrnlmp.pdb` ID
`F57E740B088E5056E8AF0772F1CC5BEB1`。执行 `.bugcheck`、`kv`、`dt`。
初次 `!analyze -v` 因本地缺分析扩展不可用；后续直接用匹配类型和栈验证结果，不宣称运行了完整扩展分析。

- Live dump 诊断码 `0x124`，参数 1=`7`；**这是启动后生成的 live dump，不证明故障前发生了 0x124 蓝屏。**
- 转储 uptime=4.674 秒，栈为 `WheapReportLiveDump -> WheapReportDeferredLiveDumps -> WheaCrashDumpInitializationComplete`。
- CPER 长度 3552、Severity=`WheaErrSevFatal`，NotifyType=`BOOT`，flags=2（PreviousError）。
- 三段长度为 2592、544、72，均 Fatal，均 Firmware Error Record Reference
  `81212a96-09ed-4996-9471-8d729c8e69ed`。
- 每段 firmware type=2、revision=2，payload GUID
  `8f87f311-c998-4d9e-a0c4-6065518c4f6d`，Intel 官方 crashlog 源码将其识别为 Intel Crash Log。
- 独立按 CPER 布局解析事件 RawData，与转储类型读回的长度、分段、GUID 和严重性一致。
- 厂商私有 payload 尚未解码；不能从这些通用字段断言 CPU 核心、内存、电源、GPU 或 FPGA 损坏。

同时保全 `USBHUB3-20261204-2050.dmp`，262144 字节，SHA256
`36D76B61965DEAC96057BF7AEDE946C844DACC812C27FA7D554698E5A0B2A0A2`。
其诊断码 `0x144`/参数1=`0x3003` 表示 USB 设备枚举失败；uptime=5.282 秒，发生在本次启动后，
目前不能把它归因到此前整机重启。

## 主机基线与 CST

- i5-14600K，PRIME Z790-P BIOS 1812；SMBIOS 本机 ReleaseDate 为 2025-01-21，
  与 ASUS 官网该版本发布日期不同，两者分别保留，不混为同一时间。
- CPU 注册表 Update Revision 字节 `00-00-00-00-2B-01-00-00`，报告修订值 `0x12B`。
- 两条各 16 GiB 内存仍为 4000 MT/s；此前 MemTest86 通过不证明当前整机负载稳定。
- XDMA 驱动包和服务均无，BCD testsigning=No，转储已加载模块无 XDMA。
  无证据将这次事故归于此前已移除的 XDMA 软件；本次未审查 FPGA 当前硬件状态。
- NVIDIA RTX 5060 Ti 当前 Present/Problem=0，驱动 `32.0.15.8157`。
  父设备实读为 Intel Root Port `7A44`。
  11 月 2 日以来该根端口累计 113 条 WHEA 17（CorrectableErrorStatus=1，UncorrectableErrorStatus=0），
  最近两条为 12 月 3 日 15:52、17:41；12 月 4 日故障前未找到同类新增事件。
  这是需要独立排查的链路线索，尚未与本次 Fatal 固件记录建立因果关系。
- CST 路径：`D:\DingoKI-TWPA\runs\FT01-WING-WIDE-20261204-A\solved`。
  runner runtime_state 仍显示 RUNNING，时间停在启动时；它是断电前残留状态，不是当前仍有求解进程的证据。
  本次启动后仅见 CST 后台服务，未见实际求解器运行。未发现本轮 GPU 加速是否开启的充分证据。
- 未找到本次资源耗尽事件；CST Viewer 的 RADAR 事件不足以认定 RAM 耗尽。
- Wi-Fi 服务 `AicWifiService.exe` 的应用崩溃发生在 20:50:43，晚于启动，不能解释先前重启。

## 判断、下一步与边界

已证明这次是 CST 求解期间发生的整机异常中断，并且下一次启动报告了前次 Fatal 固件硬件错误。
“CST 当时在运行”与“CST 软件本身导致重启”是不同结论，后者尚无证据。
优先审查 CPU/主板固件与供电/散热稳定性，再单独排查长期 PCIe 纠正错误；
尚无事故前温度、电压、功率曲线，不能区分 CPU、VRM、PSU 或保护动作。

ASUS 官方页面当前提供 1846 正式版本（2026-11-17），并在 1820 说明中明确包含 0x12F
及针对 Intel 13/14 代 Vmin Shift 条件的改进。本机仍为 1812/0x12B，固件评估是具体下一项，
不是“CPU 已损坏”的证明。升级前须另外取得具体授权、保存 BIOS 配置并评估 ME 更新不能随 BIOS 回退的限制。
下一轮可先准备传感器记录和 Intel 默认功耗基线方案，得到新授权后再做一次有限负载对照。
本轮不自动恢复中断的 CST 求解，不修改其残留状态，不开展无监控压力测试。

原始事件、两个转储、匹配符号读回、CST 日志副本和哈希存于
`D:\tmp\host-restart-20261204`，不提交 Git。
证据级别为 HOST LOG + OFFLINE DUMP；RTL/SIM/BUILD/BOARD/DMA 测试全部 NOT RUN。
当前状态：`HOST_RESTART_CONFIRMED__FATAL_FIRMWARE_RECORD__ROOT_CAUSE_OPEN`。

参考：

- [Microsoft：事件 41 的解释与限制](https://learn.microsoft.com/en-us/troubleshoot/windows-client/performance/event-id-41-restart)
- [Microsoft：WHEA 错误记录头](https://learn.microsoft.com/en-us/windows-hardware/drivers/ddi/ntddk/ns-ntddk-_whea_error_record_header)
- [Intel 官方 Crash Log GUID 定义](https://github.com/intel/crashlog/blob/main/lib/src/cper/section/fer.rs)
- [Microsoft：USB 0x144 子码](https://learn.microsoft.com/en-us/windows-hardware/drivers/debugger/bug-check-0x144--bugcode-usb3-driver)
- [ASUS PRIME Z790-P BIOS 发布说明](https://www.asus.com/me-en/supportonly/prime%20z790-p/helpdesk_bios/)
