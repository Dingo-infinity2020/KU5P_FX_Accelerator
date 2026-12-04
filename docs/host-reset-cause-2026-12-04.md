# 12 月 4 日异常重启的复位机制与验证步骤

本轮依据用户的根因排查请求，从 [初次事故记录](host-restart-triage-2026-12-04.md) 继续分析。工作区为 `D:\work\KU5P_FX_Accelerator`，分支为 `codex/host-restart-triage-2026-12-04`，起点为 `af01c542d55df83d71a6ac2d6f4e4ed6159d994e`。

## 已定位主机复位超时

启动后 WHEA 转储包含与事件 RawData 字节完全一致的 3552 字节 CPER。内部三条 Intel 记录均为 product `0x37`，Intel 官方仓库匹配 `ADP/S`。主 PMC revision 5 的 2508 字节记录表示采集完成，按官方 CLDIC 算法验证 DWORD 和为零。PMC header 的 `reason=0x5` 保留原值，未给该数值赋予未经证实的含义。

用对应产品与修订的官方 PMC_RST revision 1 表解码 40 字节记录，以下四组寄存器给出直接证据。

| 字段 | 值 | 解码 |
| --- | --- | --- |
| `gblrst_req_0` | `0x00001c00` | `pmc_fw`、`pchpwr_flr`、`syspwr_flr` 请求位均置位 |
| `gblrst_cause_0` | `0x00000400` | PMC 固件触发全局复位 |
| `fw_gblrst_cause_0` | `0x00000001` | `host_reset_timeout` |
| `host_pr_cause_0` | `0x00000002` | `cf9`，主机复位控制路径 |

Intel 700 系列 PCH 文档说明，芯片组发出主机复位后若未按时收到处理器应答，会升级为带电源循环的全局复位。该过程能解释黑屏和类似关机的响声。记录提供的是复位链条，尚缺 CF9 最初来源和应答超时起因。电源良好信号丢失属于复位请求记录，最终复位原因是固件超时。这几个位缺少相互先后的时间信息，无法区分供电先异常和电源循环过程中信号随之下降。

该次记录的三个 Intel 数据块均属于芯片组电源管理诊断范围。当前证据没有独立处理器 MCA 报告，也没有能将此次复位指向 RTX 链路的设备地址。按同产品的 PMC revision 5 表读取 28 组 PCIe 快照，所有 `ues`（不可纠正错误状态）、`ces`（可纠正错误状态）、`res`（根错误状态）均为零。快照只反映采样时读到的寄存器，内部端口未与 Windows 地址逐一映射。旧的 7A44 已纠正错误作为另一条可跟踪线索。当前启动仍为 20:50:34，复查时同一次启动仅有原始 WHEA 1 和 Kernel-Power 41。RTX 当前链路 Gen4 ×4。

## 第一项现场对照

用户补充墙插距离太远。实际第一轮改为使用原排插并保留主机原插孔。由用户先关掉并移除其他非必要负载，保留屏幕、联网及求解所需设备。独立移除辅机负载时，主机可以保持开机。记录保留设备和排插额定值，再做有人值守的同工程复测。这个对照只降低共享负载，排插本体和上游供电仍待区分。若排插出现明显发热、焦味或插头松动，改用完好的排插后再测试。21:13 复查仍为 20:50:34 那次启动，只有原始 WHEA 和异常关机，未见实际 CST 求解进程。

用户确认主机一直用共享排插，插接设备较多，机内电源型号未知。可达的接地墙插仍可作为后续对照。若近处没有可用墙插，可保持同一个上游插座，换一条额定容量合适的已知正常排插。现场人员保存工作并正常关机后移动主机电源线，再开机。更换排插对照主要验证排插本体和接触点，共用上游回路时无法排除回路本身。插孔数量不能代替对总负载的测量。

开机后复核启动时间、是否正常退出上次 Windows、WHEA、41、6008 和新 LiveKernelReports。成功引导后启用温度及功耗记录，再由现有 CST 操作者从已保存输入以新的输出目录复跑同一份 WING-WIDE 求解。首轮由人在场观察。记录 CPU Package 温度和功耗、GPU 温度和功耗、内存提交量和求解进度。传感器采样用于观察热与负载，毫秒级掉压要靠已知正常电源的对照或专业测量才容易区分。

已把 HWiNFO 便携版从官网下载并解包到本机证据目录，核验 HWiNFO64.exe 的 REALiX 数字签名为 Valid，尚未启动。复测时使用 Sensors-only 和 CSV 日志。

原故障窗口约为求解启动后 38–40 分钟。首次通过标准是完整完成 68 个频点、输出成功回执、整机无重新启动、无新增 Fatal WHEA。只跑几分钟不覆盖旧窗口。一次通过用于判断能否恢复有人值守的计算，间歇性故障归因还需多次可比运行。若墙插下仍出现同一签名，停止该轮并取新证据，下一步借用已知正常的电源作单变量对照，或先由维修台验证供电。换模组电源使用该电源原配线材。

## 已准备固件候选

主板实读为 ASUS PRIME Z790-P（DDR5、非 WIFI），当前 BIOS 1812，CPU CPUID `0xB0671`，微码 `0x12B`。已从华硕下载 1846 正式版。官方 ZIP SHA-256 与下载内容完全匹配：

`C6FE2BD3B61C4E39561486B5EDD01729FD120B35239AB37752F4F53BC47E6131`

在解包的 CAP 内找到 CPUID `0xB0671`、platform flags `0x32` 的 Intel 微码 `0x133`。其 219136 字节通过 Intel 微码 DWORD 校验。实际生效版本需要刷写后读回。CAP 本机 SHA-256 为：

`3BFE7032CB67A95A2423837BDFDB08743F137179EDF04308F93064DB2A8CDAC3`

供电稳定后，如需进行固件对照，由现场人员记录启动顺序、VMD/存储模式、内存频率、核显设置和 PCIe 配置，确认设备加密/恢复资料，再使用 UEFI EZ Flash 3 和同型号 1846 CAP。建议使用 Intel Default Settings 并保留已验证的 DDR5-4000 和原槽位配置。实际刷写、重启及固件回退风险需独立确认。华硕文档的 CrashFree BIOS 是恢复机制，ME 固件可能无法随旧 BIOS 回退。

如果墙插、正常电源及官方 BIOS/默认功耗基线下仍得到同样的 host reset timeout，保留转储并在最小配置下做维修台单变量替换。先检查板上供电与 CPU 应答链条，再用已知正常主板或同平台 CPU 交叉验证后决定保修部件。Intel 将 i5-14600K 列入延保型号。

本轮实际完成日志复查、两份 CPER 副本比对、PMC 字段解码、官方固件 ZIP 校验和 CAP 微码验证。刷写、供电切换后的实机复验与任何 CST 重跑尚无本站执行结果。未接触 FPGA、安装 XDMA 或改系统设定。原始材料在 `D:\tmp\host-restart-20261204`，留在本机。

- [Intel ADP/S 产品定义](https://github.com/intel/crashlog/blob/main/lib/collateral/ADP/S/all/all/crashlog/target_info.json)
- [Intel PMC_RST revision 1 解码表](https://github.com/intel/crashlog/blob/main/lib/collateral/ADP/S/all/green/crashlog/decode-defs/PMC_RST/1/layout.csv)
- [Intel 700 系列芯片组复位行为](https://edc.intel.com/content/www/es/es/design/products-and-solutions/processors-and-chipsets/700-series-chipset-family-platform-controller-hub-datasheet-volume-1-of/005/reset-behavior/)
- [华硕 PRIME Z790-P 官方 BIOS](https://www.asus.com/supportonly/prime%20z790-p/helpdesk_bios/)
- [华硕 EZ Flash 3 操作](https://www.asus.com/support/faq/1012815/)
- [Intel 处理器保修](https://www.intel.com/content/www/us/en/support/articles/000024255/processors.html)
